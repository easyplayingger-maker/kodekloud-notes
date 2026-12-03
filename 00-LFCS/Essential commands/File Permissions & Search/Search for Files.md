# Linux Spezialrechte & `find` – Cheat Sheet

## 1. Spezialrechte (`SUID`, `SGID`, `Sticky Bit`)

### Schnellübersicht: Oktalwerte & Bedeutung

| Oktal | Name | Wirkung auf **Dateien** | Wirkung auf **Verzeichnisse** | Position in `ls -l` |
| :--- | :--- | :--- | :--- | :--- |
| **`4xxx`** | **SUID** | Läuft mit Rechten des **Owners** | *Keine Wirkung* | Owner (`rw[s/S]------`) |
| **`2xxx`** | **SGID** | Läuft mit Rechten der **Gruppe** | Neue Dateien erben **Ordner-Gruppe** | Group (`---rw[s/S]---`) |
| **`1xxx`** | **Sticky Bit** | *Keine Wirkung* | Löschen nur durch **Dateibesitzer / root** | Others (`------rw[t/T]`) |

> [!TIP] Kleines `s`/`t` vs. Großes `S`/`T`
> * **Kleinschreibung (`s` / `t`):** Spezialrecht ist aktiv **UND** Execute-Recht (`x`) ist gesetzt *(Normalfall bei Programmen & Ordnern)*.
> * **Großschreibung (`S` / `T`):** Spezialrecht ist aktiv, **ABER** Execute-Recht (`x`) fehlt *(bei Programmen meist ein Konfigurationsfehler)*.

### Praxis-Befehle

```bash
# ── SUID (4xxx) ──────────────────────────────────────────────────────────
chmod 4755 dateiname         # Setzt SUID + rwxr-xr-x -> Ergebnis: rwsr-xr-x

# ── SGID (2xxx) ──────────────────────────────────────────────────────────
chmod 2755 dateiname         # Setzt SGID + rwxr-xr-x -> Ergebnis: rwxr-sr-x
chmod 2775 /pfad/teamordner  # Ideal für Team-Verzeichnisse (Gruppen-Vererbung)

# ── Kombination SUID + SGID (4 + 2 = 6) ──────────────────────────────────
chmod 6755 dateiname         # Ergebnis: rwsr-sr-x

# ── Sticky Bit (1xxx) – nur für Verzeichnisse ────────────────────────────
chmod +t /pfad/ordner        # Symbolisch setzen -> Ergebnis: rwxrwxrwt (wenn x gesetzt)
chmod 1777 /pfad/ordner      # Oktal setzen (Standard wie bei /tmp)

# ── Spezialrechte im System aufspüren ────────────────────────────────────
find / -perm /6000 2>/dev/null   # Findet alle Dateien mit SUID ODER SGID
find / -perm /4000 2>/dev/null   # Nur SUID-Dateien suchen
find / -perm /2000 2>/dev/null   # Nur SGID-Dateien suchen


