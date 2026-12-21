# Proxmox

## Cluster

| Node | Hardware | Role |
|------|----------|------|
| DD-Proxmox | Dell OptiPlex 3060 Micro | Primary node; runs Proxmox Datacenter Manager and the Wazuh VM |
| DD-Proxmox-2 | 2× Xeon E5-2630 v4 (40 threads), EVGA GTX 1050 Ti | GPU node; boots via GRUB; runs the Ollama VM |
| DD-Docker | Dell OptiPlex 3060 Micro | Corosync **QDevice** for two-node quorum |

DD-Proxmox-2 was previously a ZimaOS box and was rebuilt as a PVE node.

**Proxmox Datacenter Manager** manages the cluster as one remote (node 2 endpoint added by IP).

## VM / CT inventory

| ID | Name | Node | OS | IP | Purpose |
|----|------|------|----|----|---------|
| | wazuh | DD-Proxmox | Ubuntu 24.04 | 10.0.0.230 | Wazuh all-in-one |
| | dd-ollama-vm | DD-Proxmox-2 | Ubuntu | _fill in_ | Ollama w/ GPU passthrough |

## Backups

_Document backup targets, schedule, and retention here._
