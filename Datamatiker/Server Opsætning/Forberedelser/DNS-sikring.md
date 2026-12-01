---
tags: [server, homelab, forberedelse, dns, pihole]
oprettet: 2026-12-01
status: droppet
---

# DNS-sikring

> [!warning] Droppet 2026-12-01
> Jeg har valgt Pi-hole fra, så planen er ikke længere aktuel. Pi-hole fjernes efter [[10 - Immich, Pi-hole og Nextcloud#2. Pi-hole – fjernes igen]]. Noten gemmes, hvis jeg senere vil have Pi-hole igen.

← [[Forberedelser - Oversigt]] | Pi-hole-guiden: [[10 - Immich, Pi-hole og Nextcloud#2. Pi-hole]] | Server: [[homeserver]]

## Problemet

Når routeren deler `192.168.0.171` (Pi-hole) ud som DNS-server, slår **alle** enheder hjemme navne op via serveren. Går serveren ned (strømsvigt, kerneopdatering kl. 04:00, Docker-fejl, en dårlig `pihole:latest`-opdatering), virker "internettet" ikke for nogen – selvom forbindelsen er fin.

Guiden siger med vilje "ingen sekundær DNS", fordi en offentlig DNS som `8.8.8.8` får enhederne til at gå uden om Pi-hole. Løsningen er derfor ikke en offentlig reserve, men **flere lag**:

| Lag | Hvad | Beskytter mod | Pris | Sværhed |
|---|---|---|---|---|
| 0 | Gør serveren selv uafhængig af Pi-hole + nødplan | Løkker ved opstart, panik når det går galt | Gratis | Let |
| 1 | Overvågning og besked | At jeg ikke opdager det | Gratis | Let |
| 2 | Pi-hole nr. 2 på en anden enhed + automatisk synkronisering | At serveren er nede | ~300–500 kr (Raspberry Pi) | Middel |
| 3 | Fælles virtuel IP med keepalived (valgfrit) | Langsomme opslag mens den ene er nede | Gratis | Svær |
| – | Tailscale-enheder (telefon, laptop) | Samme som 2, uden for hjemmet | Gratis | Let |

Anbefaling: **lag 0 og 1 med det samme** (når Pi-hole tages i brug i routeren), **lag 2 inden for kort tid**. Lag 3 kun hvis lag 2 viser sig ikke at være godt nok.

---

## Lag 0 – Serveren må ikke afhænge af sin egen Pi-hole

### 0.1 Fast DNS på serveren

Lige nu får serveren DNS fra routeren via DHCP (`resolvectl dns` viser `192.168.0.1` + to Cloudflare IPv6-adresser). Når routeren skifter til Pi-hole, spørger serveren **sig selv**. Det giver problemer ved opstart: Docker, Tailscale, `apt` og cron-jobs skal bruge DNS, før Pi-hole-containeren kører.

Netværket styres af netplan + systemd-networkd (`/etc/netplan/00-installer-config.yaml`). Planen er at ignorere DNS fra DHCP og bruge Quad9 direkte:

```fish
sudo cp /etc/netplan/00-installer-config.yaml ~/00-installer-config.yaml.bak
sudo micro /etc/netplan/00-installer-config.yaml
```

Tilføj under `enp1s0` (ret ikke resten af filen):

```yaml
      dhcp4-overrides:
        use-dns: false
      dhcp6-overrides:
        use-dns: false
      nameservers:
        addresses: [9.9.9.9, 149.112.112.112]
```

```fish
sudo netplan try        # ruller selv tilbage efter 120 s, hvis forbindelsen ryger
resolvectl dns enp1s0   # skal vise 9.9.9.9 149.112.112.112
ping -c 1 google.com
```

> [!note] Serveren får ingen reklameblokering selv
> Det er med vilje. Serveren skal kunne starte og opdatere sig selv, også når Pi-hole er nede.

### 0.2 Fast version af Pi-hole

`pihole/pihole:latest` kan ændre sig ved en `docker compose pull`. Lås til en bestemt version i `~/docker/pihole/compose.yaml`, fx `pihole/pihole:2026.11.0` (find det aktuelle tag på Docker Hub), og opdatér bevidst.

### 0.3 IPv6 – den skjulte bagdør

Routeren deler også IPv6-DNS ud (`2606:4700:4700::1111/1001` = Cloudflare). Enheder med IPv6 kan derfor gå **uden om** Pi-hole – og omvendt fortsætter de med at virke, når Pi-hole er nede. Det skal besluttes bevidst:

- **Mest blokering:** slå IPv6-DNS (RDNSS/DHCPv6-DNS) fra i routeren, eller sæt den til Pi-holes IPv6-adresse.
- **Mest robusthed:** lad den stå. Så er Cloudflare reelt en reserve, men reklamer slipper igennem på IPv6.

Tjek først i routeren, hvad der er muligt.

### 0.4 Kort DHCP-lease

Sæt DHCP-lease-tiden i routeren til fx **2–4 timer** (i stedet for 24 t eller mere). Så når en nødændring af DNS i routeren hurtigt ud til alle enheder.

### 0.5 Nødplan (print/gem på telefonen)

Hvis internettet er "nede" hjemme, men routeren lyser normalt:

1. Test: `nslookup google.com 9.9.9.9` virker, men `nslookup google.com` gør ikke → det er DNS.
2. Log ind på routeren (`http://192.168.0.1`) → DHCP/LAN → sæt DNS tilbage til **automatisk** (eller `9.9.9.9`).
3. På enheder: slå Wi-Fi fra/til, så de får den nye DNS.
4. Tailscale: admin console → DNS → slå **Override local DNS** fra.
5. Find årsagen på serveren: `docker ps`, `docker logs pihole`, [[15 - Fejlfinding]].
6. Sæt DNS tilbage til Pi-hole, når den kører igen.

Når lag 2 er sat op, er nødplanen kun nødvendig, hvis **begge** Pi-holes er nede.

---

## Lag 1 – Opdag det hurtigt

| Hvad | Hvordan | Guide |
|---|---|---|
| Pi-hole svarer ikke | Uptime Kuma-monitor af typen **DNS**: resolver `192.168.0.171`, slå `google.com` op, interval 60 s | [[18 - Uptime Kuma#6. Mine monitors]] |
| Container stopper | `docker-watch` → Discord | [[17 - Notifikationer (Discord)#5. Besked når en container stopper uventet]] |
| Hele serveren er nede | healthchecks.io-heartbeat (Uptime Kuma kører jo på samme server og kan ikke selv sige til) | [[17 - Notifikationer (Discord)#7. healthchecks.io – når serveren er HELT nede]] |
| Pi-hole nr. 2 (lag 2) | Endnu en DNS-monitor i Uptime Kuma mod den anden IP | |

---

## Lag 2 – To Pi-holes

### Idé

En Pi-hole mere på en **anden fysisk enhed**. Routeren deler **begge** IP'er ud som DNS. Enhederne bruger den, der svarer; er den ene nede, bruger de den anden. Begge blokerer, så der er ingen "smuthul" som med `8.8.8.8`.

Indstillingerne (blokeringslister, allow/deny, lokale DNS-navne) synkroniseres automatisk fra serveren (primær) til nr. 2 med **nebula-sync**, så jeg kun retter ét sted.

```
            Router (DHCP: DNS = .171 og .172)
               /                    \
   homeserver 192.168.0.171     pi-dns 192.168.0.172
   Pi-hole (primær)  ───nebula-sync──►  Pi-hole (kopi)
```

### Hardware – vælg én

| Mulighed | Fordele | Ulemper |
|---|---|---|
| **Raspberry Pi Zero 2 W / Pi 3 / Pi 4** (anbefalet) | Billig, lille, bruger 1–3 W, uafhængig af serveren | Skal købes (~300–500 kr inkl. strømforsyning og SD-kort) |
| Gammel PC/laptop jeg har liggende | Gratis | Bruger mere strøm, larmer |
| lenovo-cachyos (min laptop) | Gratis | Er ikke altid tændt eller hjemme – **dårlig idé** |
| Pi-hole i routeren (OpenWrt) | Ingen ekstra boks | Kun hvis routeren kan køre OpenWrt |

Kabel er bedre end Wi-Fi til en DNS-server. Gerne på en anden stikkontakt/UPS end serveren.

### Plan

1. **Installér** Raspberry Pi OS Lite (64-bit) med Raspberry Pi Imager. Sæt hostname `pi-dns`, bruger `simon`, SSH-nøgle fra min PC.
2. **Fast IP:** reservér `192.168.0.172` til Pi'en i routerens DHCP.
3. **Grundopsætning** som på serveren: opdateringer, unattended-upgrades, ufw, fish, Tailscale ([[05 - Grundopsætning og sikkerhed]], [[08 - Tailscale]]).
4. **Docker + Pi-hole** med samme `compose.yaml` som på serveren ([[10 - Immich, Pi-hole og Nextcloud#2.2 compose.yaml]]). Brug samme versionstag. Husk at frigøre port 53 (afsnit 2.1). Pi'en skal også have fast DNS (lag 0.1).
5. **nebula-sync** på serveren i `~/docker/nebula-sync/compose.yaml`:

   ```yaml
   services:
     nebula-sync:
       image: ghcr.io/lovelaze/nebula-sync:latest   # lås til en version
       container_name: nebula-sync
       restart: unless-stopped
       environment:
         PRIMARY: http://192.168.0.171:8080|${PRIMARY_PASSWORD}
         REPLICAS: http://192.168.0.172:8080|${REPLICA_PASSWORD}
         FULL_SYNC: "true"
         RUN_GRAVITY: "true"
         CRON: "0 * * * *"     # hver time
         TZ: Europe/Copenhagen
   ```

   Passwords i `~/docker/nebula-sync/.env` (er allerede udelukket i `~/docker/.gitignore`). Tjek nebula-syncs README for den aktuelle syntaks, før jeg går i gang – den kan have ændret sig.
6. **Test synkroniseringen:** tilføj et domæne til deny-listen på serveren → kør `docker compose logs nebula-sync` → tjek at det dukker op på `http://192.168.0.172:8080/admin`.
7. **Router:** DHCP → DNS 1 = `192.168.0.171`, DNS 2 = `192.168.0.172`.
8. **Tailscale:** tilføj Pi'ens Tailscale-IP som ekstra nameserver ved siden af serverens.
9. **Uptime Kuma:** DNS-monitor mod `192.168.0.172`.
10. **Test failover:** `docker stop pihole` på serveren → kan telefon og PC stadig åbne sider? → `docker start pihole`.

> [!note] Begge bliver brugt
> Enhederne vælger ikke altid DNS 1 først – mange skifter frit mellem dem. Det er fint, fordi begge blokerer det samme. Statistikken i Pi-hole bliver bare delt over to dashboards.

---

## Lag 3 – Fælles virtuel IP (valgfrit)

Med to DNS-servere i routeren kan nogle enheder vente et par sekunder, før de prøver den anden, når den første er nede. **keepalived** (VRRP) giver begge Pi-holes én fælles IP, fx `192.168.0.53`, som automatisk flytter til den, der virker. Routeren deler kun `192.168.0.53` ud.

Skitse af `/etc/keepalived/keepalived.conf` på serveren (Pi'en får `state BACKUP`, `priority 100` og serverens IP som peer):

```
global_defs {
  enable_script_security
  script_user root
}

vrrp_script chk_pihole {
  script "/usr/bin/dig +short +time=1 +tries=1 @127.0.0.1 pi.hole"
  interval 5
  fall 2
  rise 2
}

vrrp_instance PIHOLE {
  state MASTER
  interface enp1s0
  virtual_router_id 53
  priority 150
  advert_int 1
  unicast_peer { 192.168.0.172 }
  authentication {
    auth_type PASS
    auth_pass <8 tegn – skal stå i .env/hemmeligt, ikke her>
  }
  virtual_ipaddress { 192.168.0.53/24 }
  track_script { chk_pihole }
}
```

Først når lag 2 har kørt stabilt et stykke tid. Kræver at `192.168.0.53` er reserveret/uden for routerens DHCP-område.

---

## Det skal jeg finde ud af først

- [ ] Hvilken router har jeg, og kan den dele **to** DNS-servere ud via DHCP?
- [ ] Deler routeren IPv6-DNS ud, og kan det slås fra/ændres?
- [ ] Hvad er routerens DHCP-område (så `.172` og evt. `.53` ligger uden for)?
- [ ] Hardware til Pi-hole nr. 2: købe en Raspberry Pi, eller har jeg noget liggende?
- [ ] Skal serveren og Pi'en på en UPS?

## Tjekliste

**Lag 0 – før Pi-hole tages i brug i routeren**
- [ ] Fast DNS på serveren (netplan `use-dns: false` + Quad9)
- [ ] Pi-hole låst til en fast version
- [ ] Besluttet hvad der skal ske med IPv6-DNS
- [ ] DHCP-lease sat til 2–4 timer
- [ ] Nødplan gemt på telefonen

**Lag 1**
- [ ] Uptime Kuma DNS-monitor mod `192.168.0.171`
- [ ] docker-watch og healthchecks.io sat op ([[17 - Notifikationer (Discord)]])

**Lag 2**
- [ ] Hardware anskaffet, Raspberry Pi OS installeret, fast IP `192.168.0.172`
- [ ] Pi-hole kører på Pi'en
- [ ] nebula-sync kører og er testet
- [ ] Routeren deler begge DNS-servere ud
- [ ] Tailscale har begge nameservere
- [ ] Failover testet med `docker stop pihole`

**Lag 3 (valgfrit)**
- [ ] keepalived på begge, virtuel IP `192.168.0.53`, routeren peger kun på den
