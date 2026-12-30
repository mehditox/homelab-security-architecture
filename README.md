# Homelab: Proxmox Zero-Trust Infrastructure, On-Demand GPU AI & Automated Active Defense

A hands-on infrastructure, network security, and SecOps engineering lab built on bare-metal **Proxmox VE**, **policy-based WireGuard & Tailscale Zero Trust routing**, **DNS filtering**, **isolated honeypot telemetry**, and an **on-demand ephemeral Colab GPU AI gateway**. Designed to reflect real resource constraints (Intel N100, 7.5 GiB RAM), least-privilege automation, encrypted CGNAT-bypass access with zero exposed public ingress ports, and honest documentation of what runs live vs. what runs as standalone lab exercises.

> [!NOTE]
> **Sanitization Notice:** All IP addresses, VLAN IDs, and subnets shown below (e.g., `10.10.x.0/24`) are sanitized RFC 1918 placeholder examples. Real LAN/Tailscale/WireGuard IPs, hostnames, tailnet domains, OAuth credentials, auth keys, and API tokens have been omitted.

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Live Proxmox VE Inventory](#live-proxmox-ve-inventory)
- [Lab 1: Proxmox VE, Zero Trust Networking & Media/Ops Stack](#lab-1-proxmox-ve-zero-trust-networking--mediaops-stack)
- [Lab 2: On-Demand Ephemeral GPU AI Gateway (Open WebUI + Colab MCP)](#lab-2-on-demand-ephemeral-gpu-ai-gateway-open-webui--colab-mcp)
- [Lab 3: Honeypot & SIEM Active Defense Lab](#lab-3-honeypot--siem-active-defense-lab)
- [Planned Upgrades](#planned-upgrades)

---

## Architecture Overview

Remote administration and service access traverse encrypted overlay and Zero Trust tunnels—eliminating exposed public ports while bypassing ISP CGNAT. Workloads are split into four lean, single-purpose Proxmox LXC containers sized carefully for an **Intel N100 (4 cores, 7.5 GiB RAM)** host with LVM thin provisioning and tuned swap/kernel settings.

```mermaid
flowchart TD
    User["Remote Admin / Client"] --> Access["Encrypted Access Layer (Zero Public Ingress)"]
    Access --> TS["Tailscale Mesh VPN + Exit Node + Tailscale SSH"]
    Access --> CF["Cloudflare Zero Trust Tunnel"]
    Access --> VLESS["VLESS VPN + DNS-over-HTTPS (DoH)"]

    TS --> PVE["Proxmox VE Host (Intel N100, 4c / 7.5 GiB RAM, LVM Thin Pool, zram)"]
    CF --> PVE
    VLESS --> PVE

    PVE --> CT100["LXC 100: Gateway & Self-Hosted Docker Stack (10.10.20.0/24)"]
    PVE --> CT103["LXC 103: AdGuard Home DNS + Portainer Agent (10.10.10.0/24)"]
    PVE --> CT104["LXC 104: OpenCanary Honeypot (10.10.99.0/24)"]
    PVE --> CT105["LXC 105: Open WebUI + On-Demand Colab MCP Proxy (10.10.40.0/24)"]

    CT100 -->|fwmark Policy Routing via wg0| WG["WireGuard Upstream Relay (vpn-geo CLI)"]
    CT105 -->|OAuth + Colab MCP API| COLAB["Ephemeral Colab GPU VM (G4 96 GB / A100 80 GB / L4 24 GB)"]
    COLAB -->|Userspace Tailscale + Ollama 11434| CT105
```

---

## Live Proxmox VE Inventory

| CT ID | Role | Sizing (Cores / RAM / Swap / Disk) | Isolation & Devices | Key Services |
| :--- | :--- | :--- | :--- | :--- |
| **100** | App/Media & VPN Gateway | 4c / 5.0 GiB / 1.0 GiB / 340 GiB | `nesting=1`, `onboot=1`, `/dev/net/tun`, `/dev/dri` (Intel QuickSync) | Docker Compose stack (Jellyfin, Sonarr, Radarr, Prowlarr, Bazarr, Seerr, qBittorrent, Threadfin, FlareSolverr, Homepage, Uptime Kuma, Portainer, ntfy, Watchtower), Tailscale Exit Node & Tailscale SSH |
| **103** | Network-Wide DNS | 1c / 1.0 GiB / 512 MiB / 8 GiB | `unprivileged=1`, `nesting=1`, `onboot=1` | AdGuard Home, Portainer Agent |
| **104** | Isolated Honeypot | 1c / 512 MiB / 256 MiB / 4 GiB | `unprivileged=1`, `firewall=1`, `onboot=1` | OpenCanary (`/opt/opencanary`) |
| **105** | Private AI Gateway | 2c / 1.5 GiB / 1.0 GiB / 18 GiB | `unprivileged=1`, `nesting=1`, `onboot=1`, `/dev/net/tun` | Open WebUI (Docker, lean remote-only config), Tailscale, `ollama-host-proxy.service` |

**Host Storage & Kernel Tuning (`pve`):**
- **Thin Pool:** `local-lvm` (`~363 GiB` thin pool) + dedicated `60 GiB` `rclone-cache` logical volume; periodic `pct fstrim` reclamation.
- **Swap & Memory:** `11 GiB` total swap (prioritized compressed **zram** + disk swap).
- **Sysctl (`/etc/sysctl.d/99-proxmox-opt.conf`):** `vm.swappiness=15`, `vm.vfs_cache_pressure=50`, `net.core.rmem_max=2500000`, `net.core.wmem_max=2500000` for responsive WireGuard/Tailscale UDP throughput.
- **Logging (`/etc/systemd/journald.conf.d/99-size.conf`):** `systemd-journald` capped at `256M` / `14day` retention.

---

## Lab 1: Proxmox VE, Zero Trust Networking & Media/Ops Stack

**Tech Stack:** Proxmox VE (Intel N100), Ubuntu 24.04 / Debian Linux, WireGuard (`wg0` with `fwmark` policy routing), Tailscale (Exit Node & Tailscale SSH), Cloudflare Zero Trust Tunnels, VLESS VPN, AdGuard Home (DoH), Docker Compose, Linux Firewalls, Bash

### Key Engineering Highlights

- **Policy-Based VPN & Zero-Trust Access:**
  - Uses Linux policy routing (`fwmark` + dedicated routing table) on WireGuard (`wg0`) alongside **Tailscale Exit Node**, **Tailscale SSH**, **Cloudflare Zero Trust Tunnels**, and **VLESS VPN** for CGNAT-bypass remote administration with zero open public ingress ports.
  - Built a least-privilege Bash CLI (`vpn-geo`) backed by a scoped `NOPASSWD` `sudoers` wrapper to query upstream WireGuard relay APIs and rotate active regional endpoints quickly without granting broad root access.
- **Segmented Unprivileged LXCs & Hardware Passthrough:**
  - Isolates **AdGuard Home** (CT 103), **OpenCanary** (CT 104), and **Open WebUI** (CT 105) as unprivileged LXC containers.
  - Passes `/dev/dri` (`card1`/`renderD128`) into CT 100 for **Intel QuickSync / VAAPI** hardware transcoding in Jellyfin and `/dev/net/tun` into CT 100 and CT 105 for Tailscale mesh connectivity.
- **Self-Hosted Ops & Reliability:**
  - Monitors uptime and services with **Uptime Kuma**, **Homepage**, and **ntfy** push notifications; manages containers via **Portainer** (+ `portainer_agent` on CT 103) and automated updates via **Watchtower**.
  - Tuned indexer/search profiles and disabled upgrade loops on media automation (`Sonarr`/`Radarr`/`Prowlarr`/`Bazarr`/`Seerr`) to eliminate duplicate-search contention.

---

## Lab 2: On-Demand Ephemeral GPU AI Gateway (Open WebUI + Colab MCP)

**Tech Stack:** Open WebUI (Docker), Python (`ollama-host-proxy.py`), systemd, Tailscale (userspace networking + `tailscale serve`), Google Colab MCP (`colaboratory.googleapis.com/mcp`), Ollama, OAuth 2.0

### Why It Exists
The Intel N100 host has no discrete GPU. Rather than paying for an always-on cloud GPU or overloading the 7.5 GiB homelab host, **CT 105 (`open-webui`)** acts as an always-on, lightweight private chat frontend that provisions **ephemeral cloud GPUs on demand** over an unbilled GCP project (`colab-mcp-free` — billing explicitly disabled and verified).

### Architecture & Safety Controls

- **Lean Open WebUI Container (CT 105):** Runs with local RAG embedding, STT, and TTS engines disabled (`~660 MiB` RAM used) on host networking, reachable privately over Tailscale.
- **Smart Virtual Ollama Proxy (`ollama-host-proxy.service`):**
  - Always exposes a curated, category-tagged catalog of **18 models** across **General/Reasoning** (`gpt-oss:120b`, `deepseek-r1:70b`, `llama3.3:70b`, `qwen3.8:27b-q8_0`, `qwen3.5:9b`), **Coding/SWE** (`qwen4`, `qwen3-coder-next`, `qwen3-coder:30b`, `devstral-small-2`), **Cybersecurity** (`Foundation-Sec-8B`, `WhiteRabbitNeo`), and **Abliterated/Uncensored** research tiers even while no GPU is running.
  - Supports in-chat slash commands inside Open WebUI (`/start g4`, `/start a100`, `/start l4`, `/status`, `/rm <model>`, `/stop`, `/help`) for optional pre-warming and manual runtime management without resetting the idle timer on read-only checks.
  - Maps each model to its minimum VRAM tier (`G4 96 GB` → `A100 80 GB` → `L4 24 GB`), blocks oversized model pulls onto an active L4, skips GPU boot on background non-streaming UI requests (title/tag generation), and streams live status + keepalive updates during cold starts and pulls.
  - Rewrites `Host: localhost:11434` on proxied requests to satisfy Ollama's strict host-header check over Tailscale, and serves clean `200` stubs for `/api/version` and `/api/ps` while offline.
- **Ephemeral Worker Bootstrap:**
  - Provisions runtimes via `create_runtime` (with UUID `requestId` idempotency and `DEADLINE_EXCEEDED` retry).
  - Bootstraps `zstd`, **Tailscale** (`--tun=userspace-networking`, reusable **ephemeral** auth key), and **Ollama** bound strictly to `127.0.0.1:11434` exposed only to the tailnet via `tailscale serve --bg --tcp 11434`.
- **Cost & Access Guardrails:**
  - Single-runtime startup lock prevents double-spawns on concurrent requests.
  - **6-minute idle reaper (`IDLE_TIMEOUT_SECONDS=360`):** Background thread automatically calls `delete_runtime` after 6 minutes of inactivity so GPUs never stay up burning Compute Units.
  - Credentials (`COLAB_REFRESH_TOKEN`, `TS_AUTHKEY`, OAuth client) live solely in `/etc/colab-proxy.env` (`chmod 600`), never committed to git.
  - OAuth app intentionally kept in **Testing** mode (unverified, single test user, periodic 7-day token refresh via `/usr/local/bin/colab-auth.py`).

---

## Lab 3: Honeypot & SIEM Active Defense Lab

**Tech Stack:** OpenCanary (live on CT 104), Wazuh, Splunk, Linux Firewalls (`iptables` / `nftables`)

- **Live on Proxmox (CT 104):** Unprivileged, firewall-enabled **OpenCanary** honeypot container (`/opt/opencanary`) deployed with minimal footprint (`512 MiB` RAM) to safely capture unauthorized reconnaissance and auth attempts.
- **Standalone SIEM & Active Defense Exercises:** Administered **Wazuh** and **Splunk** in separate lab environments to ingest host/network telemetry, tune custom detection rules, and automate active-response firewall blocks against simulated SSH brute-force and Nmap scans. *(Not permanently resident on the N100 host to preserve RAM headroom.)*

```mermaid
sequenceDiagram
    participant Attacker as "Unauthorized Scanner / Attacker"
    participant Host as "Linux Host / OpenCanary Honeypot"
    participant Agent as "Wazuh Agent (Lab)"
    participant Manager as "Wazuh Manager (SIEM)"
    participant FW as "Host Firewall"

    Attacker->>Host: Nmap recon scan / SSH brute-force attempts
    Host->>Agent: Auth & network logs recorded
    Agent->>Manager: Forward structured telemetry
    Manager->>Manager: Match custom correlation rule & threshold
    Manager->>Agent: Trigger Active Response command
    Agent->>FW: Dynamically block source IP
```

---

## Planned Upgrades

- [ ] Forward **OpenCanary** (CT 104) and **AdGuard Home** (CT 103) logs to a centralized lightweight collector or cloud SIEM lab for live alert correlation.
- [ ] Enforce stricter **`pve-firewall` / `nftables`** inter-LXC micro-segmentation policies (isolating CT 104 honeypot egress/lateral movement explicitly).
- [ ] Add automated **LVM thin-pool usage alerting** via `ntfy` and schedule periodic off-host backups of `/etc/pve`, CT configs, and Open WebUI data.
- [ ] Offload multi-subnet firewall, IDS, and identity governance labs to **Microsoft Azure / Entra ID** (aligned with SC-300 & Terraform Infrastructure-as-Code).
