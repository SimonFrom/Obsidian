---
tags: [server, homelab, forberedelse, backup, immich]
oprettet: 2026-12-01
status: planlagt
---

# Backup af billeder

← [[Forberedelser - Oversigt]] | Server: [[homeserver]] | Immich: [[10 - Immich, Pi-hole og Nextcloud#1. Immich]]

Jeg vil sikre mine billeder bedst muligt.
Min umiddelbare plan er:
- Alt fra telefonerne bliver uploadet til immich og ligger på hardisken på serveren.
- Derudover vil jeg opsætte et cronjob der tager ImmichBackup mappen og zipper den og uploader den til mit Google Drive.

Hvis du har andre løsninger eller ideer så kom med dem

---

## Hvad der er i dag (01-12-2026)

| Hvad | Hvor | Størrelse |
|---|---|---|
| Immichs billeder og videoer (`UPLOAD_LOCATION`) | `/mnt/toshiba/ImmichBackup` på Toshiba-disken (USB, 1 TB, NTFS) | 183 MB |
| Immichs database (`DB_DATA_LOCATION`) | `~/docker/immich/postgres` på den interne SSD | lille |
| Andre fotomapper, **kun** på Toshiba-disken | `Foto`, `RAW 2023`, `RAW Rod`, `Mads Og Caroline Bryllup`, `Theo`, `Til aflevering`, `Rekonstrueret-*` | ca. 135 GB |
| Gammel kopi fra før Immich blev flyttet til Toshiba | `~/docker/immich/library` | 183 MB (samme indhold) |

Lige nu findes billederne ét sted på serveren: Toshiba-disken. Er de slettet fra telefonen, er det den eneste kopi. En gammel 2,5" USB-disk er det, der oftest går i stykker.

## Min plan – og hvad jeg ændrer

Idéen er god: Immich på serveren plus en kopi uden for huset på Google Drive. Men at zippe hele mappen hver nat giver nogle problemer:

| Zip hver nat | Problem |
|---|---|
| Hele mappen pakkes og uploades hver gang | Med 100 GB billeder er det 100 GB upload hver nat. Billeder kan ikke komprimeres, så zip sparer ingenting |
| Kun den nyeste zip | Sletter jeg et billede ved en fejl (eller Immich gør), er det også væk fra næste nats zip. Gemmer jeg flere zip-filer, fylder de det hele mange gange |
| Ukrypteret | Google kan se alle billeder |
| Databasen | Albums, personer og ansigter ligger i databasen, ikke i mappen. Den skal med |
| Kun to kopier | Telefonen er ikke en kopi, når Immich-appen har ryddet op i den |

**I stedet:** [restic](https://restic.net) – et backupprogram, der kun uploader det, der er nyt, krypterer alt, før det forlader serveren, og gemmer "snapshots", så jeg kan hente et billede tilbage, som det så ud for en uge, en måned eller et år siden. restic kan bruge Google Drive via [rclone](https://rclone.org), så Google Drive bliver stadig stedet uden for huset.

## Beslutninger

| Spørgsmål | Valg |
|---|---|
| Værktøj | **restic** (krypteret, inkrementel, snapshots) med **rclone** som forbindelse til Google Drive |
| Kopier | 1) Toshiba-disken (originalen) 2) restic på den interne SSD 3) restic på Google Drive – *3-2-1-reglen*: 3 kopier, 2 forskellige diske, 1 uden for huset |
| Hvad kommer med | Hele `ImmichBackup` undtagen `thumbs` og `encoded-video` (Immich kan lave dem igen). Immichs egne database-dumps ligger i `ImmichBackup/backups` og kommer derfor med |
| Andre fotomapper (135 GB) | **Trin 11**, når der er plads på Google Drive. De ligger kun ét sted i dag, så det er vigtigt |
| Hvornår | Backup hver nat kl. **02:30** (efter Immichs database-dump kl. 02:00). Oprydning søndag kl. 05:30. Stikprøve af data d. 1. i måneden |
| Hvor længe gemmes snapshots | 7 dage, 5 uger, 12 måneder, 5 år |
| Besked | Fejl i `#alarm` via `notify` fra [[17 - Notifikationer (Discord)]]. Ugentlig status i `#status`. Virker også uden `notify` (så logges der bare) |
| Google Drive-adgang | rclone får kun adgang til de filer, den selv laver (`drive.file`), ikke resten af mit Drive |

## Overblik

```
Telefon ──Immich-app──► Immich ──► /mnt/toshiba/ImmichBackup      (kopi 1)
                                     │  kl. 02:00 Immich laver database-dump i backups/
                                     │
            kl. 02:30 backup-billeder (restic, kun det nye, krypteret)
                                     ├──► /var/backups/restic-billeder   (kopi 2, intern SSD)
                                     └──► Google Drive: homeserver-restic (kopi 3, uden for huset)
                                              │
            søndag 05:30  forget + prune + check ──► status i #status
            d. 1. kl. 06:30  læs 1/12 af alle data ──► hele backuppen er læst én gang om året
            fejl ──► #alarm (+ healthchecks.io, hvis serveren slet ikke kører)
```

---

## Forudsætninger

- [ ] Immich kører og bruger `/mnt/toshiba/ImmichBackup` (det gør den)
- [ ] Gerne: [[17 - Notifikationer (Discord)]] afsnit 1–3 (`notify`). Ellers kommer der bare ingen beskeder, før det er sat op
- [ ] Google-konto med plads. Gratis er 15 GB delt med Gmail og Google Fotos – nok til Immich nu, men ikke til de andre fotomapper
- [ ] Min primære PC (til at logge rclone ind på Google, trin 4)
- [ ] Et sted at gemme et password sikkert **uden for serveren** (password manager + papir)

## Trin 1 – Tjek at Immich laver database-dumps

1. `http://homeserver:2283` → **Administration** → **Settings** → **Backup Settings**
2. **Database Dump**: slået til, kl. `0 02 * * *` (hver nat kl. 02), behold **14**
3. Dagen efter (eller med det samme via **Administration** → **Job Queues** → **Create job** → backup af database, hvis min version har den):

```fish
ls -lh /mnt/toshiba/ImmichBackup/backups/
# immich-db-backup-…sql.gz
```

Der ligger kun `.immich` i dag, fordi Immich blev sat op i går eftermiddags.

## Trin 2 – Installer restic og rclone

```fish
sudo apt install -y restic rclone smartmontools
restic version
rclone version
```

`smartmontools` er til at holde øje med Toshiba-diskens helbred (trin 12).

> [!note] rclone-versionen
> Ubuntus rclone er 1.60 (fra 2022). Den virker fint til Google Drive. Giver login problemer, så installer den nyeste fra rclone.org i stedet: `sudo apt remove rclone`, og `curl https://rclone.org/install.sh | sudo bash`.

## Trin 3 – Password til backuppen

```fish
sudo mkdir -p /etc/restic
sudo chmod 700 /etc/restic
openssl rand -base64 32 | sudo tee /etc/restic/password >/dev/null
sudo chmod 600 /etc/restic/password
sudo cat /etc/restic/password
```

> [!danger] Gem passwordet uden for serveren – nu
> Alt i backuppen er krypteret med det password. Dør serveren, og passwordet kun lå på den, kan backuppen på Google Drive **aldrig** åbnes igen.
> - Læg det i min password manager (fx Bitwarden) **og** skriv det på papir.
> - **Ikke** i Obsidian – vaulten ligger på GitHub.

## Trin 4 – Forbind rclone til Google Drive

Serveren har ingen browser, så login sker på min primære PC.

**På min primære PC** (CachyOS):

```fish
sudo pacman -S rclone
```

**På serveren:**

```fish
sudo rclone config --config /etc/restic/rclone.conf
```

| rclone spørger | Svar |
|---|---|
| `n/s/q>` | `n` (new remote) |
| `name>` | `gdrive` |
| `Storage>` | `drive` (Google Drive) |
| `client_id>` / `client_secret>` | tom (Enter) |
| `scope>` | **`drive.file`** – rclone kan kun se de filer, den selv laver |
| `service_account_file>` | tom |
| `Edit advanced config?` | `n` |
| `Use web browser to automatically authenticate?` | **`n`** |

rclone skriver nu en kommando som `rclone authorize "drive" "eyJ…"`. **Kopiér den, og kør den på min primære PC.** Browseren åbner, jeg logger ind med Google og giver adgang. PC'en skriver en lang token – kopiér den tilbage til serveren ved `config_token>`.

| rclone spørger | Svar |
|---|---|
| `Configure this as a Shared Drive?` | `n` |
| `Keep this "gdrive" remote?` | `y` |
| `n/s/q>` | `q` |

Tjek:

```fish
sudo chmod 600 /etc/restic/rclone.conf
sudo rclone --config /etc/restic/rclone.conf about gdrive:    # Total / Used / Free
sudo rclone --config /etc/restic/rclone.conf lsd gdrive:      # tom, og det er rigtigt (drive.file)
```

> [!tip] Hvis det går langsomt
> rclones indbyggede Google-adgang deles af alle rclone-brugere og kan blive begrænset. Så kan jeg lave mit eget *client ID* ([rclone.org/drive/#making-your-own-client-id](https://rclone.org/drive/#making-your-own-client-id)) og køre `rclone config` igen. Husk at sætte appen til **In production** i Google Cloud Console, ellers udløber login efter 7 dage.

## Trin 5 – Opret de to backup-repos

```fish
sudo mkdir -p /var/backups/restic-billeder
sudo restic -r /var/backups/restic-billeder --password-file /etc/restic/password init
sudo RCLONE_CONFIG=/etc/restic/rclone.conf restic -r rclone:gdrive:homeserver-restic --password-file /etc/restic/password init
```

Begge skal skrive `created restic repository …`. På Google Drive dukker mappen `homeserver-restic` op – den indeholder kun krypterede filer.

## Trin 6 – Konfiguration

```fish
sudo micro /etc/restic/backup-billeder.conf
```

```bash
# Læses af /usr/local/sbin/backup-billeder
# Guide: Obsidian → Server Opsætning/Forberedelser/Backup af billeder
RESTIC_PASSWORD_FILE=/etc/restic/password
RCLONE_CONFIG=/etc/restic/rclone.conf

# = UPLOAD_LOCATION i ~/docker/immich/.env
IMMICH_DIR=/mnt/toshiba/ImmichBackup

# Kopi 2: intern SSD (hurtig gendannelse, hvis Toshiba-disken dør). Tom = slået fra
LOCAL_REPO=/var/backups/restic-billeder
LOCAL_PATHS=("$IMMICH_DIR")

# Kopi 3: Google Drive
DRIVE_REPO=rclone:gdrive:homeserver-restic
DRIVE_PATHS=("$IMMICH_DIR")
# Trin 11 – når der er plads på Google Drive:
# DRIVE_PATHS=("$IMMICH_DIR" "/mnt/toshiba/Foto" "/mnt/toshiba/RAW 2023" "/mnt/toshiba/RAW Rod" "/mnt/toshiba/Mads Og Caroline Bryllup" "/mnt/toshiba/Theo" "/mnt/toshiba/Til aflevering")

# Hvor længe snapshots gemmes
KEEP=(--keep-daily 7 --keep-weekly 5 --keep-monthly 12 --keep-yearly 5)

# healthchecks.io ping-URL (tom = slået fra), fx https://hc-ping.com/<uuid>
HC_URL=
```

Det, der ikke skal med:

```fish
sudo micro /etc/restic/excludes
```

```
# Immich laver dem selv igen
/mnt/toshiba/ImmichBackup/thumbs
/mnt/toshiba/ImmichBackup/encoded-video
# Windows-rester på NTFS-disken
$RECYCLE.BIN
System Volume Information
Thumbs.db
desktop.ini
```

```fish
sudo chmod 600 /etc/restic/backup-billeder.conf
```

## Trin 7 – `backup-billeder`

```fish
sudo micro /usr/local/sbin/backup-billeder
```

```bash
#!/usr/bin/env bash
# Backup af billeder med restic – til den interne SSD og Google Drive.
#   backup-billeder                      daglig backup (cron kl. 02:30)
#   backup-billeder prune                ryd op i gamle snapshots + check (cron søndag)
#   backup-billeder check-data           læs 1/12 af alle data (cron d. 1. i måneden)
#   backup-billeder restic local|drive …  kør restic direkte, fx: backup-billeder restic drive snapshots
# Guide: Obsidian → Server Opsætning/Forberedelser/Backup af billeder
set -uo pipefail
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

CONF=/etc/restic/backup-billeder.conf
# shellcheck source=/dev/null
source "$CONF" || { echo "Mangler $CONF"; exit 1; }
export RESTIC_PASSWORD_FILE RCLONE_CONFIG

mode=${1:-backup}

repo_for() {
  case ${1:-} in
    local) echo "$LOCAL_REPO" ;;
    drive) echo "$DRIVE_REPO" ;;
    *) echo "Ukendt repo '${1:-}' – brug local eller drive" >&2; return 1 ;;
  esac
}

# Manuel brug: ingen log og ingen lås (restic låser selv)
if [ "$mode" = restic ]; then
  repo=$(repo_for "${2:-}") || exit 1
  shift 2
  exec restic -r "$repo" "$@"
fi

LOG_DIR=/var/log/backup-billeder
mkdir -p "$LOG_DIR"
find "$LOG_DIR" -name '*.log' -mtime +90 -delete
LOG="$LOG_DIR/$(date +%F)-$mode.log"
if [ -t 1 ]; then exec > >(tee -a "$LOG") 2>&1; else exec >>"$LOG" 2>&1; fi

exec 9>/run/backup-billeder.lock
if ! flock -n 9; then echo "$(date '+%F %T') Kører allerede – springer over"; exit 0; fi
echo "=== $(date '+%F %T') $mode ==="

status() { echo "$2: ${3:-}"; if command -v notify >/dev/null; then notify -c status -l "$1" "$2" "${3:-}" || true; fi; }
alarm()  { echo "FEJL – $1: $2"; if command -v notify >/dev/null; then notify -l alarm "$1" "$2" || true; fi; }
hc()     { [ -z "${HC_URL:-}" ] || curl -fsS -m 10 --retry 3 -o /dev/null "$HC_URL${1:-}" || true; }

repos=()
[ -n "${LOCAL_REPO:-}" ] && repos+=(local)
repos+=(drive)

do_backup() {
  hc /start

  if ! mountpoint -q /mnt/toshiba || [ ! -f "$IMMICH_DIR/backups/.immich" ]; then
    alarm "Backup af billeder: Toshiba-disken mangler" "\`/mnt/toshiba\` er ikke monteret, så der er ikke taget backup i nat.
Tjek: \`lsblk\` (er disken der?), USB-kablet, og \`sudo mount -a\`. Immich kan heller ikke gemme nye billeder, før disken er tilbage."
    hc /fail
    return 1
  fi

  if [ -z "$(find "$IMMICH_DIR/backups" -name '*.sql.gz' -mtime -2 2>/dev/null)" ]; then
    alarm "Backup af billeder: intet nyt database-dump" "Immich har ikke lavet et database-dump i \`$IMMICH_DIR/backups\` de sidste 2 døgn. Billederne kommer med, men albums, personer osv. er ikke friske.
Tjek: Immich → Administration → Settings → Backup Settings, og \`docker logs immich_server\`."
  fi

  local r rc paths failed=()
  for r in "${repos[@]}"; do
    if [ "$r" = local ]; then paths=("${LOCAL_PATHS[@]}"); else paths=("${DRIVE_PATHS[@]}"); fi
    echo "--- $r ---"
    restic -r "$(repo_for "$r")" backup "${paths[@]}" \
      --exclude-file /etc/restic/excludes --tag billeder --host homeserver
    rc=$?
    case $rc in
      0) ;;
      3) failed+=("$r: nogle filer kunne ikke læses (snapshottet er lavet, men mangler dem – se loggen)") ;;
      *) failed+=("$r: restic stoppede med kode $rc") ;;
    esac
  done

  if [ ${#failed[@]} -gt 0 ]; then
    alarm "Backup af billeder fejlede" "$(printf '• %s\n' "${failed[@]}")
Log: \`$LOG\`
Hvad jeg gør: se Fejlfinding i Obsidian → Backup af billeder. Står der \`repository is already locked\`: \`sudo backup-billeder restic drive unlock\`."
    hc /fail
    return 1
  fi
  hc
  echo "OK"
}

do_prune() {
  local r repo n size lines=() failed=()
  for r in "${repos[@]}"; do
    repo=$(repo_for "$r")
    echo "--- $r ---"
    if restic -r "$repo" forget --tag billeder --host homeserver "${KEEP[@]}" --prune && restic -r "$repo" check; then
      n=$(restic -r "$repo" snapshots --json | jq length)
      size=$(restic -r "$repo" stats --mode raw-data --json | jq -r .total_size | numfmt --to=iec)
      lines+=("$r: $n snapshots, $size")
    else
      failed+=("$r")
    fi
  done
  free=$(rclone about gdrive: --json 2>/dev/null | jq -r '.free // empty' | numfmt --to=iec 2>/dev/null)
  [ -n "$free" ] && lines+=("Ledigt på Google Drive: $free")

  if [ ${#failed[@]} -gt 0 ]; then
    alarm "Backup af billeder: oprydning/check fejlede" "Repo: ${failed[*]}
Log: \`$LOG\`
Kør \`sudo backup-billeder restic <repo> check\` og læs fejlen."
    return 1
  fi
  status ok "Backup af billeder: ugens status" "$(printf '• %s\n' "${lines[@]}")"
}

do_check_data() {
  local r part failed=()
  part="$(date +%-m)/12"     # januar = 1/12 … december = 12/12 → alt læses én gang om året
  for r in "${repos[@]}"; do
    echo "--- $r ($part) ---"
    restic -r "$(repo_for "$r")" check --read-data-subset="$part" || failed+=("$r")
  done
  if [ ${#failed[@]} -gt 0 ]; then
    alarm "Backup af billeder: data er beskadiget" "\`restic check --read-data-subset=$part\` fejlede for: ${failed[*]}
Log: \`$LOG\`
Kør \`sudo backup-billeder restic <repo> check --read-data\` og se restics dokumentation om \`repair\`."
    return 1
  fi
  echo "OK"
}

case $mode in
  backup)     do_backup ;;
  prune)      do_prune ;;
  check-data) do_check_data ;;
  *) echo "Brug: backup-billeder [backup|prune|check-data|restic local|drive …]"; exit 1 ;;
esac
```

```fish
sudo chmod 755 /usr/local/sbin/backup-billeder
bash -n /usr/local/sbin/backup-billeder && echo "syntaks OK"
```

## Trin 8 – Første backup (mens jeg ser på)

Kør den i herdr, så den ikke stopper, hvis SSH ryger:

```fish
sudo backup-billeder
```

Med 183 MB tager det et minut. Bagefter:

```fish
sudo backup-billeder restic local snapshots
sudo backup-billeder restic drive snapshots
sudo backup-billeder restic drive ls latest | head
```

Kør den en gang til med det samme – anden gang skal den være hurtig og skrive `Added to the repository: 0 B` (eller tæt på), fordi intet er ændret.

## Trin 9 – Cron

```fish
sudo micro /etc/cron.d/backup-billeder
```

```
# Backup af billeder – se Obsidian: Forberedelser/Backup af billeder
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
30 2 * * *  root  /usr/local/sbin/backup-billeder
30 5 * * 0  root  /usr/local/sbin/backup-billeder prune
30 6 1 * *  root  /usr/local/sbin/backup-billeder check-data
```

Filen skal slutte med en tom linje, og filnavnet må ikke have punktum.

**healthchecks.io (anbefales):** lav et check med perioden *1 dag* og grace *3 timer*, og sæt ping-URL'en i `HC_URL` i `/etc/restic/backup-billeder.conf`. Så får jeg også besked, hvis backuppen slet ikke kører – fx fordi serveren er nede.

## Trin 10 – Test at jeg kan få billederne tilbage (vigtigst!)

> En backup, der ikke er testet, er ikke en backup.

Hent hele Immich-mappen fra **Google Drive** ned i en testmappe og sammenlign:

```fish
sudo backup-billeder restic drive restore latest --target /var/tmp/restore-test
sudo diff -rq /mnt/toshiba/ImmichBackup /var/tmp/restore-test/mnt/toshiba/ImmichBackup \
  -x thumbs -x encoded-video; and echo "Alt er ens"
sudo rm -rf /var/tmp/restore-test
```

Gentag hvert halve år (står allerede i rutinen i [[14 - Næste skridt#6. Vedligeholdelse – rutine]]). Når der er meget data, så hent bare én mappe med `--include` (se Gendannelse).

## Trin 11 – De andre fotomapper (når der er plads)

De ca. 135 GB i `Foto`, `RAW …`, `Mads Og Caroline Bryllup` osv. ligger **kun** på Toshiba-disken. De er lige så vigtige som Immich.

1. Plads: 135 GB + vækst kræver Google One **2 TB**. Alternativer, der er billigere pr. TB og virker på samme måde med restic: Hetzner Storage Box (SFTP) eller Backblaze B2.
2. Ret `DRIVE_PATHS` i `/etc/restic/backup-billeder.conf` (linjen står klar).
3. Første upload tager lang tid (135 GB ved 20 Mbit/s upload er ca. 15 timer). Kør `sudo backup-billeder` manuelt i herdr. Bliver nettet hjemme langsomt, så kør i stedet:
   ```fish
   sudo backup-billeder restic drive backup /mnt/toshiba/Foto "/mnt/toshiba/RAW 2023" … --exclude-file /etc/restic/excludes --tag billeder --host homeserver --limit-upload 2500
   ```
   (`--limit-upload` er i KiB/s – 2500 ≈ 20 Mbit/s.) Afbrydes den, så kør den bare igen – restic fortsætter, hvor den slap. Nattens cron-kørsel springer over, så længe den manuelle kører.
4. De kommer **ikke** med i SSD-kopien – der er ikke plads.

> [!tip] Idé: vis dem i Immich
> Immich kan vise mapper som et *External Library* (kun læsning – Immich ændrer ikke filerne). Så kan jeg søge og se ansigter i de gamle billeder også. Backuppen ændres ikke af det.

## Trin 12 – Hold øje med Toshiba-disken

```fish
sudo smartctl -H -d sat /dev/sdb       # "PASSED"
sudo smartctl -A -d sat /dev/sdb | grep -Ei 'reallocated|pending|uncorrect'
```

Tallene i sidste kolonne skal være **0**. Stiger de, er disken ved at dø – køb en ny, og flyt Immich (`UPLOAD_LOCATION`). Kan med fordel tilføjes som et punkt i `daily-check` ([[17 - Notifikationer (Discord)]]).

`/dev/sdb` kan skifte navn. Brug `lsblk -o NAME,MODEL` for at finde TOSHIBA.

## Trin 13 – Telefonen og oprydning

- **Immich-appen:** brug ikke *Free up space* (slet fra telefonen), før backuppen har kørt fint i mindst en uge, og trin 10 er gennemført.
- **Gammel kopi:** `~/docker/immich/library` er fra før Immich blev flyttet til Toshiba-disken (indholdet er det samme, kun `.immich`-filerne afviger). Når backuppen virker:
  ```fish
  sudo rm -rf ~/docker/immich/library
  ```
- **Opdateringsstrategien:** når [[Server opdaterings strategi]] er sat op, så indsæt koden fra dens afsnit *Når backup er sat op* lige før `hc` / `echo "OK"` til sidst i `do_backup`.

---

## Gendannelse

### Et enkelt billede eller en mappe

```fish
# Find filen
sudo backup-billeder restic drive find "*IMG_1234*"
# Hent den (til en testmappe – ikke direkte tilbage)
sudo backup-billeder restic drive restore latest --target /var/tmp/restore \
  --include "/mnt/toshiba/ImmichBackup/upload/<sti fra find>"
```

Et ældre snapshot i stedet for `latest`: `sudo backup-billeder restic drive snapshots` og brug ID'et.

Brug `local` i stedet for `drive` – det er hurtigere, så længe SSD-kopien findes.

### Hele Immich (fx efter Toshiba-disken er død)

Fremgangsmåden følger [Immichs guide](https://docs.immich.app/administration/backup-and-restore). Tjek den først – kommandoerne kan ændre sig mellem versioner.

1. Ny disk monteret på `/mnt/toshiba` (eller ret `UPLOAD_LOCATION` i `.env` og `IMMICH_DIR` i backup-konfigurationen).
2. Hent filerne tilbage (fra SSD-kopien, hvis den findes, ellers `drive`):
   ```fish
   sudo backup-billeder restic local restore latest --target / --include /mnt/toshiba/ImmichBackup
   ```
3. Ny, tom database og indlæs det nyeste dump:
   ```fish
   cd ~/docker/immich
   docker compose down
   sudo mv postgres postgres.gammel
   docker compose pull
   docker compose create
   docker start immich_postgres
   sleep 10
   set dump (ls -t /mnt/toshiba/ImmichBackup/backups/immich-db-backup-*.sql.gz | head -1)
   gunzip --stdout $dump \
     | sed "s/SELECT pg_catalog.set_config('search_path', '', false);/SELECT pg_catalog.set_config('search_path', 'public, pg_catalog', true);/g" \
     | docker exec -i immich_postgres psql --dbname=postgres --username=postgres
   docker compose up -d
   ```
4. Log ind på `http://homeserver:2283` og tjek, at billeder, albums og personer er der. `thumbs` og `encoded-video` laves igen af Immich (Administration → Job Queues).

### Hvis hele serveren er væk

Jeg skal bruge: **restic-passwordet** (password manager / papir) og **mit Google-login**. Så kan jeg på en hvilken som helst Linux-maskine:

```fish
rclone config                     # gdrive igen, som i trin 4
restic -r rclone:gdrive:homeserver-restic snapshots
restic -r rclone:gdrive:homeserver-restic restore latest --target ~/gendannet
```

Med `drive.file` kan en ny rclone-forbindelse ikke altid se mapper, som en anden forbindelse har lavet. Virker det ikke, så hent mappen `homeserver-restic` ned fra drive.google.com (eller Google Takeout), og brug den som et lokalt repo: `restic -r ~/homeserver-restic snapshots`.

---

## Fejlfinding

| Problem | Løsning |
|---|---|
| `repository is already locked` | En kørsel blev afbrudt. Tjek, at ingen kører (`ps aux \| grep restic`), og kør `sudo backup-billeder restic drive unlock` (eller `local`) |
| `Toshiba-disken mangler` | `lsblk`, tjek kablet, `sudo mount -a`. Linjen i `/etc/fstab` har `nofail`, så serveren starter uden disken |
| rclone: `token expired` / `invalid_grant` | Login er udløbet: `sudo rclone config reconnect gdrive: --config /etc/restic/rclone.conf` (samme authorize-trick som i trin 4) |
| `storageQuotaExceeded` | Google Drive er fuld. `sudo rclone --config /etc/restic/rclone.conf about gdrive:` – køb mere plads eller fjern noget fra `DRIVE_PATHS` |
| `rateLimitExceeded` / meget langsomt | restic prøver selv igen. Bliver det ved, så lav mit eget client ID (tip i trin 4) |
| Kode 3: filer kunne ikke læses | Loggen viser hvilke. Ofte NTFS-rettigheder eller en fil, der blev skrevet imens. Hjælper det ikke ved næste kørsel: `sudo ntfsfix /dev/sdb1` (med disken afmonteret) |
| Ingen backup i nat, ingen besked | `sudo ls /var/log/backup-billeder/` og `grep CRON /var/log/syslog`. Tjek `/etc/cron.d/backup-billeder` (tom linje til sidst, intet punktum i navnet) |
| Glemt restic-passwordet | Kan ikke reddes. Lav nye repos (trin 5), og gem passwordet ordentligt denne gang |

## Tjekliste

- [ ] Trin 1: Immich laver database-dumps kl. 02, et dump ligger i `ImmichBackup/backups`
- [ ] Trin 2: restic, rclone og smartmontools installeret
- [ ] Trin 3: password lavet og gemt i password manager **og** på papir
- [ ] Trin 4: rclone forbundet til Google Drive (`drive.file`), `about gdrive:` virker
- [ ] Trin 5: repos oprettet på SSD og Google Drive
- [ ] Trin 6: `/etc/restic/backup-billeder.conf` og `/etc/restic/excludes`
- [ ] Trin 7: `/usr/local/sbin/backup-billeder`
- [ ] Trin 8: første backup kørt, snapshots findes begge steder
- [ ] Trin 9: cron + healthchecks.io
- [ ] Trin 10: gendannelse fra Google Drive testet, `diff` siger ens
- [ ] Trin 11: plads købt, de andre fotomapper med i Drive-backuppen
- [ ] Trin 12: SMART-tjek af Toshiba-disken
- [ ] Trin 13: gammel `~/docker/immich/library` slettet, *Free up space* først efter en uge
- [ ] Opdater [[homeserver]] (kør `/server-opsaetning`) og flyt guiden til en nummereret guide i [[00 - Oversigt]]
