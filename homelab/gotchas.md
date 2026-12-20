# Gotchas & Lessons Learned

Problems that cost real time to figure out, especially the ones that fail without a clear error.

## OPNsense / FreeBSD

- **config.xml restores across hardware**, but NICs have to be reassigned at the console because device names change.
- **Ports-installed software isn't in config.xml.** Reinstall it (e.g. the Wazuh agent) after a restore.
- **SSH login fails with no explanation** unless the user has *both* a Login shell set *and* the "Shell account access" privilege.
- **csh hangs on quoted heredocs** (`<<'EOF'` → `?` prompt). Run `sh` first.
- **Skip the `os-wazuh-agent` plugin.** It's stagnant; use `security/wazuh-agent` from ports.

## Hardware / ISP

- **i226-V link flaps:** known firmware bug. Disable EEE, and optionally ASPM.
- **AT&T IP Passthrough after a hardware swap:** the WAN MAC has to match the registered NIC (or be spoofed), or the WAN quietly gets no connectivity.

## Networking

- **Switch VLAN order:** add memberships *before* changing PVIDs, or you'll lock yourself out.
- **Keep VLAN 1 untagged on the router trunk** so management access survives.
- **New VLAN checklist, every time:** outbound NAT, Unbound access lists, DHCP option 6. All three fail without any error.
- **Proxmox doesn't DHCP**, so it needs static dnsmasq host entries for DNS.
- **Tailscale overwrites resolv.conf** by default. Use `tailscale set --accept-dns=false`.

## Linux

- **`dpkg -i` doesn't start services.** Follow it with `systemctl enable --now <svc>`.
