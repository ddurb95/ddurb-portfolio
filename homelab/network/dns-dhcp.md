# DNS & DHCP

## Resolution chain

```
client ──► Pi-hole (DD-Docker) ──► Unbound @ OPNsense (recursive, DNSSEC) ──► root/TLD/authoritative
                                        │
                                        └─ dd.internal ──► dnsmasq :53053
```

| Component | Host | Role |
|-----------|------|------|
| Pi-hole | DD-Docker | Filtering; handed to clients via DHCP option 6 |
| Unbound | OPNsense | Recursive resolver, DNSSEC validation |
| dnsmasq | OPNsense | DHCP + local names for `dd.internal` (port 53053) |

## Why dnsmasq over Kea

See [ADR 0001](../decisions/0001-dnsmasq-over-kea.md).

## Static hosts

Proxmox nodes never send DHCP requests, so MAC reservations create no lease and no DNS entry. Servers need **static host entries** in dnsmasq.

| Hostname | IP | Notes |
|----------|----|-------|
| opnsense.dd.internal | 10.0.0.1 | Gateway |
| wazuh.dd.internal | 10.0.0.230 | Wazuh all-in-one |
| _fill in_ | | |
