# <div align="center"> Dane Durbin | IT & Homelab Portfolio


### Hi, I'm Dane

I am a Senior End User Computing Analyst at a large healthcare organization with more than 8 years in enterprise support. I'm a campus lead and escalation point, and am currently supporting C-suite executives. I have a bachelor's degree in Computer Information Systems (w/ a focus in InfoSec) and am currently holding several certifications: CompTIA A+, Server+, Network+ and Security+, and AZ-900: Microsoft Certified Azure Fundamentals. My homelab is where I put that into practice by building, monitoring, breaking, and fixing my own infrastructure.

## About this Repo
### NOTE: This repo is a very recently deployment and will be a constant work in progress. Please be mindful that many areas are incomplete and lacking content. 
#### This repo is my online portfolio and the home for my homelab documentation. It's here to show:
  - **What I've built:** the network, servers, and services I run at home
  - **How I built it:** setup guides and configuration notes
  - **How I think:** the tradeoffs behind my decisions, the problems I hit, and how I solved them

## The Homelab
| Area | What's running |
| --- | --- |
| **Firewall and Routing** | OPNsense on a dedicated mini PC |
| **Virtualization** | Two-node Proxmox VE cluster with a QDevice for quorum |
| **Security Monitoring** | Suricata IDS on OPNsense, with alerts forwarded to a Wazuh SIEM; Wazuh agents on Linux, Windows, and the firewall |
| **DNS** | Pi-hole for filtering, with Unbound as a recursive, DNSSEC-validating resolver |
| **Containers** | Docker host managed with Portainer |
| **Local AI** | Ollama on a VM with GPU passthrough, with Open WebUI as the chat interface |
| **Remote Access** | Tailscale |

## What's Next
  - Roll out VLANs to seperate trusted, IoT, and guest devices
  - Evaluate running Suricata inline as an IPS
  - Move servers to their own VLAN
  - Build locally managed security system

## Documentation
### Write-ups will be added here as I finish them. Here's what's on deck:
  - Forwarding Suricata alerts from OPNsense to Wazuh
  - Building a two-node Proxmox cluster with a QDevice
  - Running a local LLM with GPU passthrough on Proxmox

***IP addresses, hostnames, and other identifying details in this repo are changed or removed***

## Contact
  - **Email:** dhdurbin@protonmail.com
  - [**LinkedIn**](https://www.linkedin.com/in/danehdurbin/)
