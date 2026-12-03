
```bash

# Suche nach Dateinamen
find /pfad -name '*.jpg'     # exakt (groß-/kleinschreibung beachtend)
find /pfad -iname '*.jpg'    # nicht case-sensitive (findet auch .JPG)
find -name 'f*'              # Wildcard; ohne Pfad wird im aktuellen Verzeichnis (.) gesucht

# Suche nach Dateigröße (Einheiten: c = Bytes, k = KiB, M = MiB, G = GiB)
find /pfad -size +10M        # größer als 10 MiB (+ = größer als, - = kleiner als, ohne Vorzeichen = exakt)

# Suche nach Änderungszeit des Dateiinhalts (mtime = Tage à 24h, mmin = Minuten)
find /pfad -mmin -1          # Inhalt vor weniger als 1 Minute geändert (- = weniger als, + = mehr als)
find /pfad -mtime -1         # Inhalt in den letzten 24 Stunden geändert (0 bis <24h)
find /pfad -mtime 1          # Inhalt vor 24 bis 48 Stunden geändert (exakt 1 Tag her)
find /pfad -mtime +1         # Inhalt vor mehr als 48 Stunden geändert

# Suche nach Metadaten-Änderungen (ctime/cmin = z. B. Rechte via chmod, Owner via chown oder Umbenennen)
find -cmin -5                # Metadaten/Permissions in den letzten 5 Minuten geändert

# Logische Operatoren kombinieren
# UND (-a) ist der Standard, wenn nichts dazwischen steht. ODER ist -o, Negation ist -not (oder !)
find /pfad -name '*.log' -size +5M                # *.log UND größer als 5 MiB
find /pfad \( -name '*.jpg' -o -name '*.png' \)   # Klammern nutzen, wenn -o mit anderen Optionen kombiniert wird
find /pfad -not -name '*.tmp'                     # alles außer *.tmp

# Suche nach Berechtigungen (Permissions)
find -perm 664               # exakte Übereinstimmung (genau rw-rw-r--)
find -perm -664              # ALLE angegebenen Bits müssen mindestens gesetzt sein (z. B. findet auch 775)
find -perm /664              # MINDESTENS EINES der angegebenen Bits ist gesetzt (z. B. r bei u ODER r bei g ODER r bei o)

# Symbolische Schreibweise bei -perm (ohne Komma am Ende)
find -perm u=rw,g=x,o=r      # exakt: Owner rw, Group x, Others r
find -perm -u=rw,g=x         # mindestens Owner rw und Group x (andere Rechte egal)
find -perm /u=w,g=w          # Owner hat Schreibrecht ODER Group hat Schreibrecht


