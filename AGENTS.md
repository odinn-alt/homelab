# Homelab: map

Public showcase of the home server. **Everything here is public.** Real config lives only in the
private config repo and on the server itself.

| Path | What |
|---|---|
| `README.md` | Front page: hardware, services, highlights |
| `LICENSE`, `LICENSE-docs` | MIT for code, scripts and config; CC BY 4.0 for written docs |
| `.github/workflows/gitleaks.yml` | Secret scan of the full history on every push and pull request; false positives go in `.gitleaksignore` |
| `docs/walkthrough.md` | The build approach from bare parts, checks after each step |
| `docs/parts.md` | Parts list: exact models, why, what was not bought. No prices |
| `docs/wiki/` | Six-page wiki (handbook standard) |
| `docs/worklog/` | Monthly worklog |

## Rules

- This repo shows the approach, never a map of the live setup. No IPs, MACs, hostnames or local
  names, ports, usernames, share or mount layout, auth settings, schedules, exact versions,
  keys, tokens, passwords, emails, drive serials or account ids, in files or history.
- No real config files. Describe a setting in words only if it is safe to know.
- Public scope: only services safe to show publicly appear here. Private services, and any doc line
  that refers to them, stay private.
- Legal sources only. No em dashes. Standards: `odinn-alt/handbook` STANDARDS.md.
