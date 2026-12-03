## Linux Spezialrechte (`SUID`, `SGID`, `Sticky Bit`)

### Schnellübersicht: Oktalwerte & Bedeutung

| Oktal | Name | Wirkung auf **Dateien** | Wirkung auf **Verzeichnisse** | Position in `ls -l` |
| :--- | :--- | :--- | :--- | :--- |
| **`4xxx`** | **SUID** | Läuft mit Rechten des **Owners** | *Keine Wirkung* | Owner (`rw[s/S]------`) |
| **`2xxx`** | **SGID** | Läuft mit Rechten der **Gruppe** | Neue Dateien erben **Ordner-Gruppe** | Group (`---rw[s/S]---`) |
| **`1xxx`** | **Sticky Bit** | *Keine Wirkung* | Löschen nur durch **Dateibesitzer, Ordnerbesitzer oder root** | Others (`------rw[t/T]`) |

> [!TIP] Kleines `s`/`t` vs. Großes `S`/`T`
> * **Kleinschreibung (`s` / `t`):** Spezialrecht ist aktiv **UND** Execute-Recht (`x`) ist gesetzt *(Normalfall bei Programmen & Ordnern)*.
> * **Großschreibung (`S` / `T`):** Spezialrecht ist aktiv, **ABER** Execute-Recht (`x`) fehlt *(bei Programmen meist ein Konfigurationsfehler, da die Datei nicht ausführbar ist)*.

### Praxis-Befehle

```bash
# ── SUID (4xxx) – Set User ID ────────────────────────────────────────────
# Programm läuft mit den Rechten des Owners statt des ausführenden Users
chmod 4755 dateiname         # SUID + rwxr-xr-x -> Ergebnis: rwsr-xr-x

# ── SGID (2xxx) – Set Group ID ───────────────────────────────────────────
# Dateien: Programm läuft mit Rechten der Dateigruppe
# Ordner: Neue Dateien erben automatisch die Gruppe des Ordners
chmod 2755 dateiname         # SGID + rwxr-xr-x -> Ergebnis: rwxr-sr-x
chmod 2775 /pfad/teamordner  # Ideal für gemeinsame Team-Verzeichnisse

# ── Kombination SUID + SGID (4 + 2 = 6) ──────────────────────────────────
chmod 6755 dateiname         # Ergebnis: rwsr-sr-x

# ── Sticky Bit (1xxx) – Nur für Verzeichnisse relevant ───────────────────
# Löschen/Umbenennen nur für Dateibesitzer, Ordnerbesitzer und root erlaubt
chmod +t ordnername          # Symbolisch setzen -> Ergebnis: rwxrwxrwt (mit x)
chmod 1777 ordnername        # Oktal setzen (Standard wie bei /tmp)

# ── Spezialrechte im System aufspüren ────────────────────────────────────
# Das '/' bedeutet: mindestens eines der angegebenen Bits ist gesetzt
find . -perm /6000           # Findet Dateien mit SUID ODER SGID
find . -perm /4000           # Nur SUID-Dateien suchen
find . -perm /2000           # Nur SGID-Dateien suchen