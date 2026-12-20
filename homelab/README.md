# dd-homelab

Documentation and configuration for my home network and homelab: a segmented, monitored, self-hosted environment built on OPNsense, Proxmox, and Docker.

> **Status:** Active and evolving. VLAN segmentation rollout in progress. See [roadmap.md](roadmap.md).

## Goals

- **Security first** — network segmentation, IDS/IPS, and centralized log monitoring
- **Traffic isolation** — VLANs separating trusted, IoT, guest, and camera devices
- **Visibility** — every critical host reports to a SIEM (Wazuh)
- **Self-hosting** — run useful services locally, including local LLM inference
- **Reproducibility** — documented well enough to rebuild from scratch

## Architecture at a glance

```
                 Internet
                    │
        AT&T Fiber 1G (BGW, IP Passthrough)
                    │
          ┌─────────▼─────────┐
          │  OPNsense (mini PC)│  Firewall · Unbound · dnsmasq · Suricata · Wazuh agent
          └─────────┬─────────┘
                    │ 802.1Q trunk
          ┌─────────▼─────────┐
          │ TP-Link ES220GP    │  16-port PoE+ managed switch
          └──┬──────┬──────┬──┘
             │      │      │
   Omada EAP AX3000 │   Servers (VLAN 1 / Mgmt)
   SSIDs: Home/IoT/ │   ├─ DD-Proxmox     (PVE node 1, PDM, Wazuh VM)
          Guest     │   ├─ DD-Proxmox-2   (PVE node 2, GPU, Ollama VM)
                    │   └─ DD-Docker      (Pi-hole, Open WebUI, QDevice)
               Wired clients
```

| VLAN | Name | Subnet | Purpose |
|-----:|------|--------|---------|
| 1  | Management | 10.0.0.0/24  | Network gear and servers |
| 10 | Trusted    | 10.0.10.0/24 | Personal laptops, PCs, phones |
| 30 | IoT        | 10.0.30.0/24 | TVs, streaming devices, Ring |
| 40 | Guest      | 10.0.40.0/24 | Fully isolated guest WiFi |
| 50 | Cameras    | 10.0.50.0/24 | Reserved for future NVR |

DNS chain: `client → Pi-hole → Unbound (recursive, DNSSEC) → internet`, with `dd.internal` resolved by dnsmasq.

## Repository layout

| Path | Contents |
|------|----------|
| [`network/`](network/) | Hardware, VLAN design, DNS/DHCP, firewall notes |
| [`proxmox/`](proxmox/) | Cluster layout, nodes, VM inventory |
| [`docker/`](docker/) | Compose stacks for DD-Docker |
| [`security/`](security/) | Wazuh SIEM and Suricata IDS |
| [`ai/`](ai/) | Local LLM stack (Ollama + Open WebUI, GPU passthrough) |
| [`runbooks/`](runbooks/) | Step-by-step procedures |
| [`decisions/`](decisions/) | Architecture Decision Records (why things are the way they are) |
| [`gotchas.md`](gotchas.md) | Hard-won lessons and silent failure modes |
| [`roadmap.md`](roadmap.md) | What's next |

## Conventions

- Secrets never get committed. Every stack ships a `.env.example`; real `.env` files are gitignored.
- One change, one commit, with a clear message (`network: add IoT firewall rules`).
- Every non-obvious choice gets an ADR in `decisions/`.
- Procedures go in `runbooks/` using [the template](runbooks/_template.md).
