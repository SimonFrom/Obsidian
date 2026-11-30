---
tags: [server, linux, homelab, docker, overvågning]
oprettet: 2026-11-30
---

# 18 – Uptime Kuma

← [[00 - Oversigt]] | Notifikationer: [[17 - Notifikationer (Discord)]] | Fejlfinding: [[15 - Fejlfinding]]

**Uptime Kuma** er et web-dashboard, der hele tiden tjekker, om mine tjenester svarer. Når en tjeneste går ned eller kommer op igen, sender den en besked til Discord. Samtidig gemmer den historik over oppetid og svartider.

```
Uptime Kuma (container) ──hvert 60. sek──► Immich, Nextcloud, Pi-hole, Cockpit, SSH, containere …
        │
        └── ned / oppe igen ──► Discord #alarm
```

> [!info] Hvad den kan, og hvad den ikke kan
> - ✅ Opdager, at en tjeneste **ikke svarer**, også selvom containeren kører (fx en hængt Nextcloud eller en database, der er gået ned bagved).
> - ✅ Viser et overblik og en historik: hvor tit og hvor længe har Immich været nede?
> - ❌ Kører **på samme server**. Går serveren ned, går Uptime Kuma også ned og kan ikke sige til. Det klarer healthchecks.io i [[17 - Notifikationer (Discord)#7. healthchecks.io – når serveren er HELT nede]].
> - ❌ Ser ikke diskplads, SMART eller "genstart påkrævet". Det klarer `daily-check` i [[17 - Notifikationer (Discord)#6. Dagligt tjek – ting der kræver handling]].

## 1. Begreber

| Begreb | Betyder |
|--------|---------|
| **Monitor** | Ét tjek, fx "svarer Immich på port 2283?" |
| **Heartbeat** | Ét enkelt resultat af et tjek (grøn = oppe, rød = nede) |
| **Interval** | Hvor tit tjekket køres (standard 60 sek.) |
| **Retries** | Hvor mange fejl i træk før monitoren regnes som nede. Forhindrer alarmer ved et enkelt hik |
| **Notification** | Hvor beskeden sendes hen (her: Discord) |
| **Maintenance** | Tidsrum hvor der ikke sendes alarmer, fx mens jeg opdaterer |
| **Status page** | Valgfri offentlig/delt side med status for udvalgte monitors |

## 2. Compose-fil

```bash
mkdir -p ~/docker/uptime-kuma && cd ~/docker/uptime-kuma
micro compose.yaml
```

```yaml
services:
  uptime-kuma:
    image: louislam/uptime-kuma:2
    container_name: uptime-kuma
    restart: unless-stopped
    ports:
      - "3001:3001"
    volumes:
      - ./data:/app/data
      # Giver læseadgang til Docker, så den kan tjekke, om containere kører
      - /var/run/docker.sock:/var/run/docker.sock:ro
    environment:
      - TZ=Europe/Copenhagen
    extra_hosts:
      # Så "host.docker.internal" peger på selve serveren inde fra containeren
      - "host.docker.internal:host-gateway"
```

| Linje | Hvorfor |
|-------|---------|
| `image: louislam/uptime-kuma:2` | Version 2. Låst til hovedversionen, så en `pull` ikke springer til en ny version med ændringer, der ikke virker med min opsætning |
| `restart: unless-stopped` | Starter selv efter genstart af serveren, medmindre jeg selv har stoppet den |
| `ports: "3001:3001"` | Web-UI'et. Docker går uden om UFW, se [[09 - Docker#Docker og firewall]] |
| `./data:/app/data` | Database, indstillinger og historik. **Det er den mappe, der skal tages backup af** |
| `docker.sock:ro` | Nødvendig for monitortypen *Docker Container*. Se advarslen nedenfor |
| `TZ` | Rigtige tidspunkter i UI og beskeder |
| `extra_hosts` | Inde i containeren kender den ikke navnet `homeserver`. `host.docker.internal` peger på serveren |

> [!warning] docker.sock
> Selv med `:ro` kan en container med adgang til `docker.sock` reelt styre hele serveren (Docker-API'et er ikke rigtig read-only). Det er normalt for Uptime Kuma på en hjemmeserver, men UI'et skal derfor beskyttes godt (stærkt password + 2FA, kun adgang via LAN/Tailscale). Vil jeg ikke have den risiko, fjerner jeg linjen og bruger `docker-watch` fra [[17 - Notifikationer (Discord)#5. Besked når en container stopper uventet]] i stedet.

**Start:**

```bash
sudo docker compose up -d
sudo docker compose logs -f     # Ctrl+C for at stoppe visningen
```

Vent på `Listening on 3001`, og åbn `http://homeserver:3001` på min primære PC (via Tailscale eller LAN).

## 3. Første opsætning

1. **Database:** vælg **SQLite**. Det er rigeligt til en hjemmeserver, og det er bare én fil i `./data`. MariaDB giver kun mening ved hundredvis af monitors.
2. **Admin-bruger:** brugernavn og et langt password (gem det i password manageren).
3. **Settings → General**
   - *Display Timezone* / *Server Timezone*: `Europe/Copenhagen`
   - *Primary Base URL*: `http://homeserver:3001` (bruges i links i Discord-beskederne)
4. **Settings → Security → Two Factor Authentication:** slå til.
5. **Settings → Monitor History:** behold historik i fx **90 dage**, så databasen ikke vokser uendeligt.

## 4. Discord som notifikation

1. **Settings → Notifications → Setup Notification**
2. Udfyld:

| Felt | Værdi |
|------|-------|
| Notification Type | **Discord** |
| Friendly Name | `Discord #alarm` |
| Discord Webhook URL | Samme URL som i `/etc/notify.env` (eller lav en ekstra webhook i Discord kun til Kuma) |
| Bot Display Name | `Uptime Kuma` |
| Prefix Custom Message | `<@MIT_DISCORD_ID>` – så jeg bliver nævnt og får push |
| Default enabled | ✅ – bliver slået til på alle nye monitors |
| Apply on all existing monitors | ✅ |

3. **Test** → der skal komme en besked i Discord → **Save**.

Der kommer en besked, når en monitor går **ned** 🔴, og igen når den er **oppe** 🟢.

## 5. Docker Host (til container-monitors)

**Settings → Docker Hosts → Setup Docker Host**

| Felt | Værdi |
|------|-------|
| Friendly Name | `homeserver` |
| Connection Type | **Socket** |
| Docker Daemon | `/var/run/docker.sock` |

Tryk **Test** → "Connected Successfully" → **Save**.

## 6. Mine monitors

### Fælles indstillinger

Bruges på alle monitors, medmindre andet står:

| Felt | Værdi | Hvorfor |
|------|-------|---------|
| Heartbeat Interval | `60` sek. | Tjek hvert minut |
| Retries | `2` | To fejl i træk tillades, så alarmen kommer efter ca. 2–3 min. Ingen alarm ved et enkelt hik |
| Heartbeat Retry Interval | `30` sek. | Tjekker hurtigere, når noget ser forkert ud |
| Resend Notification every X times | `0` | Kun én besked når den går ned (ikke hvert minut) |
| Request Timeout | `48` sek. (standard) | |

> [!tip] Adresser inde fra containeren
> Brug **`192.168.0.171`** (serverens LAN-IP) eller **`host.docker.internal`**. Navnet `homeserver` og `localhost` virker ikke inde i containeren. `localhost` er containeren selv.

### Grupper

Lav først grupper (**Add New Monitor → Monitor Type: Group**), så dashboardet er overskueligt:

- `Tjenester` – det jeg selv bruger
- `Containere` – kører containerne?
- `System` – SSH, Cockpit, internet

Vælg gruppen under *Monitor Group* på hver monitor.

### Tjenester

| Navn | Type | URL / host | Ekstra | Hvorfor sådan |
|------|------|------------|--------|---------------|
| Immich | HTTP(s) - Keyword | `http://192.168.0.171:2283/api/server/ping` | Keyword: `pong` | Immichs eget ping-endpoint. Svarer kun `pong`, når serveren rent faktisk virker |
| Nextcloud | HTTP(s) - Keyword | `http://192.168.0.171:8081/status.php` | Keyword: `"maintenance":false` | Fanger også, når Nextcloud hænger i *maintenance mode* efter en fejlet opdatering |
| Pi-hole web | HTTP(s) | `http://192.168.0.171:8080/admin/` | | Web-UI'et svarer |
| Pi-hole DNS | DNS | Hostname: `google.com` · Resolver: `192.168.0.171` · Port `53` · Record: `A` | | **Det vigtigste for Pi-hole:** svarer DNS? Går den ned, virker internettet ikke for hele huset |

> [!note] Kun tjenester der kører
> Immich, Pi-hole og Nextcloud er planlagt, men ikke sat op endnu (se [[homeserver]]). Opret monitors, når de kører, ellers står de bare røde.

### Containere

Type **Docker Container**, Docker Host: `homeserver`. *Container Name / ID* skal være præcis containernavnet (`sudo docker ps --format '{{.Names}}'`).

| Monitor | Container Name | Bemærkning |
|---------|----------------|------------|
| Immich server | `immich_server` | |
| Immich ML | `immich_machine_learning` | Ansigtsgenkendelse/søgning. Kan gå ned uden at Immich-UI'et gør |
| Immich database | `immich_postgres` | |
| Immich redis | `immich_redis` | |
| Pi-hole | `pihole` | |
| Nextcloud | `nextcloud` | |
| Nextcloud database | `nextcloud-db` | |
| Nextcloud redis | `nextcloud-redis` | |
| Nextcloud cron | `nextcloud-cron` | Baggrundsjobs. Går den ned, mærker jeg det først efter lang tid |

> HTTP-monitoren siger "Immich svarer ikke". Container-monitorerne siger **hvorfor**, fx at databasen er stoppet.

### System

| Navn | Type | Host / URL | Ekstra |
|------|------|------------|--------|
| SSH | TCP Port | `192.168.0.171` port `22` | |
| Cockpit | HTTP(s) | `https://192.168.0.171:9090` | ✅ *Ignore TLS/SSL errors* (selvsigneret certifikat) |
| Internet | Ping | `1.1.1.1` | Viser i historikken, om nedetid skyldtes internettet. *Notifications: slå fra* – virker internettet ikke, kan beskeden alligevel ikke komme frem |
| Router | Ping | `192.168.0.1` | Samme: historik, ingen notifikation |

## 7. Push-monitors (cron-jobs) – kun hvis jeg ikke bruger healthchecks.io

Type **Push** virker omvendt: Kuma venter på, at **scriptet** kalder en URL. Kommer kaldet ikke inden for *Heartbeat Interval*, er monitoren nede.

```cron
0 2 * * * $HOME/bin/git-autopull.sh && curl -fsS -m 10 -o /dev/null "http://localhost:3001/api/push/<token>?status=up&msg=OK"
```

Jeg bruger **healthchecks.io** til det i stedet ([[17 - Notifikationer (Discord)#Mine cron-jobs]]), fordi det kører uden for serveren og derfor også virker, når serveren selv er nede. Push-monitors er kun en reserve.

## 8. Vedligeholdelsesvinduer

Så jeg ikke får alarmer, når jeg selv genstarter ting.

**Maintenance → Schedule Maintenance**

| Navn | Strategi | Hvornår | Monitors |
|------|----------|---------|----------|
| Planlagt arbejde | *Manual* | Slås til/fra med en knap | Alle |
| Natlige opdateringer | *Recurring – Day of Week* | Fx søndag 04:00–04:30, hvis jeg senere laver automatisk `docker compose pull` | De berørte |

Husk at slå *Manual* fra igen bagefter.

## 9. Opdatering

```bash
cd ~/docker/uptime-kuma
sudo docker compose pull
sudo docker compose up -d
sudo docker image prune -f
```

Læs release notes først ved større spring: <https://github.com/louislam/uptime-kuma/releases>. Skift til en ny hovedversion (fx `:3`) kun bevidst, og tag backup først.

## 10. Backup

Alt ligger i `~/docker/uptime-kuma/data` (ejes af root). Stop containeren kort, så SQLite-filen ikke kopieres midt i en skrivning:

```bash
cd ~/docker/uptime-kuma
sudo docker compose stop
sudo tar czf ~/uptime-kuma-backup-$(date +%F).tar.gz data
sudo docker compose start
```

Mappen skal med i den rigtige backup (restic/Borg) fra [[14 - Næste skridt#1. Backup (vigtigst!)]].

**Gendannelse:** stop containeren, pak `data` ud samme sted, start igen.

## 11. Sikkerhed

- **Adgang:** port 3001 er åben for hele LAN'et (Docker går uden om UFW). Ingen porte i routeren → okay. Vil jeg stramme op: bind til Tailscale-IP'en (`"100.106.255.65:3001:3001"`) – men så starter containeren ikke, hvis Tailscale ikke er oppe, når Docker starter.
- **Pænere adresse med HTTPS via Tailscale:** `sudo tailscale serve --bg 3001` → `https://homeserver.<tailnet>.ts.net`
- **2FA** slået til (trin 3).
- **Ikke offentlig på internettet.** Vil jeg vise en status-side for andre, så kun selve status-siden og ikke admin-UI'et.

## Tjekliste

- [ ] `compose.yaml` med `docker.sock` og `TZ`
- [ ] Containeren kører, `http://homeserver:3001` åbner
- [ ] Admin-bruger + 2FA
- [ ] Tidszone og Primary Base URL sat
- [ ] Discord-notifikation testet
- [ ] Docker Host tilføjet
- [ ] Monitors for SSH og Cockpit
- [ ] Monitors for Immich, Pi-hole og Nextcloud (når de kører)
- [ ] Test: `sudo docker stop pihole` → besked i Discord efter ~2–3 min → `sudo docker start pihole` → "oppe"-besked
- [ ] `data`-mappen med i backup

## Fejlfinding

| Problem | Løsning |
|---------|---------|
| `http://homeserver:3001` åbner ikke | `sudo docker ps` – kører den? `sudo docker compose logs` i `~/docker/uptime-kuma` |
| Container starter ikke: `network ... not found` | Docker-netværket er væk (fx efter en Docker-opdatering): `sudo docker compose down && sudo docker compose up -d` |
| Alle monitors til `localhost` / `homeserver` er røde | Brug `192.168.0.171` eller `host.docker.internal`, se trin 6 |
| Docker Host: `connect EACCES /var/run/docker.sock` | Linjen med `docker.sock` mangler i compose-filen, eller containeren er ikke genstartet efter ændringen |
| Container-monitor: `container not found` | Forkert navn. Tjek med `sudo docker ps -a --format '{{.Names}}'` |
| Cockpit-monitor fejler med certifikatfejl | Slå *Ignore TLS/SSL errors* til |
| DNS-monitor fejler, men Pi-hole virker | Tjek *Resolver Server* = `192.168.0.171` og port `53`. Tjek `dig @192.168.0.171 google.com` på serveren |
| For mange alarmer ved små hik | Sæt *Retries* op (fx `3`), eller forlæng *Heartbeat Interval* |
| Ingen beskeder i Discord | **Settings → Notifications → Test**. Er notifikationen slået til på monitoren (nederst i redigeringen)? |
| Databasen fylder meget | Sænk *Monitor History* under Settings, og tryk *Shrink Database* |
