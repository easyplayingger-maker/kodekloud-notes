
```bash
# SUID (4xxx) - Set User ID
# Das Programm läuft nicht mit den Rechten des ausführenden Users, sondern mit den Rechten des Owners.
# Kleines 's' = SUID + Execute-Recht gesetzt (Normalfall bei Programmen, z. B. rwsr-xr-x)
# Großes 'S' = SUID gesetzt, aber Execute-Recht fehlt (z. B. rwSr--r-- -> Datei nicht ausführbar)
chmod 4755 dateiname

# SGID (2xxx) - Set Group ID
# Bei Dateien: Das Programm läuft mit den Rechten der Dateigruppe.
# Bei Ordnern: Neue Dateien erben automatisch die Gruppe des Ordners.
# Position des 's'/'S' ist bei den Gruppenrechten (z. B. rwxrwsr-x oder rwxrwSr--)
chmod 2755 dateiname

# Kombination aus SUID + SGID (4 + 2 = 6)
chmod 6755 dateiname

# Nach Dateien mit SUID oder SGID suchen (das '/' bedeutet: mindestens eines der Bits ist gesetzt)
find . -perm /6000
# Oder einzeln:
find . -perm /4000   # nur SUID
find . -perm /2000   # nur SGID

# Sticky Bit (1xxx) - Nur für Verzeichnisse relevant
# In diesem Ordner dürfen nur der Dateibesitzer (Owner), der Ordnerbesitzer und root Dateien löschen/umbenennen.
# Kleines 't' = Sticky Bit + Execute-Recht für Others gesetzt (Normalfall, z. B. rwxrwxrwt bei /tmp)
# Großes 'T' = Sticky Bit gesetzt, aber Execute-Recht für Others fehlt (z. B. rwxrwxrwT)
chmod +t ordnername
# oder oktal:
chmod 1777 ordnername

