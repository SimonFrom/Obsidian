---
tags: [server, linux, homelab, docker, cloudflare, netværk]
oprettet: 2026-12-08
---

# 19 – Cloudflare Tunnel

← [[00 - Oversigt]] | Docker: [[09 - Docker]] | Fejlfinding: [[15 - Fejlfinding]]

**Cloudflare Tunnel** gør udvalgte tjenester på serveren tilgængelige på internettet, fx `app.simonsserver.app`, med HTTPS. Der åbnes **ingen porte i routeren**: containeren `cloudflared` ringer selv ud til Cloudflare og holder forbindelsen åben. Foran det hele står **Cloudflare Access**, så kun mig og familien kan komme ind.

```
Familie / mig (browser)
      │  https://app.simonsserver.app
      ▼
Cloudflare ── Access: login med e-mail-kode ── kun godkendte e-mails
      │
      ▼  (forbindelse, som serveren selv har åbnet udad)
cloudflared (container) ── Docker-netværket "web" ──► app, nextcloud, whoami …
```

| | Tailscale ([[08 - Tailscale]]) | Cloudflare Tunnel |
|---|---|---|
| Til | Mig: SSH, Cockpit, Immich, administration | Webapps, som familien og andre skal kunne åbne uden at installere noget |
| Kræver | Tailscale-app på enheden | Kun en browser |
| Bliver | ✅ uændret | Nyt |

> [!important] Det kommer IKKE gennem tunnelen
> SSH, Cockpit, Uptime Kumas admin og Immich bliver på Tailscale. En tjeneste kommer kun ud på internettet, når jeg selv tilføjer et hostname til den i trin 6.

**Beslutninger:**
- Tunnelen styres fra Cloudflares dashboard med et token (ingen config-filer på serveren)
- `cloudflared` kører i Docker i `~/docker/cloudflared`, som de andre tjenester
- Alt på `*.simonsserver.app` er som standard bag Access (mig + familie). En app skal åbnes **bevidst**, hvis den skal være offentlig (fx et projekt til en jobansøgning)
- Til start: diverse hjemmelavede webapps og projekter. Nextcloud kommer senere

---

## 1. Køb et domæne

> [!success] Valgt: `simonsserver.app`
> `.app` er på browsernes HSTS-preload-liste, så alt på domænet **skal** køre over HTTPS. Det klarer Cloudflare af sig selv. `http://`-adresser til domænet virker aldrig, heller ikke til test.

Der er to muligheder:

| | A: Cloudflare Registrar (anbefalet) | B: .dk hos en dansk forhandler |
|---|---|---|
| Endelser | `.com`, `.dev`, `.net`, `.org`, `.app`, … (ikke `.dk`) | `.dk` |
| Pris | Kostpris, typisk 70–150 kr./år, uden mark-up ved fornyelse | Varierer, typisk 50–100 kr./år |
| Ekstra arbejde | Ingen: domænet ligger på Cloudflare fra start | Skift nameservers til Cloudflare (trin 2.2) |

**A:** Lav først Cloudflare-kontoen (trin 2.1) → **Domain Registration** → **Register Domains** → søg og køb. Spring derefter trin 2.2 over (DNSSEC i 2.3 slås til med ét klik, uden DS-post).

**B:** Køb `.dk` hos fx Simply.com, Gigahost eller One.com. Ved `.dk` bliver jeg selv registrant hos Punktum dk og skal bekræfte med MitID.

> [!tip] Navnet
> Vælg noget kort, jeg gerne vil vise frem (fx mit navn), da projekter til jobansøgninger også kan komme til at ligge her.

## 2. Cloudflare-konto og domæne

### 2.1 Konto

1. Opret en konto på `dash.cloudflare.com`, og slå **2FA** til med det samme (*My Profile* → *Authentication*)

### 2.2 Tilføj domænet (kun ved B)

1. **Add a domain** → skriv domænet → plan: **Free**
2. Cloudflare scanner eksisterende DNS-poster. Et helt nyt domæne har ingen, og det er fint
3. Cloudflare viser to nameservers, fx `xxx.ns.cloudflare.com` og `yyy.ns.cloudflare.com`
4. Hos forhandleren (eller i Punktum dk's selvbetjening): skift domænets nameservers til de to fra Cloudflare
5. Vent til domænet står som **Active** i Cloudflare (minutter til et par timer, max 24 timer). Cloudflare sender en mail

### 2.3 Grundindstillinger for domænet

| Hvor | Indstilling |
|---|---|
| **SSL/TLS** → *Edge Certificates* | **Always Use HTTPS**: til · **Minimum TLS Version**: 1.2 |
| **DNS** → *Settings* | **DNSSEC**: Enable. Ved B: læg den viste DS-post hos forhandleren/Punktum dk. Ved A sker det af sig selv |

## 3. Zero Trust (Access og Tunnels)

Tunneler og Access ligger i **Zero Trust**-delen af dashboardet.

1. Dashboardet → **Zero Trust**
2. Vælg et **team name**, fx `simon-homelab`. Login-siden bliver `simon-homelab.cloudflareaccess.com`
3. Plan: **Free** (op til 50 brugere). Cloudflare kan bede om et betalingskort, selvom planen er gratis

### 3.1 Login-metode

**Settings** → **Authentication** → **Login methods**: **One-time PIN** er slået til som standard. Familien skriver deres e-mail og får en kode. Det kræver ingen konto.

Valgfrit: tilføj **Google** som login-metode, så vi kan logge ind med Google-konto i stedet for at vente på en kode.

## 4. Access FØR tunnelen

Access sættes op **før** der kommer noget på internettet, så der aldrig er et øjeblik, hvor en app står åben.

### 4.1 Politik: hvem må komme ind

**Access** → **Policies** → **Add a policy**
- Name: `Mig og familie`
- Action: **Allow**
- Session duration: **1 month** (så familien ikke skal logge ind hele tiden)
- Include → **Emails**: min egen e-mail og familiens, én pr. linje

### 4.2 Fang-alt-app for hele domænet

**Access** → **Applications** → **Add an application** → **Self-hosted**
- Application name: `Alt på simonsserver.app`
- Public hostname: subdomain `*`, domain `simonsserver.app`
- Tilføj endnu et hostname uden subdomain (selve `simonsserver.app`)
- Policies: **Mig og familie**
- Gem

Nu er **alle** hostnames på domænet, også dem, der kommer i fremtiden, bag login. Glemmer jeg at beskytte en ny app, er den stadig beskyttet.

## 5. Tunnelen og `cloudflared`

### 5.1 Opret tunnelen

**Networks** → **Tunnels** → **Create a tunnel** → **Cloudflared**
- Name: `homeserver`
- Environment: **Docker**
- Kopiér **kun tokenet** fra kommandoen, der vises (den lange tekst efter `--token`). Trinet med *routes* (Public hostnames) springes over indtil videre

> [!danger] Tokenet er en adgangskode
> Med tokenet kan alle køre min tunnel. Det må aldrig i git eller i Obsidian. Lækker det: **Tunnels** → `homeserver` → **Refresh token**, og indsæt det nye i `.env`.

### 5.2 Fælles Docker-netværk

Apps, der skal gennem tunnelen, kommer på et fælles netværk `web`, så `cloudflared` kan nå dem på containernavnet (fx `http://whoami:80`). De behøver så ingen `ports:`, og de bliver derfor heller ikke åbne på LAN'et.

```fish
docker network create web
```

### 5.3 Compose-fil

```fish
mkdir -p ~/docker/cloudflared
cd ~/docker/cloudflared
micro .env
```

```bash
TUNNEL_TOKEN=eyJhIjoi...hele-tokenet...
```

```fish
chmod 600 .env
micro compose.yaml
```

```yaml
services:
  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared
    restart: unless-stopped
    command: tunnel --no-autoupdate --metrics 0.0.0.0:2000 run
    environment:
      - TUNNEL_TOKEN=${TUNNEL_TOKEN}
      - TZ=Europe/Copenhagen
    ports:
      - "127.0.0.1:2000:2000"     # /ready til Uptime Kuma, kun lokalt
    extra_hosts:
      - "host.docker.internal:host-gateway"   # apps der kører direkte på serveren
    networks:
      - web

networks:
  web:
    external: true
```

```fish
docker compose up -d
docker compose logs -f
```

Forventet: 4 linjer med `Registered tunnel connection` (forbindelser til to-tre Cloudflare-datacentre). `Ctrl+C` for at stoppe visningen af loggen.

Tjek:

```fish
curl -s localhost:2000/ready     # {"status":200,"readyConnections":4,...}
```

I dashboardet står tunnelen nu som **HEALTHY**.

`.env` er allerede udelukket af `~/docker/.gitignore`.

## 6. Første app: testsiden `whoami`

En lille container, der bare viser info om forespørgslen. God til at teste hele kæden.

```fish
mkdir -p ~/docker/whoami
cd ~/docker/whoami
micro compose.yaml
```

```yaml
services:
  whoami:
    image: traefik/whoami
    container_name: whoami
    restart: unless-stopped
    networks:
      - web

networks:
  web:
    external: true
```

```fish
docker compose up -d
```

Der skal laves **to** routes: én til `test` og én til selve domænet.

**Networks** → **Tunnels** → `homeserver` → **Published application routes** → **Add route**

| | Route 1 | Route 2 (selve domænet) |
|---|---|---|
| Subdomain | `test` | *(tom)* |
| Domain | `simonsserver.app` | `simonsserver.app` |
| Path | *(tom)* | *(tom)* |
| Service URL | `http://whoami:80` | `http://whoami:80` |
| Additional application settings | standard | standard |

> [!important] Service URL skal starte med `http://`
> Den nye formular har ingen separat vælger til typen. Typen skrives i URL'en. Brug **`http://`** og ikke `https://`: containerne taler almindelig HTTP inde på serveren, og med `https://` kommer der **502**. Trafikken mellem browser og Cloudflare er stadig HTTPS. Får feltet fejlen *Invalid service URL format*, selvom det ser rigtigt ud, så slet alt (Ctrl+A) og skriv det igen. Der sniger sig nemt et mellemrum ind foran.

> [!warning] Selve domænet SKAL have en route
> Uden route 2 har `simonsserver.app` ingen DNS-post. Efter Access-login kan browseren ende på selve domænet og give **`ERR_NAME_NOT_RESOLVED`** ("IP-adressen … blev ikke fundet"), selvom `test.` virker. Det skete første gang. Selve domænet er stadig bag login, fordi fang-alt-appen fra trin 4.2 dækker det.

Cloudflare opretter selv DNS-posterne (CNAME → tunnelen) for begge.

**Test** fra telefonen på mobildata (ikke wifi):
1. Åbn `https://test.simonsserver.app`
2. → Cloudflare Access-login. Skriv min e-mail, og indtast koden
3. → `whoami`-siden vises. Linjen `Cf-Connecting-Ip` viser telefonens IP
4. Åbn `https://simonsserver.app` → samme `whoami`-side (allerede logget ind)
5. Prøv i et privat vindue med en e-mail, der **ikke** er på listen → ingen kode / adgang nægtet ✅

> [!tip] Hvis telefonen siger "kan ikke finde IP-adressen"
> - **Se på adresselinjen:** står der `simonsserver.app` uden `test.`? Så mangler route 2, eller Chrome har autofuldført til en gammel adresse. Skriv hele adressen, tryk **Gå** på tastaturet og ikke på et forslag. Slet gamle forslag ved at holde fingeren på dem.
> - **Test uden login:** `https://test.simonsserver.app/cdn-cgi/trace` besvares af Cloudflare selv. Kommer der tekst, virker DNS for `test.`.
> - **Gammelt "findes ikke" i cachen:** Har jeg prøvet adressen, før routen fandtes, kan telefonen huske fejlen i op til 30 min. Slå flytilstand til og fra.
> - **Tjek fra serveren:** `dig +short test.simonsserver.app @1.1.1.1` skal give to Cloudflare-IP'er, og `curl -sI https://test.simonsserver.app` skal give `302` til `…cloudflareaccess.com`.

Når alt virker, kan testsiden fjernes: slet route 1 i tunnelen og kør `docker compose down` i `~/docker/whoami`. **Route 2 skal blive**: peg den på en forside eller en af mine apps (ret Service URL), før `whoami` stoppes. Ellers giver selve domænet 502.

## 7. Mine egne webapps

### 7.1 App i Docker (anbefalet)

Skabelon til et projekt i `~/docker/<app>/compose.yaml`:

```yaml
services:
  minapp:
    build: ./src                 # eller image: ghcr.io/simonfrom/minapp:latest
    container_name: minapp
    restart: unless-stopped
    env_file: .env
    networks:
      - web
    # ingen "ports:" – appen nås kun gennem tunnelen (og fra andre containere)

networks:
  web:
    external: true
```

Tilføj derefter et hostname i tunnelen: `minapp.simonsserver.app` → Service URL `http://minapp:<port appen lytter på inde i containeren>`.

> Lytter appen på `localhost` inde i containeren, kan cloudflared ikke nå den. Den skal lytte på `0.0.0.0` (fx ASP.NET: `ASPNETCORE_URLS=http://0.0.0.0:8080`, Node: `app.listen(3000, '0.0.0.0')`).

Skal jeg også kunne nå appen via Tailscale/LAN under udvikling, så tilføj `ports: ["127.0.0.1:8080:8080"]` og brug SSH-tunnel, eller udelad `127.0.0.1:` for hele LAN'et.

### 7.2 App der kører direkte på serveren (uden Docker)

Fx `dotnet run` eller `npm start` på port 5000:

- Route: Service URL `http://host.docker.internal:5000`
- Appen skal lytte på `0.0.0.0`, og UFW skal tillade trafik fra Docker-netværkene:

```fish
sudo ufw allow from 172.16.0.0/12 to any port 5000 proto tcp comment 'cloudflared → app'
```

### 7.3 En offentlig app (fx til jobansøgninger)

Skal en arbejdsgiver kunne åbne et projekt uden login:

**Access** → **Applications** → **Add an application** → **Self-hosted**
- Name: `<app> – offentlig` · Hostname: `<app>.simonsserver.app`
- **Add a policy**: Action **Bypass**, Include **Everyone**

Et konkret hostname vinder over fang-alt-appen `*`, så kun den app bliver offentlig. Appen er så direkte på internettet: kun appens egen sikkerhed beskytter den, så den bør ikke have adgang til noget privat.

## 8. Nextcloud (senere)

Når Nextcloud er sat op ([[10 - Immich, Pi-hole og Nextcloud]]):

1. Sæt Nextcloud-containeren på netværket `web` (ud over dens eget netværk med databasen)
2. Hostname: `cloud.simonsserver.app` → Service URL `http://nextcloud:80`
3. Fortæl Nextcloud, at den står bag en proxy med HTTPS. I compose under `environment`:

```yaml
      - NEXTCLOUD_TRUSTED_DOMAINS=cloud.simonsserver.app homeserver 192.168.0.171
      - OVERWRITEPROTOCOL=https
      - TRUSTED_PROXIES=172.16.0.0/12
```

> [!warning] To begrænsninger
> - **Sync-apps kan ikke logge ind gennem Access.** Nextcloud-appen på telefon og PC kan ikke vise Cloudflares login-side. Løsning: browseren bruger `cloud.simonsserver.app` (bag Access), og sync-apps bruger Tailscale-adressen (`http://homeserver:8081`). Familien uden Tailscale kan få en Bypass-app som i 7.3. Så **skal** Nextcloud have 2FA og brute force-beskyttelse slået til.
> - **Max 100 MB pr. forespørgsel** på Cloudflares gratis plan. Nextclouds web og apps deler store filer op i bidder, så det virker normalt, men andre apps kan få fejl `413`.

## 9. Overvågning og opdatering

### 9.1 Uptime Kuma

Ny monitor ([[18 - Uptime Kuma]]):
- Type: **HTTP(s) – Keyword**
- URL: `http://host.docker.internal:2000/ready` (kræver `extra_hosts` i Uptime Kumas compose, se guide 18), keyword: `"status":200`
- Navn: `Cloudflare Tunnel`

Plus en HTTP-monitor pr. vigtig app på dens **interne** adresse. Den offentlige adresse giver Access-login og ikke appen.

### 9.2 Ugentlig opdatering

`cloudflared` opdateres automatisk med `:latest`. Tilføj den til den automatiske opdatering i [[Server opdaterings strategi]]:

```fish
sudo micro /etc/server-update.conf     # AUTO_PROJECTS="uptime-kuma cloudflared"
```

Ved opdateringen afbrydes tunnelen i nogle sekunder.

### 9.3 Besked fra Cloudflare (valgfrit)

Zero Trust → **Notifications** → **Add** → **Tunnel Health Alert** → min e-mail. Så får jeg også besked, hvis hele serveren er nede (det er Cloudflare, der sender den, ikke serveren).

## 10. Sikkerhed – kort

- **Access er hoveddøren.** Brug kun Bypass (7.3) til apps, der er bygget til at være offentlige
- Familiens adgang styres ét sted: politikken `Mig og familie`. Fjern en e-mail → personen er ude, senest når sessionen udløber. Øjeblikkeligt: **Access** → **Users** → **Revoke**
- Ingen porte åbnes i routeren, og serverens IP vises ikke i DNS (kun en CNAME til `cfargotunnel.com`)
- Cloudflare dekrypterer trafikken i deres datacentre. Til almindelige webapps er det fint. Private billeder bliver i Immich på Tailscale
- **Security** → **WAF** på domænet: de gratis *managed rules* er slået til som standard

## Fejlfinding

| Fejl i browseren | Årsag | Løsning |
|---|---|---|
| **Error 1033** | Tunnelen er nede | `docker compose -f ~/docker/cloudflared/compose.yaml logs --tail 30`. Ugyldigt token? → ny token (trin 5.1) |
| **502 Bad Gateway** | cloudflared kan ikke nå appen | Service URL starter med `https://` i stedet for `http://`, forkert containernavn/port i routen, appen er ikke på netværket `web`, eller den lytter på `localhost` i stedet for `0.0.0.0`. Test fra netværket `web`: `docker run --rm --network web busybox wget -qO- http://minapp:8080` |
| `ERR_TOO_MANY_REDIRECTS` | Appen sender selv videre til HTTPS | Slå app'ens egen HTTPS-redirect fra, eller brug Service URL `https://…` + *No TLS Verify* under routens *Additional application settings* → *TLS* |
| Access-login sender tilbage til login | Cookies blokeret / forkert e-mail | Prøv et privat vindue. Tjek **Access** → **Logs** (Zero Trust) for afvist login og årsag |
| **413** ved upload | Over 100 MB | Del filen op, eller brug Tailscale-adressen |
| `ERR_NAME_NOT_RESOLVED` efter login | Selve domænet mangler en route | Tilføj route 2 fra trin 6 |
| Domænet virker slet ikke | Nameservers / DNS | `dig +short test.simonsserver.app` skal give Cloudflare-IP'er. Står domænet **Active** i Cloudflare? |

## Filer

| Sti | Indhold |
|---|---|
| `~/docker/cloudflared/compose.yaml` | cloudflared-containeren |
| `~/docker/cloudflared/.env` | `TUNNEL_TOKEN` (hemmelig, ikke i git) |
| `~/docker/<app>/compose.yaml` | Mine apps, på netværket `web` |
| Cloudflare-dashboardet | Hostnames, Access-politikker, DNS. Ingen lokal config |

## Tjekliste

- [ ] Domæne købt (A: Cloudflare Registrar / B: .dk + nameservers flyttet)
- [ ] Cloudflare-konto med 2FA, domænet står **Active**
- [ ] Always Use HTTPS, TLS 1.2 og DNSSEC
- [ ] Zero Trust: team name, Free plan, One-time PIN
- [ ] Access: politikken `Mig og familie` + fang-alt-appen `*.simonsserver.app` og selve domænet
- [ ] Tunnelen `homeserver` oprettet, token i `~/docker/cloudflared/.env` (chmod 600)
- [ ] `docker network create web`
- [ ] `cloudflared` kører, `/ready` svarer 200, tunnelen er HEALTHY
- [ ] Routes til `test.` og selve domænet (`http://whoami:80`)
- [ ] `test.simonsserver.app` og `simonsserver.app` testet: login virker, og en fremmed e-mail afvises
- [ ] Første egen webapp gennem tunnelen
- [ ] Uptime Kuma-monitor for tunnelen
- [ ] `cloudflared` tilføjet til `AUTO_PROJECTS`
- [ ] Tunnel Health Alert slået til
- [ ] Opdater [[homeserver]] (kør `/server-opsaetning`)
