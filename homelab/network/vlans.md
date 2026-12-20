# VLAN Segmentation

**Status:** Design complete · rollout in progress

## Design

| VLAN | Name | Subnet | Members | SSID |
|-----:|------|--------|---------|------|
| 1  | Management | 10.0.0.0/24  | Network gear, Proxmox nodes, DD-Docker, Wazuh | — |
| 10 | Trusted    | 10.0.10.0/24 | Laptop, PC, iPhone | DD-Home |
| 30 | IoT        | 10.0.30.0/24 | Smart TVs, Apple TV, Ring | DD-IoT |
| 40 | Guest      | 10.0.40.0/24 | Visitors (client isolation on) | DD-Guest |
| 50 | Cameras    | 10.0.50.0/24 | Reserved — future NVR | — |
| 20 | Servers    | 10.0.20.0/24 | *Planned* — see [ADR 0002](../decisions/0002-defer-server-vlan.md) | — |

## Cross-VLAN services

- **mDNS:** `os-mdns-repeater` bridges Trusted ↔ IoT only (AirPlay, casting)
- **Guest casting:** intentionally not supported; Apple TV peer-to-peer AirPlay ("Everyone" access) covers it

## Rollout checklist

- [ ] Create VLAN interfaces on OPNsense, assign and enable
- [ ] DHCP ranges per VLAN in dnsmasq (option 6 → Pi-hole)
- [ ] Outbound NAT covers every new subnet
- [ ] Unbound access lists include every new subnet
- [ ] Firewall rules per VLAN (see [firewall.md](firewall.md))
- [ ] Switch: add VLAN memberships **before** changing PVIDs
- [ ] Keep VLAN 1 untagged on the OPNsense trunk port
- [ ] Verify each VLAN wired before touching the AP
- [ ] Omada: create SSIDs mapped to VLANs 10/30/40
- [ ] Move clients and verify DNS, internet, and isolation per VLAN
