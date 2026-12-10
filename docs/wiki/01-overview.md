# 1. Overview

A single Proxmox host serving the household: storage on a three-drive ZFS pool, media, photo
backup, DNS filtering, VPN access, monitoring, a game server, home automation and a private AI
stack, in unprivileged Debian containers and one VM. A few private services on the same host are
left out of this repo on purpose.

## Status (2026-12-08)

| Item | State |
|---|---|
| Pool | RAIDZ1 over 3× 18 TB, ONLINE, last scrub clean; about 13 TB used of 49 TB raw |
| Backups | Nightly, all guests, 7 daily / 4 weekly / 3 monthly |
| Remote access | WireGuard |

## Who did what

Odinn chose the hardware, built the machine and made every decision about what runs on it.
Claude worked through each layer with him in Claude Code sessions: commands over SSH, scripts,
and explanations of each layer as it went in.
