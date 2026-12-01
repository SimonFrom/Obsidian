---
tags: [server, homelab, forberedelse, opdatering]
oprettet: 2026-12-01
status: planlagt
---

# Server opdaterings strategi

← [[Forberedelser - Oversigt]] | Server: [[homeserver]] | Kræver: [[17 - Notifikationer (Discord)]]

Jeg vil have en plan for en solid opdaterings strategi. Alle punkter gælder både for Ubuntu men også alle under programmer og services.

Mine nøglepunkter er:
- Advisering når en planlagt opdatering skal køre, en dag i forvejen.
- Advisering hvis en opdatering fejler, hvorfor og hvad jeg skal gøre.

---

## Beslutninger

| Spørgsmål | Valg |
|---|---|
| Hvornår | **Lørdag kl. 04:00**, varsel **fredag kl. 18:00**. Kritiske sikkerhedsrettelser installeres stadig hver nat uden varsel, men genstarten venter til lørdag |
| Docker | Automatisk opdatering + tjek af health + automatisk rollback. **Undtagen Immich**: kun besked om ny version, jeg opdaterer selv |
| Besked | Discord via `notify` fra [[17 - Notifikationer (Discord)]]. Varsel og opsummering i `#status`, fejl i `#alarm` med @ |
| Sikring | **LVM-snapshot** af `/` før hver opdatering. Det slettes, næste gang der laves en backup, der virker. Indtil der er backup, erstattes det hver lørdag |
| Varsel | Liste over det, der opdateres, og mulighed for at aflyse med `sudo update-skip` |
| Andre programmer | Ingen ændring. Snaps og Claude Code opdaterer stadig sig selv, herdr og lazydocker opdateres manuelt |

## Overblik

```
Hver nat ~06:00   unattended-upgrades: kun sikkerhedsrettelser, ingen genstart
                  └─ fejler den → ua-check → #alarm

Fredag 18:00      server-update preview
                  ├─ apt update + liste over pakker
                  ├─ docker compose pull (henter kun, genstarter intet)
                  ├─ Immich: kørende version vs. nyeste på GitHub
                  └─ #status: "I morgen kl. 04 opdateres …  Aflys: sudo update-skip"

Lørdag 04:00      server-update run
                  ├─ aflyst? → besked og stop
                  ├─ fejlede sidste uge og er ikke løst? → stop (snapshot bevares)
                  ├─ 1. LVM-snapshot af / (+ kopi af /boot)  ── fejler → stop, intet opdateret
                  ├─ 2. apt full-upgrade                      ── fejler → #alarm, ingen genstart
                  ├─ 3. Docker: pull → up → vent på healthy   ── fejler → rollback + #alarm
                  ├─ 4. Immich: kun besked om ny version
                  ├─ 5. opsummering i #status
                  └─ 6. genstart, hvis det kræves

Efter genstart    server-update after-reboot (3 min. efter boot)
                  └─ services og containere OK? → #status, ellers #alarm
```

## Hvad jeg får besked om

| Hvornår | Kanal | Indhold |
|---|---|---|
| Fredag kl. 18 | `#status` | Pakker og images der opdateres, om der kommer genstart, ny Immich-version |
| Når jeg kører `update-skip` | `#status` | Bekræftelse af, at lørdagens kørsel er aflyst |
| Lørdag, når den er færdig | `#status` | Opsummering: hvad der er opdateret, og hvad der fejlede |
| Et trin fejler | `#alarm` + @ | **Hvorfor** (årsag og loglinjer) og **hvad jeg skal gøre** (konkrete kommandoer) |
| Efter genstart | `#status` / `#alarm` | "Oppe igen" med kerneversion, eller hvad der ikke startede |
| De natlige sikkerhedsopdateringer fejler | `#alarm` + @ | Fejl fra loggen og hvad jeg skal gøre |
| Snapshottet er over 80 % fuldt | `#alarm` | Via `daily-check` |
| Lørdagsjobbet kørte slet ikke (valgfrit) | healthchecks.io | Se trin 6 |

---

## Forudsætninger

- [ ] [[17 - Notifikationer (Discord)]] afsnit 1–3 er sat op: `/etc/notify.env` findes, og `notify -c status "Test"` virker
- [ ] Afsnit 6 (`daily-check`) er sat op (rettes i trin 7 herunder)
- [ ] Skærm og tastatur til serveren og Ubuntu-USB'en fra [[01 - Forberedelse og USB]] (kun til trin 1)

## Trin 1 – Gør plads til snapshots (én gang)

**Problemet:** Et LVM-snapshot skal ligge i samme volume group som det, der tages snapshot af. I dag fylder `ubuntu-lv` hele `ubuntu-vg` (220,5 GB), så der er 0 fri plads. `/` bruger kun 21 GB, så den formindskes til **170 GB**. Det giver ca. 50 GB fri til snapshots.

ext4 kan kun gøres mindre, når den ikke er mountet. Derfor skal det gøres fra USB'en.

### 1.1 Før jeg starter

```fish
sudo vgs          # VFree er 0
sudo lvs
df -h /           # Used skal være langt under 170G
```

Lav en ekstra kopi af det vigtigste på Toshiba-disken. Formindskelse er sikkert, når det gøres rigtigt, men der er ingen backup endnu:

```fish
sudo docker compose -f ~/docker/immich/compose.yaml stop
sudo tar -czf /mnt/toshiba/homeserver-foer-lvreduce.tar.gz -C / etc home/simon/docker
sudo docker compose -f ~/docker/immich/compose.yaml start
```

### 1.2 Fra USB'en

1. Sæt USB'en i, genstart, og boot fra den (boot-menuen, typisk F11/F12)
2. I Ubuntu Server-installeren: **Help** (øverst til højre) → **Enter shell**
3. Kør:

```bash
vgchange -ay ubuntu-vg
e2fsck -f /dev/ubuntu-vg/ubuntu-lv
lvreduce --resizefs -L 170G /dev/ubuntu-vg/ubuntu-lv
vgs                      # VFree skal nu være ca. 50G
```

`--resizefs` formindsker først filsystemet og derefter volumet. Rækkefølgen er vigtig, og det er derfor, kommandoen gør begge dele.

4. Tag USB'en ud, og skriv `reboot`

### 1.3 Tjek

```fish
df -h /           # Size ca. 167G
sudo vgs          # VFree ca. 50G
sudo docker ps    # alt kører
```

## Trin 2 – Natlige sikkerhedsopdateringer: genstart til lørdag + besked ved fejl

### 2.1 Kun sikkerhedsrettelser om natten

Tjek, at unattended-upgrades kun tager sikkerhedsrettelser (det er standard):

```fish
grep -A8 'Allowed-Origins' /etc/apt/apt.conf.d/50unattended-upgrades
```

Kun linjerne med `-security` og `ESM` må være uden `//` foran. `-updates` skal være udkommenteret. Resten klarer lørdagens kørsel.

### 2.2 Ingen automatisk genstart om natten

```fish
sudo micro /etc/apt/apt.conf.d/52unattended-upgrades-local
```

```
Unattended-Upgrade::Automatic-Reboot "false";
```

Fjern linjen med `Automatic-Reboot-Time`. Genstarten sker nu lørdag kl. 04, når `server-update` ser `/var/run/reboot-required`.

### 2.3 Besked hvis de natlige opdateringer fejler

```fish
sudo micro /usr/local/sbin/ua-check
```

```bash
#!/usr/bin/env bash
# Kaldes af systemd efter de natlige sikkerhedsopdateringer (apt-daily-upgrade.service).
# systemd sætter SERVICE_RESULT og EXIT_STATUS.
export PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
LOG=/var/log/unattended-upgrades/unattended-upgrades.log

errs=$(grep -E "^$(date +%F).*ERROR" "$LOG" 2>/dev/null | tail -5)

if [ "${SERVICE_RESULT:-success}" != success ] || [ -n "$errs" ]; then
  notify -l alarm "Natlige sikkerhedsopdateringer fejlede" "**Hvorfor:**
systemd: \`${SERVICE_RESULT:-?}\` (exit \`${EXIT_STATUS:-?}\`)
\`\`\`
${errs:-$(tail -8 "$LOG" 2>/dev/null)}
\`\`\`
**Hvad jeg skal gøre:**
1. Læs loggen: \`less $LOG\`
2. Blev dpkg afbrudt: \`sudo dpkg --configure -a\`
3. Test igen: \`sudo unattended-upgrade --dry-run --debug\`
4. Lørdagens opdatering retter det tit selv. Kommer fejlen igen, så spørg Claude med loggen."
fi
```

```fish
sudo chmod 755 /usr/local/sbin/ua-check
sudo systemctl edit apt-daily-upgrade.service
```

Skriv i den tomme del øverst:

```ini
[Service]
ExecStopPost=/usr/local/sbin/ua-check
```

`ExecStopPost` kører, uanset om servicen lykkes eller fejler.

**Test:**

```fish
sudo env SERVICE_RESULT=exit-code EXIT_STATUS=1 /usr/local/sbin/ua-check
```

→ Der skal komme en alarm i `#alarm`.

## Trin 3 – Konfiguration

```fish
sudo micro /etc/server-update.conf
```

```bash
# Indstillinger til /usr/local/sbin/server-update
VG=ubuntu-vg
LV=ubuntu-lv
SNAP=pre-update            # navnet på snapshottet
SNAP_SIZE=20G              # plads til ændringer, mens snapshottet findes
DOCKER_DIR=/home/simon/docker
AUTO_PROJECTS="uptime-kuma"   # opdateres automatisk med rollback. Nextcloud tilføjes her senere
IMMICH_URL=http://localhost:2283
HEALTH_TIMEOUT=300         # sekunder en container har til at blive healthy
```

> [!note] Pi-hole er ikke med
> Pi-hole fjernes efter [[10 - Immich, Pi-hole og Nextcloud#2. Pi-hole – fjernes igen]] og bliver derfor ikke opdateret.

> [!tip] Nextcloud senere
> Nextcloud kan ikke springe en hovedversion over. Brug et tag med hovedversionen (fx `nextcloud:31`) i stedet for `latest`, så den automatiske opdatering kun tager mindre opdateringer.

## Trin 4 – `server-update`

```fish
sudo micro /usr/local/sbin/server-update
```

```bash
#!/usr/bin/env bash
# Planlagt opdatering af homeserver. Køres som root af cron.
#   server-update preview       varsel dagen før (fredag kl. 18)
#   server-update run           selve opdateringen (lørdag kl. 04)
#   server-update after-reboot  tjek efter genstart (fra @reboot)
# Guide: Obsidian → Server Opsætning/Forberedelser/Server opdaterings strategi
set -uo pipefail
export PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
export DEBIAN_FRONTEND=noninteractive
source /etc/server-update.conf

MODE="${1:-}"
case "$MODE" in
  preview|run|after-reboot) ;;
  *) echo "Brug: server-update preview|run|after-reboot" >&2; exit 2 ;;
esac

STATE=/var/lib/server-update
LOGDIR=/var/log/server-update
mkdir -p "$STATE" "$LOGDIR"
LOG="$LOGDIR/$(date +%F_%H%M)-$MODE.log"
exec >>"$LOG" 2>&1
find "$LOGDIR" -name '*.log' -mtime +90 -delete

# Kun én kørsel ad gangen
exec 9>/run/server-update.lock
flock -n 9 || { echo "Kører allerede"; exit 0; }

echo "=== server-update $MODE $(date) ==="
errors=()
report=()

# fail "Trin" "Hvorfor" "Hvad jeg skal gøre"
fail() {
  errors+=("$1")
  echo "FEJL: $1 – $2"
  notify -l alarm "Opdatering fejlede: $1" "**Hvorfor:**
$2

**Hvad jeg skal gøre:**
$3

Log: \`$LOG\`"
}

# Sætter WHY og WHAT ud fra apt's output
explain_apt() {
  local out=$1
  if grep -qiE 'Could not resolve|Temporary failure resolving|Failed to fetch' "$out"; then
    WHY='Serveren kunne ikke hente pakker (netværk eller DNS).'
    WHAT='Tjek `ping -c1 archive.ubuntu.com` og `resolvectl status`. Virker nettet igen: `sudo server-update run`.'
  elif grep -qiE 'No space left' "$out"; then
    WHY='Disken er fuld.'
    WHAT='Find det, der fylder: `sudo ncdu /`. Ryd op med `sudo apt clean` og `sudo docker system prune`. Kør så `sudo server-update run`.'
  elif grep -qiE 'Could not get lock|dpkg was interrupted' "$out"; then
    WHY='apt/dpkg var låst, eller en tidligere installation blev afbrudt.'
    WHAT='`sudo dpkg --configure -a`, så `sudo apt -f install`, og til sidst `sudo server-update run`.'
  elif grep -qiE 'held broken packages|unmet dependencies' "$out"; then
    WHY='Nogle pakker kræver andre pakker, som ikke kan installeres.'
    WHAT='`sudo apt -f install`. Hjælper det ikke, så vent en uge (tit er en udgivelse fra Ubuntu ikke helt færdig), eller spørg Claude med loggen.'
  else
    WHY="Ukendt fejl. Sidste linjer:
\`\`\`
$(grep -vE '^(Get|Hit|Ign):' "$out" | tail -8)
\`\`\`"
    WHAT='Kør `sudo apt full-upgrade`, og læs fejlen. Er systemet i stykker: rul tilbage (guiden, afsnit Rollback).'
  fi
}

# Immich: kørende version vs. nyeste udgivelse
immich_status() {
  local cur new
  cur=$(curl -fsS -m 10 "$IMMICH_URL/api/server/version" | jq -r '"v\(.major).\(.minor).\(.patch)"') \
    || { echo "kunne ikke læse versionen (kører Immich?)"; return; }
  new=$(curl -fsS -m 10 https://api.github.com/repos/immich-app/immich/releases/latest | jq -r .tag_name) \
    || { echo "$cur (kunne ikke tjekke GitHub)"; return; }
  if [ "$cur" = "$new" ]; then
    echo "$cur, nyeste version"
  else
    echo "**$cur → $new**, opdateres ikke automatisk. Release notes: https://github.com/immich-app/immich/releases/tag/$new (se guidens afsnit *Immich manuelt*)"
  fi
}

# Henter nye images (genstarter intet) og fortæller, om der er nyt
docker_pending() {
  local p=$1 c ref id new=()
  cd "$DOCKER_DIR/$p" 2>/dev/null || { echo "mappen findes ikke"; return; }
  docker compose pull -q >/dev/null 2>&1 || { echo "kunne ikke tjekke (pull fejlede)"; return; }
  for c in $(docker compose ps -q); do
    read -r ref id < <(docker inspect -f '{{.Config.Image}} {{.Image}}' "$c")
    [ "$(docker image inspect -f '{{.Id}}' "$ref")" != "$id" ] && new+=("$ref")
  done
  if (( ${#new[@]} )); then echo "ny version af ${new[*]}"; else echo "intet nyt"; fi
}

# Venter på, at alle containere i projektet (cwd) kører og er healthy
wait_healthy() {
  local end=$((SECONDS + HEALTH_TIMEOUT)) c s ok
  sleep 30
  while (( SECONDS < end )); do
    ok=1
    for c in $(docker compose ps -aq); do
      s=$(docker inspect -f '{{.State.Status}}/{{if .State.Health}}{{.State.Health.Status}}{{else}}none{{end}}' "$c")
      [[ $s == running/healthy || $s == running/none ]] || ok=0
    done
    (( ok )) && return 0
    sleep 10
  done
  return 1
}

# ---------- preview ----------
preview() {
  local out pkgs n msg="" p
  out=$(mktemp)
  if ! apt-get update -q >"$out" 2>&1; then
    explain_apt "$out"
    fail "Varsel: apt update" "$WHY" "$WHAT"
  fi
  cat "$out"; rm -f "$out"

  pkgs=$(apt list --upgradable 2>/dev/null | tail -n +2 | cut -d/ -f1)
  n=$(grep -c . <<<"$pkgs")
  if (( n )); then
    msg+="**Ubuntu ($n pakker):** $(head -25 <<<"$pkgs" | tr '\n' ' ')"
    (( n > 25 )) && msg+="… og $((n - 25)) mere"
  else
    msg+="**Ubuntu:** intet nyt"
  fi
  msg+=$'\n'

  if [ -f /var/run/reboot-required ] || grep -qE '^linux-(image|modules)' <<<"$pkgs"; then
    msg+=$'**Genstart:** ja, ca. kl. 04:15\n'
  else
    msg+=$'**Genstart:** sandsynligvis ikke\n'
  fi

  for p in $AUTO_PROJECTS; do
    msg+="**$p:** $(docker_pending "$p")"$'\n'
  done
  msg+="**Immich:** $(immich_status)"$'\n\n'

  if [ -f "$STATE/skip" ]; then
    msg+="⏭️ Allerede aflyst. Fortryd: \`sudo rm $STATE/skip\`"
  else
    msg+="Aflys ugens kørsel: \`sudo update-skip\`"
  fi
  notify -c status "Opdatering i morgen (lørdag) kl. 04:00" "$msg"
}

# ---------- run ----------
make_snapshot() {
  if lvs "$VG/$SNAP" >/dev/null 2>&1; then
    lvremove -y "$VG/$SNAP" || return 1
  fi
  # /boot ligger på sin egen partition og kommer ikke med i snapshottet
  tar --exclude=boot/efi -czf /var/backups/boot-pre-update.tar.gz -C / boot || return 1
  sync
  lvcreate -y -s -L "$SNAP_SIZE" -n "$SNAP" "$VG/$LV" || return 1
}

apt_upgrade() {
  local out n
  out=$(mktemp)
  if ! apt-get update -q >"$out" 2>&1; then
    cat "$out"; explain_apt "$out"; rm -f "$out"
    fail "Ubuntu: apt update" "$WHY" "$WHAT"
    return 1
  fi
  cat "$out"
  n=$(apt list --upgradable 2>/dev/null | tail -n +2 | grep -c .)
  if apt-get -y -q -o DPkg::Lock::Timeout=600 \
       -o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold \
       full-upgrade >"$out" 2>&1; then
    cat "$out"; rm -f "$out"
    apt-get -y -q autoremove --purge
    report+=("🐧 Ubuntu: $n pakker opdateret")
  else
    cat "$out"; explain_apt "$out"; rm -f "$out"
    fail "Ubuntu: apt full-upgrade" "$WHY" "$WHAT"
    return 1
  fi
}

update_project() {
  local p=$1 c ref id changed=0 logs
  local -A old=()
  if ! cd "$DOCKER_DIR/$p" 2>/dev/null; then
    fail "Docker: $p" "Mappen \`$DOCKER_DIR/$p\` findes ikke." 'Ret `AUTO_PROJECTS` i `/etc/server-update.conf`.'
    return
  fi
  for c in $(docker compose ps -q); do
    read -r ref id < <(docker inspect -f '{{.Config.Image}} {{.Image}}' "$c")
    old[$ref]=$id
  done
  if (( ${#old[@]} == 0 )); then
    report+=("🐳 $p: kører ikke, sprunget over")
    return
  fi
  if ! docker compose pull -q; then
    fail "Docker: $p" "Kunne ikke hente nye images (registry nede, netværk, eller tagget findes ikke mere)." \
      "Prøv \`cd $DOCKER_DIR/$p && sudo docker compose pull\`. Containerne kører videre på den gamle version."
    return
  fi
  for ref in "${!old[@]}"; do
    [ "$(docker image inspect -f '{{.Id}}' "$ref")" != "${old[$ref]}" ] && changed=1
  done
  if (( ! changed )); then
    report+=("🐳 $p: intet nyt")
    return
  fi

  docker compose up -d
  if wait_healthy; then
    report+=("🐳 $p: opdateret")
    return
  fi

  # Rollback: peg tagget tilbage på det gamle image og start igen
  logs=$(docker compose logs --tail 20 2>&1 | tail -20)
  for ref in "${!old[@]}"; do docker tag "${old[$ref]}" "$ref"; done
  docker compose up -d --pull never
  if wait_healthy; then
    fail "Docker: $p" "Den nye version blev ikke healthy inden for $HEALTH_TIMEOUT sek. **Den er rullet tilbage, og den gamle version kører igen.**
\`\`\`
$logs
\`\`\`" "Ikke akut. Læs release notes for $p. Næste lørdag prøver den igen. Vil jeg blive på den gamle version, så sæt et fast versionstag i \`$DOCKER_DIR/$p/compose.yaml\`."
  else
    fail "Docker: $p" "Den nye version blev ikke healthy, og **den gamle version starter heller ikke**.
\`\`\`
$logs
\`\`\`" "\`cd $DOCKER_DIR/$p && sudo docker compose logs --tail 50\`. Kan jeg ikke finde fejlen: rul hele \`/\` tilbage (guiden, afsnit Rollback)."
  fi
}

run() {
  local p apt_ok=1 pk level=ok title="Opdatering færdig"

  if [ -f "$STATE/skip" ]; then
    rm -f "$STATE/skip"
    notify -c status "Opdatering sprunget over" "Aflyst med \`update-skip\`. Næste kørsel er næste lørdag kl. 04:00."
    exit 0
  fi

  if [ -f "$STATE/last-failed" ]; then
    fail "Start" "Sidste opdatering fejlede og er ikke markeret som løst. Der opdateres ikke, så snapshottet fra dengang bevares, og jeg stadig kan rulle tilbage." \
      'Løs fejlen fra sidst (se den tidligere besked i #alarm). Kør så `sudo rm /var/lib/server-update/last-failed` og evt. `sudo server-update run`.'
    exit 1
  fi

  # Sidste uges gamle images (bruges ikke længere til rollback)
  docker image prune -f

  # 1. Snapshot – uden sikring, ingen opdatering
  if ! make_snapshot; then
    fail "Snapshot" "Kunne ikke lave snapshot af \`/\`. **Der er ikke opdateret noget.**
\`\`\`
$(tail -5 "$LOG")
\`\`\`" "Tjek fri plads med \`sudo vgs\` (VFree skal være mindst $SNAP_SIZE) og \`sudo lvs\`. Kør så \`sudo server-update run\`."
    exit 1
  fi
  report+=("📸 Snapshot \`$VG/$SNAP\` lavet")

  # 2. Ubuntu
  apt_upgrade || apt_ok=0

  # 3. Docker
  for p in $AUTO_PROJECTS; do update_project "$p"; done

  # 4. Immich – kun besked
  report+=("👀 Immich: $(immich_status)")

  docker ps --format '{{.Names}}' | sort > "$STATE/running-before"
  (( ${#errors[@]} )) && touch "$STATE/last-failed"

  # 5. Genstart? Kun hvis apt gik godt
  if [ -f /var/run/reboot-required ]; then
    pk=$(sort -u /var/run/reboot-required.pkgs 2>/dev/null | tr '\n' ' ')
    if (( apt_ok )); then
      touch "$STATE/rebooting"
      report+=("🔄 Genstarter nu (${pk:-ukendt}). Der kommer en besked, når serveren er oppe igen.")
    else
      report+=("⚠️ Genstart påkrævet, men springes over, fordi apt fejlede. Ret fejlen først, og kør så \`sudo reboot\`.")
    fi
  fi

  if (( ${#errors[@]} )); then level=warn; title="Opdatering færdig med ${#errors[@]} fejl"; fi
  notify -c status -l "$level" "$title" "$(printf '%s\n' "${report[@]}")"

  [ -f "$STATE/rebooting" ] && systemctl reboot
}

# ---------- after-reboot ----------
after_reboot() {
  local failed missing unhealthy
  [ -f "$STATE/rebooting" ] || exit 0
  rm -f "$STATE/rebooting"

  failed=$(systemctl --failed --no-legend --plain | awk '{print $1}' | tr '\n' ' ')
  missing=$(comm -23 "$STATE/running-before" <(docker ps --format '{{.Names}}' | sort) | tr '\n' ' ')
  unhealthy=$(docker ps --filter health=unhealthy --format '{{.Names}}' | tr '\n' ' ')

  if [ -z "$failed$missing$unhealthy" ]; then
    notify -c status -l ok "Oppe igen efter opdatering" "Kerne: \`$(uname -r)\`. Alle services og containere kører."
  else
    touch "$STATE/last-failed"
    fail "Efter genstart" "Kerne: \`$(uname -r)\`
${failed:+Fejlede services: \`$failed\`
}${missing:+Containere der ikke kører: \`$missing\`
}${unhealthy:+Containere der er unhealthy: \`$unhealthy\`}" \
"1. Services: \`systemctl --failed\` og \`journalctl -b -u <service>\`
2. Containere: \`sudo docker logs <navn>\` og \`cd ~/docker/<app> && sudo docker compose up -d\`
3. Er det kernen: vælg den forrige kerne i GRUB (*Advanced options for Ubuntu*)
4. Kan det ikke rettes: rul tilbage (guiden, afsnit Rollback)
5. Når alt virker: \`sudo rm /var/lib/server-update/last-failed\`"
  fi
}

case "$MODE" in
  preview) preview ;;
  run) run ;;
  after-reboot) after_reboot ;;
esac
```

```fish
sudo chmod 755 /usr/local/sbin/server-update
```

**Hvordan Docker-rollback virker:** Før `pull` gemmer scriptet ID'et på det image, hver container kører på. Bliver de nye containere ikke `healthy` inden for 5 minutter, sættes tagget (fx `louislam/uptime-kuma:2`) tilbage til det gamle ID, og `docker compose up -d --pull never` starter den gamle version igen. Det gamle image slettes først ved næste lørdags kørsel (`docker image prune`).

## Trin 5 – `update-skip`

```fish
sudo micro /usr/local/sbin/update-skip
```

```bash
#!/usr/bin/env bash
# Aflyser næste planlagte opdatering. Brug: sudo update-skip
set -euo pipefail
mkdir -p /var/lib/server-update
touch /var/lib/server-update/skip
notify -c status "Ugens opdatering er aflyst" "Kører igen næste lørdag kl. 04:00. Fortryd: \`sudo rm /var/lib/server-update/skip\`"
```

```fish
sudo chmod 755 /usr/local/sbin/update-skip
```

## Trin 6 – Cron

```fish
sudo micro /etc/cron.d/server-update
```

```cron
# Planlagt opdatering – se Obsidian: Forberedelser/Server opdaterings strategi
0 18 * * 5  root  /usr/local/sbin/server-update preview
0 4  * * 6  root  /usr/local/sbin/server-update run
@reboot     root  sleep 180 && /usr/local/sbin/server-update after-reboot
```

Filen skal slutte med en tom linje.

**Valgfrit: besked hvis lørdagsjobbet slet ikke kører** (fx hvis serveren var slukket). Lav et check på healthchecks.io som i [[17 - Notifikationer (Discord)#7. healthchecks.io – når serveren er HELT nede]], med *Period* 1 uge og *Grace* 2 timer, og ret linjen:

```cron
0 4  * * 6  root  /usr/local/sbin/server-update run; curl -fsS -m 10 --retry 3 -o /dev/null https://hc-ping.com/<uuid-server-update>/$?
```

> Ved en genstart når curl ikke at sende ping, fordi serveren genstarter først. Brug derfor ikke exit-koden alene til at vurdere en kørsel. healthchecks.io skal kun fange, at jobbet slet ikke kørte.

## Trin 7 – Ret `daily-check`

I `/usr/local/bin/daily-check` fra [[17 - Notifikationer (Discord)#6. Dagligt tjek – ting der kræver handling]]:

**Punkt 1** ville nu klage hver dag fra en sikkerhedsrettelse til lørdag. Det skal kun klage, hvis genstarten har ventet mere end en uge (dvs. lørdagens genstart blev ikke til noget):

```bash
# 1. Genstart påkrævet og ikke klaret af lørdagens opdatering
if [ -n "$(find /var/run/reboot-required -mtime +7 2>/dev/null)" ]; then
  pkgs=$(sort -u /var/run/reboot-required.pkgs 2>/dev/null | tr '\n' ' ')
  problems+=("🔄 Genstart har ventet over en uge (${pkgs:-ukendt}) → \`sudo reboot\`")
fi
```

**Nyt punkt 6** – snapshottet må ikke løbe fuldt (ved 100 % er det ubrugeligt):

```bash
# 6. Snapshot før opdatering
if snap=$(lvs --noheadings -o data_percent ubuntu-vg/pre-update 2>/dev/null); then
  pct=${snap// /}; pct=${pct%%.*}
  (( pct >= 80 )) && problems+=("📸 Snapshot \`pre-update\` er ${pct} % fuldt → \`sudo lvextend -L +10G ubuntu-vg/pre-update\` eller slet det: \`sudo lvremove ubuntu-vg/pre-update\`")
fi
```

## Trin 8 – Uptime Kuma: vedligeholdelsesvindue

Så Uptime Kuma ikke sender alarmer, mens serveren genstarter:

**Maintenance** → **Add Maintenance**
- Title: `Ugentlig opdatering`
- Strategy: **Recurring – Day of Week**, lørdag
- Tid: 04:00–04:45
- Affected monitors: alle

## Trin 9 – Test

### 9.1 Varsel

```fish
sudo server-update preview
```

→ `#status`: "Opdatering i morgen (lørdag) kl. 04:00" med liste. Loggen ligger i `/var/log/server-update/`.

### 9.2 Aflys

```fish
sudo update-skip
sudo server-update run
```

→ Først "Ugens opdatering er aflyst", så "Opdatering sprunget over". Der er ikke opdateret noget.

### 9.3 Første rigtige kørsel (mens jeg ser på)

Tilføj midlertidigt et projekt, der ikke findes, så jeg også ser en fejlbesked:

```fish
sudo micro /etc/server-update.conf     # AUTO_PROJECTS="uptime-kuma findes-ikke"
sudo server-update run
sudo lvs                                # pre-update findes
```

→ En alarm for `findes-ikke` i `#alarm` og en opsummering "færdig med 1 fejl" i `#status`. Kræves der genstart, genstarter serveren, og 3 minutter senere kommer "Oppe igen".

Ryd op bagefter:

```fish
sudo micro /etc/server-update.conf     # AUTO_PROJECTS="uptime-kuma"
sudo rm /var/lib/server-update/last-failed
```

### 9.4 Øv rollback én gang (anbefales)

Så jeg ved, at det virker, før jeg får brug for det:

```fish
echo før | sudo tee /root/rollback-test
sudo lvcreate -s -L 5G -n rollback-test ubuntu-vg/ubuntu-lv
echo efter | sudo tee /root/rollback-test
sudo lvconvert --merge ubuntu-vg/rollback-test
sudo reboot
```

Efter genstart:

```fish
sudo cat /root/rollback-test   # → før
sudo lvs                       # rollback-test er væk (det er flettet ind)
sudo rm /root/rollback-test
```

---

## Rollback – hele systemet tilbage til før opdateringen

Brug det kun, når Ubuntu er i stykker efter en opdatering, og jeg ikke kan rette det. Docker-containere rulles selv tilbage.

> [!warning] Det ruller **alt** på `/` tilbage
> Alt, der er skrevet siden lørdag kl. 04, forsvinder: nye billeder i Immich (de ligger stadig på telefonen og uploades igen), Uptime Kuma-historik, logs og git pulls. Toshiba-disken (`/mnt/toshiba`) bliver ikke rørt.

```fish
# 1. Hent den gamle /boot (den ligger ikke i snapshottet)
sudo mkdir -p /mnt/snap
sudo mount -o ro /dev/ubuntu-vg/pre-update /mnt/snap
sudo tar -xzf /mnt/snap/var/backups/boot-pre-update.tar.gz -C /
sudo umount /mnt/snap

# 2. Flet snapshottet tilbage – sker ved næste opstart
sudo lvconvert --merge ubuntu-vg/pre-update
sudo reboot
```

Efter genstart:

```fish
uname -r          # den gamle kerne
sudo lvs          # pre-update er væk
sudo rm /var/lib/server-update/last-failed
```

Kan serveren slet ikke starte: vælg den forrige kerne i GRUB (*Advanced options for Ubuntu*). Virker det heller ikke: boot fra USB'en (som i trin 1.2), og kør `vgchange -ay ubuntu-vg` og `lvconvert --merge ubuntu-vg/pre-update`. Genstart derefter.

## Immich manuelt

Når varslet eller opsummeringen siger **vX → vY**:

1. Læs release notes for **alle** versioner mellem den nuværende og den nye. Kig efter *Breaking changes*
2. Ret `compose.yaml`/`.env`, hvis release notes beder om det
3. Lav et snapshot (der er plads til det ved siden af `pre-update`):

```fish
sudo lvcreate -s -L 20G -n pre-immich ubuntu-vg/ubuntu-lv
cd ~/docker/immich
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps          # alle healthy?
```

4. Tjek i appen og på `http://homeserver:2283`
5. Virker det et par dage efter: `sudo lvremove ubuntu-vg/pre-immich`. Går det galt: samme fremgangsmåde som under Rollback, bare med `pre-immich`

`IMMICH_VERSION=v2` i `.env` betyder, at `pull` tager den nyeste 2.x. Vil jeg ramme en bestemt version, så sæt fx `IMMICH_VERSION=v2.4.0`.

> [!important] Status 01-12-2026: v2.7.5 kører, v3.4.2 er nyeste
> Skiftet til v3 er en ny hovedversion. Den kommer **ikke** med `pull`, så længe der står `IMMICH_VERSION=v2`. Læs v3-release notes (især migreringen), ret `IMMICH_VERSION=v3` i `~/docker/immich/.env`, og sammenlign `compose.yaml` med den nyeste fra Immich, før jeg følger trinene ovenfor.

## Når backup er sat op

Snapshottet skal slettes, når der er lavet en backup, der virker (se [[14 - Næste skridt]]). Tilføj til sidst i backup-scriptet, **efter** backuppen og `restic check` er gået godt:

```bash
# Backuppen virker → snapshottet fra lørdag er ikke længere nødvendigt
if [ ! -f /var/lib/server-update/last-failed ] && lvs ubuntu-vg/pre-update >/dev/null 2>&1; then
  lvremove -y ubuntu-vg/pre-update && notify -c status "Snapshot slettet" "Backup OK, så \`pre-update\` er fjernet."
fi
```

Fejlede sidste opdatering, bliver snapshottet liggende, til jeg har løst det.

## Det opdateres ikke af planen

| Program | Hvordan det opdateres |
|---|---|
| Snaps (`snapd`, `core24`, `hwctl`) | Opdaterer selv, når som helst, uden besked |
| Claude Code | Opdaterer selv i baggrunden |
| herdr, lazydocker | Manuelt (`~/.local/bin`) |
| Firmware (`fwupd`) | Manuelt: `fwupdmgr get-updates` |
| Immich | Manuelt, se ovenfor. Jeg får besked hver fredag og lørdag |

## Fejlfinding

| Problem | Løsning |
|---|---|
| Intet varsel fredag | `sudo ls /var/log/server-update/`. Er der ingen log, så tjek `/etc/cron.d/server-update` (filnavn uden punktum, slutter med en tom linje). Kør `sudo server-update preview` manuelt |
| "Kører allerede" i loggen | En kørsel hænger: `ps aux \| grep server-update` |
| Snapshot fejler: `Insufficient free space` | `sudo vgs`. Gamle snapshots: `sudo lvs`, og slet dem, der ikke bruges (`sudo lvremove ubuntu-vg/<navn>`) |
| Den kører ikke lørdag: "Sidste opdatering fejlede" | Det er med vilje. Løs den gamle fejl, og kør `sudo rm /var/lib/server-update/last-failed` |
| Ingen "Oppe igen" efter genstart | `sudo ls /var/lib/server-update/` (findes `rebooting` stadig?) og `grep CRON /var/log/syslog` |
| Discord-beskeder kommer ikke | `sudo notify -c status "test"`. Se fejlfinding i [[17 - Notifikationer (Discord)]] |

## Tjekliste

- [ ] Forudsætninger: `notify` og `daily-check` fra guide 17
- [ ] Trin 1: `/` formindsket til 170G, `sudo vgs` viser ca. 50G fri
- [ ] Trin 2: genstart om natten slået fra, `ua-check` sat op og testet
- [ ] Trin 3: `/etc/server-update.conf`
- [ ] Trin 4: `/usr/local/sbin/server-update`
- [ ] Trin 5: `/usr/local/sbin/update-skip`
- [ ] Trin 6: `/etc/cron.d/server-update` (+ evt. healthchecks.io)
- [ ] Trin 7: `daily-check` punkt 1 rettet og punkt 6 tilføjet
- [ ] Trin 8: vedligeholdelsesvindue i Uptime Kuma
- [ ] Trin 9: test af varsel, aflysning, første kørsel og rollback
- [ ] Opdater [[homeserver]] (kør `/server-opsaetning`) og flyt guiden til en nummereret guide i [[00 - Oversigt]]
