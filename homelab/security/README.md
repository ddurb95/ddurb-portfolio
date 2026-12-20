# Security Monitoring

## Wazuh (SIEM / XDR)

| Item | Value |
|------|-------|
| Deployment | All-in-one (manager, indexer, dashboard) |
| Host | Dedicated Proxmox VM, Ubuntu 24.04, 10.0.0.230 |
| Version | 4.14.x |

### Enrolled agents

| Host | Install method |
|------|----------------|
| DD-Docker | apt package |
| OPNsense | FreeBSD ports `security/wazuh-agent` ([runbook](../runbooks/opnsense-wazuh-agent.md)) |
| Windows devices / VMs | MSI |
| _add as enrolled_ | |

> Don't use the `os-wazuh-agent` OPNsense plugin. It's stuck around 4.7.x.

## Suricata (IDS)

| Item | Value |
|------|-------|
| Interface | WAN |
| Mode | IDS (passive) |
| Rulesets | **None loaded yet**, so it's effectively off |

## Open gaps

- [ ] Load Suricata rulesets (ET Open to start); check CPU headroom before inline IPS mode
- [ ] Forward Suricata `eve.json` to Wazuh from OPNsense
- [ ] Rebuild OPNsense active response (lost with the old plugin)
