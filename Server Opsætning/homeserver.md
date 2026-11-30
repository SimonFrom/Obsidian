---
host: homeserver
opdateret: 2026-11-30 15:11
os: Ubuntu 26.04.1 LTS (kerne 7.0.0-44)
tags: [server, homelab]
---
# homeserver

> Status pr. 30-11-2026. Genereret med `/server-opsaetning`. Ret gerne i "Mine noter", den bevares.

## Overblik
En lille Ubuntu-server på en AMD G-Series-tynd klient. Den kører automatiske Claude Code-jobs (jobsøgning), holder git-repoer (bl.a. Obsidian-vaulten) opdateret og skal stå for overvågning med Uptime Kuma. Den nås via SSH, Cockpit og Tailscale. Docker er installeret, men lige nu kører der ingen containere.

## Hardware og system
| | |
|---|---|
| CPU | AMD Embedded G-Series GX-215JJ (2 kerner) |
| RAM | 14 GiB + 4 GiB swap |
| Disk | Intel SSD 240 GB, LVM `/`: 13 GB brugt, 193 GB fri (7 %) |
| OS | Ubuntu 26.04.1 LTS, kerne 7.0.0-44-generic |
| Oppetid | 4 dage |

## Netværk og adgang
| Hvad | Værdi | Bemærkning |
|---|---|---|
| LAN-IP | 192.168.0.171 (`enp1s0`) | |
| Tailscale | 100.106.255.65 | Andre i tailnettet: cachyos-desktop, lenovo-cachyos, iphone-12. Ingen `tailscale serve`. |
| SSH | port 22 (alle interfaces) | |
| Cockpit | port 9090 (alle interfaces) | Webadministration af serveren |
| Firewall | ufw er enabled | Regler kræver root at læse |

## Services og apps
| App | Kører som | Port / adgang | Status | Bruges til |
|---|---|---|---|---|
| Tailscale | systemd (`tailscaled`) | tailnet | ✅ | Sikker fjernadgang til serveren fra desktop, laptop og telefon |
| OpenSSH | systemd (`ssh`) | 22 | ✅ | Terminaladgang, også til VS Code Remote og Claude Code |
| Cockpit | socket-aktiveret | 9090 | ✅ | Webpanel til at administrere serveren (logs, services, opdateringer) |
| Glances | systemd (`glances -s`) | 61209 (kun localhost) | ✅ | Systemovervågning (CPU, RAM, disk). Kun lokalt, så klienter skal gå via SSH |
| Docker + containerd | systemd | – | ✅ | Kører app-containere fra `~/docker/` |
| Uptime Kuma | Docker (`~/docker/uptime-kuma`) | 3001 | ⚠️ kører ikke | Overvåger om mine tjenester og sider er oppe. Porten svarer ikke og Docker-netværket er nede |
| Claude Code | `~/.local/bin/claude` | – | ✅ | Kører `/job-soegning` automatisk via cron og bruges interaktivt |
| unattended-upgrades | systemd | – | ✅ | Installerer sikkerhedsopdateringer automatisk |
| sysstat | timer (hvert 10. min) | – | ✅ | Gemmer historik over belastning (`sar`) |

Status: ✅ kører, ⚠️ installeret men kører ikke / ukendt, ❌ fejler.

Ubuntu-standardting (NetworkManager, chrony, rsyslog, snapd, udisks2, fwupd, ModemManager m.fl.) kører også, men er ikke sat op af mig.

## Planlagte jobs
| Hvornår | Job | Hvad det gør | Log |
|---|---|---|---|
| Hver nat kl. 02:00 | `~/bin/git-autopull.sh` | `git pull --ff-only` af alle repos i `~/Documents`, `~/Code`, `~/docker`. Springer repos med lokale ændringer over | `~/logs/git-autopull-<dato>.log` |
| Tirsdag kl. 03:00 | `~/bin/job-soegning.sh` | Puller vaulten, kører `claude -p "/job-soegning"`, committer og pusher resultatet til GitHub | `~/logs/job-soegning-<dato>.log` (slettes efter 90 dage) |

## Værktøjer på serveren
- **lazydocker**: TUI til at styre Docker-containere
- **herdr**: terminal-workspace-manager til AI-kodeagenter
- **btop / htop / glances**: overvågning af ressourcer
- **tmux, fish, micro, eza, ncdu, tree, jq**: terminal, shell, editor og hjælpeværktøjer
- **gh, git**: GitHub og versionsstyring

## Mapper og filer
| Sti | Indhold |
|---|---|
| `~/docker/<app>/compose.yaml` | Docker Compose-projekter (lige nu kun uptime-kuma) |
| `~/docker/uptime-kuma/data` | Uptime Kumas database (ejet af root) |
| `~/bin/` | Cron-scripts |
| `~/logs/` | Logs fra cron-scripts |
| `~/Documents/Obsidian/Obsidian` | Obsidian-vaulten (git: `SimonFrom/Obsidian`) |
| `~/.claude/skills/` | Claude Code-skills (job-soegning, job-ansoegning, server-opsaetning) |

## Opmærksomhedspunkter
- **Uptime Kuma kører ikke.** Start den med `cd ~/docker/uptime-kuma && sudo docker compose up -d`.
- **Simon er ikke i `docker`-gruppen**, så Docker-status kan kun ses med sudo. Kør `sudo usermod -aG docker simon` (log ud og ind bagefter), så skill'en kan læse containerne direkte.
- **Jobsøgningen fejlede ved testkørslen 30-11 kl. 13:46** ("Execution error" i loggen). Tjek `~/logs/job-soegning-2026-11-30.log`.
- **To opsætninger til jobsøgning:** cron bruger `~/bin/job-soegning.sh`, men skill'en har også sin egen `run.sh` med strammere værktøjsrettigheder. Vælg én.
- `git-autopull.sh` søger i `~/Code`, som ikke findes på serveren.
- **Cockpit (9090) og SSH lytter på alle interfaces.** Tjek at ufw kun tillader dem fra LAN/Tailscale.
- **Ingen backup** af serveren eller Uptime Kuma-data er sat op.

## Åbne spørgsmål
- Skal Cockpit kun være tilgængelig via Tailscale?
- Hvilke tjenester skal Uptime Kuma overvåge?

## Ændringslog
- 2026-11-30: Første version af noten.

## Mine noter
_Plads til egne noter._
