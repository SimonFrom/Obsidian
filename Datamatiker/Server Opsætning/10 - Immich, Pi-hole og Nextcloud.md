---
tags: [server, linux, homelab, docker, immich, pihole, nextcloud]
---

# 10 – Immich, Pi-hole og Nextcloud

← [[09 - Docker]] | Næste: [[11 - Claude Code]] →

Tre tjenester, der kører i Docker, hver i sin egen mappe under `~/docker` (se [[09 - Docker#6. Mappestruktur til tjenester]]):

| Tjeneste | Hvad | Adresse |
|----------|------|---------|
| **Immich** | Billedbackup fra telefonen (Google Photos-alternativ) | `http://homeserver:2283` |
| ~~Pi-hole~~ | Fravalgt 2026-12-01 – afsnit 2 fjerner det, der blev sat op | – |
| **Nextcloud** | Filer, kalender og kontakter (Google Drive-alternativ) | `http://homeserver:8081` |

> [!note] Portoversigt
> Hold styr på, hvilke porte der er i brug, så to tjenester ikke tager den samme:
> `2283` Immich · `3001` Uptime Kuma · `8081` Nextcloud (`53` og `8080` er ledige, efter Pi-hole er fjernet)

## 0. Forberedelse

Passwords og data-mapper må ikke ende i git:

```fish
cd ~/docker
printf '%s\n' .env '*/data/' '*/db/' '*/library/' '*/postgres/' '*/nextcloud/' >> .gitignore
```

Lav stærke passwords med:

```fish
openssl rand -base64 24 | tr -d '/+='
```

---

## 1. Immich

Kræver mindst **4 GB RAM** (6 GB+ anbefales) pga. machine learning (ansigtsgenkendelse og smart søgning).

### 1.1 Hent compose-fil og .env

Immich ændrer sin compose-fil mellem udgaver, så den hentes direkte fra deres releases i stedet for at skrive den selv:

```fish
mkdir -p ~/docker/immich && cd ~/docker/immich
wget -O compose.yaml https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml
wget -O .env https://github.com/immich-app/immich/releases/latest/download/example.env
```

### 1.2 Ret .env

```fish
micro .env
```

```env
# Hvor billeder og videoer gemmes (kan pege på en ekstern disk, fx /mnt/data/immich)
UPLOAD_LOCATION=./library
# Databasen – SKAL ligge på en lokal disk (SSD), ikke et netværksdrev
DB_DATA_LOCATION=./postgres

TZ=Europe/Copenhagen

# Lad stå som den er
IMMICH_VERSION=v2

# Skift til et tilfældigt password (kun bogstaver og tal)
DB_PASSWORD=<langt-tilfældigt-password>
DB_USERNAME=postgres
DB_DATABASE_NAME=immich
```

### 1.3 Start

```fish
docker compose up -d
docker compose logs -f      # vent til immich_server skriver, at den lytter
```

### 1.4 Første login

1. Åbn `http://homeserver:2283` på min primære PC.
2. Den første bruger, der oprettes, bliver **admin**.
3. Installér **Immich**-appen på telefonen → server-URL: `http://homeserver:2283` (virker hjemme og ude via Tailscale).
4. I appen: **Backup** → vælg albummer (fx *Kamera*) → slå backup til, også i baggrunden.

> [!tip] Backup af Immich
> Immich laver selv dumps af databasen hver nat i `UPLOAD_LOCATION/backups`. Til backup (se [[14 - Næste skridt]]) er det derfor nok at tage hele `UPLOAD_LOCATION`-mappen med.

### 1.5 Opdatering

```fish
cd ~/docker/immich
docker compose pull && docker compose up -d
```

> [!warning]
> Læs release notes på <https://github.com/immich-app/immich/releases> før opdatering. Ved større ændringer skal `compose.yaml` hentes igen (trin 1.1, men **ikke** `.env`).

---

## 2. Pi-hole – fjernes igen

> [!info] Fravalgt 2026-12-01
> Jeg har droppet Pi-hole. Den blev sat op 01-12-2026, men gør hele hjemmenettet afhængigt af serveren: er serveren nede, virker internettet ikke. Afsnittet her fjerner alt det, der blev lavet, og sætter DNS tilbage, som det var.

Det der blev lavet, og som skal fjernes:

| Hvad | Hvor |
|------|------|
| Pi-hole-containeren | `~/docker/pihole` (`compose.yaml`, `.env`, `etc-pihole/`) |
| Docker-imaget | `pihole/pihole:latest` |
| Routerens DNS peger på serveren | Routerens DHCP/LAN-indstillinger |
| Tailscale-nameserver (hvis sat op) | Tailscale admin console → DNS |
| `systemd-resolved`s stub listener slået fra | `/etc/systemd/resolved.conf.d/pihole.conf` + `/etc/resolv.conf`-symlinket |
| Linje i `.gitignore` | `*/etc-pihole/` i `~/docker/.gitignore` |

> [!warning] Rækkefølgen er vigtig
> Sæt routeren tilbage **før** containeren stoppes. Ellers mister alle enheder internettet, indtil de får ny DNS.

### 2.1 Routeren tilbage til normal DNS

1. Log ind på routeren (`http://192.168.0.1`).
2. **DHCP / LAN** → **DNS-server**: sæt tilbage til **automatisk** (routeren selv / internetudbyderen). Fjern `192.168.0.171`.
3. Har jeg også sat `192.168.0.171` som routerens egen (WAN/upstream) DNS, så sæt den tilbage til automatisk.
4. Gem. Enhederne får den nye DNS, når de forbinder igen – slå Wi-Fi fra/til på telefon og PC.

Test fra min primære PC (der må **ikke** stå `192.168.0.171` som server, og reklamedomæner skal give en rigtig IP, ikke `0.0.0.0`):

```fish
resolvectl dns                 # eller: nmcli dev show | grep DNS
dig doubleclick.net +short     # skal give en rigtig IP
```

### 2.2 Tailscale

Kun hvis jeg nåede at lave afsnittet om Tailscale-DNS:

1. Tailscale admin console → **DNS** → **Nameservers** → fjern serverens Tailscale-IP (`100.106.255.65`).
2. Slå **Override local DNS** fra igen, hvis der ikke er andre nameservere.
3. Har jeg kørt `sudo tailscale set --accept-dns=false` på serveren, så slå det til igen:
   ```fish
   sudo tailscale set --accept-dns=true
   ```

### 2.3 Stop og slet containeren

Tag eventuelt en kopi af indstillingerne først, hvis jeg skulle fortryde (kan slettes senere):

```fish
cd ~/docker/pihole
tar czf ~/pihole-backup-(date +%F).tar.gz compose.yaml .env etc-pihole
```

Fjern containeren, mappen og imaget:

```fish
cd ~/docker/pihole
docker compose down
cd ~/docker
rm -rf ~/docker/pihole
docker image rm pihole/pihole:latest
```

`etc-pihole` ejes af `simon`, så `rm -rf` virker uden sudo. Får jeg "Permission denied", så brug `sudo rm -rf ~/docker/pihole`.

### 2.4 Giv port 53 tilbage til systemd-resolved

Fjern filen, der slog stub listeneren fra, og sæt `/etc/resolv.conf` tilbage til Ubuntus standard:

```fish
sudo rm /etc/systemd/resolved.conf.d/pihole.conf
sudo ln -sf ../run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
sudo systemctl restart systemd-resolved
```

Tjek:

```fish
sudo ss -lntup | grep ':53 '   # skal nu vise 127.0.0.53 (systemd-resolved), ikke docker-proxy
grep nameserver /etc/resolv.conf   # skal vise 127.0.0.53
ping -c 1 google.com
```

### 2.5 Ryd op

```fish
sed -i '/etc-pihole/d' ~/docker/.gitignore
```

- **Uptime Kuma:** slet monitorerne *Pi-hole web*, *Pi-hole DNS* og containeren `pihole`, hvis jeg har lavet dem ([[18 - Uptime Kuma]]).
- Port **8080** og **53** er nu ledige.

### 2.6 Bekræft at alt er væk

```fish
docker ps -a | grep pihole              # intet
curl -s -o /dev/null -w '%{http_code}\n' localhost:8080   # 000 = intet svarer
dig @192.168.0.171 example.com +time=2 +tries=1   # skal time ud / blive afvist
```

Kør `/server-opsaetning` bagefter, så [[homeserver]] også viser, at Pi-hole er væk.

---

## 3. Nextcloud

Bruger det officielle `nextcloud`-image sammen med MariaDB (database) og Redis (cache). *Nextcloud AIO* er et alternativ, men det forventer et offentligt domæne med HTTPS, så den almindelige opsætning passer bedre til en server, der kun er tilgængelig via Tailscale.

### 3.1 .env

```fish
mkdir -p ~/docker/nextcloud && cd ~/docker/nextcloud
micro .env
```

```env
MYSQL_ROOT_PASSWORD=<langt-tilfældigt-password>
MYSQL_PASSWORD=<andet-langt-tilfældigt-password>
```

### 3.2 compose.yaml

```fish
micro compose.yaml
```

```yaml
services:
  db:
    image: mariadb:11.4
    container_name: nextcloud-db
    restart: unless-stopped
    command: --transaction-isolation=READ-COMMITTED
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
      MYSQL_DATABASE: nextcloud
      MYSQL_USER: nextcloud
    volumes:
      - ./db:/var/lib/mysql

  redis:
    image: redis:alpine
    container_name: nextcloud-redis
    restart: unless-stopped

  app:
    image: nextcloud:stable-apache
    container_name: nextcloud
    restart: unless-stopped
    depends_on:
      - db
      - redis
    ports:
      - "8081:80"
    environment:
      MYSQL_HOST: db
      MYSQL_DATABASE: nextcloud
      MYSQL_USER: nextcloud
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
      REDIS_HOST: redis
      NEXTCLOUD_TRUSTED_DOMAINS: homeserver 192.168.0.171
      PHP_UPLOAD_LIMIT: 10G
    volumes:
      - ./nextcloud:/var/www/html

  cron:
    image: nextcloud:stable-apache
    container_name: nextcloud-cron
    restart: unless-stopped
    entrypoint: /cron.sh
    depends_on:
      - db
      - redis
    volumes:
      - ./nextcloud:/var/www/html
```

```fish
docker compose up -d
docker compose logs -f app
```

### 3.3 Første login

1. Åbn `http://homeserver:8081`.
2. Opret admin-bruger. Database-felterne er allerede udfyldt fra `.env`.
3. Spring de anbefalede apps over i første omgang (kan tilføjes senere).
4. **Administration settings** → **Basic settings** → **Background jobs** → vælg **Cron** (det er `cron`-containeren, der kører dem).

Tjek opsætningen for advarsler: **Administration settings** → **Overview**. Ret de fleste med `occ`:

```fish
# alias til Nextclouds kommandolinjeværktøj
alias occ 'docker exec -u www-data -it nextcloud php occ'

occ maintenance:repair --include-expensive
occ db:add-missing-indices
occ config:system:set default_phone_region --value="DK"
occ config:system:set maintenance_window_start --type=integer --value=1
```

(Gem aliasset permanent med `funcsave occ`, hvis jeg vil beholde det.)

### 3.4 Klienter

- **Primær PC (CachyOS):** `sudo pacman -S nextcloud-client` → server: `http://homeserver:8081`.
- **Telefon:** Nextcloud-appen. Kalender og kontakter synkroniseres med **DAVx⁵** (Android).

> [!tip] HTTPS med Tailscale Serve
> Appen og nogle klienter brokker sig over `http://`. Med Tailscale Serve får jeg et gyldigt certifikat (kræver, at **HTTPS Certificates** er slået til under **DNS** i Tailscale admin console):
> ```fish
> sudo tailscale serve --bg --https=8443 http://localhost:8081
> occ config:system:set trusted_domains 2 --value="homeserver.<tailnet>.ts.net"
> occ config:system:set overwriteprotocol --value="https"
> occ config:system:set trusted_proxies 0 --value="127.0.0.1"
> ```
> Adressen bliver så `https://homeserver.<tailnet>.ts.net:8443`. Samme trick virker for Immich (`--https=2284 http://localhost:2283`).

### 3.5 Opdatering

```fish
cd ~/docker/nextcloud
docker compose pull && docker compose up -d
docker compose logs -f app     # opgraderingen kører automatisk ved start
```

> [!warning] Spring aldrig en hovedversion over
> Nextcloud kan kun opgradere én hovedversion ad gangen (fx 31 → 32 → 33). `stable`-tagget flytter én version ad gangen, så det går fint, så længe jeg opdaterer jævnligt – mindst hver anden-tredje måned.

---

## Tjekliste

- [x] Immich kører, admin oprettet, telefonen tager backup
- [ ] Pi-hole fjernet: routerens DNS sat tilbage til automatisk (2.1)
- [ ] Tailscale-DNS ryddet op, hvis den var sat op (2.2)
- [ ] Container, mappe og image slettet (2.3)
- [ ] systemd-resolved har port 53 igen, `ping google.com` virker (2.4)
- [ ] `.gitignore` og Uptime Kuma ryddet op (2.5)
- [ ] Nextcloud kører, background jobs sat til Cron, ingen advarsler i Overview
- [ ] Nextcloud-klient på primær PC og telefon
- [ ] Hele `~/docker` (billeder, filer og databaser) med i backup (se [[14 - Næste skridt]])

---

Næste: [[11 - Claude Code]] →
