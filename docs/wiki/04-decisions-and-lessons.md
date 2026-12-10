# 4. Decisions and lessons

## Decisions

| Decision | Why |
|---|---|
| Proxmox with LXC containers | One service per container: easy backups, restores and resource limits, little overhead. |
| RAIDZ1 over three drives | 32 TB usable with one-drive redundancy, once the third drive tested clean. |
| WireGuard for remote access | Small and well understood. A remote-access client on the PC kept taking over LAN routes. |
| Self-healing in steps | Most faults clear with a restart. Bigger changes wait for smaller ones to fail. |

## Lessons

- Check the installer path before the day: a graphical installer can fail on an iGPU.
- One DNS server for the house is a single point of failure; know the one-line fix.
- Parallel DNS lookups from one script tripped Pi-hole's rate limit and broke DNS for a whole
  container. Cache and pace lookups.
- Put memory caps on every container in a shared stack: one greedy service froze the rest.
- Jellyfin needs disk headroom for transcodes and guide images; it refuses to start below 2 GB free.
- Samba's default directory leases hide server-side folders from Windows.
- Test the repair paths by breaking things on purpose.
- SMART-check used drives before they join a pool.
