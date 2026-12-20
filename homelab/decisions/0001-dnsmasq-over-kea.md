# 0001 — Use dnsmasq for DHCP instead of Kea

**Status:** Accepted

## Context

OPNsense offers both Kea and dnsmasq for DHCP. The network needs per-VLAN DHCP options, local hostname resolution for `dd.internal`, and has to coexist with Pi-hole as the clients' DNS server.

## Decision

Use dnsmasq for DHCP and local names (port 53053), with Unbound as the recursive resolver forwarding `dd.internal` to dnsmasq.

## Consequences

- ✅ Tag support and simpler option handling than Kea
- ✅ Works cleanly alongside Pi-hole, no port conflict
- ⚠️ Hosts that never request DHCP (Proxmox) need static host entries
