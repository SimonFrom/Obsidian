---
tags: [server, homelab, docker, cloudflare, netværket]
oprettet: 2026-12-08
status: i gang
---

# Netværket – test-deploy på serveren

← [[Forberedelser - Oversigt]] | Tunnel: [[19 - Cloudflare Tunnel]] | Projekt: [[Mission statement]]

En **midlertidig** test af Netværket som "rigtig" app på `https://netvaerket.simonsserver.app`, bag Cloudflare Access (mig + familie). Den skal fjernes igen kort efter (se *Fjern det hele*).

| Beslutning | Valg |
|---|---|
| Kode | Egen klon på serveren: `~/apps/netvaerket`, branch `chore/server-test` (= main + Docker-filerne). Udviklingsklonen `~/Code/Netværket` (dev) røres ikke |
| Filer | `deploy/` i Netværket-repoet: `backend.Dockerfile`, `web.Dockerfile`, `nginx.conf`, `compose.yaml`, `.env.example` |
| Miljø | API i **Development**, så dev-konti seedes. Web-buildet er et almindeligt produktionsbuild, så knappen "Skift til Arrangør" vises ikke |
| Opdatering | Ingen automatik: `git pull` + `docker compose up -d --build` i hånden, hvis det overhovedet bliver nødvendigt |

## Hvad kører

```
Browser ──► Cloudflare Access ──► tunnel ──► netvaerket-web (nginx, netværket "web")
                                                ├─ /        → Expo web-build (statisk)
                                                └─ /api/... → api:8080 (ASP.NET, Development)
                                                                   └─► db (SQL Server 2022)
migrate (engangs-container): EF Core migrations bundle, kører før api starter
```

- Kun `netvaerket-web` er på netværket `web`. API og database er kun på projektets eget netværk, og ingen porte er åbne på serveren
- Frontenden bruger relative `/api`-adresser (`EXPO_PUBLIC_API_URL=/`), så der er ingen CORS
- Dev-konti: `dev.frivillig@netvaerket.dk` og `dev.arrangoer@netvaerket.dk`. Passwordet står i Netværkets `README.md` (afsnittet om Development)

> [!warning] Kun bag Access
> Development betyder kendte dev-passwords og OpenAPI. Appen må **aldrig** få en Bypass-politik (offentlig) i den her form.

## 1. Byg og start (allerede gjort 08-12-2026)

```fish
git clone -b main git@github.com:SimonFrom/Netv-rket.git ~/apps/netvaerket
cd ~/apps/netvaerket
git switch -c chore/server-test        # deploy/-filerne er committet her
cp deploy/.env.example deploy/.env      # tilfældigt SA-password + JWT-nøgle
chmod 600 deploy/.env
cd deploy
docker compose up -d --build            # første build tager ca. 10 min på serveren
```

Tjek:

```fish
docker compose -p netvaerket ps         # db healthy, api og web Up, migrate Exited (0)
docker logs netvaerket-migrate-1 | tail -1    # Done.
```

## 2. Route i tunnelen

**Networks** → **Tunnels** → `homeserver` → **Published application routes** → **Add route**

| Felt | Værdi |
|---|---|
| Subdomain | `netvaerket` |
| Domain | `simonsserver.app` |
| Path | *(tom)* |
| Service URL | `http://netvaerket-web:80` |

Access-appen `*.simonsserver.app` dækker den automatisk.

## 3. Test

1. Åbn `https://netvaerket.simonsserver.app` → Access-login → Netværkets login-side
2. Log ind som `dev.frivillig@netvaerket.dk` med dev-passwordet → frivillig-fanerne
3. Log ud, og log ind som `dev.arrangoer@netvaerket.dk` → arrangør-visningen
4. Opret og publicér et event som arrangør, log ind som frivillig igen, og vælg en hjælperrolle → notifikation hos arrangøren

Native-appen (Expo Go) kan ikke bruges: den kan ikke komme igennem Access-login.

## Opdatér til nyeste main (hvis nødvendigt)

```fish
cd ~/apps/netvaerket
git fetch && git merge origin/main
cd deploy && docker compose up -d --build
```

## Fjern det hele

```fish
cd ~/apps/netvaerket/deploy
docker compose down -v                  # stopper alt og sletter databasen
docker image rm netvaerket-api netvaerket-migrate netvaerket-web
docker builder prune -f                 # byggecachen (.NET SDK, bun, node_modules)
rm -rf ~/apps/netvaerket
```

I Cloudflare: slet routen `netvaerket.simonsserver.app` i tunnelen (DNS-posten forsvinder med den).

Skal `deploy/`-filerne gemmes til senere, så push branchen `chore/server-test` til GitHub, før mappen slettes.

## Lærdomme

- `dotnet ef migrations bundle` kører `Program.cs` for at finde `AppDbContext`, og den kræver en `Jwt`-sektion. Byggetrinnet får derfor dummy-værdier som miljøvariabler (kun i det `RUN`, ikke i det færdige image)
- `appsettings.Development.json` er git-ignoreret, så en frisk klon har ingen Jwt/forbindelsesstreng. Alt sættes med miljøvariabler i `compose.yaml` (`Jwt__Key`, `ConnectionStrings__DefaultConnection`)
- `expo export --dev` **virker ikke**: alle route-chunks får den samme tomme hash, så filer med samme navn (10 × `_layout`, 10 × `index`) overskriver hinanden, og appen fejler med "Requiring unknown module …". Derfor bruges et produktionsbuild, og så forsvinder `__DEV__`-rolleskiftet
- Lige efter en genstart giver `/api` 502 i nogle sekunder, indtil API'en lytter
- Inde i nginx-containeren skal man teste med `127.0.0.1` og ikke `localhost`, fordi nginx kun lytter på IPv4
