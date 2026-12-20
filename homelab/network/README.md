# Network

## Hardware

| Role | Device | Notes |
|------|--------|-------|
| ISP | AT&T Fiber 1 Gbps, BGW gateway | IP Passthrough mode |
| Router/firewall | OPNsense on mini PC (2× i226-V) | Replaced Dell OptiPlex |
| Switch | TP-Link ES220GP | 16-port PoE+, 802.1Q |
| Wireless | TP-Link Omada EAP AX3000 | WiFi 6, PoE+ from switch |

Old hardware is kept intact and unplugged after each migration as a rollback option.

## Contents

- [vlans.md](vlans.md) — segmentation design and rollout status
- [dns-dhcp.md](dns-dhcp.md) — Pi-hole / Unbound / dnsmasq chain
- [firewall.md](firewall.md) — inter-VLAN policy and aliases

## Remote access

Tailscale on Proxmox, run with `--accept-dns=false` so it doesn't override local DNS.
