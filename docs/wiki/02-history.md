# 2. History

| Date | Step |
|---|---|
| 2026-10-19 | Parts chosen: a custom tower with eight drive bays over a used small-form-factor PC with an external disk card, for room to grow. |
| 2026-10-31 to 11-01 | Built. Proxmox installed with the text installer after the graphical one showed a white screen. Pi-hole and nightly backups first. No cable could stay in place to the router, so the server went offline until a powerline kit arrived. |
| 2026-11-03 | Powerline link up (about 74 Mbit/s, 4 ms). A third 18 TB drive passed its SMART check, so the pool was rebuilt as RAIDZ1 over three drives instead of a two-drive mirror. Immich, Jellyfin libraries, mail alerts. |
| 2026-11-04 | WireGuard, Uptime Kuma with ntfy, Audiobookshelf, Valheim, Home Assistant. |
| 2026-11-05 | Home AI (Open WebUI) pointed at the gaming PC's Ollama. |
| 2026-11-06 to 11-10 | A guide-data container used 1.6 GB and froze its neighbour, which led to memory caps and health checks on every Docker service, tested by breaking things on purpose. |
| 2026-11-15 | Jellyfin on Intel Quick Sync (0.65x to 1.47x); ffmpeg wrapper for one Live TV provider; Jellyfin's root disk grown after it filled. |
| 2026-11-20 | Game storage share and Homelab Drop. |
| 2026-11-25 to 11-29 | Hermes agent container with read-only access to Proxmox; old remote-access client retired; alerts locked down. |
