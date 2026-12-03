#!/bin/bash
#==============================================================================
# secure_wipe.sh - Sicheres Loeschen von Datentraegern
#                  (NIST SP 800-88 / BSI / VSITR-Verfahren)
# Plattform: Kali Linux, Ausfuehrung als root
# Version:   4.0
# Aenderungen ggue. 3.0:
#   - Vier-Augen-Prinzip entfernt, nur noch ein Bearbeiter
#   - Protokoll: Seriennummer Geraet + Datentraeger, Verfahren, Start/Stop
#   - Protokoll wird zusaetzlich als PDF abgelegt (Fallback-Kette)
#==============================================================================

set -u

LOGDIR="/root/loeschprotokolle"
mkdir -p "$LOGDIR"

# Farben
RED=$'\e[31m'; GRN=$'\e[32m'; YEL=$'\e[33m'; CYN=$'\e[36m'; RST=$'\e[0m'

# Globale Variablen
DURCHGAENGE=0
MODUS=""                 # frei | vsitr | ata | nvme
METHODE=""
VERIFY_MODE="none"       # none | zero | aa
VERIFY_MUSTER="00"
DURCHGANG_LOG=""         # Zeilen mit Start/Ende je Durchgang

#------------------------------------------------------------------------------
# Hilfsfunktionen
#------------------------------------------------------------------------------
fehler() { echo "${RED}FEHLER: $*${RST}" >&2; exit 1; }
info()   { echo "${CYN}[INFO]${RST} $*"; }
ok()     { echo "${GRN}[OK]${RST} $*"; }
warn()   { echo "${YEL}[WARNUNG]${RST} $*"; }

zeitstempel() { date '+%Y-%m-%d %H:%M:%S'; }

dauer_format() {
    local s="$1"
    printf '%02d:%02d:%02d' $((s/3600)) $(((s%3600)/60)) $((s%60))
}

# Root-Pruefung
[ "$(id -u)" -eq 0 ] || fehler "Bitte als root ausfuehren."

# Benoetigte Programme pruefen (PDF-Tools werden separat geprueft)
for tool in lsblk hdparm smartctl nvme dd blockdev findmnt dmidecode tr head; do
    command -v "$tool" >/dev/null 2>&1 || fehler "Programm '$tool' fehlt. Installation: apt install -y dmidecode hdparm nvme-cli smartmontools util-linux coreutils enscript ghostscript python3-reportlab"
done

#------------------------------------------------------------------------------
# PDF-Erzeugung (Fallback-Kette): erzeuge_pdf <txt> <pdf>
#------------------------------------------------------------------------------
erzeuge_pdf() {
    local txt=${1:?Usage: erzeuge_pdf <txt> <pdf>}
    local pdf=${2:?Usage: erzeuge_pdf <txt> <pdf>}
    local dir tmp_ps line escaped y

    [[ -r "$txt" ]] || {
        echo "erzeuge_pdf: cannot read: $txt" >&2
        return 2
    }
    dir=$(dirname -- "$pdf")
    [[ -d "$dir" && -w "$dir" ]] || {
        echo "erzeuge_pdf: output directory not writable: $dir" >&2
        return 2
    }

    # 1a. Enscript -> PostScript -> PDF, A4 mit Courier.
    if command -v enscript >/dev/null 2>&1 &&
       command -v ps2pdf >/dev/null 2>&1; then
        tmp_ps=$(mktemp "${TMPDIR:-/tmp}/wipe-protocol.XXXXXX.ps") ||
            return 1
        if enscript -B -f Courier8 -M A4 -p "$tmp_ps" "$txt" \
              >/dev/null 2>&1 &&
           ps2pdf -sPAPERSIZE=a4 "$tmp_ps" "$pdf" >/dev/null 2>&1; then
            rm -f -- "$tmp_ps"
            echo "PDF-Verfahren: enscript + ps2pdf" >&2
            return 0
        fi
        rm -f -- "$tmp_ps" "$pdf"
    fi

    # 1b. CUPS-Filter
    if command -v cupsfilter >/dev/null 2>&1; then
        if cupsfilter -i text/plain -m application/pdf -o media=A4 \
              "$txt" >"$pdf" 2>/dev/null &&
           [[ -s "$pdf" ]]; then
            echo "PDF-Verfahren: cupsfilter" >&2
            return 0
        fi
        rm -f -- "$pdf"
    fi

    # 2. Pandoc (benoetigt zusaetzlich eine PDF-Engine, z. B. texlive-latex-base)
    if command -v pandoc >/dev/null 2>&1; then
        if pandoc "$txt" -o "$pdf" >/dev/null 2>&1 &&
           [[ -s "$pdf" ]]; then
            echo "PDF-Verfahren: pandoc" >&2
            return 0
        fi
        rm -f -- "$pdf"
    fi

    # 3. ReportLab (Courier, A4)
    if command -v python3 >/dev/null 2>&1 &&
       python3 -c 'import reportlab' >/dev/null 2>&1; then
        if python3 - "$txt" "$pdf" <<'PY'
import sys, textwrap
from reportlab.lib.pagesizes import A4
from reportlab.pdfgen import canvas

src, dest = sys.argv[1:]
with open(src, encoding="utf-8", errors="replace") as f:
    lines = f.read().splitlines()

c = canvas.Canvas(dest, pagesize=A4)
c.setTitle("Loeschprotokoll")
_, height = A4
left, top, bottom, leading = 48, height - 48, 42, 12
c.setFont("Courier", 9)
y = top

for raw in lines:
    chunks = textwrap.wrap(
        raw, width=92, replace_whitespace=False, drop_whitespace=False
    ) if raw else [""]
    for part in chunks:
        if y < bottom:
            c.showPage()
            c.setFont("Courier", 9)
            y = top
        c.drawString(left, y, part)
        y -= leading

c.save()
PY
        then
            echo "PDF-Verfahren: python3 + reportlab" >&2
            return 0
        fi
        rm -f -- "$pdf"
    fi

    # 4. Bash erzeugt PostScript, Ghostscript wandelt in PDF um
    if command -v gs >/dev/null 2>&1; then
        tmp_ps=$(mktemp "${TMPDIR:-/tmp}/wipe-protocol.XXXXXX.ps") ||
            return 1
        {
            printf '%s\n' '%!PS-Adobe-3.0' '%%BoundingBox: 0 0 595 842'
            printf '%s\n' '/Courier findfont 9 scalefont setfont'
            printf '%s\n' '/showline { 48 exch moveto show } bind def'
            y=794
            while IFS= read -r line || [[ -n "$line" ]]; do
                escaped=${line//\\/\\\\}
                escaped=${escaped//\(/\\(}
                escaped=${escaped//\)/\\)}
                if (( y < 42 )); then
                    printf '%s\n' 'showpage'
                    y=794
                fi
                printf '(%s) %d showline\n' "$escaped" "$y"
                y=$((y - 12))
            done <"$txt"
            printf '%s\n' 'showpage' '%%EOF'
        } >"$tmp_ps"

        if gs -q -dBATCH -dNOPAUSE -sDEVICE=pdfwrite \
              -sPAPERSIZE=a4 -sOutputFile="$pdf" "$tmp_ps" \
              >/dev/null 2>&1 &&
           [[ -s "$pdf" ]]; then
            rm -f -- "$tmp_ps"
            echo "PDF-Verfahren: Bash PostScript + gs" >&2
            return 0
        fi
        rm -f -- "$tmp_ps" "$pdf"
    fi

    echo "erzeuge_pdf: kein nutzbares PDF-Verfahren gefunden" >&2
    return 1
}

#------------------------------------------------------------------------------
# Seriennummer der Platte / Modell
#------------------------------------------------------------------------------
hole_seriennummer() {
    local dev="$1" sn=""
    sn=$(lsblk -dno SERIAL "$dev" 2>/dev/null | tr -d ' ')
    if [ -z "$sn" ]; then
        sn=$(smartctl -i "$dev" 2>/dev/null | awk -F: '/Serial [Nn]umber/ {gsub(/^[ \t]+/,"",$2); print $2; exit}')
    fi
    if [ -z "$sn" ] && [[ "$dev" == /dev/nvme* ]]; then
        sn=$(nvme id-ctrl "$dev" 2>/dev/null | awk -F: '/^sn / {gsub(/^[ \t]+/,"",$2); print $2; exit}')
    fi
    if [ -z "$sn" ]; then
        sn=$(hdparm -I "$dev" 2>/dev/null | awk -F: '/Serial Number/ {gsub(/^[ \t]+/,"",$2); print $2; exit}')
    fi
    echo "${sn:-UNBEKANNT}"
}

hole_modell() {
    local dev="$1" m=""
    m=$(lsblk -dno MODEL "$dev" 2>/dev/null | sed 's/[ \t]*$//')
    echo "${m:-UNBEKANNT}"
}

#------------------------------------------------------------------------------
# Geraeteinformationen des Rechners (DMI)
#------------------------------------------------------------------------------
ist_platzhalter() {
    local v
    v=$(echo "$1" | tr '[:upper:]' '[:lower:]')
    case "$v" in
        ""|"to be filled by o.e.m."|"default string"|"none"|"not specified"|"system serial number"|"0"|"n/a"|"unknown") return 0 ;;
        *) return 1 ;;
    esac
}

hole_geraeteinfo() {
    GER_HERSTELLER=$(dmidecode -s system-manufacturer 2>/dev/null | head -n1)
    GER_PRODUKT=$(dmidecode -s system-product-name 2>/dev/null | head -n1)
    GER_SERIAL=$(dmidecode -s system-serial-number 2>/dev/null | head -n1)
    GER_ASSET=$(dmidecode -s chassis-asset-tag 2>/dev/null | head -n1)

    GER_HERSTELLER="${GER_HERSTELLER:-UNBEKANNT}"
    GER_PRODUKT="${GER_PRODUKT:-UNBEKANNT}"

    if ist_platzhalter "$GER_SERIAL"; then
        warn "Seriennummer des Geraets konnte nicht automatisch gelesen werden."
        read -rp "Seriennummer des Geraets manuell eingeben (Enter = unbekannt): " GER_SERIAL
        GER_SERIAL="${GER_SERIAL:-UNBEKANNT}"
        GER_SERIAL_QUELLE="manuell eingegeben"
    else
        GER_SERIAL_QUELLE="automatisch (dmidecode)"
    fi
    ist_platzhalter "$GER_ASSET" && GER_ASSET="-"
}

#------------------------------------------------------------------------------
# SMART-Werte (Reallocated / Pending Sektoren)
#------------------------------------------------------------------------------
hole_smart_kurz() {
    local dev="$1" out
    if [[ "$dev" == /dev/nvme* ]]; then
        out=$(smartctl -A "$dev" 2>/dev/null | awk -F: '/Available Spare:|Percentage Used:|Media and Data Integrity Errors:/ {gsub(/^[ \t]+/,"",$2); printf "%s=%s; ", $1, $2}')
    else
        out=$(smartctl -A "$dev" 2>/dev/null | awk '/Reallocated_Sector_Ct|Current_Pending_Sector|Offline_Uncorrectable/ {printf "%s=%s; ", $2, $NF}')
    fi
    echo "${out:-nicht verfuegbar}"
}

#------------------------------------------------------------------------------
# Systemlaufwerke ermitteln (werden nie geloescht)
#------------------------------------------------------------------------------
system_laufwerke() {
    local src
    for mp in / /boot /boot/efi /run/live/medium /lib/live/mount/medium /cdrom; do
        src=$(findmnt -n -o SOURCE "$mp" 2>/dev/null) || continue
        [ -b "$src" ] || continue
        lsblk -no PKNAME "$src" 2>/dev/null | head -n1
    done | sort -u
}

#------------------------------------------------------------------------------
# Typ erkennen: nvme / ssd / hdd
#------------------------------------------------------------------------------
erkenne_typ() {
    local dev="$1" name rot
    name=$(basename "$dev")
    if [[ "$name" == nvme* ]]; then
        echo "nvme"; return
    fi
    rot=$(cat "/sys/block/$name/queue/rotational" 2>/dev/null || echo 1)
    if [ "$rot" = "0" ]; then echo "ssd"; else echo "hdd"; fi
}

#------------------------------------------------------------------------------
# Laufwerksliste (nummerierte Auswahl)
#------------------------------------------------------------------------------
declare -a LW_DEV LW_SPERRE

baue_liste() {
    LW_DEV=()
    LW_SPERRE=()
    local sysdrv name
    sysdrv=$(system_laufwerke)
    while read -r name; do
        LW_DEV+=("/dev/$name")
        if echo "$sysdrv" | grep -qx "$name"; then
            LW_SPERRE+=("1")
        else
            LW_SPERRE+=("0")
        fi
    done < <(lsblk -dno NAME,TYPE | awk '$2=="disk" {print $1}')
}

zeige_liste() {
    echo
    echo "======================================================================================="
    echo " Erkannte Laufwerke"
    echo "======================================================================================="
    printf " %-4s %-14s %-9s %-26s %-22s %s\n" "NR" "GERAET" "GROESSE" "MODELL" "SERIENNUMMER" "HINWEIS"
    echo "---------------------------------------------------------------------------------------"
    local i dev size model sn hint
    for i in "${!LW_DEV[@]}"; do
        dev="${LW_DEV[$i]}"
        size=$(lsblk -dno SIZE "$dev")
        model=$(hole_modell "$dev")
        sn=$(hole_seriennummer "$dev")
        hint=""
        if [ "${LW_SPERRE[$i]}" = "1" ]; then
            hint="${RED}SYSTEM/LIVE-MEDIUM - gesperrt${RST}"
        fi
        printf " %-4s %-14s %-9s %-26s %-22s %s\n" "$((i+1))" "$dev" "$size" "${model:0:25}" "$sn" "$hint"
    done
    echo "---------------------------------------------------------------------------------------"
    echo " 0    Abbruch"
    echo
}

#------------------------------------------------------------------------------
# Methode: NVMe Sanitize / Format (NIST Purge)
#------------------------------------------------------------------------------
loesche_nvme() {
    local dev="$1"
    local ctrl
    ctrl=$(echo "$dev" | sed -E 's/n[0-9]+$//')

    local sanicap
    sanicap=$(nvme id-ctrl "$ctrl" 2>/dev/null | awk -F: '/^sanicap/ {gsub(/[ \t]/,"",$2); print $2}')

    if [ -n "$sanicap" ] && [ "$sanicap" != "0" ]; then
        info "NVMe unterstuetzt Sanitize (sanicap=$sanicap)."
        local sanact=""
        if (( sanicap & 2 )); then sanact=2; METHODE="NVMe Sanitize Block Erase (NIST Purge)"
        elif (( sanicap & 1 )); then sanact=4; METHODE="NVMe Sanitize Crypto Erase (NIST Purge)"
        elif (( sanicap & 4 )); then sanact=3; METHODE="NVMe Sanitize Overwrite (NIST Purge)"
        fi
        if [ -n "$sanact" ]; then
            info "Starte: $METHODE"
            nvme sanitize "$ctrl" --sanact="$sanact" || return 1
            info "Warte auf Abschluss des Sanitize-Vorgangs ..."
            while true; do
                local log sraw prog
                log=$(nvme sanitize-log "$ctrl" 2>/dev/null)
                prog=$(echo "$log" | awk -F: '/Sanitize Progress/ {print $2; exit}')
                sraw=$(echo "$log" | awk '/\(SSTAT\)/ {print $NF; exit}')
                echo "   Fortschritt:${prog}  SSTAT:${sraw}"
                if [[ "$sraw" =~ ^0x ]] && (( (sraw & 7) == 1 )); then
                    break
                fi
                if [ -z "$sraw" ]; then sleep 30; break; fi
                sleep 10
            done
            return 0
        fi
    fi

    warn "Sanitize nicht verfuegbar - verwende nvme format mit Secure Erase Setting."
    METHODE="NVMe Format SES=1 (User Data Erase)"
    nvme format "$dev" --ses=1 --force || return 1
    return 0
}

#------------------------------------------------------------------------------
# Methode: ATA Secure Erase (NIST Purge)
#------------------------------------------------------------------------------
loesche_ata_secure_erase() {
    local dev="$1"
    local info_out
    info_out=$(hdparm -I "$dev" 2>/dev/null)

    echo "$info_out" | grep -q "Security:" || { warn "Laufwerk meldet keine ATA-Security-Unterstuetzung."; return 1; }

    if echo "$info_out" | grep -E "^\s+frozen\s*$" >/dev/null; then
        warn "Laufwerk ist 'frozen'. Abhilfe: Rechner in Standby versetzen (systemctl suspend),"
        warn "aufwecken und Script erneut starten, oder Laufwerk im Betrieb neu anstecken (Hotplug)."
        return 1
    fi

    if ! echo "$info_out" | grep -q "SECURITY ERASE UNIT"; then
        warn "SECURITY ERASE UNIT wird nicht unterstuetzt."
        return 1
    fi

    local pw="Loeschen$(date +%s)"
    info "Setze temporaeres ATA-Passwort ..."
    hdparm --user-master u --security-set-pass "$pw" "$dev" || return 1

    if echo "$info_out" | grep -q "supported: enhanced erase"; then
        METHODE="ATA Enhanced Secure Erase (NIST Purge)"
        info "Starte: $METHODE (kann Stunden dauern)"
        hdparm --user-master u --security-erase-enhanced "$pw" "$dev"
    else
        METHODE="ATA Secure Erase (NIST Purge)"
        info "Starte: $METHODE (kann Stunden dauern)"
        hdparm --user-master u --security-erase "$pw" "$dev"
    fi
    local rc=$?

    if [ $rc -ne 0 ]; then
        warn "Secure Erase fehlgeschlagen - Passwort wird zurueckgesetzt."
        hdparm --user-master u --security-disable "$pw" "$dev" >/dev/null 2>&1
        return 1
    fi
    return 0
}

#------------------------------------------------------------------------------
# Ein einzelner Ueberschreib-Durchgang
#   $1 = Geraet, $2 = Nummer, $3 = Gesamt, $4 = Muster (random | 00 | FF | AA ...)
#------------------------------------------------------------------------------
ein_durchgang() {
    local dev="$1" nr="$2" gesamt="$3" muster="$4"
    local t_start t_ende s_start s_ende

    t_start=$(zeitstempel); s_start=$(date +%s)
    echo
    info "Durchgang $nr von $gesamt (Muster: $muster) - Start: $t_start"

    if [ "$muster" = "random" ]; then
        dd if=/dev/urandom of="$dev" bs=4M oflag=direct status=progress conv=fsync 2>&1
    else
        local oct
        oct=$(printf '\\%03o' "0x$muster")
        if [ "$muster" = "00" ]; then
            dd if=/dev/zero of="$dev" bs=4M oflag=direct status=progress conv=fsync 2>&1
        else
            tr '\0' "$oct" < /dev/zero | dd of="$dev" bs=4M iflag=fullblock oflag=direct status=progress conv=fsync 2>&1
        fi
    fi

    if [ ! -b "$dev" ]; then
        warn "Geraet $dev ist waehrend des Durchgangs verschwunden!"
        return 1
    fi
    sync
    t_ende=$(zeitstempel); s_ende=$(date +%s)
    ok "Durchgang $nr von $gesamt abgeschlossen - Ende: $t_ende (Dauer $(dauer_format $((s_ende-s_start))))"
    DURCHGANG_LOG+="  Durchgang $nr/$gesamt  Muster $muster  Start $t_start  Ende $t_ende  Dauer $(dauer_format $((s_ende-s_start)))"$'\n'
    return 0
}

#------------------------------------------------------------------------------
# Modus FREI: manuelle Anzahl, (N-1)x Zufall + 1x Nullen
#------------------------------------------------------------------------------
loesche_frei() {
    local dev="$1" n="$DURCHGAENGE" pass
    METHODE="Frei: ${n} Durchgaenge ($((n-1))x Zufallsdaten + 1x Nullen) (NIST Clear / BSI)"
    [ "$n" -eq 1 ] && METHODE="Frei: 1 Durchgang (Nullen) (NIST Clear / BSI)"
    info "Starte: $METHODE"
    for ((pass=1; pass<=n; pass++)); do
        if [ "$pass" -lt "$n" ]; then
            ein_durchgang "$dev" "$pass" "$n" "random" || return 1
        else
            ein_durchgang "$dev" "$pass" "$n" "00" || return 1
        fi
    done
    VERIFY_MODE="zero"; VERIFY_MUSTER="00"
    return 0
}

#------------------------------------------------------------------------------
# Modus VSITR: 7 Durchgaenge 00,FF,00,FF,00,FF,AA
#------------------------------------------------------------------------------
loesche_vsitr() {
    local dev="$1"
    local -a muster=(00 FF 00 FF 00 FF AA)
    local n=${#muster[@]} i
    DURCHGAENGE=$n
    METHODE="VSITR-Verfahren: 7 Durchgaenge (00, FF, 00, FF, 00, FF, AA)"
    info "Starte: $METHODE"
    for ((i=0; i<n; i++)); do
        ein_durchgang "$dev" "$((i+1))" "$n" "${muster[$i]}" || return 1
    done
    VERIFY_MODE="aa"; VERIFY_MUSTER="AA"
    return 0
}

#------------------------------------------------------------------------------
# Verifikation (Stichproben auf erwartetes Endmuster)
#------------------------------------------------------------------------------
verifiziere() {
    local dev="$1" muster="$2"
    info "Verifikation: pruefe Stichproben (erwartet: nur 0x$muster) ..."
    local size bs=1048576 stichproben=64 fehler_cnt=0
    size=$(blockdev --getsize64 "$dev")
    local blocks=$(( size / bs ))
    [ "$blocks" -gt 0 ] || return 0

    local positions=(0 $((blocks-1)))
    local i
    for ((i=0; i<stichproben; i++)); do
        positions+=( $(( (RANDOM * 32768 + RANDOM) % blocks )) )
    done

    local oct
    oct=$(printf '\\%03o' "0x$muster")

    local p
    for p in "${positions[@]}"; do
        if dd if="$dev" bs=$bs skip="$p" count=1 2>/dev/null | tr -d "$oct" | head -c 1 | grep -q .; then
            fehler_cnt=$((fehler_cnt+1))
        fi
    done

    if [ "$fehler_cnt" -gt 0 ]; then
        warn "Verifikation: $fehler_cnt von ${#positions[@]} Stichproben weichen vom Muster 0x$muster ab!"
        return 1
    fi
    ok "Verifikation bestanden (${#positions[@]} Stichproben, alle 0x$muster)."
    return 0
}

#==============================================================================
# Hauptprogramm
#==============================================================================
clear
echo "${RED}==============================================================${RST}"
echo "${RED}  SECURE WIPE v4.0 - Datentraeger unwiederbringlich loeschen${RST}"
echo "${RED}  Alle Daten auf dem gewaehlten Laufwerk gehen VERLOREN!${RST}"
echo "${RED}==============================================================${RST}"

# Geraeteinformationen (Rechner)
hole_geraeteinfo
echo
echo "--------------------------------------------------------------"
echo " GERAET (Rechner, an dem geloescht wird)"
echo "--------------------------------------------------------------"
echo " Hersteller:        $GER_HERSTELLER"
echo " Produkt:           $GER_PRODUKT"
echo " ${YEL}Seriennummer:      $GER_SERIAL${RST}  ($GER_SERIAL_QUELLE)"
echo " Asset Tag:         $GER_ASSET"
echo "--------------------------------------------------------------"

# Laufwerksliste und Auswahl
baue_liste
[ "${#LW_DEV[@]}" -gt 0 ] || fehler "Keine Laufwerke gefunden."
zeige_liste

while true; do
    read -rp "Nummer des zu loeschenden Laufwerks eingeben (0 = Abbruch): " AUSWAHL
    if ! [[ "$AUSWAHL" =~ ^[0-9]+$ ]]; then
        warn "Bitte nur eine Ziffer eingeben."
        continue
    fi
    if [ "$AUSWAHL" -eq 0 ]; then
        info "Abbruch durch Benutzer."
        exit 0
    fi
    if [ "$AUSWAHL" -lt 1 ] || [ "$AUSWAHL" -gt "${#LW_DEV[@]}" ]; then
        warn "Ungueltige Nummer. Gueltig: 1 bis ${#LW_DEV[@]}."
        continue
    fi
    IDX=$((AUSWAHL-1))
    if [ "${LW_SPERRE[$IDX]}" = "1" ]; then
        warn "Laufwerk ${LW_DEV[$IDX]} ist System-/Live-Laufwerk und gesperrt. Bitte anderes waehlen."
        continue
    fi
    break
done

DEV="${LW_DEV[$IDX]}"
[ -b "$DEV" ] || fehler "'$DEV' ist kein Blockgeraet."

# Eingehaengte Partitionen aushaengen
if lsblk -no MOUNTPOINT "$DEV" | grep -q .; then
    warn "Auf $DEV sind Partitionen eingehaengt:"
    lsblk -no NAME,MOUNTPOINT "$DEV" | grep -v '^$'
    read -rp "Alle aushaengen? (JA/NEIN): " ANTW
    [ "$ANTW" = "JA" ] || fehler "Abbruch."
    for p in $(lsblk -lno PATH,MOUNTPOINT "$DEV" | awk 'NF==2 {print $1}'); do
        umount "$p" || fehler "Konnte $p nicht aushaengen."
    done
fi

SERIAL=$(hole_seriennummer "$DEV")
MODEL=$(hole_modell "$DEV")
GROESSE=$(lsblk -dno SIZE "$DEV")
TYP=$(erkenne_typ "$DEV")
SMART_VOR=$(hole_smart_kurz "$DEV")

echo
echo "--------------------------------------------------------------"
echo " AUSGEWAEHLTES LAUFWERK"
echo "--------------------------------------------------------------"
echo " Geraet:            $DEV"
echo " Modell:            $MODEL"
echo " ${YEL}Seriennummer:      $SERIAL${RST}"
echo " Groesse:           $GROESSE"
echo " Typ:               $TYP"
echo " SMART (vorher):    $SMART_VOR"
echo "--------------------------------------------------------------"
echo
echo "Bitte Seriennummer mit dem Aufkleber auf dem physischen Laufwerk vergleichen!"
echo

# Zusatzangaben fuer das Protokoll
read -rp "Name des Bearbeiters: " BEARBEITER
[ -n "$BEARBEITER" ] || fehler "Name des Bearbeiters ist erforderlich."

# Methodenwahl
echo
if [ "$TYP" = "nvme" ]; then
    MODUS="nvme"
    info "NVMe erkannt: Firmware-Loeschung (Sanitize) wird verwendet."
else
    echo "Verfuegbare Loeschmethoden:"
    echo "  1) Frei: Anzahl Durchgaenge manuell festlegen (Zufallsdaten + Nullen)"
    echo "  2) VSITR: 7 Durchgaenge (00, FF, 00, FF, 00, FF, AA) + Verifikation"
    echo "  3) ATA Secure Erase (Firmware, empfohlen fuer SSD, falls unterstuetzt)"
    echo "  0) Abbruch"
    while true; do
        read -rp "Methode waehlen [1/2/3/0]: " M
        case "$M" in
            1) MODUS="frei"; break ;;
            2) MODUS="vsitr"; break ;;
            3) MODUS="ata"; break ;;
            0) info "Abbruch durch Benutzer."; exit 0 ;;
            *) warn "Bitte 1, 2, 3 oder 0 eingeben." ;;
        esac
    done
fi

# Anzahl Durchgaenge manuell (nur Modus frei)
if [ "$MODUS" = "frei" ]; then
    while true; do
        read -rp "Anzahl der Loeschdurchgaenge eingeben (1-35): " DURCHGAENGE
        if [[ "$DURCHGAENGE" =~ ^[0-9]+$ ]] && [ "$DURCHGAENGE" -ge 1 ] && [ "$DURCHGAENGE" -le 35 ]; then
            break
        fi
        warn "Bitte eine ganze Zahl zwischen 1 und 35 eingeben."
    done
fi

# SSD-Warnung bei Ueberschreib-Modi
if [ "$TYP" = "ssd" ] && { [ "$MODUS" = "frei" ] || [ "$MODUS" = "vsitr" ]; }; then
    warn "SSD: Ueberschreiben (auch VSITR) erreicht wegen Wear-Leveling nicht alle Zellen."
    warn "Fuer SSDs ATA Secure Erase nutzen und bei hohem Schutzbedarf physisch vernichten!"
fi

# Zusammenfassung
echo
echo "--------------------------------------------------------------"
echo " ZUSAMMENFASSUNG"
echo "--------------------------------------------------------------"
echo " Geraet S/N:        $GER_SERIAL"
echo " Laufwerk:          $DEV  ($MODEL)"
echo " ${YEL}Laufwerk S/N:      $SERIAL${RST}"
echo " Modus:             $MODUS"
[ "$MODUS" = "frei" ] && echo " Durchgaenge:       $DURCHGAENGE"
[ "$MODUS" = "vsitr" ] && echo " Durchgaenge:       7 (00, FF, 00, FF, 00, FF, AA)"
echo " Bearbeiter:        $BEARBEITER"
echo "--------------------------------------------------------------"
echo
read -rp "${RED}Alle Daten auf $DEV (S/N: $SERIAL) unwiderruflich loeschen? Zur Bestaetigung 'JA' eingeben: ${RST}" FINAL
[ "$FINAL" = "JA" ] || fehler "Abbruch durch Benutzer (Eingabe war nicht exakt 'JA')."

#------------------------------------------------------------------------------
# Loeschvorgang
#------------------------------------------------------------------------------
START=$(zeitstempel)
START_S=$(date +%s)
ERGEBNIS="FEHLGESCHLAGEN"

echo
info "Startzeit: $START"

case "$MODUS" in
    nvme)
        if loesche_nvme "$DEV"; then
            ERGEBNIS="ERFOLGREICH"
            echo
            read -rp "Zusaetzlich per VSITR-Muster ueberschreiben? (JA/NEIN): " ZUS
            if [ "$ZUS" = "JA" ]; then
                METHODE_NVME="$METHODE"
                if loesche_vsitr "$DEV"; then
                    METHODE="$METHODE_NVME + VSITR-Ueberschreiben (7 Durchgaenge)"
                else
                    ERGEBNIS="TEILWEISE (Sanitize ok, Ueberschreiben fehlgeschlagen)"
                fi
            fi
        fi
        ;;
    ata)
        if loesche_ata_secure_erase "$DEV"; then
            ERGEBNIS="ERFOLGREICH"
        else
            warn "ATA Secure Erase nicht moeglich/fehlgeschlagen."
            read -rp "Stattdessen VSITR-Ueberschreiben (7 Durchgaenge) ausfuehren? (JA/NEIN): " FB
            if [ "$FB" = "JA" ]; then
                if loesche_vsitr "$DEV"; then ERGEBNIS="ERFOLGREICH"; fi
            fi
        fi
        ;;
    frei)
        if loesche_frei "$DEV"; then ERGEBNIS="ERFOLGREICH"; fi
        ;;
    vsitr)
        if loesche_vsitr "$DEV"; then ERGEBNIS="ERFOLGREICH"; fi
        ;;
esac

# Verifikation
VERIF="nicht durchgefuehrt"
if [ "$VERIFY_MODE" != "none" ] && [ "$ERGEBNIS" != "FEHLGESCHLAGEN" ]; then
    if verifiziere "$DEV" "$VERIFY_MUSTER"; then
        VERIF="bestanden (Endmuster 0x$VERIFY_MUSTER)"
    else
        VERIF="FEHLGESCHLAGEN"
        ERGEBNIS="FEHLGESCHLAGEN (Verifikation)"
    fi
fi

ENDE=$(zeitstempel)
ENDE_S=$(date +%s)
GESAMTDAUER=$(dauer_format $((ENDE_S-START_S)))
SMART_NACH=$(hole_smart_kurz "$DEV")

info "Stopzeit: $ENDE (Dauer $GESAMTDAUER)"

#------------------------------------------------------------------------------
# Protokoll schreiben (TXT) und als PDF ablegen
#------------------------------------------------------------------------------
BASIS="$LOGDIR/wipe_${SERIAL}_$(date +%Y%m%d_%H%M%S)"
PROTOKOLL="${BASIS}.txt"
PROTOKOLL_PDF="${BASIS}.pdf"

{
    echo "=============================================================="
    echo " LOESCHPROTOKOLL"
    echo "=============================================================="
    echo "Startzeit:          $START"
    echo "Stopzeit:           $ENDE"
    echo "Gesamtdauer:        $GESAMTDAUER"
    echo "--------------------------------------------------------------"
    echo " GERAET"
    echo "Hersteller:         $GER_HERSTELLER"
    echo "Produkt:            $GER_PRODUKT"
    echo "Seriennummer Geraet:        $GER_SERIAL"
    echo "--------------------------------------------------------------"
    echo " GELOESCHTER DATENTRAEGER"
    echo "Modell:             $MODEL"
    echo "Seriennummer Datentraeger:  $SERIAL"
    echo "Groesse:            $GROESSE"
    echo "Typ:                $TYP"
    echo "SMART vorher:       $SMART_VOR"
    echo "SMART nachher:      $SMART_NACH"
    echo "--------------------------------------------------------------"
    echo " VERFAHREN"
    echo "Verfahren:          ${METHODE:-keine}"
    [ "$DURCHGAENGE" -gt 0 ] && echo "Anzahl Durchgaenge: $DURCHGAENGE"
    if [ -n "$DURCHGANG_LOG" ]; then
        echo "Durchgaenge im Detail:"
        printf '%s' "$DURCHGANG_LOG"
    fi
    echo "Verifikation:       $VERIF"
    echo "Ergebnis:           $ERGEBNIS"
    echo "--------------------------------------------------------------"
    echo "Bearbeiter:         $BEARBEITER"
    echo "=============================================================="
} | tee "$PROTOKOLL"

echo
ok "Protokoll (TXT): $PROTOKOLL"

if erzeuge_pdf "$PROTOKOLL" "$PROTOKOLL_PDF"; then
    ok "Protokoll (PDF): $PROTOKOLL_PDF"
else
    warn "PDF konnte nicht erzeugt werden. Pakete pruefen: apt install -y enscript ghostscript python3-reportlab"
fi

echo
echo "Hinweis: Fuer hoechsten Schutzbedarf Laufwerk zusaetzlich physisch zerstoeren."
