## Archive & Komprimierung (`tar`, `gzip`, `bzip2`, `xz`)

### Schnellübersicht: Die wichtigsten `tar`-Optionen

| Option | Kategorie | Bedeutung | Hinweis / Eselsbrücke |
| :--- | :--- | :--- | :--- |
| **`-c`** | **Modus** *(einen wählen)* | **C**reate – Neues Archiv erstellen | Nicht zusammen mit `-x` oder `-t` nutzen |
| **`-x`** | **Modus** *(einen wählen)* | E**x**tract – Archiv entpacken | Extrahiert in aktuellen Ordner *(oder `-C`)* |
| **`-t`** | **Modus** *(einen wählen)* | Lis**t** – Inhalt anzeigen, ohne zu entpacken | Ideal zum Prüfen vor dem Entpacken |
| **`-f`** | **Pflicht-Option** | **F**ile – Name der Archivdatei angeben | Muss bei kurzen Optionen **immer ganz rechts** stehen *(direkt vor dem Dateinamen)* |
| **`-v`** | **Ausgabe** | **V**erbose – Zeigt verarbeitete Dateien live an | Optional, hilfreich bei großen Archiven |
| **`-C`** | **Zielpfad** | **C**hange Directory – Zielordner zum Entpacken | Zielordner muss bereits existieren |
| **`-z`** | **Komprimierung** | **g**zip-Komprimierung (`*.tar.gz` / `*.tgz`) | Schnell, gute Komprimierung (Standard) |
| **`-j`** | **Komprimierung** | **b**zip2-Komprimierung (`*.tar.bz2`) | Etwas langsamer, komprimiert stärker als `gzip` |
| **`-J`** | **Komprimierung** | **x**z-Komprimierung (`*.tar.xz`) | Sehr starke Komprimierung *(großes `J`!)* |

> [!TIP] Wichtige Praxis-Regeln zu `tar`
> * **Container vs. Komprimierung:** `tar` (*Tape Archive*) bündelt Dateien und Ordner zunächst nur unkomprimiert in eine einzige Datei (`*.tar`) – dabei bleiben **Berechtigungen, Besitzer und Zeitstempel erhalten**. Erst durch Flags wie `-z` oder `-j` wird das Archiv zusätzlich komprimiert.
> * **Reihenfolge von `-f`:** Schreibst du Optionen gebündelt, muss **`f` immer an letzter Stelle** stehen (z. B. `tar -czvf archiv.tar.gz ...`), da `tar` direkt dahinter den Dateinamen erwartet.
> * **Automatisches Entpacken:** Moderne `tar`-Versionen erkennen das Komprimierungsformat beim Entpacken (`-xf`) meist automatisch – du kannst `-z` oder `-j` beim Auspacken also oft weglassen.

### Praxis-Befehle: `tar`, `gzip` & `bzip2`

```bash
# ── Archive erstellen (-c = create) ──────────────────────────────────────
tar -cvf archiv.tar /pfad/ordner               # Unkomprimiertes tar-Archiv erstellen
tar -czvf archiv.tar.gz /pfad/ordner           # Mit gzip komprimieren (-z -> .tar.gz)
tar -cjvf archiv.tar.bz2 /pfad/ordner          # Mit bzip2 komprimieren (-j -> .tar.bz2)

# ── Archivinhalt prüfen (-t = list) ──────────────────────────────────────
tar -tvf archiv.tar.gz                         # Listet alle enthaltenen Dateien inkl. Rechten auf

# ── Archive entpacken (-x = extract) ─────────────────────────────────────
tar -xvf archiv.tar.gz                         # Entpackt ins aktuelle Verzeichnis
tar -xzvf archiv.tar.gz -C /ziel/ordner        # Entpackt gezielt nach /ziel/ordner (-C)

# ── Einzelne Dateien komprimieren & entpacken (gzip / bzip2) ──────────────
# Hinweis: gzip/bzip2 ersetzen die Originaldatei durch die komprimierte Version!
gzip dateiname                                 # Erstellt 'dateiname.gz' (Original wird gelöscht)
gzip -d dateiname.gz                           # Entpackt (-d = decompress) -> wieder 'dateiname'
gunzip dateiname.gz                            # Kurzform für 'gzip -d'

bzip2 dateiname                                # Erstellt 'dateiname.bz2' (stärkere Komprimierung)
bzip2 -d dateiname.bz2                         # Entpackt -> wieder 'dateiname' (Kurzform: bunzip2)