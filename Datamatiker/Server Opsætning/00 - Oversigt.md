---
tags: [server, linux, homelab]
oprettet: 2026-11-26
---

# Server Opsætning – Oversigt

Guide til at sætte min mini PC op som hjemmeserver med **Ubuntu Server (LTS)**. Skærm og tastatur bruges kun i starten; så hurtigt som muligt går jeg over til at logge ind med **SSH fra min primære PC** og laver resten derfra.

## Rækkefølge

Rækkefølgen er valgt sådan, at jeg kan tage skærmen af så tidligt som muligt, og sådan at hvert trin bygger på det forrige.

| # | Trin | Skærm på? | Hvorfor her |
|---|------|-----------|-------------|
| 1 | [[01 - Forberedelse og USB]] | – | BIOS-indstillinger og installations-USB laves på forhånd |
| 2 | [[02 - Installer Ubuntu Server]] | ✅ | Installationen kræver skærm og tastatur |
| 3 | [[03 - Første boot og SSH]] | ✅ → ❌ | Når SSH virker, kan skærmen tages af |
| 4 | [[04 - Herdr]] | ❌ | Faste sessioner – resten af opsætningen laves inde i herdr, så intet stopper, hvis SSH ryger |
| 5 | [[05 - Grundopsætning og sikkerhed]] | ❌ | Opdateringer, firewall og SSH-hærdning før der installeres andet |
| 6 | [[06 - Grundværktøjer og Git]] | ❌ | git, btop, ncdu m.m. bruges i resten af guiden |
| 7 | [[07 - Teksteditor (micro)]] | ❌ | En editor jeg kan lide, før jeg skal redigere konfigurationsfiler |
| 8 | [[08 - Tailscale]] | ❌ | Adgang til serveren hjemmefra og udefra uden at åbne porte i routeren |
| 9 | [[09 - Docker]] | ❌ | Docker kører alle tjenesterne på serveren |
| 10 | [[10 - Immich, Pi-hole og Nextcloud]] | ❌ | Billedbackup, reklameblokering og egen sky – de første rigtige tjenester |
| 11 | [[11 - Claude Code]] | ❌ | Kommer sidst, så Claude kan hjælpe med vedligehold og nye tjenester |
| 12 | [[12 - Cron job - Jobsøgning]] | ❌ | Kører `job-soegning`-skill'en én gang om ugen om natten |
| 13 | [[13 - Cron job - Auto pull af git repos]] | ❌ | `git pull` i alle repos hver nat |
| 14 | [[14 - Næste skridt]] | ❌ | Backup, overvågning og forslag til tjenester |

Fejlfinding: [[15 - Fejlfinding]]

Ekstra enheder: [[16 - Forbind fra laptop]] – kan laves når som helst efter trin 8

Notifikationer: [[17 - Notifikationer (Discord)]] – besked på Discord ved genstart, nedbrud og containere der stopper. Kan laves når som helst efter trin 9

Overvågning: [[18 - Uptime Kuma]] – dashboard der tjekker, om tjenesterne svarer, og sender besked til Discord

Internettet: [[19 - Cloudflare Tunnel]] – mine webapps på eget domæne med HTTPS bag login (Cloudflare Access), uden at åbne porte. Kan laves når som helst efter trin 9

> [!tip] Hvorfor Claude Code til sidst?
> Claude Code har mest værdi, når git, Docker og resten allerede er installeret. Så kan den arbejde direkte med `docker compose`, repos og logfiler. Den kan godt installeres tidligere, hvis jeg vil have hjælp undervejs.

## Hvad jeg har tilføjet ud over min oprindelige liste

- **OpenSSH server** – installeres sammen med Ubuntu, så jeg hurtigt kan komme på fra min primære PC.
- **UFW (firewall)** og **unattended-upgrades** (automatiske sikkerhedsopdateringer).
- **herdr** – faste terminal-sessioner til AI-agenter. Processer (fx Claude Code) bliver ved med at køre, selvom SSH-forbindelsen ryger. **tmux** som reserve.
- **btop, ncdu, curl, unzip** – overvågning og diverse værktøjer.
- **fish** som shell – samme som på min primære PC. Alle kommandoer i guiden er skrevet til fish. Scripts (cron, systemd) er stadig bash med `#!/usr/bin/env bash` i toppen.
- **micro** som teksteditor – tastaturgenveje som i VS Code (Ctrl+S, Ctrl+C/V, Ctrl+F, mus).
- **VS Code Remote-SSH** (valgfrit) – mappen på serveren åbnes i VS Code på min primære PC.
- **gh** (GitHub CLI) – valgfrit, nemt login på GitHub.
- **Cron jobs** – ugentlig jobsøgning med Claude Code og `job-soegning`-skill'en, og natlig auto pull af alle git repos.

## Faste værdier i guiden

Ret dem til, hvis jeg vælger noget andet:

| Hvad | Værdi |
|------|-------|
| Servernavn (hostname) | `homeserver` |
| Brugernavn | `simon` |
| Lokal IP | `192.168.0.171` (se [[03 - Første boot og SSH]]) |
| SSH-alias på min PC | `homeserver` |

## Tjekliste

- [ ] BIOS opsat (boot fra USB, power on efter strømsvigt)
- [ ] Ubuntu Server installeret
- [ ] SSH-login med nøgle fra primær PC virker
- [ ] fish sat som login-shell
- [ ] Skærm taget af
- [ ] herdr installeret, `herdr --remote homeserver` virker fra primær PC
- [ ] System opdateret, tidszone sat
- [ ] Login med password over SSH slået fra
- [ ] UFW slået til
- [ ] Automatiske sikkerhedsopdateringer slået til
- [ ] Grundværktøjer + git installeret og konfigureret
- [ ] GitHub SSH-nøgle tilføjet
- [ ] micro installeret og sat som standard-editor
- [ ] Tailscale installeret på server og primær PC
- [ ] Key expiry slået fra for serveren i Tailscale
- [ ] Docker + Compose installeret, `hello-world` virker uden sudo
- [ ] Immich, Pi-hole og Nextcloud kører (se [[10 - Immich, Pi-hole og Nextcloud]])
- [ ] Claude Code installeret og logget ind
- [ ] herdr-integration til Claude Code installeret
- [ ] Vault klonet og skills kopieret til serveren
- [ ] Discord-notifikationer sat op og testet (se [[17 - Notifikationer (Discord)]])
- [ ] healthchecks.io heartbeat sat op
- [ ] Uptime Kuma kører med monitors og Discord (se [[18 - Uptime Kuma]])
- [ ] Cron job til ugentlig jobsøgning testet og oprettet
- [ ] Cron job til natlig auto pull af git repos testet og oprettet
- [ ] Laptop kan forbinde (se [[16 - Forbind fra laptop]])
- [ ] Cloudflare Tunnel sat op (se [[19 - Cloudflare Tunnel]])
- [ ] Backup sat op
