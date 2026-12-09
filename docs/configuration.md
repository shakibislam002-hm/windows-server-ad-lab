# Configuration

## Network

| Setting | Value |
|---|---|
| Domain | `MK.Kombat` |
| Subnet mask | 255.255.0.0 |
| DNS server | 172.16.0.1 (FATALITY) |
| Gateway | None |
| DHCP scope | Endurance, 172.16.0.9 to 172.16.0.15 |

Each server had 2 GB of RAM and a 60 GB disk.

## Users and groups

| Organizational unit | Security group | Users |
|---|---|---|
| Maskedman | G_maskedman | szero, scorpion, nobot |
| Shadows | G_shadows | kit, jade, reptile |
| Ninjas | G_ninjas | raiden, liuk, jcage |

## Shared folders on ARCADE

| Share | Local path | Intended use |
|---|---|---|
| Shares | `C:\Shares` | Parent folder |
| Maskedman | `C:\Shares\Maskedman` | Maskedman group |
| Shadows | `C:\Shares\Shadows` | Shadows group |
| Ninjas | `C:\Shares\Ninjas` | Ninjas group |
| home | `C:\Shares\home` | A folder for each user |
| Public | `C:\Shares\Public` | Everyone |

From the client, the shares open at `\ARCADE`.

The permissions didn't fully match this plan. See [Lessons learned](../README.md#lessons-learned).
