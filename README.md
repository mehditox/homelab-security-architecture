# Homelab Setup (Proxmox VE, Tailscale, OpenCanary, On-Demand GPU AI)

My personal homelab running on an Intel N100 mini PC (4 cores, 7.5 GB RAM) with Proxmox VE. Everything is built around two constraints: no open ports on my home router (CGNAT) and keeping RAM usage low enough that the box actually stays stable.

All IPs and subnets below (like `10.10.x.0/24`) are placeholders. Real LAN/Tailscale IPs, hostnames, tokens, and keys are left out.

## Overview

```mermaid
flowchart TD
    Me["Phone / Laptop"] --> TS["Tailscale Mesh + Tailscale SSH"]
    Me --> CF["Cloudflare Tunnel"]
    Me --> VLESS["VLESS + DoH"]

    TS --> PVE["Proxmox VE (Intel N100, 7.5 GB RAM)"]
    CF --> PVE
    VLESS --> PVE

    PVE --> CT100["CT 100: Media Stack + VPN Gateway (10.10.20.0/24)"]
    PVE --> CT103["CT 103: AdGuard Home + Portainer Agent (10.10.10.0/24)"]
    PVE --> CT104["CT 104: OpenCanary Honeypot (10.10.99.0/24)"]
    PVE --> CT105["CT 105: Open WebUI + Colab GPU Proxy (10.10.40.0/24)"]

    CT100 -->|WireGuard wg0 + fwmark| WG["WireGuard Upstream (vpn-geo CLI)"]
    CT105 -->|OAuth + Colab MCP| COLAB["Ephemeral Colab GPU (G4 / A100 / L4)"]
    COLAB -->|Tailscale userspace + Ollama| CT105
```

## What's Running on Proxmox

| CT | Purpose | Resources | Setup | Services |
| :--- | :--- | :--- | :--- | :--- |
| 100 | Media stack & VPN gateway | 4c, 5 GB RAM, 1 GB swap, 340 GB disk | `nesting=1`, `/dev/net/tun`, `/dev/dri` (QuickSync) | Jellyfin, Sonarr, Radarr, Prowlarr, Bazarr, Seerr, qBittorrent, Threadfin, FlareSolverr, Homepage, Uptime Kuma, Portainer, ntfy, Watchtower, Tailscale Exit Node |
| 103 | Local DNS | 1c, 1 GB RAM, 512 MB swap, 8 GB disk | unprivileged, `nesting=1` | AdGuard Home (DoH), Portainer Agent |
| 104 | Honeypot | 1c, 512 MB RAM, 256 MB swap, 4 GB disk | unprivileged, `firewall=1` | OpenCanary (`/opt/opencanary`) |
| 105 | Private AI chat | 2c, 1.5 GB RAM, 1 GB swap, 18 GB disk | unprivileged, `nesting=1`, `/dev/net/tun` | Open WebUI, Tailscale, `ollama-host-proxy.service` |

Host tweaks on `pve`:
- `local-lvm` thin pool (~363 GB) plus a 60 GB `rclone-cache` LV, reclaimed periodically with `pct fstrim`.
- 11 GB total swap (zram prioritized ahead of disk swap).
- `/etc/sysctl.d/99-proxmox-opt.conf`: `vm.swappiness=15`, `vm.vfs_cache_pressure=50`, `net.core.rmem_max=2500000`, `net.core.wmem_max=2500000`.
- `/etc/systemd/journald.conf.d/99-size.conf`: logs capped at `256M` / `14day`.

## Networking & VPN Routing

Because of ISP CGNAT, I don't forward any ports. Remote access goes through Tailscale (with Tailscale SSH and an exit node on CT 100), Cloudflare Tunnels, and VLESS.

Instead of running nested VPNs inside Docker containers, CT 100 runs a single host WireGuard interface (`wg0`) with `fwmark` policy routing so Docker workloads and exit-node traffic don't fight each other. I also wrote a small Bash CLI (`vpn-geo`) that hits the VPN provider's relay API and swaps regions in a couple seconds via a scoped `NOPASSWD` sudoers wrapper, so the CLI itself doesn't need full root.

CT 100 also passes through `/dev/dri` so Jellyfin can use the N100's Intel QuickSync for hardware transcoding.

## On-Demand Cloud GPU Gateway (CT 105)

The N100 has no GPU, and I already had monthly compute units sitting around on a Google AI Pro plan. To use them from my phone or laptop without leaving a GPU running, I set up CT 105:

- **Open WebUI** runs in Docker with local RAG, STT, and TTS turned off so it stays around ~660 MB of RAM.
- **`ollama-host-proxy.py`** sits between Open WebUI and Tailscale (`127.0.0.1:11435`). Even when no GPU is on, it returns my 18-model list (general/reasoning from 9B to 120B, coding/SWE, cybersecurity models like Foundation-Sec and WhiteRabbitNeo, plus abliterated/uncensored variants) so the dropdown is always populated.
- **On-demand boot:** Sending a prompt calls the Google Colab MCP API using a separate GCP project with billing disabled. It picks a GPU tier that fits the model (G4 96 GB, A100 80 GB, or L4 24 GB), installs `zstd` + Ollama + userspace Tailscale with an ephemeral auth key, exposes Ollama only on the tailnet (`tailscale serve`), and streams status lines in chat while it boots and pulls the model.
- **Manual commands:** I added Open WebUI slash commands (`/start g4`, `/start a100`, `/start l4`, `/status`, `/rm <model>`, `/stop`, `/help`) in case I want to warm up a specific GPU before chatting.
- **Guardrails:**
  - 6-minute idle timer (`IDLE_TIMEOUT_SECONDS=360`) deletes the runtime automatically after inactivity. Read-only commands like `/status` don't reset the timer.
  - Background `stream: false` requests from Open WebUI (like auto-generating chat titles) never trigger a GPU boot.
  - If an L4 is already running and I pick a 70B/120B model, the proxy stops it before pulling and tells me to switch GPUs or pick a smaller model.
  - Rewrites `Host: localhost:11434` so Ollama accepts Tailscale requests, and returns stub responses for `/api/version` and `/api/ps` while offline.
  - Credentials stay in `/etc/colab-proxy.env` (`chmod 600`). OAuth stays in Testing mode and gets refreshed weekly with a small helper script.

## Honeypot & SIEM Labs

- **OpenCanary (live on CT 104):** Small unprivileged container with Proxmox firewall enabled to log stray scans and login attempts.
- **Wazuh & Splunk (separate lab):** I didn't keep Wazuh or Splunk running permanently on the N100 because of the 7.5 GB RAM limit. I ran them in separate lab VMs to practice log ingestion, rule tuning, and active-response firewall blocks against SSH brute-force and Nmap scans.

## Next Up

- Ship OpenCanary (CT 104) and AdGuard Home (CT 103) logs to a lightweight collector for alerting.
- Lock down inter-LXC traffic with `pve-firewall` / `nftables`, especially isolating CT 104.
- Add LVM thin-pool usage alerts through `ntfy` and automate off-host backups of `/etc/pve` and Open WebUI data.
- Move heavier multi-subnet firewall, IDS, and Entra ID / SC-300 labs to Azure with Terraform.
