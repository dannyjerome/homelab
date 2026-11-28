# Proxmox Host Configuration

## Host Information

| Property | Value |
|---|---|
| Hostname | pve01 |
| Platform | Dell OptiPlex 3060 |
| Proxmox VE | 9.2.27 |
| Operating System | Debian 13 |
| Kernel | 7.0.14-29-pve |
| Architecture | x86_64 |

## Network

| Property | Value |
|---|---|
| Management IP | 192.168.1.10/24 |
| Gateway | 192.168.1.1 |
| Bridge | vmbr0 |
| Physical interface | nic0 |
| Wake-on-LAN | Enabled through ethtool configuration |

## Storage

| Storage | Type | Purpose |
|---|---|---|
| local | Directory | ISO, templates, backups |
| local-lvm | LVM-Thin | LXC and VM disks |

## Containers

| CT ID | Hostname | IP | CPU | RAM | Disk |
|---|---|---|---:|---:|---:|
| 100 | dns01 | 192.168.1.11 | 1 | 1024 MB | 8 GB |
| 101 | caddy01 | 192.168.1.12 | 1 | 512 MB | 4 GB |
| 102 | monitoring01 | 192.168.1.13 | 2 | 1536 MB | 12 GB |

All containers use Debian 13 and unprivileged LXC.

## APT Repositories

- Debian Trixie
- Debian Trixie Security
- Proxmox VE No-Subscription
- Proxmox Enterprise disabled
- Ceph Enterprise disabled

## Recovery Notes

1. Install Proxmox VE.
2. Configure network bridge vmbr0.
3. Configure local and local-lvm storage.
4. Restore repository configuration.
5. Recreate LXC containers using their saved configurations.
6. Restore application data and service configurations separately.

A detailed recovery guide will be added under the main docs directory.