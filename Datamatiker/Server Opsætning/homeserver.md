---
host: homeserver
opdateret: 2026-12-04
os: Ubuntu 26.04.1 LTS (kerne 7.0.0-44)
tags: [server, homelab]
---
# homeserver

> Status pr. 01-12-2026. Genereret med `/server-opsaetning`. Ret gerne i "Mine noter", den bevares. Guiden: [[00 - Oversigt]]

## Overblik
En lille Ubuntu-server på en AMD G-Series-tynd klient. Den kører Immich (billedbackup), Pi-hole (reklameblokering via DNS) og Uptime Kuma (overvågning) i Docker, og derudover automatiske Claude Code-jobs (jobsøgning) og natlig git pull af vaulten. Den nås via SSH, Cockpit og Tailscale. Det vigtigste nu: Nextcloud, Discord-notifikationer og backup mangler stadig, og Pi-hole skal sættes som DNS i routeren/Tailscale for at gøre noget.

## Hardware og system
| | |
|---|---|
| Maskine | HP t530 Thin Client (bundkort 8267) |
| CPU | AMD Embedded G-Series GX-215JJ, 2 kerner / 2 tråde, 1,1–1,5 GHz |
| RAM | 14 GiB synlig + 4 GiB swap (4,6 GiB brugt, 9,5 GiB tilgængelig) |
| Systemdisk | Intel SSDSCKKW24 (540s), 240 GB, LVM `/`: 34 GB brugt, 172 GB fri (17 %) |
| Datadisk | Toshiba MQ04UBF100, 1 TB 2,5" HDD i USB-kabinet, NTFS på `/mnt/toshiba`: 180 GB brugt, 752 GB fri (20 %) |
| Netværk | Realtek RTL8111, 1 Gbit Ethernet (`enp1s0`) |
| Grafik | AMD Radeon R2E, integreret i CPU'en |
| BIOS | HP M41 v01.13 (19-01-2026) |
| OS | Ubuntu 26.04.1 LTS, kerne 7.0.0-44-generic |
| Oppetid | 1 uge, 18 timer |

### Komponenttyper og opgradering
| Komponent | Type / interface | Kan opgraderes? |
|---|---|---|
| CPU | AMD GX-215JJ, loddet fast på bundkortet (BGA) | Nej |
| RAM | DDR4 SO-DIMM, 1 slot. 14 GiB synlig tyder på et 16 GB-modul, hvor ca. 2 GB er reserveret til grafikken | Sandsynligvis allerede maks. Ikke bekræftet: kræver `sudo dmidecode -t memory` |
| Systemdisk | M.2 SATA (AHCI), link 6 Gb/s | Ja, med en større **M.2 SATA**-disk (ikke NVMe). Tjek længden (2242/2280), når kabinettet er åbent |
| Datadisk | 2,5" HDD via USB. Monteres via UUID i `/etc/fstab` (`nofail`), så porten er ligegyldig | Ja, enhver USB-disk |
| Netværk | Indbygget Realtek 1 Gbit | Ikke reelt |
| Grafik | Integreret i CPU'en | Nej |

Flaskehalsen er CPU'en, og den kan ikke skiftes. Kræver Immich (machine learning, transcoding) mere kraft, skal hele maskinen skiftes, fx til en brugt mini-pc (Lenovo M720q, HP EliteDesk 800 G4 mini).

## Netværk og adgang
| Hvad | Værdi | Bemærkning |
|---|---|---|
| LAN-IP | 192.168.0.171 (`enp1s0`) | |
| Tailscale | 100.106.255.65 | Andre i tailnettet: cachyos-desktop, lenovo-cachyos, iphone-12. Ingen `tailscale serve`. |
| SSH | port 22 (alle interfaces) | |
| Cockpit | port 9090 (alle interfaces) | Webadministration af serveren |
| DNS | port 53 (Pi-hole) | `systemd-resolved`s stub listener er slået fra (`/etc/systemd/resolved.conf.d/pihole.conf`). Serveren selv slår op via routeren (192.168.0.1) |
| Firewall | ufw er enabled | Regler kræver root at læse |

## Services og apps
| App | Kører som | Port / adgang | Status | Bruges til | Guide |
|---|---|---|---|---|---|
| Tailscale | systemd (`tailscaled`) | tailnet | ✅ | Adgang til serveren hjemmefra og udefra uden at åbne porte i routeren | [[08 - Tailscale]] |
| OpenSSH | systemd (`ssh`) | 22 | ✅ | Terminaladgang fra min primære PC og laptop, også VS Code Remote | [[03 - Første boot og SSH]] |
| Cockpit | socket-aktiveret | 9090 | ✅ | Web-UI til selve Ubuntu (logs, services, opdateringer) | [[14 - Næste skridt]] |
| Glances | systemd (`glances -s`) | 61209 (kun localhost) | ✅ | Systemovervågning (CPU, RAM, disk). Kun lokalt, så klienter skal gå via SSH | |
| Docker + containerd | systemd | – | ✅ | Kører alle tjenesterne på serveren fra `~/docker/` | [[09 - Docker]] |
| Immich | Docker (`~/docker/immich`, 4 containere: server, machine-learning, postgres, valkey; `IMMICH_VERSION=v2`) | 2283 | ✅ healthy | Billedbackup fra telefonen (Google Photos-alternativ) | [[10 - Immich, Pi-hole og Nextcloud]] |
| Pi-hole | Docker (`~/docker/pihole`, `pihole/pihole:latest`) | 53 (DNS), 8080 (web-UI: `/admin`) | ✅ healthy, blokerer (testet: `doubleclick.net` → 0.0.0.0) | Reklame- og trackerblokering for hele netværket (DNS). Upstream: Quad9 | [[10 - Immich, Pi-hole og Nextcloud]] |
| Uptime Kuma | Docker (`~/docker/uptime-kuma`, `louislam/uptime-kuma:2`) | 3001 (alle interfaces) | ✅ healthy | Holder øje med, om mine tjenester er oppe, og skal sende besked til Discord | [[18 - Uptime Kuma]] |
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
| Nextcloud (port 8081) | Filer, kalender og kontakter (Google Drive-alternativ). `.gitignore` i `~/docker` har allerede plads til den | [[10 - Immich, Pi-hole og Nextcloud]] |
| Pi-hole som DNS for netværket | Routerens DHCP-DNS → 192.168.0.171 og Tailscale-nameserver → 100.106.255.65, så enhederne faktisk bruger Pi-hole | [[10 - Immich, Pi-hole og Nextcloud#2.4 Brug Pi-hole på hjemmenetværket]] |
| Discord-notifikationer (`notify`, boot-notify, docker-watch, daily-check, job-summary) | Besked på Discord ved genstart, nedbrud, containere der stopper, fuld disk og når jobsøgningen har kørt. `/etc/notify.env` findes ikke endnu | [[17 - Notifikationer (Discord)]] |
| healthchecks.io heartbeat | Besked udefra, hvis serveren er helt nede | [[17 - Notifikationer (Discord)]] |
| Claude via Discord / Remote Control | Skrive til Claude på serveren uden SSH | [[17 - Notifikationer (Discord)#12. På sigt: skriv til Claude uden SSH]] |
| Backup (restic/Borg) | Backup af `~/docker` (nu også Immich-billeder og -database), `/etc` og `~/.ssh` | [[14 - Næste skridt]] |

## Planlagte jobs
| Hvornår | Job | Hvad det gør | Log | Guide |
|---|---|---|---|---|
| Hver nat kl. 02:00 | `~/bin/git-autopull.sh` | `git pull --ff-only` af alle repos i `~/Documents`, `~/Code`, `~/docker`. Springer repos med lokale ændringer over | `~/logs/git-autopull-<dato>.log` | [[13 - Cron job - Auto pull af git repos]] |
| Tirsdag kl. 03:00 | `~/bin/job-soegning.sh` | Puller vaulten, kører `claude -p "/job-soegning"`, committer og pusher resultatet til GitHub | `~/logs/job-soegning-<dato>.log` (slettes efter 90 dage) | [[12 - Cron job - Jobsøgning]] |

Seneste kørsler: autopull 01-12 kl. 02:00 OK (vaulten + claude-skills). Jobsøgning 01-12 kl. 03:00–03:07 OK: 7 nye opslag, 1 udkast, committet og pushet (`0fe7e6a`).

## Automatisk genstart
| Hvad | Opsætning | Bemærkning |
|---|---|---|
| Genstart efter opdateringer | `Unattended-Upgrade::Automatic-Reboot "true"`, kl. 04:00 (`/etc/apt/apt.conf.d/52unattended-upgrades-local`) | Genstarter kun, når en opdatering kræver det (fx ny kerne), ikke hver nat |
| Docker | `docker.service` er enabled | Starter ved boot |
| Uptime Kuma, Pi-hole | restart policy `unless-stopped` | Starter igen sammen med Docker, medmindre de er stoppet manuelt |
| Immich | restart policy `always` | Starter altid igen sammen med Docker |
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
- **dig** (bind9-dnsutils): test af DNS/Pi-hole

## Mapper og filer
| Sti | Indhold |
|---|---|
| `~/docker/<app>/compose.yaml` | Docker Compose-projekter: immich, pihole, uptime-kuma |
| `~/docker/.gitignore` | Udelukker `.env`, data-, database- og billedmapper (klar til `git init`) |
| `~/docker/immich/library` | Immichs billeder og videoer (`UPLOAD_LOCATION`, ejet af root, 183 MB nu) |
| `~/docker/immich/postgres` | Immichs database (`DB_DATA_LOCATION`) |
| `~/docker/pihole/etc-pihole` | Pi-holes konfiguration og lister |
| `~/docker/uptime-kuma/data` | Uptime Kumas database (ejet af root) |
| `~/docker/*/.env` | Passwords og variabler (må ikke i git) |
| `~/bin/` | Cron-scripts |
| `~/logs/` | Logs fra cron-scripts |
| `~/Documents/Obsidian/Obsidian` | Obsidian-vaulten (git: `SimonFrom/Obsidian`) |
| `~/Code/claude-skills` | Git-repo med mine Claude Code-skills (`SimonFrom/claude-skills`) |
| `~/.claude/skills/` | Symlink til `~/Code/claude-skills` (job-soegning, job-ansoegning, server-opsaetning) |

## Opmærksomhedspunkter
- **Toshiba-disken kører med USB 2.0-hastighed (480 Mbit/s)**, selvom maskinen har USB 3-porte. Flyt den til en USB 3-port: stop `immich_server`, `sudo umount /mnt/toshiba`, flyt kablet, `sudo mount -a`, start Immich igen. Tjek bagefter at `findmnt /mnt/toshiba` viser disken, ellers skriver Immich backup til den tomme mappe på SSD'en.
- **Pi-hole kører, men bruges ikke af nogen endnu:** serveren selv slår op via routeren (192.168.0.1), og der er ingen tegn på, at routeren eller Tailscale peger på Pi-hole. Følg [[10 - Immich, Pi-hole og Nextcloud#2.4 Brug Pi-hole på hjemmenetværket]] og afsnit 2.5.
- **Tailscale `accept-dns` er stadig slået til på serveren.** Når Pi-hole sættes som nameserver i Tailscale, skal `sudo tailscale set --accept-dns=false` køres, ellers laver serveren en DNS-løkke (afsnit 2.5).
- **Serveren er nu et single point of failure for DNS**, når routeren peger på den. Går serveren ned, virker internettet ikke hjemme. Uptime Kuma/Discord-besked bliver vigtigere. Plan: [[DNS-sikring]].
- **Ingen backup, og nu ligger der billeder på serveren** (`~/docker/immich/library` + database). [[14 - Næste skridt]] kalder backup det vigtigste.
- **Uptime Kumas compose-fil mangler stadig dele fra [[18 - Uptime Kuma]]:** `docker.sock` (til monitortypen *Docker Container*), `TZ=Europe/Copenhagen` og `extra_hosts` (`host.docker.internal`).
- **Port 2283, 3001, 8080 og 53 er åbne for hele LAN'et**, fordi Docker går uden om UFW. Se [[18 - Uptime Kuma#11. Sikkerhed]], hvis de kun skal kunne nås via Tailscale.
- **Discord-notifikationer og healthchecks.io er ikke sat op endnu**, så jeg får ingen besked, hvis serveren genstarter, går ned eller en container stopper.
- **`~/docker` er ikke et git-repo endnu**, selvom `.gitignore` nu er lavet. Mangler `git init` ([[09 - Docker]]).
- **To opsætninger til jobsøgning:** cron bruger `~/bin/job-soegning.sh`, men skill'en har også sin egen `run.sh` med strammere værktøjsrettigheder. Vælg én.
- **Pi-hole bruger `:latest`**, så opdateringer kan ændre noget uden varsel. Overvej et fast versionstag.
- **Cockpit (9090) og SSH lytter på alle interfaces.** Tjek at ufw kun tillader dem fra LAN/Tailscale.

## Åbne spørgsmål
- Skal Cockpit kun være tilgængelig via Tailscale?
- Hvilke tjenester skal Uptime Kuma overvåge? (Immich og Pi-hole er nu oplagte)
- Er "Restore on AC Power Loss" slået til i BIOS?
- Skal Immich-billederne på sigt ligge på en ekstern disk (fx `/mnt/data/immich`)?

## Ændringslog
- 2026-12-04: Udvidet "Hardware og system" med maskinmodel, Toshiba-datadisk, netværk, grafik og BIOS, og ny tabel "Komponenttyper og opgradering". Opdateret disk-, RAM- og oppetidstal. Nyt opmærksomhedspunkt: Toshiba-disken kører på USB 2.0.
- 2026-12-01 14:05: Immich (4 containere, port 2283) og Pi-hole (port 53 + 8080) er sat op og kører healthy – flyttet fra "Planlagt" til "Services". `systemd-resolved`s stub listener er slået fra. `~/docker/.gitignore` er lavet. Jobsøgningen er nu kørt korrekt (01-12 kl. 03:00), så det gamle opmærksomhedspunkt er fjernet; autopull logger ikke længere vaulten dobbelt. Nye punkter: Pi-hole bruges endnu ikke som DNS, Tailscale accept-dns, backup af billeder. Tilføjet "Claude via Discord" under "Planlagt".
- 2026-11-30 21:15: Uptime Kuma kører nu (healthy) og linker til [[18 - Uptime Kuma]]. Simon er nu i `docker`-gruppen. `~/Code/claude-skills` er tilføjet (`~/.claude/skills` peger dertil). Tilføjet Discord-notifikationer og healthchecks.io under "Planlagt". Nyt opmærksomhedspunkt: compose-filen afviger fra guiden.
- 2026-11-30 21:05: Tilføjet sektionen "Automatisk genstart" (genstart efter opdateringer kl. 04:00, Dockers restart policy, services der starter ved boot).
- 2026-11-30 15:33: Ingen ændringer i services. Tilføjet: jobsøgningens anden testkørsel blev afbrudt, autopull logger vaulten dobbelt, `~/docker` er ikke versioneret.
- 2026-11-30: Første version af noten.

## Mine noter
_Plads til egne noter._
