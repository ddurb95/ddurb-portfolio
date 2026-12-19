# Dane Durbin | IT & Homelab Portfolio
Hi, I'm Dane. I'm a Senior End User Computing Analyst at a large healthcare organization with more than 8 years in enterprise support. I'm a campus lead and escalation point, and am currently supporting C-suite executives.
I have a degree in Computer Information Systems (Information Security focus) and am currently holding several certifcations: CompTIA A+, Server+, Network+ and Security+, and AZ-900: Microsoft Certified Azure Fundamentals. My homelab is where I put that into practice by building, monitoring, breaking, and fixing my own infrastructure.

## About this repo
#### This repo is my online portfolio and the home for my homelab documentation. It's here to show:
  - **What I've built:** the network, servers, and services I run at home
  - **How i built it:** setup guides and configuration notes
  - **How i think:** the tradeoffs behind my decisions, the problems I hit, and how I solved them

## The Homelab
<table>
  <tr>
    <td>Area</td>
    <td>''What's running''</td>
  </tr>
  <tr>
    <td>Firewall and Routing</td>
    <td>OPNsense on a dedicated mini PC</td>
  </tr>
  <tr>  
    <td>Virtualization</td>
    <td>Two-node Proxmox VE cluster with a QDevice for quorum</td>
  </tr>
  <tr>
    <td>Security Monitoring</td>
    <td>Suricata IDS on OPNsense, with alerts forwarded to a Wazuh SIEM; Wazuh agents on Windows, Linux, and the firewall</td>
  </tr>
  <tr>
    <td>DNS</td>
    <td>Pi-hole for filtering, with Unbound as a recursive, DNSSEC-validating resolver</td>
  </tr>
  <tr>
    <td>Containers</td>
    <td>Docker host managed with Portainer</td>
  </tr>
  <tr>
    <td>Local AI</td>
    <td>Ollama on a VM wiht GPU passthrough, with Open WebUI as the chat interface</td>
  </tr>
  <tr>
    <td>Remote Access</td>
    <td>Tailscale</td>
  </tr>
</table>

## What's next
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
