---
tags: [server, linux, homelab]
---

# 14 – Næste skridt

← [[13 - Cron job - Auto pull af git repos]] | Fejlfinding: [[15 - Fejlfinding]]

Grundopsætningen er færdig. Her er idéer til, hvad der er værd at lave bagefter, med de vigtigste først.

## 1. Backup (vigtigst!)

> En server uden backup er en server, der venter på at miste data.

- **Hvad skal med:** `~/docker` (compose-filer + data-mapper), `/etc` og evt. `~/.ssh`.
- **Værktøj:** [restic](https://restic.net) eller [BorgBackup](https://www.borgbackup.org) – krypterede, inkrementelle backups.
- **Hvorhen:** en ekstern disk + et sted uden for huset (fx Backblaze B2, Hetzner Storage Box eller en vens server via Tailscale).
- Kør backup automatisk med en `systemd`-timer eller `cron`, og **test en gendannelse** mindst én gang.

```fish
sudo apt install -y restic
```

## 2. Overvågning

- **Notifikationer på Discord** – besked ved genstart, nedbrud, containere der stopper, fuld disk m.m. Se [[17 - Notifikationer (Discord)]]
- **Uptime Kuma** – er mine tjenester oppe? Se [[18 - Uptime Kuma]]
- **btop** – live CPU/RAM/disk i terminalen.
- **Beszel** eller **Netdata** – grafer over ressourceforbrug over tid.
- Diskens helbred:
  ```fish
  sudo apt install -y smartmontools
  sudo smartctl -a /dev/nvme0n1
  ```

## 3. Administration via web (valgfrit)

- **Dockge** – nemt web-UI til at styre compose-stacks i `~/docker`.
- **Portainer** – mere omfattende Docker-UI.
- **Cockpit** – web-UI til selve Ubuntu (logs, services, opdateringer):
  ```fish
  sudo apt install -y cockpit
  # https://homeserver:9090
  ```

## 4. Reverse proxy + pæne adresser

Når der er flere tjenester, kan jeg få adresser som `kuma.homeserver.ts.net` i stedet for `homeserver:3001`:

- **Caddy** eller **Nginx Proxy Manager** som reverse proxy.
- **Tailscale Serve** – giver HTTPS på tailnet-adressen med én kommando:
  ```fish
  sudo tailscale serve --bg 3001
  ```

## 5. Populære tjenester til en hjemmeserver

Immich, Pi-hole og Nextcloud er allerede sat op i [[10 - Immich, Pi-hole og Nextcloud]].

| Tjeneste | Hvad |
|----------|------|
| **Jellyfin** | Egen Netflix til film og serier |
| **Seafile** | Filer (lettere alternativ til Nextcloud) |
| **Vaultwarden** | Password manager (Bitwarden-kompatibel) |
| **Home Assistant** | Smart home |
| **Gitea** / **Forgejo** | Egen Git-server |
| **Syncthing** | Synk mapper mellem enheder (fx min Obsidian-vault) |
| **Watchtower** / **What's Up Docker** | Opdatér / giv besked om nye images |

## 6. Vedligeholdelse – rutine

| Hvor tit | Opgave |
|----------|--------|
| Automatisk | Sikkerhedsopdateringer (unattended-upgrades) |
| Ugentligt | `update` (alias), tjek `df -h`, tjek at backup kørte |
| Månedligt | `docker compose pull && docker compose up -d` i hver mappe, `docker image prune -a` |
| Hvert halve år | Test gendannelse af backup |
| Hvert 2. år | `sudo do-release-upgrade` til næste LTS (vent til `.1`-udgaven) |
