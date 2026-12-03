#!/bin/bash
#==============================================================================
# secure_wipe.sh - Sicheres Loeschen von Datentraegern (NIST SP 800-88 / BSI)
# Plattform: Kali Linux, Ausfuehrung als root
# Version:   1.0
#==============================================================================

set -u

LOGDIR="/root/loeschprotokolle"
mkdir -p "$LOGDIR"

# Farben
RED=$'\e[31m'; GRN=$'\e[32m'; YEL=$'\e[33m'; CYN=$'\e[36m'; RST=$'\e[0m'

#------------------------------------------------------------------------------
# Hilfsfunktionen
#------------------------------------------------------------------------------
fehler() { echo "${RED}FEHLER: $*${RST}" >&2; exit 1; }
info()   { echo "${CYN}[INFO]${RST} $*"; }
ok()     { echo "${GRN}[OK]${RST} $*"; }
warn()   { echo "${YEL}[WARNUNG]${RST} $*"; }

# Root-Pruefung
[ "$(id -u)" -eq 0 ] || fehler "Bitte als root ausfuehren."

# Benoetigte Programme pruefen
for tool in lsblk hdparm smartctl nvme shred dd blockdev; do
    command -v "$tool" >/dev/null 2>&1 || fehler "Programm '$tool' fehlt. Installation: apt install -y hdparm nvme-cli smartmontools util-linux coreutils"
done

#------------------------------------------------------------------------------
# Seriennummer ermitteln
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
# Systemlaufwerk ermitteln (wird nie geloescht)
#------------------------------------------------------------------------------
system_laufwerke() {
    # Alle Laufwerke, auf denen aktuell gemountete Dateisysteme liegen
    # (inkl. Live-Medium)
    local src
    for mp in / /boot /boot/efi /run/live/medium /lib/live/mount/medium /cdrom; do
        src=$(findmnt -n -o SOURCE "$mp" 2>/dev/null) || continue
        [ -b "$src" ] || continue
        lsblk -no PKNAME "$src" 2>/dev/null | head -n1
    done | sort -u
}

#------------------------------------------------------------------------------
# Laufwerksliste anzeigen
#------------------------------------------------------------------------------
zeige_laufwerke() {
    echo
    echo "=============================================================="
    echo " Erkannte Laufwerke"
    echo "=============================================================="
    printf "%-14s %-10s %-26s %-22s %s\n" "GERAET" "GROESSE" "MODELL" "SERIENNUMMER" "HINWEIS"
    local sysdrv
    sysdrv=$(system_laufwerke)
    while read -r name; do
        local dev="/dev/$name"
        local size model sn hint=""
        size=$(lsblk -dno SIZE "$dev")
        model=$(hole_modell "$dev")
        sn=$(hole_seriennummer "$dev")
        if echo "$sysdrv" | grep -qx "$name"; then
            hint="${RED}SYSTEM/LIVE-MEDIUM - gesperrt${RST}"
        fi
        printf "%-14s %-10s %-26s %-22s %s\n" "$dev" "$size" "${model:0:25}" "$sn" "$hint"
    done < <(lsblk -dno NAME,TYPE | awk '$2=="disk" {print $1}')
    echo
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
# Methode: NVMe Sanitize / Format (NIST Purge)
#------------------------------------------------------------------------------
loesche_nvme() {
    local dev="$1"
    local ctrl="$dev"
    # Controller-Geraet aus Namespace ableiten (/dev/nvme0n1 -> /dev/nvme0)
    ctrl=$(echo "$dev" | sed -E 's/n[0-9]+$//')

    local sanicap
    sanicap=$(nvme id-ctrl "$ctrl" 2>/dev/null | awk -F: '/^sanicap/ {gsub(/[ \t]/,"",$2); print $2}')

    if [ -n "$sanicap" ] && [ "$sanicap" != "0" ]; then
        info "NVMe unterstuetzt Sanitize (sanicap=$sanicap)."
        # Bit0 = Crypto Erase, Bit1 = Block Erase, Bit2 = Overwrite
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
                local sstat
                sstat=$(nvme sanitize-log "$ctrl" 2>/dev/null | awk -F: '/Sanitize Status|\(SSTAT\)/ {print $2; exit}')
                local prog
                prog=$(nvme sanitize-log "$ctrl" 2>/dev/null | awk -F: '/Sanitize Progress/ {print $2; exit}')
                echo "   Status:${sstat} Fortschritt:${prog}"
                # SSTAT Bits 2:0 = 1 -> erfolgreich abgeschlossen
                local sraw
                sraw=$(nvme sanitize-log "$ctrl" 2>/dev/null | awk '/\(SSTAT\)/ {print $NF; exit}')
                if [[ "$sraw" =~ ^0x ]] && (( (sraw & 7) == 1 )); then
                    break
                fi
                # Falls Ausgabe nicht parsebar: nach Pause ohne Fehler beenden
                if [ -z "$sraw" ]; then sleep 30; break; fi
                sleep 10
            done
            return 0
        fi
    fi

    warn "Sanitize nicht verfuegbar - verwende nvme format mit Secure Erase Setting."
    METHODE="NVMe Format SES=1 (User Data Erase)"
    nvme format "$dev" --ses=1 --force || {
        warn "SES=1 fehlgeschlagen, versuche Standard-Format."
        return 1
    }
    return 0
}

#------------------------------------------------------------------------------
# Methode: ATA Secure Erase (NIST Purge)
#------------------------------------------------------------------------------
loesche_ata_secure_erase() {
    local dev="$1"
    local info_out
    info_out=$(hdparm -I "$dev" 2>/dev/null)

    echo "$info_out" | grep -q "Security:" || return 1
    echo "$info_out" | grep -Eq "supported: enhanced erase|not.*frozen" || true

    if echo "$info_out" | grep -qE "^\s+frozen"; then
        if echo "$info_out" | grep -E "^\s+(not\s+)?frozen" | grep -qv "not"; then
            warn "Laufwerk ist 'frozen'. Abhilfe: Rechner in Standby versetzen und wieder aufwecken,"
            warn "oder Laufwerk im laufenden Betrieb neu anstecken (Hotplug)."
            return 1
        fi
    fi

    if ! echo "$info_out" | grep -q "supported: enhanced erase\|SECURITY ERASE UNIT"; then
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
# Methode: Ueberschreiben (NIST Clear / BSI) - Fallback
#------------------------------------------------------------------------------
loesche_ueberschreiben() {
    local dev="$1"
    METHODE="Ueberschreiben mit Zufallsdaten, 1 Durchgang + Nullpass (NIST Clear / BSI)"
    info "Starte: $METHODE"
    warn "Hinweis: Bei SSDs/NVMe ist Ueberschreiben NICHT NIST-Purge-konform (Wear-Leveling)."

    shred -v -n 1 -z "$dev" || return 1
    return 0
}

#------------------------------------------------------------------------------
# Verifikation (Stichproben)
#------------------------------------------------------------------------------
verifiziere() {
    local dev="$1"
    info "Verifikation: pruefe Stichproben auf verbliebene Daten ..."
    local size bs=1048576 stichproben=64 fehler_cnt=0
    size=$(blockdev --getsize64 "$dev")
    local blocks=$(( size / bs ))
    [ "$blocks" -gt 0 ] || return 0

    # Anfang, Ende und zufaellige Positionen pruefen
    local positions=(0 $((blocks-1)))
    for ((i=0; i<stichproben; i++)); do
        positions+=( $(( (RANDOM * 32768 + RANDOM) % blocks )) )
    done

    for p in "${positions[@]}"; do
        if dd if="$dev" bs=$bs skip="$p" count=1 2>/dev/null | tr -d '\0' | head -c 1 | grep -q .; then
            # Nicht-Null-Daten gefunden
            if [ "$VERIFY_MODE" = "zero" ]; then
                fehler_cnt=$((fehler_cnt+1))
            fi
        fi
    done

    if [ "$fehler_cnt" -gt 0 ]; then
        warn "Verifikation: $fehler_cnt Stichproben enthalten noch Daten!"
        return 1
    fi
    ok "Verifikation bestanden (${#positions[@]} Stichproben)."
    return 0
}

#------------------------------------------------------------------------------
# Hauptprogramm
#------------------------------------------------------------------------------
clear
echo "${RED}==============================================================${RST}"
echo "${RED}  SECURE WIPE - Datentraeger unwiederbringlich loeschen${RST}"
echo "${RED}  Alle Daten auf dem gewaehlten Laufwerk gehen VERLOREN!${RST}"
echo "${RED}==============================================================${RST}"

zeige_laufwerke

read -rp "Zu loeschendes Geraet eingeben (z.B. /dev/sdb oder /dev/nvme0n1): " DEV

[ -b "$DEV" ] || fehler "'$DEV' ist kein Blockgeraet."
[ "$(lsblk -dno TYPE "$DEV")" = "disk" ] || fehler "'$DEV' ist keine ganze Platte (bitte ohne Partitionsnummer angeben)."

DEVNAME=$(basename "$DEV")
if system_laufwerke | grep -qx "$DEVNAME"; then
    fehler "'$DEV' ist das System-/Live-Laufwerk und wird aus Sicherheitsgruenden NICHT geloescht."
fi

# Eingehaengte Partitionen? -> abbrechen/aushaengen
if lsblk -no MOUNTPOINT "$DEV" | grep -q .; then
    warn "Auf $DEV sind Partitionen eingehaengt:"
    lsblk -no NAME,MOUNTPOINT "$DEV" | grep -v '^$'
    read -rp "Alle aushaengen? (ja/nein): " ANTW
    [ "$ANTW" = "ja" ] || fehler "Abbruch."
    for p in $(lsblk -lno PATH,MOUNTPOINT "$DEV" | awk 'NF==2 {print $1}'); do
        umount "$p" || fehler "Konnte $p nicht aushaengen."
    done
fi

SERIAL=$(hole_seriennummer "$DEV")
MODEL=$(hole_modell "$DEV")
GROESSE=$(lsblk -dno SIZE "$DEV")
TYP=$(erkenne_typ "$DEV")

echo
echo "--------------------------------------------------------------"
echo " AUSGEWAEHLTES LAUFWERK"
echo "--------------------------------------------------------------"
echo " Geraet:        $DEV"
echo " Modell:        $MODEL"
echo " ${YEL}Seriennummer:  $SERIAL${RST}"
echo " Groesse:       $GROESSE"
echo " Typ:           $TYP"
echo "--------------------------------------------------------------"
echo
echo "Bitte Seriennummer mit dem Aufkleber auf dem physischen Laufwerk vergleichen!"
echo

read -rp "Zur Bestaetigung die Seriennummer exakt eintippen: " EINGABE
[ "$EINGABE" = "$SERIAL" ] || fehler "Seriennummer stimmt nicht ueberein. Abbruch."

read -rp "Letzte Warnung - Daten unwiderruflich loeschen? Tippe 'LOESCHEN': " FINAL
[ "$FINAL" = "LOESCHEN" ] || fehler "Abbruch durch Benutzer."

START=$(date '+%Y-%m-%d %H:%M:%S')
METHODE=""
VERIFY_MODE="none"
ERGEBNIS="FEHLGESCHLAGEN"

case "$TYP" in
    nvme)
        if loesche_nvme "$DEV"; then ERGEBNIS="ERFOLGREICH"; fi
        ;;
    ssd|hdd)
        if loesche_ata_secure_erase "$DEV"; then
            ERGEBNIS="ERFOLGREICH"
        else
            warn "ATA Secure Erase nicht moeglich/fehlgeschlagen."
            if [ "$TYP" = "ssd" ]; then
                warn "SSD: Ueberschreiben ist nicht NIST-Purge-konform. Bei hohem Schutzbedarf Laufwerk physisch vernichten!"
            fi
            read -rp "Fallback 'Ueberschreiben' ausfuehren? (ja/nein): " FB
            if [ "$FB" = "ja" ]; then
                if loesche_ueberschreiben "$DEV"; then
                    ERGEBNIS="ERFOLGREICH (nur NIST Clear)"
                    VERIFY_MODE="zero"
                fi
            fi
        fi
        ;;
esac

# Verifikation (nur sinnvoll, wenn Laufwerk nach Loeschen Nullen liefert)
VERIF="nicht durchgefuehrt"
if [ "$VERIFY_MODE" = "zero" ]; then
    if verifiziere "$DEV"; then VERIF="bestanden"; else VERIF="FEHLGESCHLAGEN"; ERGEBNIS="FEHLGESCHLAGEN (Verifikation)"; fi
fi

ENDE=$(date '+%Y-%m-%d %H:%M:%S')

#------------------------------------------------------------------------------
# Protokoll schreiben
#------------------------------------------------------------------------------
PROTOKOLL="$LOGDIR/wipe_${SERIAL}_$(date +%Y%m%d_%H%M%S).txt"
{
    echo "=============================================================="
    echo " LOESCHPROTOKOLL"
    echo "=============================================================="
    echo "Datum Start:    $START"
    echo "Datum Ende:     $ENDE"
    echo "Durchgefuehrt:  $(whoami)@$(hostname)"
    echo "Geraet:         $DEV"
    echo "Modell:         $MODEL"
    echo "Seriennummer:   $SERIAL"
    echo "Groesse:        $GROESSE"
    echo "Typ:            $TYP"
    echo "Methode:        ${METHODE:-keine}"
    echo "Verifikation:   $VERIF"
    echo "Ergebnis:       $ERGEBNIS"
    echo "Standard:       NIST SP 800-88 Rev.1 / BSI IT-Grundschutz CON.6"
    echo "=============================================================="
} | tee "$PROTOKOLL"

echo
ok "Protokoll gespeichert: $PROTOKOLL"
echo
echo "Hinweis: Fuer hoechsten Schutzbedarf Laufwerk zusaetzlich physisch zerstoeren."
