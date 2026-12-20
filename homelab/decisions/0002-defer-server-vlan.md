# 0002 — Keep servers on VLAN 1 for now

**Status:** Accepted (revisit after VLAN rollout is stable)

## Context

The ideal design puts servers on a dedicated VLAN 20 (10.0.20.0/24). Moving them means re-IPing every statically configured service.

## Decision

Leave servers on VLAN 1 (Management) during the initial segmentation rollout. Migrate later as a separate project.

## Consequences

- ✅ Smaller blast radius during the VLAN rollout
- ✅ No changes needed to Proxmox networking, Wazuh agent endpoints, dnsmasq host entries, or Pi-hole/DHCP option 6
- ⚠️ Servers share a segment with network management interfaces
- 📋 Future migration has to touch: Proxmox bridges, corosync/QDevice, Wazuh manager IP on all agents, dnsmasq static hosts, DHCP option 6 on every VLAN, firewall rules
