## Besitzer & Standard-Berechtigungen (`chown`, `chgrp`, `chmod`)

![[Pasted image 20261202101203.png|337]]

![[Pasted image 20261202102250.png|469]]

### Schnellübersicht: Berechtigungen & Oktalwerte

| Oktal | Binär | Symbolisch | Bedeutung für **Dateien** | Bedeutung für **Verzeichnisse** |
| :--- | :--- | :--- | :--- | :--- |
| **`4`** | `100` | `r--` (Read) | Dateiinhalt lesen | Inhalt auflisten (`ls`) |
| **`2`** | `010` | `-w-` (Write) | Datei ändern / überschreiben | Dateien anlegen, löschen, umbenennen *(wenn `x` gesetzt)* |
| **`1`** | `001` | `--x` (Execute) | Datei als Programm ausführen | In das Verzeichnis wechseln (`cd`) |
| **`0`** | `000` | `---` | Keine Rechte | Keine Rechte |

> [!TIP] Symbolische Schreibweise im Überblick
> * **Wer (`Who`):** **`u`** = User (Owner), **`g`** = Group, **`o`** = Others, **`a`** = All (`u+g+o`)
> * **Operator:** **`+`** = Recht hinzufügen, **`-`** = Recht entfernen, **`=`** = Recht exakt setzen *(überschreibt bisherige)*

### Praxis-Befehle

```bash
# ── Besitzer (Owner) & Gruppe ändern ─────────────────────────────────────
sudo chown aaron:family dateiname   # Ändert Owner auf 'aaron' UND Gruppe auf 'family'
sudo chown aaron dateiname          # Ändert nur den Owner auf 'aaron'
sudo chown :family dateiname        # Ändert nur die Gruppe auf 'family'
sudo chgrp family dateiname         # Alternative zum Ändern der Gruppe

# ── Rechte symbolisch ändern (chmod) ─────────────────────────────────────
chmod u+w dateiname                 # Schreibrecht für Owner hinzufügen
chmod g+r dateiname                 # Leserecht für Gruppe hinzufügen
chmod u-w dateiname                 # Schreibrecht für Owner entfernen
chmod g=rw dateiname                # Rechte der Gruppe exakt auf rw setzen
chmod u+rw,g=r,o= dateiname         # Kombination: u +rw, g exakt r, o keine Rechte

# ── Rechte oktal ändern (chmod) ──────────────────────────────────────────
# Berechnung: r=4, w=2, x=1 -> z. B. 6 (4+2=rw), 4 (r), 0 (---)
chmod 640 dateiname                 # Ergebnis: rw-r----- (Owner rw, Group r, Others -)
chmod 755 dateiname                 # Ergebnis: rwxr-xr-x (Standard für Skripte/Ordner)