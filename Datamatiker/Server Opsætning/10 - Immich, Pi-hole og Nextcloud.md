---
tags: [server, linux, homelab, docker, immich, pihole, nextcloud]
---

# 10 – Immich, Pi-hole og Nextcloud

← [[09 - Docker]] | Næste: [[11 - Claude Code]] →

Tre tjenester, der kører i Docker, hver i sin egen mappe under `~/docker` (se [[09 - Docker#6. Mappestruktur til tjenester]]):

| Tjeneste | Hvad | Adresse |
|----------|------|---------|
| **Immich** | Billedbackup fra telefonen (Google Photos-alternativ) | `http://homeserver:2283` |
| **Pi-hole** | Reklame- og tracker-blokering for hele netværket (DNS) | `http://homeserver:8080/admin` |
| **Nextcloud** | Filer, kalender og kontakter (Google Drive-alternativ) | `http://homeserver:8081` |

> [!note] Portoversigt
> Hold styr på, hvilke porte der er i brug, så to tjenester ikke tager den samme:
> `53` Pi-hole DNS · `2283` Immich · `3001` Uptime Kuma · `8080` Pi-hole web · `8081` Nextcloud

## 0. Forberedelse

Passwords og data-mapper må ikke ende i git:

```fish
cd ~/docker
printf '%s\n' .env '*/data/' '*/db/' '*/library/' '*/postgres/' '*/etc-pihole/' '*/nextcloud/' >> .gitignore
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

## 2. Pi-hole

Pi-hole er en DNS-server, der blokerer reklame- og tracking-domæner for alle enheder, der bruger den.

### 2.1 Frigør port 53

Ubuntu kører `systemd-resolved`, som allerede bruger port 53. Slå den lokale "stub listener" fra, så Pi-hole kan få porten:

```fish
sudo mkdir -p /etc/systemd/resolved.conf.d
printf '%s\n' '[Resolve]' 'DNSStubListener=no' | sudo tee /etc/systemd/resolved.conf.d/pihole.conf > /dev/null
sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
sudo systemctl restart systemd-resolved
```

Tjek at porten er fri, og at serveren stadig kan slå navne op:

```fish
sudo ss -lntup | grep ':53 '   # skal ikke vise noget
ping -c 1 google.com
```

### 2.2 compose.yaml

```fish
mkdir -p ~/docker/pihole && cd ~/docker/pihole
micro .env
```

```env
PIHOLE_PASSWORD=<password-til-web-ui>
```

```fish
micro compose.yaml
```

```yaml
services:
  pihole:
    image: pihole/pihole:latest
    container_name: pihole
    restart: unless-stopped
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "8080:80/tcp"          # web-UI
    environment:
      TZ: Europe/Copenhagen
      FTLCONF_webserver_api_password: ${PIHOLE_PASSWORD}
      FTLCONF_dns_listeningMode: all     # svar på forespørgsler fra LAN og Tailscale
      FTLCONF_dns_upstreams: 9.9.9.9;149.112.112.112   # Quad9
    volumes:
      - ./etc-pihole:/etc/pihole
```

```fish
docker compose up -d
docker compose logs -f
```

Test fra min primære PC:

```fish
dig @homeserver example.com       # skal give et svar
dig @homeserver doubleclick.net   # skal give 0.0.0.0 (blokeret)
```

### 2.3 Log ind på web-UI'et

|                |                                                                          |
| -------------- | ------------------------------------------------------------------------ |
| **Adresse**    | `http://homeserver:8080/admin` (eller `http://192.168.0.171:8080/admin`) |
| **Brugernavn** | Intet – Pi-hole har kun et password-felt                                 |
| **Password**   | Værdien af `PIHOLE_PASSWORD` i `~/docker/pihole/.env`                    |

Glemt passwordet? Slå det op på serveren:

```fish
grep PIHOLE_PASSWORD ~/docker/pihole/.env
```

> [!warning] Passwordet virker ikke?
> - Hvis `PIHOLE_PASSWORD` var tom, da containeren startede første gang, laver Pi-hole selv et tilfældigt password og skriver det i loggen: `docker compose logs pihole | grep -i password`
> - Har jeg ændret `.env` bagefter, skal containeren genskabes: `docker compose up -d --force-recreate`
> - Eller sæt bare et nyt: `docker exec -it pihole pihole setpassword`
> - Brug kun bogstaver og tal i passwordet (fx fra `openssl`-kommandoen i afsnit 0) – et `$` bliver tolket af Docker Compose og ødelægger det.

### 2.4 Brug Pi-hole på hjemmenetværket

I routerens indstillinger → **DHCP / LAN** → sæt **DNS-server** til `192.168.0.171`.

> [!warning] Ingen sekundær DNS
> Sæt **ikke** `8.8.8.8` eller lignende som sekundær DNS i routeren. Så bruger enhederne den i stedet og går uden om Pi-hole. Hvis serveren er nede, virker internettet ikke – så kan jeg midlertidigt sætte routerens DNS tilbage.

Enhederne får den nye DNS, når de forbinder igen (eller slå Wi-Fi fra/til).

### 2.5 Brug Pi-hole via Tailscale (også uden for hjemmet)

1. Tailscale admin console → **DNS** → **Nameservers** → **Add nameserver** → **Custom** → serverens Tailscale-IP (`tailscale ip -4`).
2. Slå **Override local DNS** til.
3. Selve serveren må ikke bruge sig selv via Tailscale (giver en løkke):
   ```fish
   sudo tailscale set --accept-dns=false
   ```

Nu får telefon og laptop reklameblokering, når Tailscale er slået til – også på mobildata.

### 2.6 Nyttigt

| Kommando | Hvad |
|----------|------|
| `docker exec -it pihole pihole setpassword` | Nyt password til web-UI |
| `docker exec -it pihole pihole -g` | Opdatér blokeringslister |
| `docker exec -it pihole pihole disable 5m` | Slå blokering fra i 5 min |

Flere blokeringslister: web-UI → **Lists**. Hvis en side ikke virker: **Query Log** → find domænet → **Allow**.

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

- [ ] Immich kører, admin oprettet, telefonen tager backup
- [ ] Port 53 frigjort, Pi-hole kører, `dig @homeserver` virker
- [ ] Router bruger Pi-hole som DNS
- [ ] Tailscale DNS peger på Pi-hole, `accept-dns=false` på serveren
- [ ] Nextcloud kører, background jobs sat til Cron, ingen advarsler i Overview
- [ ] Nextcloud-klient på primær PC og telefon
- [ ] Hele `~/docker` (billeder, filer og databaser) med i backup (se [[14 - Næste skridt]])

---

Næste: [[11 - Claude Code]] →
