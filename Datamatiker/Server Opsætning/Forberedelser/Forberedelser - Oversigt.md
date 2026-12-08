---
tags: [server, homelab, forberedelse]
oprettet: 2026-12-01
---

# Forberedelser – Oversigt

Planer til ting, der gør serveren mere robust, men som **ikke er sat op endnu**. Hver note beskriver problemet, de mulige løsninger, hvad jeg skal anskaffe/beslutte, og en trin-for-trin plan, jeg kan følge, når jeg går i gang.

Når en plan er gennemført, flyttes den til en nummereret guide i [[00 - Oversigt]], og status sættes til ✅ her.

| Emne | Problem | Status | Note |
|---|---|---|---|
| DNS-sikring | Hele hjemmenettet mister internet, hvis serveren (Pi-hole) går ned | ❌ droppet – Pi-hole fjernes i stedet ([[10 - Immich, Pi-hole og Nextcloud#2. Pi-hole – fjernes igen]]) | [[DNS-sikring]] |
| Opdateringsstrategi | Opdateringer kører uden varsel, og fejl opdages ikke | 📝 planlagt | [[Server opdaterings strategi]] |
| Netværket test-deploy | Prøve Netværket som rigtig app på `netvaerket.simonsserver.app` (midlertidigt) | 🔧 i gang – fjernes efter test | [[Netværket test-deploy]] |
| Backup af billeder | Immich-billederne ligger kun på Toshiba-disken – små udgaver som zip på Google Drive | 📝 planlagt | [[Backup af billeder]] |

Status: 📝 planlagt · 🔧 i gang · ✅ færdig (flyttet til guide) · ❌ droppet

## Idéer til senere noter
- Backup af resten: Docker-data, `/etc` og `~/.ssh` (restic + offsite) – se [[14 - Næste skridt]]
- Strømsvigt: BIOS "Restore on AC Power Loss" + evt. UPS
- Overvågning udefra (healthchecks.io), så jeg får besked, når serveren er helt nede – se [[17 - Notifikationer (Discord)]]

Status på serveren lige nu: [[homeserver]]
