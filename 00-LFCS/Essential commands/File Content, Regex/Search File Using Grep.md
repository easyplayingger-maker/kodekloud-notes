## Textmuster durchsuchen mit `grep`

### Schnellübersicht: Die wichtigsten Optionen

| Option | Bedeutung | Wirkung / Beispiel |
| :--- | :--- | :--- |
| **`-i`** | **Case-Insensitive** | Ignoriert Groß-/Kleinschreibung (`Password`, `PASSWORD`, `password`) |
| **`-r`** | **Rekursiv** (*recursive*) | Durchsucht ein komplettes Verzeichnis inklusive aller Unterordner |
| **`-v`** | **Invertieren** (*invert match*) | Zeigt nur Zeilen an, die den Suchbegriff **nicht** enthalten *(ideal zum Ausblenden von Kommentaren)* |
| **`-w`** | **Ganzes Wort** (*word regexp*) | Findet nur das exakte Wort (`pass` findet nicht `password`) |
| **`-o`** | **Nur Treffer** (*only matching*) | Gibt ausschließlich den gefundenen Suchbegriff aus, nicht die gesamte Zeile |
| **`-n`** | **Zeilennummer** (*line number*) | Zeigt vor jedem Treffer die exakte Zeilennummer in der Datei an |
| **`--color`** | **Farbige Hervorhebung** | Hebt Treffer farbig hervor *(besonders nützlich in Kombination mit `sudo`)* |

> [!TIP] Warum verschwinden die Farben bei `sudo grep`?
> Standardmäßig ist `grep` oft als Alias (`grep='grep --color=auto'`) eingerichtet. Da `sudo` aus Sicherheitsgründen keine Benutzer-Aliase übernimmt, fehlt dort die Hervorhebung – mit **`sudo grep --color ...`** holst du sie dir zurück.

### Praxis-Befehle

```bash
# ── Grundlegende Suche & Kombinationen ───────────────────────────────────
grep 'password' /etc/ssh/sshd_config          # Sucht exakt nach 'password' in der Datei
grep -i 'password' /etc/ssh/sshd_config         # Ignoriert Groß-/Kleinschreibung
grep -ri 'password' /etc/ssh/                   # Rekursiv im gesamten Ordner + case-insensitive

# ── Systemdateien mit sudo & Farbhervorhebung ─────────────────────────────
sudo grep --color -i 'password' /etc/ssh/sshd_config   # Hebt Treffer trotz sudo farbig hervor

# ── Treffer eingrenzen & filtern (-w, -v, -o) ────────────────────────────
grep -w 'root' /etc/passwd                      # Findet nur das exakte Wort 'root' (keine Teilwörter)
grep -v '^#' /etc/ssh/sshd_config               # Blendet alle Kommentarzeilen (beginnend mit #) aus
grep -oE '[0-9]{1,3}(\.[0-9]{1,3}){3}' datei    # Gibt nur die gefundenen IP-Adressen ohne Restzeile aus