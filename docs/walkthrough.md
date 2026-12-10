# Walkthrough: from parts to a running homelab

First built 2026-10-31 to 2026-11-20 on Proxmox VE with Debian containers. Each step ends with
**Check**; don't move on until it passes. This is the approach, not a copy of the live setup:
addresses, ports, names, accounts and the real config files stay private on purpose. Passwords go
in a password manager, never in files.

## 1. Build and BIOS

1. Assemble. In the Node 804, large drives mount with the case's long-drive strips, connectors
   facing down toward the power supply.
2. Enterprise drives with the 3.3 V power-disable feature may not spin up on modern SATA power;
   use SATA power adapters without the 3.3 V line (Molex-to-SATA works too).
3. BIOS: enable XMP, set **Restore after AC power loss = Power On**, enable VT-d.

**Check:** the BIOS shows all memory at full speed and every drive.

For used or recertified drives, run a SMART check before trusting them (step 3).

## 2. Install Proxmox

1. Write the Proxmox VE ISO to a USB stick (Rufus in DD mode). Verify the ISO checksum first.
2. Boot it. On this board the graphical installer showed a white screen with the iGPU; the
   **Terminal UI installer** works.
3. Install to the SSD with a static address, and give the router a matching static lease.
4. After install: switch to the no-subscription repository, fully update, and reboot.

**Check:** the web UI opens from another machine on the LAN, and `pveversion` shows the new kernel.

## 3. The ZFS pool

1. SMART-check every drive: `smartctl -a /dev/sdX` (power-on hours, reallocated and pending
   sectors), then a short self-test.
2. Create a RAIDZ1 pool **by disk id**, not `sdX` names, with `ashift=12`, lz4 compression and
   `atime=off`. Give each kind of data its own dataset (media, shares, photos, backups, VM data),
   with 1M records for datasets of large files.
3. Add a dataset as a backup store in Proxmox, and another as a ZFS store for guest disks.

**Check:** `zpool status` shows ONLINE with no errors.

Unprivileged containers see files under a shifted uid on the host, so give the datasets they write
to the matching owner.

## 4. Backups and alerts first

1. Datacenter > Backup: a nightly job of all guests, snapshot mode, zstd, keep 7 daily, 4 weekly,
   3 monthly, mail on failure.
2. Mail: relay Proxmox's postfix through your mail provider with an app password so backup, ZFS
   and SMART alerts reach you.

**Check:** run the job once by hand; a small container backs up in seconds. Send a test mail.

## 5. Pi-hole

1. Create a small unprivileged Debian container with a static address and install Pi-hole.
2. Point the house's DNS at it, through DHCP or the router's upstream DNS setting.
3. Add local names for the services.

**Check:** an ad domain resolves to `0.0.0.0`, and a local name resolves to its container.
(PowerShell's `Resolve-DnsName` gave empty answers here; use `nslookup`.)

If Pi-hole is down, the whole house loses DNS. Know the one-line fix before you need it: start the
container, or set the router back to automatic DNS.

Container console tip: the console opens at a login prompt that swallows pasted commands. Setting
the container's console mode to `shell` and restarting it gives a root shell.

## 6. Samba

Bind-mount the datasets into the container and share them to named users only, no guest access.
Set `smb3 directory leases = no`, or Windows never sees folders created on the server until Samba
restarts.

**Check:** the share opens from Windows and a folder made on the server appears at once.

## 7. Jellyfin with hardware transcoding

1. A container with the media dataset bind-mounted and the iGPU's render device passed in.
2. Install Jellyfin; in Dashboard > Playback choose Intel Quick Sync.
3. Keep a placeholder file in each library folder: Jellyfin skips refreshing an **empty** one.
4. Give the root disk room. Transcodes and guide images filled a 16 GB disk once.

**Check:** a transcode test runs faster than real time (here 0.65x on CPU became 1.47x on Quick Sync).

## 8. Remote access

A WireGuard server in its own container is the only service reachable from outside. Phones use a
full tunnel, laptops a split tunnel to the home network. Client configs stay on the server.

**Check:** on mobile data, the phone reaches a local service by name and an ad domain is blocked.

## 9. Monitoring and alerts

Uptime Kuma and a self-hosted ntfy server. Add a monitor per service and an ntfy notification;
subscribe the phone. Require a login on every ntfy topic.

**Check:** stop a test container; the phone gets an alert within the monitor interval.

## 10. The rest

| Service | Notes |
|---|---|
| Immich | Official compose; photos on their own dataset, database on the SSD |
| Audiobookshelf | Libraries from the media dataset |
| Valheim | Game server image |
| Home AI and Hermes | Full build in [Local AI Stack](https://github.com/odinn-alt/local-ai-stack) |
| Home Assistant | HAOS image as a VM |

## 11. Homelab Drop (Windows PC)

A scheduled task moves anything in a drop folder on the PC to the right share, checks each file's
size, then deletes the local copy. A small WPF window shows tiles, progress and status.

**Check:** drop a small file in a subfolder; within a few minutes it is on the share and gone locally.
