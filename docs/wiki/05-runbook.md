# 5. Runbook

| Symptom or task | Do |
|---|---|
| House has no DNS | `pct start 100`; if Pi-hole is broken, set the router's DNS back to automatic |
| A service is down | Its Uptime Kuma alert names it; `pct status <id>`, `pct start <id>`, then the service's own logs |
| Jellyfin "playback failed" | `pct exec 103 -- df -h /` first; clear old transcodes or grow the disk |
| Restore a container | Datacenter > Backup, or `pct restore` from the latest backup |
| Pool health | `zpool status tank`; a monthly scrub runs on its own |
| After any config change | Copy the file into the private config repo. Real config is never committed here |
