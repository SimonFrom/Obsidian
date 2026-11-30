---
tags: [server, linux, homelab, overvågning, discord]
oprettet: 2026-11-30
---

# 17 – Notifikationer (Discord)

← [[00 - Oversigt]] | Fejlfinding: [[15 - Fejlfinding]]

Serveren sender en besked til en kanal på Discord, når der sker noget, jeg skal reagere på: genstart, nedbrud, en container der stopper uventet, fuld disk, osv. Kan laves når som helst efter [[09 - Docker]].

```
Serveren selv ──► notify ──► Discord-webhook ──► #homeserver på min telefon
   ├─ boot-notify     (opstart / nedlukning)
   ├─ docker-watch    (container dør, OOM, unhealthy)
   ├─ daily-check     (genstart påkrævet, disk, SMART, fejlede services)
   └─ Uptime Kuma     (er tjenesterne oppe?)

healthchecks.io (udefra) ──► Discord   (serveren er HELT nede / cron-job kørte ikke)
```

> [!important] Hvorfor også noget udefra?
> Hvis strømmen går, eller serveren fryser, kan den ikke selv sige til. Derfor pinger serveren **healthchecks.io** hvert 5. minut. Stopper pingene, sender healthchecks.io besked til Discord. Det er en *dead man's switch*.

## 1. Discord: server, kanal og webhook

1. Lav en privat Discord-server: **+** i venstre side → *Create My Own* → *For me and my friends*. Kald den fx `Homelab`.
2. Lav kanaler:
   - `#alarm` – ting der kræver handling (det her guiden bruger)
   - evt. `#log` – "backup kørte OK" o.l., hvis jeg senere vil have det
3. Kanalens tandhjul → **Integrations** → **Webhooks** → **New Webhook**
   - Navn: `homeserver`, evt. et ikon
   - **Copy Webhook URL**
4. Find mit bruger-ID, så alarmer kan nævne mig (`@Simon`) og give push, selvom kanalen er muted:
   - *User Settings* → *Advanced* → slå **Developer Mode** til
   - Højreklik på mit navn → **Copy User ID**
5. På telefonen: hold på kanalen `#alarm` → *Notification Settings* → **All Messages**.

> [!danger] Webhook-URL'en er en adgangskode
> Alle med URL'en kan skrive i kanalen. Den må aldrig i git eller i Obsidian. Lækker den: slet webhooken i Discord og lav en ny.

## 2. Gem URL'en på serveren

```bash
sudo micro /etc/notify.env
```

```bash
DISCORD_WEBHOOK="https://discord.com/api/webhooks/1234567890/AbCdEf..."
DISCORD_USER_ID="123456789012345678"
```

Kun root og min bruger må læse den:

```bash
sudo chown root:simon /etc/notify.env
sudo chmod 640 /etc/notify.env
```

## 3. `notify` – fælles kommando til alle scripts

Alle de andre dele kalder bare `notify`. Skal jeg skifte til ntfy eller Telegram senere, er det kun den her fil, der skal rettes.

```bash
sudo micro /usr/local/bin/notify
```

```bash
#!/usr/bin/env bash
# Sender en besked til Discord.
# Brug: notify [-l info|ok|warn|alarm] "Titel" ["Tekst"]
#   alarm = rød + nævner mig (@), så der kommer push på telefonen
set -euo pipefail
source /etc/notify.env

level=info
if [ "${1:-}" = "-l" ]; then level="$2"; shift 2; fi
title="${1:?Mangler titel}"
text="${2:-}"
text="${text:0:3900}"   # Discord tillader max 4096 tegn i en embed

case "$level" in
  ok)    color=3066993;  icon="✅" ;;
  warn)  color=16776960; icon="⚠️" ;;
  alarm) color=15158332; icon="🚨" ;;
  *)     color=3447003;  icon="ℹ️" ;;
esac

content=""
if [ "$level" = alarm ] && [ -n "${DISCORD_USER_ID:-}" ]; then
  content="<@${DISCORD_USER_ID}>"
fi

payload=$(jq -n \
  --arg c "$content" --arg t "$icon $title" --arg d "$text" \
  --arg h "$(hostname)" --argjson col "$color" \
  '{content: $c,
    embeds: [{title: $t, description: $d, color: $col,
              footer: {text: $h}, timestamp: (now | todate)}]}')

curl -fsS -m 10 --retry 3 --retry-all-errors --retry-delay 5 \
  -H "Content-Type: application/json" -d "$payload" \
  "$DISCORD_WEBHOOK" > /dev/null
```

```bash
sudo chmod 755 /usr/local/bin/notify
```

`jq` bygger JSON'en, så anførselstegn og linjeskift i teksten ikke ødelægger noget (jq er allerede installeret, ellers `sudo apt install -y jq`).

**Test:**

```bash
notify "Test" "Hej fra homeserver"
notify -l alarm "Test af alarm" "Her skulle jeg gerne få en push-besked"
```

## 4. Besked ved opstart og nedlukning

Scriptet lægger en markørfil ved en **ren** nedlukning. Mangler filen ved næste opstart, er serveren gået ned uden at lukke pænt (strømsvigt, frysning, hård genstart), og så kommer der en alarm.

```bash
sudo micro /usr/local/bin/boot-notify
```

```bash
#!/usr/bin/env bash
# Kaldes af boot-notify.service ved opstart (start) og nedlukning (stop).
DIR=/var/lib/boot-notify
MARKER=$DIR/clean-shutdown
mkdir -p "$DIR"

case "${1:-}" in
  start)
    if [ -f "$MARKER" ]; then
      /usr/local/bin/notify -l info "Serveren er startet igen" \
        "Planlagt genstart. Lukkede ned: $(cat "$MARKER")"
      rm -f "$MARKER"
    else
      /usr/local/bin/notify -l alarm "Serveren er startet efter et nedbrud" \
"Der blev ikke registreret en ren nedlukning (strømsvigt, frysning eller hård genstart).
Se hvad der skete lige før: \`journalctl -b -1 -e\`"
    fi
    ;;
  stop)
    date '+%F %T' > "$MARKER"
    if systemctl list-jobs --no-legend | grep -q 'reboot.target'; then
      what="genstarter"
    else
      what="lukker ned"
    fi
    /usr/local/bin/notify -l warn "Serveren $what" "" || true
    ;;
esac
```

```bash
sudo chmod 755 /usr/local/bin/boot-notify
sudo micro /etc/systemd/system/boot-notify.service
```

```ini
[Unit]
Description=Discord-besked ved opstart og nedlukning
Wants=network-online.target
After=network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/bin/boot-notify start
ExecStop=/usr/local/bin/boot-notify stop
TimeoutStopSec=30

[Install]
WantedBy=multi-user.target
```

`After=network-online.target` betyder, at beskeden ved opstart først sendes, når netværket er oppe, og at beskeden ved nedlukning sendes, *før* netværket går ned.

```bash
sudo systemctl daemon-reload
# Lav markøren første gang, så installationen ikke tæller som et nedbrud
sudo mkdir -p /var/lib/boot-notify
echo "installation" | sudo tee /var/lib/boot-notify/clean-shutdown
sudo systemctl enable --now boot-notify
```

Der skulle nu komme "Serveren er startet igen". **Test** med `sudo reboot` → to beskeder: "genstarter" og "startet igen".

## 5. Besked når en container stopper uventet

Et lille script lytter på Docker's hændelser og sender besked, når en container:
- stopper med en fejlkode (`die`)
- løber tør for hukommelse (`oom`)
- får status `unhealthy` (hvis containeren har en healthcheck)

Stopper jeg selv en container (`docker stop`, `docker compose down`), er exit code `0` eller `143`, og så kommer der ingen besked. Hænger en container i en genstarts-løkke, kommer der max én besked pr. container hvert 10. minut.

```bash
sudo micro /usr/local/bin/docker-watch
```

```bash
#!/usr/bin/env bash
# Lytter på Docker-hændelser og sender besked, når en container dør uventet.
set -uo pipefail

QUIET=600          # max én besked pr. container pr. 10 min
declare -A last    # tidspunkt for sidste besked pr. container

docker events \
  --filter type=container \
  --filter event=die --filter event=oom --filter event=health_status \
  --format '{{.Action}}|{{.Actor.Attributes.name}}|{{.Actor.Attributes.exitCode}}' |
while IFS='|' read -r action name code; do
  case "$action" in
    die)
      # 0 = sluttede normalt, 143 = stoppet af mig (docker stop / compose down)
      [[ "$code" == 0 || "$code" == 143 ]] && continue
      msg="Containeren stoppede med exit code **$code**." ;;
    oom)
      msg="Containeren løb tør for hukommelse (OOM)." ;;
    "health_status: unhealthy")
      msg="Containerens healthcheck fejler." ;;
    *)
      continue ;;
  esac

  now=$(date +%s)
  (( now - ${last[$name]:-0} < QUIET )) && continue
  last[$name]=$now

  logs=$(docker logs --tail 15 "$name" 2>&1 | tail -c 1500)
  /usr/local/bin/notify -l alarm "Container: $name" "$msg

Seneste log:
\`\`\`
$logs
\`\`\`" || true
done
```

```bash
sudo chmod 755 /usr/local/bin/docker-watch
sudo micro /etc/systemd/system/docker-watch.service
```

```ini
[Unit]
Description=Discord-besked når en container stopper uventet
After=docker.service
Requires=docker.service

[Service]
ExecStart=/usr/local/bin/docker-watch
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now docker-watch
systemctl status docker-watch
```

Servicen kører som root, så den virker, selvom min bruger ikke er i `docker`-gruppen. Når serveren lukker ned, stopper den *før* Docker, så nedlukningen giver ikke falske alarmer.

**Test** – en container der "crasher" med exit code 3:

```bash
sudo docker run --name crashtest alpine sh -c 'echo "noget gik galt"; exit 3'
sudo docker rm crashtest
```

## 6. Dagligt tjek – ting der kræver handling

Kører hver morgen kl. 09:00 og sender kun en besked, hvis der er noget:

| Tjek | Hvad jeg skal gøre |
|------|--------------------|
| `/var/run/reboot-required` findes | unattended-upgrades har installeret noget (typisk kernen), der kræver genstart → `sudo reboot` |
| En disk er over 85 % fuld | Ryd op: `ncdu /`, `docker system prune` |
| SMART siger, at disken fejler | Tag backup **nu**, og skift disken |
| En systemd-service er fejlet | `systemctl --failed`, `journalctl -u <service>` |
| En container er `unhealthy` eller genstarter i ring | `sudo docker logs <navn>` |

SMART kræver smartmontools:

```bash
sudo apt install -y smartmontools
```

```bash
sudo micro /usr/local/bin/daily-check
```

```bash
#!/usr/bin/env bash
# Dagligt tjek af ting, der kræver, at jeg gør noget. Køres som root af cron.
set -uo pipefail
export PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"

DISK_LIMIT=85
problems=()

# 1. Genstart påkrævet efter opdateringer
if [ -f /var/run/reboot-required ]; then
  pkgs=$(sort -u /var/run/reboot-required.pkgs 2>/dev/null | tr '\n' ' ')
  problems+=("🔄 Genstart påkrævet (opdateret: ${pkgs:-ukendt}) → \`sudo reboot\`")
fi

# 2. Diskplads
while read -r use mount; do
  pct=${use%\%}
  (( pct >= DISK_LIMIT )) && problems+=("💾 \`$mount\` er $use fuld → \`sudo ncdu $mount\`")
done < <(df --output=pcent,target -x tmpfs -x devtmpfs -x overlay -x squashfs -x efivarfs | tail -n +2)

# 3. Diskens helbred (SMART)
while read -r dev _; do
  if ! smartctl -H "$dev" 2>/dev/null | grep -qE 'PASSED|: OK'; then
    problems+=("🩺 SMART-advarsel på \`$dev\` → \`sudo smartctl -a $dev\`")
  fi
done < <(smartctl --scan 2>/dev/null)

# 4. Fejlede systemd-services
failed=$(systemctl --failed --no-legend --plain | awk '{print $1}' | tr '\n' ' ')
[ -n "$failed" ] && problems+=("❌ Fejlede services: $failed → \`systemctl --failed\`")

# 5. Containere der er unhealthy eller genstarter i ring
if command -v docker >/dev/null; then
  bad=$( { docker ps --filter health=unhealthy --format '{{.Names}}'
           docker ps -a --filter status=restarting --format '{{.Names}}'; } | sort -u | tr '\n' ' ')
  [ -n "$bad" ] && problems+=("🐳 Containere med problemer: $bad")
fi

if (( ${#problems[@]} )); then
  /usr/local/bin/notify -l warn "Dagligt tjek: ${#problems[@]} ting kræver handling" \
    "$(printf '• %s\n' "${problems[@]}")"
fi
```

```bash
sudo chmod 755 /usr/local/bin/daily-check
```

Cron-job som root (i `/etc/cron.d`, så det ikke blandes med mine egne jobs i `crontab -e`):

```bash
echo '0 9 * * * root /usr/local/bin/daily-check' | sudo tee /etc/cron.d/daily-check
```

> Filnavne i `/etc/cron.d` må ikke indeholde punktum, og filen skal slutte med et linjeskift (det gør `tee` her).

**Test** – lav en falsk "genstart påkrævet":

```bash
sudo touch /var/run/reboot-required
sudo daily-check
sudo rm /var/run/reboot-required
```

## 7. healthchecks.io – når serveren er HELT nede

Gratis til 20 tjek. Den sender selv til Discord.

1. Opret en konto på <https://healthchecks.io>.
2. **Integrations** → **Discord** → log ind og vælg serveren `Homelab` og kanalen `#alarm`.
3. Opret tjek (**Add Check**) – sæt *Period* og *Grace* under *Change Schedule*:

| Tjek | Period | Grace | Hvad det fanger |
|------|--------|-------|-----------------|
| `homeserver-heartbeat` | 5 min | 10 min | Serveren er nede, uden strøm eller uden internet |
| `git-autopull` | 1 dag | 2 timer | Natlig git pull kørte ikke eller fejlede |
| `job-soegning` | 7 dage | 6 timer | Ugentlig jobsøgning kørte ikke eller fejlede |

Hvert tjek får en ping-URL som `https://hc-ping.com/<uuid>`. Ping-URL'erne er ikke hemmelige på samme måde som webhooken (de kan kun sige "jeg lever"), men de skal stadig ikke i git.

### Heartbeat

```bash
crontab -e
```

```cron
# Heartbeat til healthchecks.io – hvert 5. minut
*/5 * * * * curl -fsS -m 10 --retry 3 -o /dev/null https://hc-ping.com/<uuid-heartbeat>
```

### Mine cron-jobs

Ret de eksisterende linjer fra [[12 - Cron job - Jobsøgning]] og [[13 - Cron job - Auto pull af git repos]], så de pinger healthchecks.io med deres **exit code** bagefter. `0` = OK, alt andet = fejl, og så kommer der en alarm. Kører jobbet slet ikke, kommer alarmen, når *Period + Grace* er gået.

```cron
# Auto pull af alle git repos – hver nat kl. 02:00
0 2 * * * /usr/bin/flock -n /tmp/git-autopull.lock $HOME/bin/git-autopull.sh; curl -fsS -m 10 --retry 3 -o /dev/null https://hc-ping.com/<uuid-git-autopull>/$?

# Ugentlig jobsøgning
0 3 * * 1 /usr/bin/flock -n /tmp/job-soegning.lock $HOME/bin/job-soegning.sh; curl -fsS -m 10 --retry 3 -o /dev/null https://hc-ping.com/<uuid-job-soegning>/$?
```

> [!note] `git-autopull.sh` slutter altid med exit code 0
> Scriptet fortsætter med vilje efter fejl i et enkelt repo. Vil jeg også have besked om `FEJL:`-linjer, kan jeg tilføje sidst i scriptet:
> ```bash
> grep -q '^FEJL' "$LOG" && exit 1
> ```

## 8. Uptime Kuma → Discord

Uptime Kuma tjekker, om tjenesterne svarer, og har Discord indbygget.

> [!tip] Hele opsætningen af Uptime Kuma
> Compose-fil, monitors, backup og fejlfinding står i [[18 - Uptime Kuma]]. Herunder er kun det korte overblik.

1. **Settings** → **Notifications** → **Setup Notification**
   - Type: **Discord**
   - Webhook URL: samme som i `/etc/notify.env` (eller lav en webhook mere i Discord)
   - Sæt kryds i **Default enabled** og **Apply on all existing monitors**
2. Opret monitors:

| Monitor-type | Hvad | Eksempel |
|--------------|------|----------|
| HTTP(s) | Webtjenester | `http://homeserver:2283` (Immich), `http://homeserver:8081` (Nextcloud) |
| DNS | Pi-hole svarer på DNS | Server `192.168.0.171`, hostname `google.com` |
| Docker Container | Containeren kører | Kræver docker.sock, se nedenfor |

Til **Docker Container**-monitors skal Uptime Kuma kunne se Docker. Tilføj en linje i `~/docker/uptime-kuma/compose.yaml`:

```yaml
    volumes:
      - ./data:/app/data
      - /var/run/docker.sock:/var/run/docker.sock:ro
```

```bash
cd ~/docker/uptime-kuma && sudo docker compose up -d
```

Derefter: **Settings** → **Docker Hosts** → **Setup Docker Host** → *Connection Type*: Socket, *Docker Daemon*: `/var/run/docker.sock`.

> [!warning] docker.sock giver fuld adgang
> En container med `docker.sock` kan reelt styre hele serveren. Det er normalt for Uptime Kuma på en hjemmeserver, men det er grunden til, at `docker-watch` (trin 5) er en god reserve, hvis jeg hellere vil lade være.

> [!note] Uptime Kuma kører på samme server
> Går serveren ned, går Uptime Kuma også ned. Det er derfor, trin 7 (healthchecks.io) er nødvendigt.

## 9. Ekstra: besked når en bestemt service fejler (valgfrit)

`daily-check` fanger fejlede services én gang om dagen. Skal jeg have besked **med det samme** for en vigtig service, fx Tailscale:

```bash
sudo micro /etc/systemd/system/notify-failure@.service
```

```ini
[Unit]
Description=Discord-besked når %i fejler

[Service]
Type=oneshot
ExecStart=/bin/sh -c '/usr/local/bin/notify -l alarm "Service fejlede: %i" "$(journalctl -u %i -n 15 --no-pager | tail -c 1500)"'
```

```bash
sudo systemctl edit tailscaled
```

Indsæt mellem kommentarlinjerne:

```ini
[Unit]
OnFailure=notify-failure@%n.service
```

```bash
sudo systemctl daemon-reload
```

## Oversigt over hvad jeg får besked om

| Hændelse | Hvem opdager det | Hvornår |
|----------|------------------|---------|
| Planlagt genstart / nedlukning | `boot-notify` | Med det samme |
| Nedbrud / strømsvigt (når den kommer op igen) | `boot-notify` | Ved næste opstart |
| Serveren er nede og kommer ikke op | healthchecks.io | Efter ~15 min |
| Container dør, OOM, unhealthy | `docker-watch` | Med det samme |
| Tjeneste svarer ikke | Uptime Kuma | Efter 1–2 min |
| Genstart påkrævet, disk fuld, SMART, fejlede services | `daily-check` | Kl. 09:00 |
| Cron-job fejlede eller kørte ikke | healthchecks.io | Efter jobbet / efter grace |

## Filer

| Fil | Hvad |
|-----|------|
| `/etc/notify.env` | Webhook-URL og mit Discord-ID (hemmelig, 640 root:simon) |
| `/usr/local/bin/notify` | Sender en besked til Discord |
| `/usr/local/bin/boot-notify` + `/etc/systemd/system/boot-notify.service` | Opstart / nedlukning |
| `/usr/local/bin/docker-watch` + `/etc/systemd/system/docker-watch.service` | Container-hændelser |
| `/usr/local/bin/daily-check` + `/etc/cron.d/daily-check` | Dagligt tjek |
| `/var/lib/boot-notify/clean-shutdown` | Markør for ren nedlukning |

## Fejlfinding

| Problem | Løsning |
|---------|---------|
| `notify` giver `curl: (22) ... 404` | Webhooken er slettet eller URL'en er forkert. Lav en ny i Discord |
| `notify` giver `400` | Ugyldig JSON. Tjek at `jq` er installeret |
| `notify` giver `429` | For mange beskeder (ca. 30/min). Et script kører i ring |
| Beskeden kommer, men ingen push på telefonen | Kanalen skal stå på *All Messages*, eller `DISCORD_USER_ID` mangler (bruges kun ved `-l alarm`) |
| Ingen besked ved opstart | `journalctl -u boot-notify -b`. Typisk var netværket/DNS ikke klar. Pi-hole på samme server kan forsinke DNS |
| Falsk "nedbrud" efter opstart | Nedlukningen nåede ikke at skrive markøren. `journalctl -u boot-notify -b -1` |
| Ingen besked når en container dør | `systemctl status docker-watch` og `journalctl -u docker-watch -f`, mens jeg tester |
| Besked når jeg selv stopper en container | Den stoppede ikke inden for 10 sek. og blev dræbt (exit code `137`). Normalt for langsomme containere. Sæt `stop_grace_period: 30s` i compose-filen |
| healthchecks.io siger "down", selvom serveren kører | `grep CRON /var/log/syslog \| tail`, og prøv curl-linjen manuelt |
