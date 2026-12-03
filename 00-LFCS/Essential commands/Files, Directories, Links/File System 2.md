## Datei- & Verzeichnisverwaltung (`cp`, `mv`, `rm`, `mkdir`, `tree`, `stat`)

### Schnellübersicht: Befehle & Besonderheiten

| Befehl | Zweck | Besonderheiten & Wichtige Optionen |
| :--- | :--- | :--- |
| **`cp -r`** | Dateien & Ordner kopieren | **`-r`** (*recursive*) ist bei Verzeichnissen Pflicht, sonst bricht `cp` mit einer Fehlermeldung ab |
| **`mv`** | Verschieben & Umbenennen | Verschiebt Ordner **immer komplett** inkl. Unterordnern – **kein `-r` nötig** *(kennt die Option gar nicht)* |
| **`rm -r`** | Dateien & Ordner löschen | **`-r`** löscht Verzeichnisse inklusive Inhalt *(mit `-rf` ohne Rückfrage – Vorsicht!)* |
| **`mkdir -p`** | Verzeichnisse erstellen | **`-p`** (*parents*) legt fehlende Elternordner automatisch mit an und wirft keinen Fehler, wenn der Ordner schon existiert |
| **`rmdir`** | Leere Ordner löschen | Funktioniert **nur**, wenn das Verzeichnis komplett leer ist *(sichere Alternative zu `rm -r`)* |
| **`touch`** | Leere Datei erstellen | Legt eine neue leere Datei an oder aktualisiert den Zeitstempel einer bestehenden Datei |
| **`tree`** | Verzeichnisbaum anzeigen | Stellt Ordner und Unterordner übersichtlich als Baumstruktur dar *(ggf. via `dnf install tree` nachinstallieren)* |
| **`stat`** | Detaillierte Metadaten anzeigen | Zeigt Inode, genaue Größe, Berechtigungen (oktal & symbolisch), Owner und alle Zeitstempel (`Access`, `Modify`, `Change`) |

> [!TIP] Dateiinhalte schnell anzeigen (`cat`, `head`, `tail`, `more`)
> * **`cat datei`** → Gibt die komplette Datei auf einmal aus.
> * **`head -n 10 datei`** / **`tail -n 10 datei`** → Zeigt die **ersten** bzw. **letzten** `n` Zeilen an *(Standard ohne `-n` ist immer **10** Zeilen)*.
> * **`more datei`** → Zeigt den Inhalt seitenweise an (*one page at a time*, Weiterblättern mit `Leertaste`, Beenden mit `q`).

### Praxis-Befehle

```bash
# ── Kopieren, Verschieben & Umbenennen ───────────────────────────────────
cp datei.txt /ziel/pfad/               # Einzelne Datei kopieren
cp -r quellordner/ /ziel/pfad/         # Kompletten Ordner inkl. Unterordnern kopieren (-r)
mv alter_name.txt neuer_name.txt       # Datei oder Ordner umbenennen
mv quellordner/ /ziel/pfad/            # Ordner verschieben (nimmt Unterordner automatisch mit!)

# ── Erstellen & Löschen ──────────────────────────────────────────────────
mkdir -p projekt/unterordner/logs      # Erstellt gesamte Ordnerstruktur auf einmal ohne Fehler
touch projekt/neue_datei.txt           # Leere Datei anlegen (oder Zeitstempel aktualisieren)
rmdir leerer_ordner/                   # Löscht NUR leere Verzeichnisse
rm -r projekt/                         # Löscht Verzeichnis samt aller Unterordner und Dateien

# ── Struktur & Metadaten prüfen ──────────────────────────────────────────
tree /pfad/ordner                      # Zeigt die komplette Ordnerstruktur als Baum
tree -L 2 /pfad/ordner                 # Begrenzt die Tiefe (-L = Level) auf 2 Ebenen
stat dateiname                         # Zeigt alle Metadaten, Inode, Rechte & Zeitstempel (atime/mtime/ctime)

# ── Schneller Blick in Dateien ───────────────────────────────────────────
cat dateiname                          # Gesamten Inhalt ausgeben
head -n 5 dateiname                    # Erste 5 Zeilen anzeigen (Standard: 10)
tail -n 20 dateiname                   # Letzte 20 Zeilen anzeigen (Standard: 10)
more dateiname                         # Seitenweise durchblättern (Leertaste = weiter, q = Ende)