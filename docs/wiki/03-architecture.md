# 3. Architecture

## Storage

| Layer | Detail |
|---|---|
| SSD (500 GB) | Proxmox root, swap, and `local-lvm` thin pool for container root disks and databases |
| `tank` (RAIDZ1, 3× 18 TB) | `media`, `shares`, `photos`, `games`, `backups`, `vmdata`; lz4, atime off, 1M records for large files |
| Access | Datasets are bind-mounted into the containers that need them; Samba shares them to the PC |

## Network

Router, then Pi-hole for DNS, then the services. Remote access is through WireGuard; the rest stays
on the home network. Addresses and ports are not published.

## Watching it

| What | How |
|---|---|
| Services up | Uptime Kuma checks each one; alerts through ntfy to the phone |
| Disks and backups | ZFS and SMART alerts and backup failures by mail |
| Whole host | The Hermes agent's morning report and a regular watchdog, with read-only access |
