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
2. Lav to kanaler:
   - `#alarm` – ting der kræver, at jeg gør noget. Nævner mig (@), så der kommer push
   - `#status` – godt at vide: jobsøgningens sammendrag, backup OK, nye versioner. Ingen @
3. Lav en webhook i **hver** kanal: kanalens tandhjul → **Integrations** → **Webhooks** → **New Webhook**
   - Navn: `homeserver`, evt. et ikon
   - **Copy Webhook URL**
   Alarm og status webhook id kan findes på serveren:
   ```
   etc/notify.env
   ```
1. Find mit bruger-ID, så alarmer kan nævne mig (`@Simon`) og give push, selvom kanalen er muted:
   - *User Settings* → *Advanced* → slå **Developer Mode** til
   - Højreklik på mit navn → **Copy User ID**
     User id: simonfrom4
1. På telefonen: hold på kanalen `#alarm` → *Notification Settings* → **All Messages**. `#status` kan stå på *Only @mentions*, så den ikke bipper.

> [!danger] Webhook-URL'en er en adgangskode
> Alle med URL'en kan skrive i kanalen. Den må aldrig i git eller i Obsidian. Lækker den: slet webhooken i Discord og lav en ny.

## 2. Gem URL'en på serveren

```fish
sudo micro /etc/notify.env
```

```bash
# #alarm – standard
DISCORD_WEBHOOK="https://discord.com/api/webhooks/1234567890/AbCdEf..."
# #status – bruges med: notify -c status ...
DISCORD_WEBHOOK_STATUS="https://discord.com/api/webhooks/1234567891/GhIjKl..."
DISCORD_USER_ID="123456789012345678"
```

Kun root og min bruger må læse den:

```fish
sudo chown root:simon /etc/notify.env
sudo chmod 640 /etc/notify.env
```

## 3. `notify` – fælles kommando til alle scripts

Alle de andre dele kalder bare `notify`. Skal jeg skifte til ntfy eller Telegram senere, er det kun den her fil, der skal rettes.

```fish
sudo micro /usr/local/bin/notify
```

```bash
#!/usr/bin/env bash
# Sender en besked til Discord.
# Brug: notify [-l info|ok|warn|alarm] [-c status] "Titel" ["Tekst"]
#   -l alarm  = rød + nævner mig (@), så der kommer push på telefonen
#   -c status = send til #status (DISCORD_WEBHOOK_STATUS) i stedet for #alarm
set -euo pipefail
source /etc/notify.env

level=info
channel=""
while getopts "l:c:" opt; do
  case "$opt" in
    l) level="$OPTARG" ;;
    c) channel="${OPTARG^^}" ;;    # status → STATUS
    *) exit 2 ;;
  esac
done
shift $((OPTIND - 1))

# DISCORD_WEBHOOK_<KANAL>, ellers standard-webhooken (#alarm)
var="DISCORD_WEBHOOK${channel:+_$channel}"
url="${!var:-$DISCORD_WEBHOOK}"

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
  "$url" > /dev/null
```

```fish
sudo chmod 755 /usr/local/bin/notify
```

`jq` bygger JSON'en, så anførselstegn og linjeskift i teksten ikke ødelægger noget (jq er allerede installeret, ellers `sudo apt install -y jq`).

**Test:**

```fish
notify "Test" "Hej fra homeserver"
notify -l alarm "Test af alarm" "Her skulle jeg gerne få en push-besked"
notify -c status -l ok "Test af status" "Den her skulle lande i #status"
```

## 4. Besked ved opstart og nedlukning

Scriptet lægger en markørfil ved en **ren** nedlukning. Mangler filen ved næste opstart, er serveren gået ned uden at lukke pænt (strømsvigt, frysning, hård genstart), og så kommer der en alarm.

```fish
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

```fish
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

```fish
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

```fish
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

```fish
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

```fish
sudo systemctl daemon-reload
sudo systemctl enable --now docker-watch
systemctl status docker-watch
```

Servicen kører som root, så den virker, selvom min bruger ikke er i `docker`-gruppen. Når serveren lukker ned, stopper den *før* Docker, så nedlukningen giver ikke falske alarmer.

**Test** – en container der "crasher" med exit code 3:

```fish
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

```fish
sudo apt install -y smartmontools
```

```fish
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
# Output gemmes først: grep -q i et pipe + pipefail giver falske alarmer (SIGPIPE/141)
while read -r dev _; do
  health=$(smartctl -H "$dev" 2>/dev/null)
  if ! grep -qE 'PASSED|: OK' <<<"$health"; then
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

```fish
sudo chmod 755 /usr/local/bin/daily-check
```

Cron-job som root (i `/etc/cron.d`, så det ikke blandes med mine egne jobs i `crontab -e`):

```fish
echo '0 9 * * * root /usr/local/bin/daily-check' | sudo tee /etc/cron.d/daily-check
```

> Filnavne i `/etc/cron.d` må ikke indeholde punktum, og filen skal slutte med et linjeskift (det gør `tee` her).

**Test** – lav en falsk "genstart påkrævet":

```fish
sudo touch /var/run/reboot-required
sudo daily-check
sudo rm /var/run/reboot-required
```

> [!bug] Rettet 2026-12-05: falske SMART-advarsler
> Den første version kørte `smartctl -H "$dev" | grep -q PASSED` direkte i et pipe. `grep -q` stopper ved første match, og hvis `smartctl` stadig skriver (den tomme linje efter `PASSED`), bliver den dræbt med SIGPIPE (exit `141`). Med `set -o pipefail` tæller det som fejl, så **begge** diske fik "SMART-advarsel", selvom de var sunde. Det sker kun nogle gange, fordi det afhænger af timing.
> **Fix:** gem outputtet i en variabel først og kør `grep` på den (`<<<"$health"`), som i scriptet ovenfor.
> **Regel:** brug aldrig `cmd | grep -q` sammen med `pipefail`.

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

```fish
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

```fish
cd ~/docker/uptime-kuma && sudo docker compose up -d
```

Derefter: **Settings** → **Docker Hosts** → **Setup Docker Host** → *Connection Type*: Socket, *Docker Daemon*: `/var/run/docker.sock`.

> [!warning] docker.sock giver fuld adgang
> En container med `docker.sock` kan reelt styre hele serveren. Det er normalt for Uptime Kuma på en hjemmeserver, men det er grunden til, at `docker-watch` (trin 5) er en god reserve, hvis jeg hellere vil lade være.

> [!note] Uptime Kuma kører på samme server
> Går serveren ned, går Uptime Kuma også ned. Det er derfor, trin 7 (healthchecks.io) er nødvendigt.

## 9. Ekstra: besked når en bestemt service fejler (valgfrit)

`daily-check` fanger fejlede services én gang om dagen. Skal jeg have besked **med det samme** for en vigtig service, fx Tailscale:

```fish
sudo micro /etc/systemd/system/notify-failure@.service
```

```ini
[Unit]
Description=Discord-besked når %i fejler

[Service]
Type=oneshot
ExecStart=/bin/sh -c '/usr/local/bin/notify -l alarm "Service fejlede: %i" "$(journalctl -u %i -n 15 --no-pager | tail -c 1500)"'
```

```fish
sudo systemctl edit tailscaled
```

Indsæt mellem kommentarlinjerne:

```ini
[Unit]
OnFailure=notify-failure@%n.service
```

```fish
sudo systemctl daemon-reload
```

## 10. Statusbesked når jobsøgningen har kørt

> [!success] Sat op 2026-12-05
> Trin 10 var kun skrevet her og aldrig lavet på serveren. Det er gjort nu: `~/bin/job-summary.sh` er oprettet, og `job-soegning.sh` har fået de tre ændringer. Testet på kørslen fra 01/12/26 (se *Test* nedenfor).

Efter hver kørsel af `/job-soegning` ([[12 - Cron job - Jobsøgning]]) kommer der et kort sammendrag i `#status`:

```
📋 Jobsøgning 01/12/26
21 nye · 2 udkast · 2 delvis match · 25 frasorteret

Nye på listen:
📝 AI Software Developer, Hesehus A/S · Odense C · hybrid · frist 14/01/27 · udkast
🟡 Backend Developer, Firma X · Remote · frist løbende · delvis match
⏳ …
Udkast lavet til tidligere opslag:
📝 Junior Developer, Maki · udkast

Problemer: Jobnet sender videre til et login …
```

Stillingerne og "udkast" er links, der kan klikkes på. Fejler kørslen, kommer der i stedet en alarm i `#alarm` med slutningen af loggen.

> [!info] Hvor kommer sammendraget fra?
> Der bliver **ikke** spurgt Claude igen. Scriptet læser, hvad skill'en har ændret i vaulten (`git diff`), før det bliver committet:
> - nye linjer i `Skal søges.md` → listen over opslag
> - den nye linje i `Kørselslog.md` → tallene og problemerne
>
> Så koster det ingen ekstra tokens, og sammendraget passer altid med det, der rent faktisk står i vaulten.

### Scriptet

```fish
micro ~/bin/job-summary.sh
```

```bash
#!/usr/bin/env bash
# Sender et sammendrag af jobsøgningen til Discord.
# Kaldes af job-soegning.sh efter "git add -A" og før commit.
# Brug: job-summary.sh <exit code fra claude> <logfil>
set -uo pipefail

STATUS="${1:-0}"
LOG="${2:-}"
VAULT="${VAULT:-$HOME/Documents/Obsidian/Obsidian}"   # kan overstyres ved test
LIST="Datamatiker/Job/Skal søges.md"
RUNLOG="Datamatiker/Job/Jobsøgning/Kørselslog.md"
MAX=12   # max antal opslag i beskeden (Discord har en grænse på længden)

cd "$VAULT" || exit 1

# Fejlede Claude? → alarm med slutningen af loggen
if [ "$STATUS" != 0 ]; then
  /usr/local/bin/notify -l alarm "Jobsøgningen fejlede (exit $STATUS)" \
"Log: \`$LOG\`
\`\`\`
$(tail -n 20 "$LOG" 2>/dev/null | tail -c 1500)
\`\`\`"
  exit 0
fi

# Den nye linje i kørselsloggen
run=$(git diff --cached -U0 -- "$RUNLOG" | grep '^+- ' | tail -n1 | sed 's/^+- //')
if [ -z "$run" ]; then
  /usr/local/bin/notify -l warn "Jobsøgningen skrev ikke i kørselsloggen" \
    "Claude sluttede uden fejl, men der er ingen ny linje i \`Kørselslog.md\`. Tjek \`$LOG\`."
  exit 0
fi

# "30/11/26 13:33 · 21 nye · … · problemer: …" → dato, tal og problemer
dato=$(echo "$run" | cut -d' ' -f1)
tal=$(echo "$run" | sed 's/ · problemer: .*//' | cut -d' ' -f4-)
problemer=$(echo "$run" | sed -n 's/.* · problemer: //p')

# Linjer på "Skal søges", der er fjernet / tilføjet i denne kørsel
diff=$(git diff --cached -U0 -- "$LIST")
removed_urls=$(echo "$diff" | grep '^-- \[' | grep -o '](http[^)]*)' | head -c 100000)

nye=() ; opdateret=()
while IFS= read -r line; do
  [ -z "$line" ] && continue
  url=$(echo "$line" | grep -o '](http[^)]*)' | head -n1)
  # Gør linjen kortere: fjern "- [ ] " og [[note|note]]-linket
  pretty=$(echo "$line" | sed -E 's/^\+- \[ \] //; s/ · \[\[[^]]*\]\]//')
  case "$pretty" in
    *"[udkast]("*)      icon="📝" ;;
    *"udkast mangler"*) icon="⏳" ;;
    *"delvis match"*)   icon="🟡" ;;
    *)                  icon="•"  ;;
  esac
  if [ -n "$url" ] && grep -qF "$url" <<< "$removed_urls"; then
    opdateret+=("$icon $pretty")
  else
    nye+=("$icon $pretty")
  fi
done < <(echo "$diff" | grep '^+- \[ \] ')

liste() {   # liste <overskrift> <linjer…>  – max $MAX linjer
  local title="$1"; shift
  (( $# == 0 )) && return
  echo "**$title**"
  printf '%s\n' "${@:1:$MAX}"
  (( $# > MAX )) && echo "… og $(( $# - MAX )) flere i \`Skal søges.md\`"
  echo
}

text="**$tal**

$(liste "Nye på listen:" "${nye[@]}")
$(liste "Udkast lavet til tidligere opslag:" "${opdateret[@]}")"
if [ -n "$problemer" ]; then
  (( ${#problemer} > 500 )) && problemer="${problemer:0:500}…"
  text+="
**Problemer:** $problemer"
fi

/usr/local/bin/notify -c status -l ok "📋 Jobsøgning $dato" "$text"
```

```fish
chmod +x ~/bin/job-summary.sh
```

### Ret `job-soegning.sh`

Tre ændringer i `~/bin/job-soegning.sh` fra [[12 - Cron job - Jobsøgning#4. Script, der står for kørslen]]:

1. En **`trap`**, så jeg får en alarm, hvis noget andet fejler (fx `git pull` eller `git push`).
2. Claude må **ikke** stoppe scriptet, når den fejler (`|| status=$?`). Så kan fejlen sendes til Discord, og det, den nåede at lave, bliver stadig committet.
3. **`job-summary.sh`** kaldes efter `git add -A`.

```bash
{
  echo "=== Start $(date '+%F %T') ==="
  trap '/usr/local/bin/notify -l alarm "Jobsøgning: fejl i scriptet" "Linje $LINENO fejlede. Se \`$LOG\`"' ERR
  cd "$VAULT"

  # Hent de seneste ændringer fra min primære PC
  git pull --rebase --autostash

  # Kør skill'en uden interaktion – en fejl her stopper ikke scriptet
  status=0
  claude -p "/job-soegning" \
    --permission-mode acceptEdits \
    --allowedTools "$ALLOWED_TOOLS" || status=$?

  # Gem ændringerne, send sammendrag, og send dem tilbage til GitHub
  git add -A
  "$HOME/bin/job-summary.sh" "$status" "$LOG" || true
  if git diff --cached --quiet; then
    echo "Ingen ændringer at committe"
  else
    git commit -m "jobsøgning: automatisk kørsel $(date +%F)"
    git push
  fi

  # Slet logs ældre end 90 dage (skal stå før exit)
  find "$HOME/logs" -name 'job-soegning-*.log' -mtime +90 -delete

  echo "=== Slut $(date '+%F %T') ==="
  exit "$status"   # så healthchecks.io også ser fejlen
} >> "$LOG" 2>&1
```

> [!note] `exit` inde i `{ … }`
> Linjen `find … -mtime +90 -delete` efter blokken ville ikke blive kørt, når der er `exit` i blokken. Derfor er den flyttet op lige før `echo "=== Slut` (som ovenfor), og den gamle linje under blokken er slettet.

### Test

Uden at køre Claude – sammendrag af den seneste kørsel, der allerede er committet:

```fish
cd ~/Documents/Obsidian/Obsidian
git reset --soft HEAD~1          # læg sidste commit tilbage som "staged"
~/bin/job-summary.sh 0 /dev/null
git commit -C ORIG_HEAD          # commit igen med samme besked
```

> Kun hvis den seneste commit er en `jobsøgning: automatisk kørsel`-commit, og den **ikke** er pushet endnu. Ellers: kør hele `job-soegning.sh` som i [[12 - Cron job - Jobsøgning#5. Test scriptet, som cron ville køre det]].

**Uden at røre vaulten** – i en midlertidig worktree (sådan blev det testet 2026-12-05). Sender en rigtig besked til `#status`:

```bash
V=~/Documents/Obsidian/Obsidian; WT=/tmp/job-summary-test
git -C $V worktree add --detach $WT <commit>^   # commit = en "automatisk kørsel"-commit
git -C $WT read-tree <commit>                    # læg kørslens ændringer som "staged"
VAULT=$WT ~/bin/job-summary.sh 0 /dev/null
git -C $V worktree remove --force $WT
```

Test af alarmen: `~/bin/job-summary.sh 1 ~/logs/job-soegning-(date +%F).log`

## 11. På sigt: fejlmeldinger fra alle tjenester

Målet er, at **alt** der kræver handling, ender i `#alarm`, og alt der bare er godt at vide, ender i `#status`. Det meste er allerede dækket af trin 4–8. For hver ny tjeneste går jeg listen igennem:

| # | Hvad | Hvordan | Gør jeg selv noget? |
|---|------|---------|---------------------|
| 1 | Containeren dør | `docker-watch` (trin 5) | Nej – virker automatisk for alle containere |
| 2 | Containeren er unhealthy / genstarter i ring | `daily-check` (trin 6) + `docker-watch` | Nej. Har containeren ingen healthcheck, kan jeg tilføje en i `compose.yaml` |
| 3 | Tjenesten svarer ikke | Uptime Kuma-monitor ([[18 - Uptime Kuma#6. Mine monitors]]) | Ja – opret en monitor |
| 4 | Fejl inde i tjenesten | Tjenestens egen Discord-/webhook-integration | Ja, hvis den har en (se nedenfor) |
| 5 | Scripts og cron-jobs | `notify` + healthchecks.io (trin 7) | Ja – `notify` i scriptet og et tjek på healthchecks.io |

**Tjenester med egen Discord-integration** (brug webhooken til `#alarm` eller `#status`):

| Tjeneste | Hvad den kan sige | Kanal |
|----------|-------------------|-------|
| Uptime Kuma | Tjeneste nede / oppe | `#alarm` |
| healthchecks.io | Server nede, cron-job fejlet | `#alarm` |
| What's Up Docker / Watchtower | Nye versioner af images | `#status` |
| Home Assistant | Alt muligt (automations) | efter behov |
| Backup-script (restic/Borg) | Backup OK / fejlet | OK → `#status`, fejl → `#alarm` |

**Tjenester der kun kan sende e-mail:** [Mailrise](https://github.com/YoRyan/mailrise) er en lille container, der tager imod e-mail (SMTP) og sender den videre til Discord. Så kan alle tjenester med e-mail-notifikationer sende til Discord.

> [!tip] Hold støjen nede
> Får jeg for mange beskeder i `#alarm`, begynder jeg at ignorere dem. Kun ting, jeg **skal** gøre noget ved, må nævne mig (`-l alarm`). Alt andet går i `#status` uden @.

## 12. På sigt: skriv til Claude uden SSH

Der er to officielle måder i Claude Code. Begge kræver, at en Claude Code-session **kører på serveren** – derfor i [[04 - Herdr|herdr]], så den bliver ved med at køre. Begge virker med min claude.ai-konto (ikke med en API-nøgle).

### A. Remote Control – fra Claude-appen (nemmest, start her)

Jeg styrer en session på serveren fra Claude-appen på telefonen eller fra claude.ai/code. Filer og kommandoer bliver på serveren.

```fish
# I en herdr-session på serveren
cd ~/Documents/Obsidian/Obsidian
claude --remote-control
```

- Den viser en URL. Tryk **mellemrum** for at få en QR-kode, og scan den med telefonen.
- I Claude-appen: **Code** → sessionen står på listen.
- I en session, der allerede kører: `/remote-control` (eller `/rc`).
- Godkendelser (må Claude køre den her kommando?) kan jeg give fra appen.

Dokumentation: <https://code.claude.com/docs/en/remote-control>

### B. Channels – skriv til Claude i Discord

Jeg skriver en DM til en **Discord-bot**, beskeden ryger ind i den kørende Claude Code-session, og Claude svarer tilbage i Discord. Det er en *research preview*, så detaljerne kan ændre sig – tjek dokumentationen: <https://code.claude.com/docs/en/channels>

> [!important] Bot, ikke webhook
> En webhook kan kun **sende** til Discord. For at Claude kan **læse** mine beskeder, skal der laves en rigtig bot med sin egen token.

**1. Lav botten** på <https://discord.com/developers/applications>:
1. **New Application** → navn fx `Claude homeserver`
2. **Bot** → **Reset Token** → kopiér tokenen (det er en adgangskode)
3. Samme side: slå **Message Content Intent** til (ellers kan botten ikke læse teksten i mine beskeder)
4. **OAuth2 → URL Generator**: scope `bot`, rettigheder *View Channels*, *Send Messages*, *Read Message History* → åbn URL'en og tilføj botten til min `Homelab`-server

**2. Installér plugin'et på serveren**

Plugin'et kræver Bun:

```fish
curl -fsSL https://bun.sh/install | bash
```

Inde i `claude`:

```
/plugin marketplace add anthropics/claude-plugins-official
/plugin install discord@claude-plugins-official
/reload-plugins
/discord:configure <bot-token>
```

Tokenen bliver gemt i `~/.claude/channels/discord/.env`.

**3. Start sessionen med kanalen slået til** (i herdr):

```fish
cd ~/Documents/Obsidian/Obsidian
claude --channels plugin:discord@claude-plugins-official
```

**4. Par min Discord-bruger:** send en DM til botten. Den svarer med en parringskode, som jeg skriver ind i Claude Code-sessionen. Kun parrede brugere kan skrive til Claude.

**Eksempler på hvad jeg kan skrive:**
- *"Hvorfor er immich_server stoppet? Kig i loggen"*
- *"Kør jobsøgningen nu"*
- *"Hvor meget plads er der tilbage på disken?"*

> [!warning] Godkendelser og sikkerhed
> - Beder Claude om lov til noget, venter den i **terminalen** på serveren. Er jeg ikke der, sker der ikke mere. Giv faste tilladelser til sikre kommandoer i `.claude/settings.json` (`allow`), fx `Bash(docker ps:*)`, `Bash(docker logs:*)`, `Bash(df:*)`.
> - Brug **ikke** `--dangerously-skip-permissions`. Så kan alle, der får fat i min Discord-konto eller bot-token, køre hvad som helst på serveren.
> - Bot-tokenen må aldrig i git. Lækker den: **Reset Token** i Developer Portal.

### Hvilken skal jeg vælge?

| | Remote Control | Channels (Discord) |
|---|---|---|
| Opsætning | Én kommando | Bot + plugin + Bun + parring |
| Hvor skriver jeg | Claude-appen / claude.ai | Discord |
| Godkendelser undervejs | ✅ fra appen | ❌ kun i terminalen (brug faste tilladelser) |
| Samme sted som alarmerne | ❌ | ✅ – kan svare direkte på en alarm |
| Status | Færdig funktion | Research preview |

**Start med Remote Control.** Skift til (eller tilføj) Channels, når jeg gerne vil kunne reagere på en alarm direkte fra Discord.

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
| Jobsøgningen er færdig (sammendrag) | `job-summary.sh` → `#status` | Når kørslen er færdig |
| Jobsøgningen fejlede | `job-summary.sh` / `trap` → `#alarm` | Med det samme |

## Filer

| Fil | Hvad |
|-----|------|
| `/etc/notify.env` | Webhook-URL'er og mit Discord-ID (hemmelig, 640 root:simon) |
| `/usr/local/bin/notify` | Sender en besked til Discord |
| `/usr/local/bin/boot-notify` + `/etc/systemd/system/boot-notify.service` | Opstart / nedlukning |
| `/usr/local/bin/docker-watch` + `/etc/systemd/system/docker-watch.service` | Container-hændelser |
| `/usr/local/bin/daily-check` + `/etc/cron.d/daily-check` | Dagligt tjek |
| `/var/lib/boot-notify/clean-shutdown` | Markør for ren nedlukning |
| `~/bin/job-summary.sh` | Sammendrag af jobsøgningen |
| `~/.claude/channels/discord/.env` | Bot-token til Claude Channels (hemmelig, kun hvis trin 12B er sat op) |

## Fejlfinding

| Problem | Løsning |
|---------|---------|
| `notify` giver `curl: (22) ... 404` | Webhooken er slettet eller URL'en er forkert. Lav en ny i Discord |
| `notify` giver `400` | Ugyldig JSON. Tjek at `jq` er installeret |
| `notify` giver `429` | For mange beskeder (ca. 30/min). Et script kører i ring |
| Beskeden kommer, men ingen push på telefonen | Kanalen skal stå på *All Messages*, eller `DISCORD_USER_ID` mangler (bruges kun ved `-l alarm`) |
| Ingen besked ved opstart | `journalctl -u boot-notify -b`. Typisk var netværket/DNS ikke klar. Pi-hole på samme server kan forsinke DNS |
| Falsk "nedbrud" efter opstart | Nedlukningen nåede ikke at skrive markøren. `journalctl -u boot-notify -b -1` |
| Intet jobsøgnings-sammendrag | Kør `~/bin/job-summary.sh 0 /dev/null` med ændringer staged (se trin 10). Står der "skrev ikke i kørselsloggen", har skill'en ikke logget kørslen |
| Sammendraget lander i `#alarm` | `DISCORD_WEBHOOK_STATUS` mangler i `/etc/notify.env` – så bruges standard-webhooken |
| Discord-botten svarer ikke (Channels) | Kører sessionen med `--channels`? Tjek `/mcp` i sessionen. Er *Message Content Intent* slået til? |
| Ingen besked når en container dør | `systemctl status docker-watch` og `journalctl -u docker-watch -f`, mens jeg tester |
| Besked når jeg selv stopper en container | Den stoppede ikke inden for 10 sek. og blev dræbt (exit code `137`). Normalt for langsomme containere. Sæt `stop_grace_period: 30s` i compose-filen |
| "SMART-advarsel" på alle diske på én gang | Næsten altid scriptet, ikke diskene. Tjek med `sudo smartctl -H /dev/sdX`. Står der `PASSED`, er det en falsk alarm (se boksen under trin 6) |
| healthchecks.io siger "down", selvom serveren kører | `grep CRON /var/log/syslog \| tail`, og prøv curl-linjen manuelt |
