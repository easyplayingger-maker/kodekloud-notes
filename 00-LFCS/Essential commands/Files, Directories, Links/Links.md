## Hard Links & Symbolic Links (`ln`, `ln -s`, `readlink`)

![[Pasted image 20261201120713.png]]
![[Pasted image 20261201120739.png]]

### Schnellübersicht: Hard Link vs. Symbolic Link (Soft Link)

| Eigenschaft | Hard Link (`ln`) | Symbolic Link / Soft Link (`ln -s`) |
| :--- | :--- | :--- |
| **Technisches Prinzip** | Zweiter Dateiname, der direkt auf **denselben Inode** (dieselben Datenblöcke) zeigt | Eigenständige kleine Verweisdatei (eigener Inode), die auf den **Dateipfad** zeigt *(wie eine Windows-Verknüpfung)* |
| **Ordner verlinken?** | **Nein** *(für normale User verboten, um Endlosschleifen im Dateisystem zu verhindern)* | **Ja** *(funktioniert problemlos für Dateien und Verzeichnisse)* |
| **Über Partitionen hinweg?** | **Nein** *(nur innerhalb desselben Dateisystems / derselben Partition)* | **Ja** *(funktioniert über verschiedene Festplatten/Partitionen hinweg)* |
| **Wenn Original gelöscht wird** | Daten bleiben erhalten, solange mindestens noch **1 Hard Link** existiert *(Link-Counter sinkt nur)* | Link wird ungültig (**„Dangling Link“ / Broken Link**) und zeigt ins Leere |
| **Erkennung in `ls -l`** | Sieht aus wie eine normale Datei (`-`); der Link-Zähler (2. Spalte) ist `> 1` | Beginnt mit **`l`** (`lrwxrwxrwx`) und zeigt mit `->` auf das Ziel |

> [!TIP] Wichtige Details zu `ln -s` & `readlink`
> * **Reihenfolge der Argumente:** Immer zuerst das **Ziel (Original)**, dann der **Name des neuen Links**: `ln -s /pfad/zum/original linkname` *(Eselsbrücke: genau wie bei `cp quelle ziel`)*.
> * **Relative vs. Absolute Pfade bei Soft Links:** Nutze bei `ln -s` idealerweise **absolute Pfade** (`/pfad/zur/datei`), sonst funktioniert der Link nicht mehr, wenn du ihn in einen anderen Ordner verschiebst.
> * **`readlink`:** Zeigt das direkte Ziel eines Symbolic Links an – mit **`readlink -f`** löst es auch mehrstufige Link-Ketten bis zum endgültigen echten Dateipfad auf.

### Praxis-Befehle

```bash
# ── Hard Link erstellen (nur für Dateien auf derselben Partition) ────────
ln original.txt hardlink.txt           # Erzeugt Hard Link (gleiche Inode-Nummer prüfbar mit 'ls -i')

# ── Symbolic Link / Soft Link erstellen (-s = symbolic) ──────────────────
ln -s /pfad/zur/original.txt softlink.txt    # Soft Link auf eine Datei erstellen
ln -s /var/log/nginx/ /home/julian/logs      # Soft Link auf ein komplettes Verzeichnis erstellen

# ── Links prüfen & auflösen ──────────────────────────────────────────────
ls -li                                 # Zeigt Inode-Nummern (-i) und Link-Ziele (->) an
readlink softlink.txt                  # Gibt das direkte Ziel des Soft Links aus
readlink -f /usr/bin/python3           # Löst verschachtelte Links komplett bis zur echten Datei auf