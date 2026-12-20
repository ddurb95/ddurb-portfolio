# Roadmap

## In progress
- [ ] VLAN segmentation rollout ([checklist](network/vlans.md#rollout-checklist))

## Next
- [ ] Load Suricata rulesets and evaluate inline IPS
- [ ] Forward Suricata `eve.json` to Wazuh
- [ ] OPNsense active response via Wazuh
- [ ] GPU passthrough runbook

## Later
- [ ] Migrate servers to VLAN 20 ([ADR 0002](decisions/0002-defer-server-vlan.md))
- [ ] NVR / camera system on VLAN 50
- [ ] Omada controller (optional)
- [ ] Config-as-code: Ansible for host setup, automated OPNsense config backups

## Done
- [x] OPNsense on mini PC (replaced OptiPlex)
- [x] Pi-hole → Unbound → dnsmasq DNS chain
- [x] Wazuh all-in-one with agents on key hosts
- [x] Two-node Proxmox cluster + QDevice + PDM
- [x] Local LLM: Ollama on GPU + Open WebUI
