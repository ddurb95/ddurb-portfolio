# Firewall Policy

## Aliases

| Alias | Contents | Used for |
|-------|----------|----------|
| `RFC1918` | 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 | "Internet only" rules |
| _add more_ | | |

## Inter-VLAN matrix

Rows = source, columns = destination. ✅ allow · ❌ block · ⚠️ specific ports only

| From \ To | Mgmt | Trusted | IoT | Guest | Cameras | Internet |
|-----------|:----:|:-------:|:---:|:-----:|:-------:|:--------:|
| Mgmt      | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| Trusted   | ⚠️ | ✅ | ✅ | ❌ | ⚠️ | ✅ |
| IoT       | ⚠️ DNS | ❌ | ✅ | ❌ | ❌ | ✅ |
| Guest     | ⚠️ DNS | ❌ | ❌ | ❌ | ❌ | ✅ |
| Cameras   | ⚠️ NVR | ❌ | ❌ | ❌ | ✅ | ❌ |

> Fill in the exact ports as rules are built. Verify the matrix after each change.

## Other settings

- **UPnP:** enabled on LAN — review whether it should be limited to specific VLANs or turned off.
