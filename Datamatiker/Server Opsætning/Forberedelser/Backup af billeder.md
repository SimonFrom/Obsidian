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
| Immichs database | `~/docker/immich/postgres` på den interne SSD | lille |
| Gammel kopi fra før Immich blev flyttet til Toshiba | `~/docker/immich/library` | 183 MB (samme indhold) |

De gamle fotomapper på Toshiba-disken (`Foto`, `RAW …` osv.) skal **ikke** med i Immich og er ikke en del af denne plan.

## Idéen: små udgaver i zip-filer på Google Drive

Google Drive skal ikke have billederne i fuld størrelse, men en udgave, der fylder meget mindre og stadig kan gendannes og ses.

**Zip alene gør dem ikke mindre.** JPEG, HEIC og video er allerede komprimeret, så en zip af `ImmichBackup` fylder næsten det samme som mappen. Pladsen spares ved at gøre billederne og videoerne mindre, **før** de zippes:

| | Original | Backup-udgave |
|---|---|---|
| Billeder (JPG, HEIC, PNG, RAW …) | fuld opløsning | JPEG, højst **2560 px** på den lange led, kvalitet 82. Dato, GPS og kamera (EXIF) bevares |
| Videoer (MOV, MP4 …) | 4K/1080p, HEVC | MP4 (H.264), højst **1080p**, CRF 28. Dato og sted bevares |
| Størrelse | 100 % | typisk 3–6 gange mindre (tjek med `backup-billeder status`) |

2560 px er nok til at se billederne på en skærm og printe op til ca. A4. Tallene kan rettes i konfigurationen.

**Én zip pr. måned** i stedet for én stor: så skal kun den måned, der har fået nye billeder, uploades igen. Gamle måneder bliver liggende urørt på Drive.

> [!warning] Det betyder planen
> - Originalerne i fuld størrelse findes **kun** på Toshiba-disken (og på telefonerne, så længe de ikke er ryddet). Dør disken, er det de små udgaver, jeg har tilbage.
> - Gendannelse fra Drive = uploade de små billeder til Immich igen. Datoer og steder kommer med (EXIF), men **albums** gør ikke, og ansigter skal genkendes igen (det gør Immich selv).
> - Zip-filerne er ikke krypteret. Google kan se billederne, ligesom hvis de lå i Google Fotos.
>
> Den billigste måde at få en ekstra kopi i fuld størrelse: **lad originalerne blive på telefonerne** (brug ikke *Free up space* i Immich-appen), eller køb en ekstra USB-disk senere.

## Beslutninger

| Spørgsmål | Valg |
|---|---|
| Hvad kommer med | Immichs originaler i `ImmichBackup/library` (efter trin 1). Ikke `thumbs`, `encoded-video` eller databasen |
| Format | Mindre JPEG/MP4, pakket i én zip pr. bruger pr. måned (`immich_simon_2026_2026-12.zip`) |
| Hvor | Lokalt i `/var/backups/billeder` på den interne SSD (små udgaver + zip) og på Google Drive i mappen `Billeder-backup` |
| Hvornår | Hver nat kl. **02:30**, med lav prioritet, så Immich ikke bliver langsom |
| Slettede billeder | De små udgaver slettes **ikke**, når et billede slettes i Immich. Så er et billede slettet ved en fejl stadig i backuppen |
| Besked | Fejl i `#alarm` via `notify` fra [[17 - Notifikationer (Discord)]]. Virker også uden (så logges der bare). healthchecks.io, hvis backuppen slet ikke kører |
| Google Drive-adgang | rclone får kun adgang til de filer, den selv laver (`drive.file`), ikke resten af mit Drive |

## Overblik

```
Telefon ──Immich-app──► Immich ──► /mnt/toshiba/ImmichBackup/library/<bruger>/<år>/<år-måned>/
                                      (originaler, sorteret med Immichs storage template)
                                     │
            kl. 02:30 backup-billeder
                                     ├─ 1. nye/ændrede filer gøres mindre
                                     │     ──► /var/backups/billeder/small/   (samme mapper)
                                     ├─ 2. måneder med nye filer zippes igen
                                     │     ──► /var/backups/billeder/zip/immich_simon_2026_2026-12.zip
                                     └─ 3. rclone copy: kun nye/ændrede zip-filer
                                           ──► Google Drive: Billeder-backup/
            fejl ──► #alarm   ·   kører slet ikke ──► healthchecks.io
```

---

## Forudsætninger

- [ ] Immich kører og bruger `/mnt/toshiba/ImmichBackup` (det gør den)
- [ ] Gerne: [[17 - Notifikationer (Discord)]] afsnit 1–3 (`notify`)
- [ ] Google-konto. De gratis 15 GB er nok i lang tid med små udgaver
- [ ] Min primære PC (til at logge rclone ind på Google, trin 4)

## Trin 1 – Sortér Immichs billeder i år og måned (storage template)

Uden storage template gemmer Immich originalerne som `upload/<bruger-id>/3f/a2/<tilfældigt-id>.jpg` – uden datoer og med tilfældige navne. Så kan der ikke laves én zip pr. måned, og filerne i zip'en ville have tilfældige navne.

1. `http://homeserver:2283` → **Administration** → **Users** → min bruger → **Edit user** → **Storage label**: `simon` (ellers bliver mappen bruger-id'et). Gør det samme for de andre brugere, hvis der er flere.
2. **Administration** → **Settings** → **Storage Template** → slå til, og skriv:
   ```
   {{y}}/{{y}}-{{MM}}/{{filename}}
   ```
   Eksemplet under feltet skal vise noget i stil med `library/simon/2026/2026-12/IMG_1234.jpg`. Gem.
3. **Administration** → **Job Queues** → **Storage Template Migration** → **Start**. Det flytter de billeder, der allerede er uploadet.
4. Tjek:
   ```fish
   find /mnt/toshiba/ImmichBackup/library -type f ! -name '.*' | head
   find /mnt/toshiba/ImmichBackup/upload -type f ! -name '.*' | wc -l   # 0 eller tæt på (kun det, der er ved at blive uploadet)
   ```

Nye billeder lander først i `upload/` og flyttes til `library/` af Immich, når datoen er læst. Derfor tager backuppen kun `library/`.

## Trin 2 – Installer værktøjerne

```fish
sudo apt install -y imagemagick libheif-plugin-libde265 libimage-exiftool-perl ffmpeg rclone zip smartmontools
magick -version | head -1
magick -list format | grep -Ei '^ *(heic|jpeg)'      # HEIC skal stå med r (read)
```

| Pakke | Til |
|---|---|
| `imagemagick` + `libheif-plugin-libde265` | Gør billeder mindre, også iPhones HEIC |
| `libimage-exiftool-perl` | Kopierer dato, GPS og kamera fra originalen til den lille udgave |
| `ffmpeg` | Gør videoer mindre |
| `rclone` | Upload til Google Drive |
| `smartmontools` | Holde øje med Toshiba-disken (trin 10) |

## Trin 3 – Mappe til konfigurationen

```fish
sudo mkdir -p /etc/backup-billeder
sudo chmod 700 /etc/backup-billeder
```

## Trin 4 – Forbind rclone til Google Drive

Serveren har ingen browser, så login sker på min primære PC.

**På min primære PC** (CachyOS):

```fish
sudo pacman -S rclone
```

**På serveren:**

```fish
sudo rclone config --config /etc/backup-billeder/rclone.conf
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
sudo chmod 600 /etc/backup-billeder/rclone.conf
sudo rclone --config /etc/backup-billeder/rclone.conf about gdrive:    # Total / Used / Free
```

> [!note] rclone-versionen
> Ubuntus rclone er 1.60 (fra 2022). Den virker fint til Google Drive. Giver login problemer, så installer den nyeste fra rclone.org i stedet: `sudo apt remove rclone`, og `curl https://rclone.org/install.sh | sudo bash`.

## Trin 5 – Konfiguration

```fish
sudo micro /etc/backup-billeder/backup.conf
```

```bash
# Læses af /usr/local/sbin/backup-billeder
# Guide: Obsidian → Server Opsætning/Forberedelser/Backup af billeder
RCLONE_CONFIG=/etc/backup-billeder/rclone.conf

# Hvad der tages backup af: "navn|mappe|dybde"
# dybde = hvor mange mapper ned der laves én zip pr. mappe.
#   library/<bruger>/<år>/<år-måned>  → 3 = én zip pr. bruger pr. måned
SOURCES=(
  "immich|/mnt/toshiba/ImmichBackup/library|3"
)

# Backuppen springes over (og jeg får besked), hvis denne disk ikke er monteret
REQUIRE_MOUNT=/mnt/toshiba

# Lokalt på den interne SSD
SMALL_DIR=/var/backups/billeder/small
ZIP_DIR=/var/backups/billeder/zip

# Google Drive
REMOTE=gdrive:Billeder-backup

# Billeder: længste side i pixels og JPEG-kvalitet (1–100)
MAX_PX=2560
JPEG_QUALITY=82
# Videoer: korteste side i pixels (1080 = 1080p), CRF (højere = mindre fil, 23–30 er fornuftigt)
VIDEO_SHORT_SIDE=1080
VIDEO_CRF=28
VIDEO_PRESET=veryfast

# healthchecks.io ping-URL (tom = slået fra), fx https://hc-ping.com/<uuid>
HC_URL=
```

Ændrer jeg `MAX_PX`, `JPEG_QUALITY` eller video-tallene senere, gælder det kun nye billeder. Skal alt laves om: `sudo rm -rf /var/backups/billeder/small /var/backups/billeder/zip` og kør backuppen igen.

## Trin 6 – `backup-billeder`

```fish
sudo micro /usr/local/sbin/backup-billeder
```

```bash
#!/usr/bin/env bash
# Backup af billeder: laver mindre udgaver af billeder og videoer, pakker dem i én zip
# pr. måned og uploader de zip-filer, der er nye eller ændret, til Google Drive.
#   backup-billeder          hele kørslen (cron kl. 02:30)
#   backup-billeder status   hvad fylder det lokalt og på Google Drive
# Guide: Obsidian → Server Opsætning/Forberedelser/Backup af billeder
set -uo pipefail
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

CONF=/etc/backup-billeder/backup.conf
# shellcheck source=/dev/null
source "$CONF" || { echo "Mangler $CONF"; exit 1; }
export RCLONE_CONFIG

IMG_EXT='jpg|jpeg|heic|heif|png|webp|tif|tiff|dng|cr2|cr3|nef|arw|raf|orf|rw2'
VID_EXT='mov|mp4|m4v|3gp|mkv|avi|mts'

mode=${1:-backup}
if [ "$mode" = status ]; then
  echo "Originaler:";   for s in "${SOURCES[@]}"; do IFS='|' read -r _ p _ <<< "$s"; du -sh "$p"; done
  echo "Lokalt:";       du -sh "$SMALL_DIR" "$ZIP_DIR"
  echo "Google Drive:"; rclone size "$REMOTE"
  rclone about "${REMOTE%%:*}:"
  exit 0
fi
[ "$mode" = backup ] || { echo "Brug: backup-billeder [backup|status]"; exit 1; }

LOG_DIR=/var/log/backup-billeder
mkdir -p "$LOG_DIR" "$SMALL_DIR" "$ZIP_DIR"
find "$LOG_DIR" -name '*.log' -mtime +90 -delete
LOG="$LOG_DIR/$(date +%F).log"
if [ -t 1 ]; then exec > >(tee -a "$LOG") 2>&1; else exec >>"$LOG" 2>&1; fi

exec 9>/run/backup-billeder.lock
if ! flock -n 9; then echo "$(date '+%F %T') Kører allerede – springer over"; exit 0; fi
echo "=== $(date '+%F %T') ==="

alarm() { echo "FEJL – $1: $2"; if command -v notify >/dev/null; then notify -l alarm "$1" "$2" || true; fi; }
hc()    { [ -z "${HC_URL:-}" ] || curl -fsS -m 10 --retry 3 -o /dev/null "$HC_URL${1:-}" || true; }

failed=()    # det, der gik galt
zipped=()    # zip-filer, der er lavet på ny

WORK=$(mktemp -d -p "$(dirname "$ZIP_DIR")" .work.XXXXXX)
trap 'rm -rf "$WORK"' EXIT

# Billede → mindre JPEG. EXIF (dato, GPS, kamera) kopieres fra originalen.
# Orientation kopieres ikke, fordi billedet allerede er drejet rigtigt (-auto-orient).
small_image() {
  magick "$1[0]" -auto-orient -resize "${MAX_PX}x${MAX_PX}>" -quality "$JPEG_QUALITY" "jpg:$2" || return 1
  exiftool -q -q -overwrite_original -TagsFromFile "$1" -all:all --Orientation "$2" || true
}

# Video → mindre MP4 (H.264). Den korteste side bliver højst VIDEO_SHORT_SIDE, så også videoer på højkant bliver 1080p.
small_video() {
  local s=$VIDEO_SHORT_SIDE
  ffmpeg -nostdin -loglevel error -y -i "$1" -map_metadata 0 \
    -vf "scale='if(gt(iw,ih),-2,trunc(min($s,iw)/2)*2)':'if(gt(iw,ih),trunc(min($s,ih)/2)*2,-2)'" \
    -c:v libx264 -preset "$VIDEO_PRESET" -crf "$VIDEO_CRF" -pix_fmt yuv420p \
    -c:a aac -b:a 128k -movflags +faststart+use_metadata_tags "$2"
}

# Laver små udgaver af alle filer, der er nye eller ændret siden sidst
convert_source() { # navn mappe
  local name=$1 root=$2 src rel lc dst tmp ok n=0
  while IFS= read -r -d '' src; do
    rel=${src#"$root"/}
    lc=${src##*.}; lc=${lc,,}
    if   [[ $lc =~ ^($IMG_EXT)$ ]]; then dst="$SMALL_DIR/$name/$rel.jpg"; tmp="$WORK/fil.jpg"
    elif [[ $lc =~ ^($VID_EXT)$ ]]; then dst="$SMALL_DIR/$name/$rel.mp4"; tmp="$WORK/fil.mp4"
    else                                 dst="$SMALL_DIR/$name/$rel";     tmp="$WORK/fil"
    fi
    [ "$dst" -nt "$src" ] && continue           # allerede lavet
    mkdir -p "${dst%/*}"
    case $tmp in
      *.jpg) small_image "$src" "$tmp" ;;
      *.mp4) small_video "$src" "$tmp" ;;
      *)     cp "$src" "$tmp" ;;
    esac
    ok=$?
    if [ "$ok" -eq 0 ] && [ -s "$tmp" ]; then
      mv "$tmp" "$dst"; n=$((n + 1))
    else
      failed+=("kunne ikke gøre mindre: $rel"); rm -f "$tmp"
    fi
  done < <(find "$root" -type f ! -name '.*' -print0 | sort -z)
  echo "$name: $n filer gjort mindre"
}

# Er en af filerne i listen nyere end zip-filen?
newer_than_zip() { # mappe liste zip
  local f
  while IFS= read -r f; do [ "$1/$f" -nt "$3" ] && return 0; done < "$2"
  return 1
}

# Én zip pr. mappe i <dybde> niveauer – laves kun igen, hvis der er kommet nyt i den
zip_source() { # navn dybde
  local name=$1 depth=$2 dir="$SMALL_DIR/$1" groups list key zip
  [ -d "$dir" ] || return 0
  groups=$(mktemp -d -p "$WORK")
  (cd "$dir" && find . -type f -printf '%P\n') | awk -F/ -v d="$depth" -v out="$groups" '{
      n = NF - 1; k = (n < d) ? n : d; key = ""
      for (i = 1; i <= k; i++) key = key (i > 1 ? "_" : "") $i
      if (key == "") key = "rod"
      print > (out "/" key)
    }'
  for list in "$groups"/*; do
    [ -f "$list" ] || continue
    key=${list##*/}
    zip="$ZIP_DIR/${name}_${key}.zip"
    if [ -f "$zip" ] && ! newer_than_zip "$dir" "$list" "$zip"; then continue; fi
    rm -f "$WORK/ny.zip"
    # -0: gem uden at komprimere – JPEG og MP4 bliver ikke mindre af det, og det går meget hurtigere
    if (cd "$dir" && zip -q -X -0 "$WORK/ny.zip" -@ < "$list") && mv "$WORK/ny.zip" "$zip"; then
      zipped+=("${zip##*/}")
    else
      failed+=("kunne ikke zippe: ${zip##*/}")
    fi
  done
}

hc /start

if [ -n "${REQUIRE_MOUNT:-}" ] && ! mountpoint -q "$REQUIRE_MOUNT"; then
  alarm "Backup af billeder: disken mangler" "\`$REQUIRE_MOUNT\` er ikke monteret, så der er ikke taget backup i nat.
Tjek: \`lsblk\` (er disken der?), USB-kablet, og \`sudo mount -a\`. Immich kan heller ikke gemme nye billeder, før disken er tilbage."
  hc /fail
  exit 1
fi

for s in "${SOURCES[@]}"; do
  IFS='|' read -r name path depth <<< "$s"
  if [ ! -d "$path" ]; then failed+=("$name: mappen $path findes ikke"); continue; fi
  convert_source "$name" "$path"
  zip_source "$name" "$depth"
done
echo "Zip-filer lavet på ny: ${#zipped[@]} ${zipped[*]}"

echo "--- upload til $REMOTE ---"
if ! rclone copy "$ZIP_DIR" "$REMOTE" --transfers 2 --stats-one-line --stats 5m -v; then
  failed+=("upload til Google Drive fejlede (se loggen)")
fi

if [ ${#failed[@]} -gt 0 ]; then
  more=""; [ ${#failed[@]} -gt 10 ] && more="
… og $(( ${#failed[@]} - 10 )) mere"
  alarm "Backup af billeder: ${#failed[@]} fejl" "$(printf '• %s\n' "${failed[@]:0:10}")$more
Log: \`$LOG\`
Se Fejlfinding i Obsidian → Backup af billeder."
  hc /fail
  exit 1
fi
hc
echo "OK"
```

```fish
sudo chmod 755 /usr/local/sbin/backup-billeder
bash -n /usr/local/sbin/backup-billeder; and echo "syntaks OK"
```

## Trin 7 – Første kørsel (mens jeg ser på)

Kør den i herdr, så den ikke stopper, hvis SSH ryger. Videoer tager tid på serverens 2 kerner (ca. lige så lang tid som videoen varer, eller mere):

```fish
sudo backup-billeder
```

Tjek resultatet:

```fish
sudo backup-billeder status
ls -lh /var/backups/billeder/zip/
unzip -l /var/backups/billeder/zip/immich_simon_*.zip | head

# Har de små billeder dato og GPS med?
set f (find /var/backups/billeder/small -name '*.jpg' | head -1)
exiftool -DateTimeOriginal -GPSPosition -ImageSize $f
```

Kør den en gang til med det samme – anden gang skal den skrive `0 filer gjort mindre` og `Zip-filer lavet på ny: 0`, og rclone skal ikke uploade noget.

På drive.google.com ligger mappen `Billeder-backup` med zip-filerne.

## Trin 8 – Cron

```fish
sudo micro /etc/cron.d/backup-billeder
```

```
# Backup af billeder – se Obsidian: Forberedelser/Backup af billeder
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
30 2 * * *  root  nice -n 19 ionice -c3 /usr/local/sbin/backup-billeder
```

Filen skal slutte med en tom linje, og filnavnet må ikke have punktum. `nice`/`ionice` gør, at backuppen viger for alt andet.

**healthchecks.io (anbefales):** lav et check med perioden *1 dag* og grace *6 timer* (første nætter med mange videoer kan tage lang tid), og sæt ping-URL'en i `HC_URL` i `/etc/backup-billeder/backup.conf`. Så får jeg også besked, hvis backuppen slet ikke kører – fx fordi serveren er nede.

## Trin 9 – Test at jeg kan få billederne tilbage (vigtigst!)

> En backup, der ikke er testet, er ikke en backup.

På min primære PC:

1. drive.google.com → `Billeder-backup` → hent en zip-fil.
2. Pak den ud, og åbn nogle billeder og en video. Ser de fine ud?
3. Tjek, at datoen er med:
   ```fish
   exiftool -DateTimeOriginal -GPSPosition <et billede>.jpg
   ```

Gentag hvert halve år (står allerede i rutinen i [[14 - Næste skridt#6. Vedligeholdelse – rutine]]).

## Trin 10 – Hold øje med Toshiba-disken

Originalerne findes kun her, så det er vigtigt at opdage, hvis disken er ved at dø:

```fish
lsblk -o NAME,MODEL | grep -i toshiba   # i dag sdb
sudo smartctl -H -d sat /dev/sdb        # "PASSED"
sudo smartctl -A -d sat /dev/sdb | grep -Ei 'reallocated|pending|uncorrect'
```

Tallene i sidste kolonne skal være **0**. Stiger de, er disken ved at dø – køb en ny, og flyt Immich (`UPLOAD_LOCATION`). Kan med fordel tilføjes som et punkt i `daily-check` ([[17 - Notifikationer (Discord)]]).

## Trin 11 – Telefonen og oprydning

- **Immich-appen:** brug ikke *Free up space* (slet fra telefonen), før backuppen har kørt fint i mindst en uge, og trin 9 er gennemført. Og husk: efter *Free up space* findes originalerne kun på Toshiba-disken.
- **Gammel kopi:** `~/docker/immich/library` er fra før Immich blev flyttet til Toshiba-disken (indholdet er det samme, kun `.immich`-filerne afviger). Når backuppen virker:
  ```fish
  sudo rm -rf ~/docker/immich/library
  ```

---

## Gendannelse

### Et enkelt billede eller en måned

Lokalt (hurtigst, så længe serveren lever): de små udgaver ligger i `/var/backups/billeder/small/immich/<bruger>/<år>/<år-måned>/`.

Fra Google Drive: hent måneden som zip på drive.google.com, eller på serveren:

```fish
sudo rclone --config /etc/backup-billeder/rclone.conf copy gdrive:Billeder-backup/immich_simon_2026_2026-12.zip /var/tmp/
```

### Alt tilbage i Immich (fx efter Toshiba-disken er død)

1. Ny disk monteret, Immich kører igen (tom).
2. Hent alle zip-filer, og pak dem ud i én mappe:
   ```fish
   mkdir -p ~/gendannet
   sudo rclone --config /etc/backup-billeder/rclone.conf copy gdrive:Billeder-backup ~/gendannet/zip
   for z in ~/gendannet/zip/*.zip; unzip -q -o $z -d ~/gendannet/billeder; end
   ```
3. Upload dem til Immich: **Upload** i web-UI'et (træk mappen ind), eller med Immichs CLI ([docs.immich.app/features/command-line-interface](https://docs.immich.app/features/command-line-interface)).
4. Immich sorterer dem efter datoen i EXIF og finder ansigter igen. Albums skal laves igen.

Er serveren helt væk, kan zip-filerne hentes direkte fra drive.google.com på en hvilken som helst computer – der skal ikke bruges noget særligt program eller password.

---

## Fejlfinding

| Problem | Løsning |
|---|---|
| `disken mangler` | `lsblk`, tjek kablet, `sudo mount -a`. Linjen i `/etc/fstab` har `nofail`, så serveren starter uden disken |
| `kunne ikke gøre mindre: …HEIC` | HEIC-støtte mangler: `magick -list format \| grep -i heic`. Installer `libheif-plugin-libde265` (trin 2) |
| `kunne ikke gøre mindre: …` (andet) | Prøv i hånden for at se fejlen: `magick "<original>" -resize 2560x2560 /tmp/test.jpg` eller `ffmpeg -i "<original>" /tmp/test.mp4`. Filen kan være beskadiget – åbn den i Immich |
| Zip-filerne bliver ved med at blive lavet igen | Ændrer en fil sig hver nat? Kig efter den i loggen. Ellers er det rigtigt, at den aktuelle måned laves igen, når der kommer nye billeder |
| rclone: `token expired` / `invalid_grant` | Login er udløbet: `sudo rclone config reconnect gdrive: --config /etc/backup-billeder/rclone.conf` (samme authorize-trick som i trin 4) |
| `storageQuotaExceeded` | Google Drive er fuld. `sudo backup-billeder status`. Sæt `MAX_PX` eller kvaliteten ned, eller køb plads |
| `rateLimitExceeded` / meget langsomt | rclone prøver selv igen. Bliver det ved, så lav mit eget client ID ([rclone.org/drive/#making-your-own-client-id](https://rclone.org/drive/#making-your-own-client-id)) – husk at sætte appen til **In production**, ellers udløber login efter 7 dage |
| Kører den stadig om morgenen? | Første gang med mange videoer kan tage timer. Næste nats cron springer over, så længe den kører (`Kører allerede` i loggen) |
| Ingen backup i nat, ingen besked | `sudo ls /var/log/backup-billeder/` og `grep CRON /var/log/syslog`. Tjek `/etc/cron.d/backup-billeder` (tom linje til sidst, intet punktum i navnet) |
| Billeder i `upload/` kommer ikke med | Storage template er slået fra, eller Immich har ikke flyttet dem endnu. Se trin 1 |

## Tjekliste

- [ ] Trin 1: storage label sat, storage template `{{y}}/{{y}}-{{MM}}/{{filename}}` slået til, migration kørt
- [ ] Trin 2: imagemagick (+ HEIC), exiftool, ffmpeg, rclone, zip og smartmontools installeret
- [ ] Trin 3–4: rclone forbundet til Google Drive (`drive.file`), `about gdrive:` virker
- [ ] Trin 5: `/etc/backup-billeder/backup.conf`
- [ ] Trin 6: `/usr/local/sbin/backup-billeder`
- [ ] Trin 7: første kørsel OK, EXIF er med, anden kørsel laver intet
- [ ] Trin 8: cron + healthchecks.io
- [ ] Trin 9: zip hentet fra Drive på PC'en, billeder og video kan åbnes, dato er med
- [ ] Trin 10: SMART-tjek af Toshiba-disken
- [ ] Trin 11: gammel `~/docker/immich/library` slettet, *Free up space* først efter en uge
- [ ] Opdater [[homeserver]] (kør `/server-opsaetning`) og flyt guiden til en nummereret guide i [[00 - Oversigt]]
