# Parts list

Every part in the server, what it is for, and what was considered instead. Prices are left out on
purpose. Model names are exact so the build can be repeated.

Built 2026-10-31 to 2026-11-03. Back to the [README](../README.md).

## The server

| Part | Exact model | What it does | Notes |
|---|---|---|---|
| CPU | Intel Core i5-12400 (non-F) | Runs Proxmox and 13 guests | The non-F matters: its UHD 730 iGPU does Jellyfin hardware transcoding. The Proxmox graphical installer white-screens on this iGPU; use the text installer. |
| CPU cooler | Thermalright Assassin X120 Refined SE | Quieter than the stock cooler | 148 mm tall, fits the Node 804's 160 mm limit |
| Motherboard | MSI PRO B760M-P DDR4 | mATX board | 4 SATA ports, 2 M.2, 1 GbE. The first pick (B760M-A DDR4 II) was out of stock everywhere. |
| Memory | TEAMGROUP Vulcan Z 32 GB DDR4-3200 (2 × 16 GB) | Room for 13 containers and a VM | Two slots left free to grow |
| Boot SSD | ADATA Legend 860 500 GB NVMe | Proxmox root, container disks, databases | Replaced the planned Samsung 980, which was discontinued |
| Storage | 3 × WD Ultrastar DC HC550 18 TB (WUH721818ALE604) | ZFS pool `tank`, RAIDZ1 | About 32 TB usable, survives one drive failure. Two manufacturer-recertified, one bought used and checked with `smartctl` before it joined the pool. |
| Drive power | Cable Matters Molex to SATA adapters | Spare power path for the drives | Bought in case the drives' 3.3 V power-disable pin stopped them spinning up. The drives came with adapters that solved it. |
| Case | Fractal Design Node 804 | Holds everything | Eight 3.5" bays, so the pool can grow without a new case |
| Power supply | Corsair RM650e | 650 W, 80+ Gold | Plenty for a CPU with no graphics card and up to eight drives |
| UPS | CyberPower CP850PFCLCD | Battery backup | Pure sine wave. BIOS is set to power on when mains returns. |
| Network | TP-Link TL-PA7017P powerline kit (AV1000, passthrough) | Links the server to the router | No cable run was possible. Measured about 74 Mbit/s and 4 ms, 0% loss. |

## Considered and not used

| Option | Why not |
|---|---|
| Used small office PC plus an external drive box (HBA) | Cheaper up front, but no room to add drives inside and more cables to fail |
| Used business tower | Proprietary boards and power supplies; hard to upgrade |
| 2 × Seagate Exos 12 TB recertified | Out of stock in SATA at the time |
| 2 × Toshiba MG07 14 TB refurbished | One listing showed about 55,000 power-on hours; too worn |
| Cat6 cable run | Bought, but no route to the router could stay in place; powerline replaced it |
| Raspberry Pi Zero 2 W as a backup Pi-hole | Out of stock; deferred |

## Lessons from the build

- Plan the network link before the build day. The server sat offline waiting for the powerline
  kit.
- Buy all pool drives before creating the pool. Going from one drive to three meant backing up,
  destroying and rebuilding `tank` as RAIDZ1.

What runs on it: [README, Services](../README.md#services). How it is set up: the
[walkthrough](walkthrough.md).
