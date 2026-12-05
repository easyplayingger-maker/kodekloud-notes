-uid
## Benutzerverwaltung & Passwortrichtlinien (`useradd`/`adduser`, `usermod`, `chage`)

> [!NOTE] Distribution-Hinweis: `useradd` (RHEL / Standard) vs. `adduser` (Debian / Ubuntu)
> * **RHEL / Fedora / Universal (`useradd`, `userdel`):** Standardbefehle auf allen Linux-Systemen. Optionen nutzen meist **`-s`** (`--shell`), **`-d`** (`--home`), **`-u`** (`--uid`), **`-m`** (`--create-home`) und **`-r`** (Systemaccount).
> * **Debian / Ubuntu (`adduser`, `deluser`):** Interaktives Perl-Wrapper-Skript mit Optionen wie `--shell`, `--home`, `--uid`, `--system`, `--no-create-home` und `--remove-home`.

### 1. Benutzer anlegen, prüfen & löschen

| Aktion                           | Debian / Ubuntu (`adduser` / `deluser`)                | RHEL / Universal (`useradd` / `userdel`)         |
| :------------------------------- | :----------------------------------------------------- | :----------------------------------------------- |
| **Standard-User anlegen**        | `sudo adduser name` *(interaktiv)*                     | `sudo useradd -m name`                           |
| **Eigene Shell & Home**          | `sudo adduser --shell /bin/zsh --home /home/pfad name` | `sudo useradd -m -s /bin/zsh -d /home/pfad name` |
| **Eigene UID festlegen**         | `sudo adduser --uid 1100 name`                         | `sudo useradd -m -u 1100 name`                   |
| **Systemaccount (`UID < 1000`)** | `sudo adduser --system --no-create-home name`          | `sudo useradd -r -s /sbin/nologin name`          |
| **User löschen (Home bleibt)**   | `sudo deluser name`                                    | `sudo userdel name`                              |
| **User + Home löschen**          | `sudo deluser --remove-home name`                      | `sudo userdel -r name`                           |

```bash
# ── Benutzerinformationen & Passwort setzen ──────────────────────────────
sudo passwd name                      # Passwort für Benutzer 'name' setzen oder ändern
id name                               # Zeigt UID, primäre GID und alle Gruppenmitgliedschaften
ls -ln /home/                         # Zeigt Besitzer- und Gruppen-IDs numerisch (-n) an
cat /etc/passwd                       # Listet alle lokalen Benutzerkonten (Feld 3 = UID, Feld 7 = Shell)
````

### 2. Benutzerkonten ändern & sperren (`usermod`)

> [!WARNING] Konto sperren (`usermod -L` vs. SSH-Keys)
> 
> **`sudo usermod -L name`** setzt ein `!` vor den Passwort-Hash in `/etc/shadow` und sperrt damit den **Passwort-Login**. Wenn der Benutzer jedoch einen hinterlegten **SSH-Key** nutzt, kann er sich trotzdem noch einloggen! Für eine vollständige Sperre zusätzlich das Ablaufdatum auf die Vergangenheit setzen (`-e 1` oder `-e 1970-01-02`) und die Shell auf `/sbin/nologin` ändern.

Bash

```
# ── Home-Verzeichnis, Login-Name & Shell ändern ──────────────────────────
sudo usermod -d /home/neues_dir -m name   # Ändert Home (-d / --home) und verschiebt Inhalt (-m / --move-home)
sudo usermod -l jane john                 # Benennt Login von 'john' in 'jane' um (-l / --login)
sudo usermod -s /bin/bash name            # Ändert die Login-Shell (-s / --shell)

# ── Konten sperren, entsperren & Ablaufdatum setzen ──────────────────────
sudo usermod -L jane                      # Sperrt Passwort-Login (-L / --lock)
sudo usermod -U jane                      # Entsperrt Passwort-Login wieder (-U / --unlock)
sudo usermod -e "" jane                   # Keine Sperre
sudo usermod -e 2028-12-10 name           # Setzt Ablaufdatum des Kontos (-e / --expiredate)
sudo usermod -e 1970-01-02 name           # Sperrt das Konto sofort (Datum in der Vergangenheit)
```

### 3. Passwort-Alter & Ablaufregeln (`chage`)

|**Option**|**Kurzform**|**Wirkung**|
|---|---|---|
|**`--lastday 0`**|`-d 0`|Erzwingt **sofortige Passwortänderung** beim nächsten Login|
|**`--lastday -1`**|`-d -1`|Hebt den erzwungenen Passwortwechsel wieder auf|
|**`--maxdays 30`**|`-M 30`|Passwort muss alle **30 Tage** geändert werden|
|**`--maxdays -1`**|`-M -1`|Passwort läuft **niemals** ab (_never expires_)|
|**`--list`**|`-l`|Zeigt alle aktuellen Passwort- und Konto-Ablaufdaten an|

Bash

```
# ── Passwort-Richtlinien verwalten (chage = Change Age) ──────────────────
sudo chage --list name                # Zeigt alle Ablaufdaten (entspricht 'chage -l name')
sudo chage --lastday 0 name           # User muss beim nächsten Login ein neues Passwort vergeben
sudo chage --lastday -1 name          # Setzt das "Last Password Change"-Datum zurück
sudo chage --maxdays 30 name          # Maximale Passwortgültigkeit auf 30 Tage setzen
sudo chage --maxdays -1 name          # Passwort läuft nie ab (Standard bei Service-Usern)
```