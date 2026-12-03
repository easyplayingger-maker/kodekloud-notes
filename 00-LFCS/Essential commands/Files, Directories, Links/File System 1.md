## Linux Verzeichnisstruktur (FHS) & Globbing / Wildcards (`ls`)

![[Pasted image 20261201112939.png]]

### 1. Linux Verzeichnisstruktur (Filesystem Hierarchy Standard)

| Verzeichnis | Zweck & Inhalt | Typische Beispiele |
| :--- | :--- | :--- |
| **`/`** | **Root-Verzeichnis** – Oberster Einstiegspunkt des gesamten Dateisystems | Alle anderen Ordner hängen hierunter |
| **`/bin`** | **User Binaries** – Grundlegende Befehle für alle Benutzer *(in RHEL/modernen Systemen Symlink auf `/usr/bin`)* | `ls`, `cp`, `cat`, `bash` |
| **`/sbin`** | **System Binaries** – Administrative Systembefehle für `root` *(Symlink auf `/usr/sbin`)* | `fdisk`, `reboot`, `iptables` |
| **`/lib`** | **Libraries** – Gemeinsame Programmbibliotheken (`*.so` = *Shared Objects*) & Kernel-Module | `libc.so.6`, `/lib/modules` |
| **`/usr`** | **Unix System Resources** – Installierte Benutzerprogramme, Bibliotheken & Dokumentation | `/usr/bin`, `/usr/share/man` |
| **`/opt`** | **Optional** – Drittanbieter-Software & optionale Zusatzpakete | Google Chrome, VMware, eigene Apps |
| **`/boot`** | **Boot-Dateien** – Linux-Kernel, Initial RAM Disk & Bootloader-Konfiguration | `vmlinuz`, `initramfs`, `/boot/grub2` |
| **`/mnt`** | **Mount** – Temporärer Einhängepunkt für externe Dateisysteme / Netzlaufwerke | USB-Sticks, ISO-Images, NFS-Shares |
| **`/srv`** | **Service Data** – Nutzdaten für vom System bereitgestellte Dienste | Webserver-Daten (`/srv/www`), FTP |
| **`/var`** | **Variable Data** – Veränderliche Laufzeitdaten wie Logs, Caches, Spools & Datenbanken | `/var/log`, `/var/www`, `/var/lib/mysql` |
| **`/dev`** | **Devices** – Gerätedateien für den Hardwarezugriff | `/dev/sda`, `/dev/nvme0n1`, `/dev/null` |
| **`/proc`** | **Process / Kernel Info** – Virtuelles Dateisystem (im RAM) mit Live-Infos zu Kernel & Prozessen | `/proc/cpuinfo`, `/proc/meminfo` |

---

### 2. Dateien auflisten & Wildcards / Globbing (`ls`)

> [!TIP] Wichtige Details zu Zeichenklassen & versteckten Dateien
> * **POSIX-Zeichenklassen:** In `ls [[:digit:]]*` gehören **zwei Doppelpunkte** (`[[:...:]]`) und am Ende ein **`*`**, sonst sucht `ls` nur nach einem einzigen einstelligen Dateinamen!
> * **Vorsicht bei `ls .*`:** Das Muster `.*` matcht in der Bash auch auf `.` (aktueller Ordner) und `..` (übergeordneter Ordner), wodurch `ls` deren kompletten Inhalt mit auflistet. Nutze für versteckte Dateien besser **`ls -a`** oder **`ls -A`** *(listet versteckte Dateien ohne `.` und `..`)*.

```bash
# ── Standard-Wildcards (* und ?) ─────────────────────────────────────────
ls *.txt                     # Alle Dateien mit der Endung .txt (* = beliebig viele Zeichen)
ls log.*                     # Alle Dateien, die mit 'log.' beginnen (z. B. log.1, log.old)
ls *x*                       # Alle Dateien, die irgendwo ein 'x' im Namen enthalten
ls file?                     # ? = Platzhalter für exakt EIN beliebiges Zeichen (z. B. file1, fileA)

# ── Zeichenbereiche & Ausschlüsse ([...]) ────────────────────────────────
ls file[12]                  # Endet auf '1' oder '2' (file1, file2)
ls file[1-4]                 # Endet auf '1' bis '4' (file1, file2, file3, file4)
ls [abc]*                    # Beginnt mit 'a', 'b' oder 'c'
ls [!ab]*                    # Beginnt NICHT mit 'a' oder 'b' (Negation mit '!' oder '^')
ls [0-9]*                    # Beginnt mit einer Ziffer (0 bis 9)
ls [a-z]*                    # Beginnt mit einem Kleinbuchstaben (a bis z)

# ── POSIX-Zeichenklassen & Geschweifte Klammern ({...}) ──────────────────
ls [[:digit:]]*              # Beginnt mit einer Zahl (Doppelpunkte beachten!)
ls [![:upper:]]*             # Beginnt NICHT mit einem Großbuchstaben
ls *.{log,txt}               # Brace Expansion: Dateien mit Endung .log ODER .txt

# ── Nützliche ls-Optionen & versteckte Dateien (Dotfiles) ────────────────
ls -a                        # Zeigt alle Dateien inkl. versteckter Dateien (beginnend mit '.')
ls -A                        # Wie -a, aber ohne '.' und '..'
ls -i                        # Zeigt zusätzlich die Inode-Nummer jeder Datei an
ls -alh                      # Alle Dateien (-a), detaillierte Liste (-l), lesbare Größen (-h: KiB/MiB)