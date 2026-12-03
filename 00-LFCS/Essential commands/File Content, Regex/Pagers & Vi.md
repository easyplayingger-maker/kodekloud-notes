## Pager & Texteditoren (`less`, `more`, `vim`)

### Schnellübersicht: Dateien durchblättern (`less` vs. `more`)

| Befehl | Besonderheit | Navigation & Steuerung |
| :--- | :--- | :--- |
| **`less /pfad/datei`** | Moderner Pager: scrollt vorwärts **und rückwärts**, lädt große Dateien extrem schnell | Pfeiltasten / `Bild ↑↓`, `/` (Suchen), `q` (Beenden) |
| **`more /pfad/datei`** | Älterer Pager: zeigt unten den **Fortschritt in Prozent** an *(scrollt primär vorwärts)* | `Leertaste` (nächste Seite), `Enter` (nächste Zeile), `q` (Beenden) |

> [!TIP] Case-Insensitive Suche in `less`
> Wenn du in `less` geöffnet bist, kannst du jederzeit **`-i`** eintippen und mit `Enter` bestätigen – ab sofort ignoriert die `/`-Suche Groß- und Kleinschreibung *(alternativ direkt beim Start: `less -i /pfad/datei`)*.

```bash
# ── Dateien seitenweise lesen ─────────────────────────────────────────────
sudo less /pfad/dateiname        # Öffnet geschützte Dateien (z. B. /var/log/secure) im Pager
sudo less -i /pfad/dateiname     # Startet direkt mit case-insensitiver Suche
more /pfad/dateiname             # Öffnet die Datei mit Prozentanzeige am unteren Rand