<div align="center">

# Homelab

**One quiet tower running the house's services: storage, media, photos, DNS, VPN, monitoring,
home automation, and a private AI stack.**

![Proxmox](https://img.shields.io/badge/Proxmox_VE-9-E57000?style=for-the-badge&logo=proxmox&logoColor=white)
![ZFS](https://img.shields.io/badge/ZFS-RAIDZ1_·_3×18_TB-2A6DB0?style=for-the-badge)
![Debian](https://img.shields.io/badge/Debian_13-LXC-A81D33?style=for-the-badge&logo=debian&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-remote_access-88171A?style=for-the-badge&logo=wireguard&logoColor=white)

[Walkthrough](docs/walkthrough.md) · [Parts](docs/parts.md) · [Wiki](docs/wiki/README.md) · [Worklog](docs/worklog/) · [Local AI Stack](https://github.com/odinn-alt/local-ai-stack)

</div>

## Hardware

| Part | Choice | Why |
|---|---|
| CPU | Intel i5-12400 (with UHD 730 graphics) | Six cores at low idle power; the iGPU does Jellyfin hardware transcoding |
| Board | MSI PRO B760M-P DDR4 | Four SATA ports, two M.2, standard parts |
| Memory | 32 GB DDR4-3200 | Room for 13 containers and a VM |
| Boot and guest disks | 500 GB NVMe SSD | Proxmox, container root disks, databases |
| Storage | 3× WD Ultrastar HC550 18 TB in ZFS RAIDZ1 | About 32 TB usable, survives one drive failure |
| Case | Fractal Node 804 | Eight drive bays to grow into |
| Power | Corsair RM650e, CyberPower 850 VA UPS | Clean shutdowns, restore-on-power in BIOS |
| Network | Powerline adapters to the router | No cable run was possible; about 74 Mbit/s, 4 ms |

## Services

| Service | Job |
|---|---|
| **Pi-hole** | DNS and ad blocking for the whole house |
| **Samba** | File shares from the ZFS pool |
| **Jellyfin** | Films, shows, music and Live TV, with Intel Quick Sync transcoding |
| **Immich** | Phone photo backup |
| **WireGuard** | Private remote access |
| **Uptime Kuma + ntfy** | Monitors every service, push alerts to the phone |
| **Audiobookshelf** | Audiobooks and ebooks |
| **Valheim** | Game server |
| **Home AI** | Open WebUI and SearXNG ([Local AI Stack](https://github.com/odinn-alt/local-ai-stack)) |
| **Hermes** | AI agent in its own sandbox ([Local AI Stack](https://github.com/odinn-alt/local-ai-stack)) |
| **Home Assistant** | Home automation |


## Highlights

- **Hardware transcoding.** Jellyfin on the CPU's Intel Quick Sync went from 0.65x to 1.47x real
  time, with no graphics card in the box.
- **Homelab Drop.** A folder and a small desktop app on the PC: drop a file, and it is copied to the
  right library on the server, verified file by file, then removed locally.
- **Everything backed up nightly** (all guests, snapshots, 7 daily / 4 weekly / 3 monthly) and every
  service watched, with alerts to the phone.

A few private services run on the same host and are left out of this repo on purpose.

Addresses, ports, accounts and the real config files are kept private on purpose: this repo shows
the approach, not a map of the live setup.

Built by Odinn W. McLoughlin with Claude (Claude Code sessions did most of the scripting and much
of the setup over SSH, step by step with him).

## License

Code, scripts and config: [MIT](LICENSE). Written docs: [CC BY 4.0](LICENSE-docs).
