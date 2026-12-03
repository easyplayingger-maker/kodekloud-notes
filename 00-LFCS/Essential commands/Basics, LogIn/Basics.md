## 💻 Wichtige Befehle (Copy-Paste)

| Befehl / Syntax | Bedeutung | Kurz-Erklärung / Beispiel |
| :--- | :--- | :--- |
| **`pwd`** | *Print Working Directory* | Zeigt aktuellen Pfad an |
| **`whoami`** | Aktueller Benutzername | Zeigt aktiven User an |
| **`touch datei`** | Datei erstellen / Zeitstempel | Legt leere Datei an oder aktualisiert Änderungsdatum |
| **`wc -l datei`** | *Word Count (Lines)* | Zählt Zeilen einer Datei / Ausgabe |
| **`date +%F`** | Datum im ISO-Format | Ausgabe als `JJJJ-MM-TT` (z. B. `2026-12-03`) |
| **`alias ll='ls -l'`** | Befehls-Abkürzung | Temporär (dauerhaft in `~/.bashrc` speichern) |
| **`$var` / `$(cmd)`** | Variable / Command Substitution | `$username` liest Variable; `$(date)` setzt Befehlsausgabe ein |
| **`su - user`** | *Switch User* | Wechselt User inkl. Umgebung (`-`) |
| **`!!` / `sudo !!`** | Letzten Befehl wiederholen | `sudo !!` führt letzten Befehl nachträglich als `root` aus |
| **`--help` / `man`** | Direkthilfe & Handbuch | `ls --help` (kurz) · `man man` (Handbuch zum Handbuch) |
| **`apropos`** | Manpages durchsuchen | `-s 1,8` filtert auf Befehle (`1` = User, `8` = Admin; Index-Fix: `sudo mandb`) |

> [!TIP] Hinweis zu Variablen & `man`-Sektionen
> * **Umleitung (`>`):** Bei `echo $username > datei` gehört hinter den Dateinamen kein zweites `$name`, sonst wird dessen Inhalt mit in die Datei geschrieben.
> * **Manpage-Sektionen:** `hostnamectl (1)` bedeutet Sektion **1** (User-Befehl), **5** = Konfigurationsdateien, **8** = Admin-Befehle.

```bash
# ── Basisbefehle & Aliase ────────────────────────────────────────────────
alias ll='ls -l'                  # Temporärer Alias (dauerhaft in ~/.bashrc eintragen)
pwd                               # Aktuelles Verzeichnis anzeigen
whoami                            # Aktuellen Usernamen anzeigen
touch dateiname                   # Leere Datei anlegen / Zeitstempel aktualisieren
wc -l dateiname                   # Zeilen zählen
date +%F                          # Datum ausgeben (JJJJ-MM-TT)

# ── Variablen & Command Substitution $(...) ──────────────────────────────
username="student"                # Variable setzen (ohne Leerzeichen um '=')
echo $username > /home/student/output7b.txt          # Variableninhalt in Datei schreiben
echo "Today is $(date)" > /home/student/today.txt    # Befehlsausgabe in Text einbetten
touch /home/student/file_$(date +%F)                 # Datei mit heutigem Datum erstellen

# ── Benutzerwechsel & Befehlswiederholung ────────────────────────────────
su - student                      # Im Namen von 'student' arbeiten (inkl. Login-Umgebung)
!!                                # Letzten Befehl wiederholen
sudo !!                           # Letzten Befehl mit sudo wiederholen

# ── Hilfe & Handbuchseiten (man / apropos) ───────────────────────────────
ls --help                         # Kurzübersicht der Optionen
man man                           # Handbuch zur Nutzung von man
apropos director                  # Alle Manpages mit 'director' suchen (bei Fehler: sudo mandb)
apropos -s 1,8 director           # Nur in Sektion 1 (User-Commands) & 8 (Admin-Commands) suchen