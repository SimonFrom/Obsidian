---
host: homeserver
opdateret: 2026-11-30 21:15
os: Ubuntu 26.04.1 LTS (kerne 7.0.0-44)
tags: [server, homelab]
---
# homeserver

> Status pr. 30-11-2026. Genereret med `/server-opsaetning`. Ret gerne i "Mine noter", den bevares. Guiden: [[00 - Oversigt]]

## Overblik
En lille Ubuntu-server på en AMD G-Series-tynd klient. Den kører automatiske Claude Code-jobs (jobsøgning), holder git-repoer (bl.a. Obsidian-vaulten) opdateret og skal stå for overvågning med Uptime Kuma. Den nås via SSH, Cockpit og Tailscale. Uptime Kuma kører nu i Docker, men har endnu ikke den fulde opsætning fra [[18 - Uptime Kuma]], og Discord-notifikationerne fra [[17 - Notifikationer (Discord)]] er ikke sat op.

## Hardware og system
| | |
|---|---|
| CPU | AMD Embedded G-Series GX-215JJ (2 kerner) |
| RAM | 14 GiB + 4 GiB swap |
| Disk | Intel SSD 240 GB, LVM `/`: 13 GB brugt, 193 GB fri (7 %) |
| OS | Ubuntu 26.04.1 LTS, kerne 7.0.0-44-generic |
| Oppetid | 4 dage, 6 timer |

## Netværk og adgang
| Hvad | Værdi | Bemærkning |
|---|---|---|
| LAN-IP | 192.168.0.171 (`enp1s0`) | |
| Tailscale | 100.106.255.65 | Andre i tailnettet: cachyos-desktop, lenovo-cachyos, iphone-12. Ingen `tailscale serve`. |
| SSH | port 22 (alle interfaces) | |
| Cockpit | port 9090 (alle interfaces) | Webadministration af serveren |
| Firewall | ufw er enabled | Regler kræver root at læse |

## Services og apps
| App | Kører som | Port / adgang | Status | Bruges til | Guide |
|---|---|---|---|---|---|
| Tailscale | systemd (`tailscaled`) | tailnet | ✅ | Adgang til serveren hjemmefra og udefra uden at åbne porte i routeren | [[08 - Tailscale]] |
| OpenSSH | systemd (`ssh`) | 22 | ✅ | Terminaladgang fra min primære PC og laptop, også VS Code Remote | [[03 - Første boot og SSH]] |
| Cockpit | socket-aktiveret | 9090 | ✅ | Web-UI til selve Ubuntu (logs, services, opdateringer) | [[14 - Næste skridt]] |
| Glances | systemd (`glances -s`) | 61209 (kun localhost) | ✅ | Systemovervågning (CPU, RAM, disk). Kun lokalt, så klienter skal gå via SSH | |
| Docker + containerd | systemd | – | ✅ | Kører alle tjenesterne på serveren fra `~/docker/` | [[09 - Docker]] |
| Uptime Kuma | Docker (`~/docker/uptime-kuma`, image `louislam/uptime-kuma:2`) | 3001 (alle interfaces) | ✅ healthy | Holder øje med, om mine tjenester er oppe, og skal sende besked til Discord | [[18 - Uptime Kuma]] |
| herdr | `~/.local/bin/herdr` | – | ✅ | Faste terminal-sessioner til AI-agenter, så Claude Code kører videre, hvis SSH ryger | [[04 - Herdr]] |
| Claude Code | `~/.local/bin/claude` | – | ✅ | Kører `/job-soegning` via cron og hjælper med vedligehold | [[11 - Claude Code]] |
| UFW | systemd | – | enabled | Firewall (reglerne kræver root at læse) | [[05 - Grundopsætning og sikkerhed]] |
| unattended-upgrades | systemd | – | ✅ | Automatiske sikkerhedsopdateringer | [[05 - Grundopsætning og sikkerhed]] |
| sysstat | timer (hvert 10. min) | – | ✅ | Gemmer historik over belastning (`sar`) | |
Status: ✅ kører, ⚠️ installeret men kører ikke / ukendt, ❌ fejler.

Ubuntu-standardting (NetworkManager, chrony, rsyslog, snapd, udisks2, fwupd, ModemManager m.fl.) kører også, men er ikke sat op af mig.

## Planlagt, men ikke sat op
| Tjeneste | Bruges til | Guide |
|---|---|---|
| Immich (port 2283) | Billedbackup fra telefonen (Google Photos-alternativ) | [[10 - Immich, Pi-hole og Nextcloud]] |
| Pi-hole (port 53 + 8080) | Reklame- og trackerblokering for hele netværket (DNS) | [[10 - Immich, Pi-hole og Nextcloud]] |
| Nextcloud (port 8081) | Filer, kalender og kontakter (Google Drive-alternativ) | [[10 - Immich, Pi-hole og Nextcloud]] |
| Discord-notifikationer (`notify`, boot-notify, docker-watch, daily-check) | Besked på Discord ved genstart, nedbrud, containere der stopper og fuld disk. `/etc/notify.env` findes ikke endnu | [[17 - Notifikationer (Discord)]] |
| healthchecks.io heartbeat | Besked udefra, hvis serveren er helt nede | [[17 - Notifikationer (Discord)]] |
| Backup (restic/Borg) | Backup af `~/docker`, `/etc` og `~/.ssh` | [[14 - Næste skridt]] |

## Planlagte jobs
| Hvornår | Job | Hvad det gør | Log | Guide |
|---|---|---|---|---|
| Hver nat kl. 02:00 | `~/bin/git-autopull.sh` | `git pull --ff-only` af alle repos i `~/Documents`, `~/Code`, `~/docker`. Springer repos med lokale ændringer over | `~/logs/git-autopull-<dato>.log` | [[13 - Cron job - Auto pull af git repos]] |
| Tirsdag kl. 03:00 | `~/bin/job-soegning.sh` | Puller vaulten, kører `claude -p "/job-soegning"`, committer og pusher resultatet til GitHub | `~/logs/job-soegning-<dato>.log` (slettes efter 90 dage) | [[12 - Cron job - Jobsøgning]] |

## Automatisk genstart
| Hvad | Opsætning | Bemærkning |
|---|---|---|
| Genstart efter opdateringer | `Unattended-Upgrade::Automatic-Reboot "true"`, kl. 04:00 (`/etc/apt/apt.conf.d/52unattended-upgrades-local`) | Genstarter kun, når en opdatering kræver det (fx ny kerne), ikke hver nat |
| Docker | `docker.service` er enabled | Starter ved boot |
| Uptime Kuma | restart policy `unless-stopped` | Starter igen sammen med Docker, medmindre den er stoppet manuelt |
| Besked ved genstart | ikke sat op | `boot-notify` fra [[17 - Notifikationer (Discord)]] mangler |
| Tailscale, Glances | enabled i systemd | Starter ved boot |
| SSH | `ssh.service` står som disabled | Startes sandsynligvis via `ssh.socket`, når nogen forbinder |
| Efter strømsvigt | ukendt | Kræver BIOS-indstillingen "Restore on AC Power Loss". Punktet er ikke afkrydset i tjeklisten i [[00 - Oversigt]] |

Der er ingen cron-jobs, der genstarter serveren.

## Værktøjer på serveren
- **lazydocker**: TUI til at styre Docker-containere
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
| `~/Code/claude-skills` | Git-repo med mine Claude Code-skills (`SimonFrom/claude-skills`) |
| `~/.claude/skills/` | Symlink til `~/Code/claude-skills` (job-soegning, job-ansoegning, server-opsaetning) |

## Opmærksomhedspunkter
- **Uptime Kumas compose-fil mangler dele fra [[18 - Uptime Kuma]]:** `docker.sock` (nødvendig for monitortypen *Docker Container*), `TZ=Europe/Copenhagen` og `extra_hosts` (`host.docker.internal`). Tilføj dem og kør `docker compose up -d` igen.
- **Port 3001 er åben for hele LAN'et**, fordi Docker går uden om UFW. Se [[18 - Uptime Kuma#11. Sikkerhed]], hvis den kun skal kunne nås via Tailscale.
- **Discord-notifikationer og healthchecks.io er ikke sat op endnu**, så jeg får ingen besked, hvis serveren genstarter, går ned eller en container stopper.
- **Jobsøgningen er ikke kørt færdig endnu.** Testkørslen 30-11 kl. 13:46 gav "Execution error", og den næste kl. 13:47 stopper efter `git pull` uden en "Slut"-linje (processen kører ikke længere, så den er afbrudt). Tjek `~/logs/job-soegning-2026-11-30.log` og kør `~/bin/job-soegning.sh` igen manuelt.
- **To opsætninger til jobsøgning:** cron bruger `~/bin/job-soegning.sh`, men skill'en har også sin egen `run.sh` med strammere værktøjsrettigheder. Vælg én.
- **Autopull-loggen viser vaulten to gange pr. kørsel**, selvom der kun er ét repo (`~/Documents/Obsidian/Obsidian`). Harmløst, men tyder på at linjen skrives dobbelt.
- **`~/docker` er ikke et git-repo**, selvom [[09 - Docker]] anbefaler det (`git init` + `.gitignore`).
- **Cockpit (9090) og SSH lytter på alle interfaces.** Tjek at ufw kun tillader dem fra LAN/Tailscale.
- **Ingen backup** er sat op, selvom [[14 - Næste skridt]] kalder det det vigtigste.

## Åbne spørgsmål
- Skal Cockpit kun være tilgængelig via Tailscale?
- Hvilke tjenester skal Uptime Kuma overvåge?
- Er "Restore on AC Power Loss" slået til i BIOS?

## Ændringslog
- 2026-11-30 21:15: Uptime Kuma kører nu (healthy) og linker til [[18 - Uptime Kuma]]. Simon er nu i `docker`-gruppen. `~/Code/claude-skills` er tilføjet (`~/.claude/skills` peger dertil). Tilføjet Discord-notifikationer og healthchecks.io under "Planlagt". Nyt opmærksomhedspunkt: compose-filen afviger fra guiden.
- 2026-11-30 21:05: Tilføjet sektionen "Automatisk genstart" (genstart efter opdateringer kl. 04:00, Dockers restart policy, services der starter ved boot).
- 2026-11-30 15:33: Ingen ændringer i services. Tilføjet: jobsøgningens anden testkørsel blev afbrudt, autopull logger vaulten dobbelt, `~/docker` er ikke versioneret.
- 2026-11-30: Første version af noten.

## Mine noter
_Plads til egne noter._
