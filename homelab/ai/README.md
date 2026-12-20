# Local AI Stack

Self-hosted LLM inference on homelab hardware, with GPU passthrough on Proxmox.

## Architecture

```
Browser ──► Open WebUI (DD-Docker :3000) ──► Ollama API (dd-ollama-vm :11434)
                                                 │
                                         GTX 1050 Ti (PCIe passthrough)
                                         on DD-Proxmox-2
```

## Components

| Component | Where | Notes |
|-----------|-------|-------|
| Ollama | `dd-ollama-vm` (Ubuntu VM on DD-Proxmox-2) | GPU passed through |
| Open WebUI | DD-Docker, Docker Compose ([stack](../docker/open-webui/)) | Port 3000 |
| GPU | EVGA GTX 1050 Ti | Node boots via GRUB (relevant for IOMMU kernel args) |

## Benchmarks

| Model | GPU offload | Throughput |
|-------|-------------|-----------:|
| llama3.2:3b | 100% GPU | ~28 tokens/s |

## To document

- [ ] GPU passthrough runbook (IOMMU, vfio, GRUB args, VM config)
- [ ] Models tested and VRAM limits
- [ ] Ideas: RAG over this repo, Wazuh alert summarization
