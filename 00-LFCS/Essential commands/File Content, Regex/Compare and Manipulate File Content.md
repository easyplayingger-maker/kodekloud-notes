## Textdateien anzeigen, bearbeiten & vergleichen (`cat`, `head`, `tail`, `sed`, `cut`, `sort`, `diff`)

### Schnellübersicht: Befehle & Zweck

| Befehl | Bedeutung | Verhalten / Funktion | Typischer Einsatzzweck |
| :--- | :--- | :--- | :--- |
| **`cat`** *(concatenate)* | Dateiinhalt ausgeben / zusammenfügen | Von **oben nach unten** *(erste bis letzte Zeile)* | Kurze Konfigurationsdateien oder Skripte lesen |
| **`tac`** *(„cat“ rückwärts)* | Dateiinhalt umgekehrt ausgeben | Von **unten nach oben** *(letzte bis erste Zeile)* | Log-Dateien prüfen *(neueste Einträge stehen ganz oben)* |
| **`head`** | Dateianfang anzeigen | Zeigt standardmäßig die **ersten 10 Zeilen** | Schneller Blick in den Header einer Datei |
| **`tail`** | Dateiende anzeigen | Zeigt standardmäßig die **letzten 10 Zeilen** | Aktuelle Log-Einträge am Ende einer Datei prüfen |
| **`sed`** *(Stream Editor)* | Text suchen & ersetzen | Bearbeitet Textströme zeilenweise | Massenhafte Textersetzungen in Konfigurationsdateien |
| **`cut`** | Spalten ausschneiden | Trennt Zeilen anhand eines Trennzeichens (`-d`) | Bestimmte Felder aus CSV- oder Systemdateien extrahieren |
| **`sort` \| `uniq`** | Sortieren & Duplikate filtern | Sortiert Zeilen und entfernt doppelte Einträge | Einzigartige Werte/Wörter aus Listen herausfiltern |
| **`diff` / `sdiff`** | Dateien vergleichen | Zeigt Unterschiede zeilenweise (`diff`) oder nebeneinander (`sdiff`) | Zwei Konfigurationsstände miteinander abgleichen |

> [!TIP] Praxistipps zu `less`, `sed` & `uniq`
> * **Große Dateien:** Nutze **`less dateiname`** statt `cat` (Navigation mit Pfeiltasten, Beenden mit **`q`**) oder **`tail -f dateiname`** für Live-Logs.
> * **`sed`-Vorschau:** Teste Ersetzungen immer erst **ohne `-i`** im Terminal. Einfache Anführungszeichen `'...'` verhindern, dass die Shell Sonderzeichen interpretiert.
> * **`uniq`-Reihenfolge:** `uniq` erkennt nur **direkt aufeinanderfolgende** Duplikate – deshalb vorher immer mit **`sort`** sortieren.

### Praxis-Befehle

```bash
# ── Dateiinhalt komplett oder rückwärts ausgeben (cat, tac) ───────────────
cat dateiname                # Gibt den gesamten Inhalt von oben nach unten aus
cat -n dateiname             # Gibt den Inhalt inklusive Zeilennummern aus
cat datei1 datei2 > gesamt   # Fügt zwei Dateien zusammen und speichert sie neu
tac dateiname                # Gibt den Inhalt von unten nach oben aus (ideal für Logs)

# ── Dateianfang & -ende anzeigen (head, tail) ────────────────────────────
head dateiname               # Zeigt die ersten 10 Zeilen
head -n 5 dateiname          # Zeigt die ersten 5 Zeilen (-n legt die Zeilenzahl fest)
tail dateiname               # Zeigt die letzten 10 Zeilen
tail -n 20 dateiname         # Zeigt die letzten 20 Zeilen

# ── Suchen & Ersetzen mit sed (Stream Editor) ────────────────────────────
# Syntax: 's/alt/neu/g' -> s = substitute, g = global (alle Treffer pro Zeile, nicht nur der erste)
sed 's/canda/canada/g' name.txt      # Vorschau im Terminal (Datei bleibt unverändert!)
sed -i 's/canda/canada/g' name.txt   # -i (in-place): Schreibt die Änderung direkt in die Datei

# ── Spalten ausschneiden mit cut ─────────────────────────────────────────
# -d = Delimiter (Trennzeichen), -f = Field (Spaltennummer)
cut -d ' ' -f 1 name.txt             # Trennt bei Leerzeichen und gibt das 1. Feld jeder Zeile aus
cut -d ':' -f 1,7 /etc/passwd        # Gibt Usernamen (Feld 1) und Login-Shell (Feld 7) aus

# ── Sortieren & Duplikate entfernen (sort, uniq) ─────────────────────────
sort name.txt | uniq                 # Sortiert alphabetisch und filtert einzigartige Zeilen heraus
sort -u name.txt                     # Kurzform: sortiert und entfernt Duplikate in einem Schritt

# ── Dateien vergleichen (diff, sdiff) ────────────────────────────────────
diff -c file1 file2                  # Zeigt Unterschiede inklusive Kontextzeilen (-c = Context)
sdiff file1 file2                    # Vergleicht beide Dateien übersichtlich nebeneinander