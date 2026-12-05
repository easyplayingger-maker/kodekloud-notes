## Gruppenverwaltung (`groupadd`, `gpasswd`, `usermod`, `groupmod`, `groupdel`)

### Schnellübersicht: Befehle & Bedeutung

| Befehl | Kurzform / Option | Zweck & Wirkung |
| :--- | :--- | :--- |
| **`groupadd name`** | `-g <GID>` | Erstellt eine neue Benutzergruppe *(optional mit eigener GID)* |
| **`gpasswd -a user gruppe`** | `--add` / `-a` | Fügt einen Benutzer als **sekundäres Mitglied** zu einer Gruppe hinzu |
| **`gpasswd -d user gruppe`** | `--delete` / `-d` | Entfernt einen Benutzer wieder aus einer Gruppe *(nicht `--remove`!)* |
| **`usermod -g gruppe user`** | `-g` / `--gid` | Ändert die **primäre Gruppe** (*Login-Gruppe*) eines Benutzers *(kleines `g`!)* |
| **`usermod -aG gruppe user`** | `-aG` / `--append --groups` | Fügt **sekundäre Gruppen** hinzu *(großes `G`! Ohne `-a` werden bestehende überschrieben!)* |
| **`groupmod -n neu alt`** | `-n` / `--new-name` | Benennt eine bestehende Gruppe um |
| **`groupdel name`** | — | Löscht eine Gruppe *(funktioniert nur, wenn sie nicht mehr als primäre Gruppe eines Users gesetzt ist)* |
| **`groups user`** | alternativ: `id user` | Zeigt die Gruppenmitgliedschaften an: `user : primäre_gruppe sekundäre_gruppe1 ...` |

> [!WARNING] Drei wichtige Stolperfallen bei Gruppen-Befehlen
> * **Syntax-Korrekturen:** Zum Entfernen aus einer Gruppe heißt die Option bei `gpasswd` **`-d`** oder **`--delete`** *(nicht `--remove`)*. Bei `usermod` hat die Option `-gid` nur **einen Bindestrich bei Kurzform** (`-g`) oder **zwei Bindestriche bei Langform** (`--gid`).
> * **Ausgabe von `groups john`:** Die Ausgabe lautet `john : john developers`. Vor dem Doppelpunkt steht der **Benutzername** (`john`), direkt **nach dem Doppelpunkt** steht als allererstes die **primäre Gruppe** (oft namensgleich mit dem User, dem sogenannten *User Private Group* / UPG), gefolgt von allen sekundären Gruppen.
> * **Kleines `-g` vs. großes `-G` bei `usermod`:** `-g` setzt die **primäre Gruppe**, `-G` die **sekundären Gruppen**. Nutze bei `-G` fast immer **`-aG`** (*append*), sonst ersetzt `usermod` alle bisherigen Zusatzgruppen durch die neu angegebene!

### Praxis-Befehle

```bash
# ── Gruppe erstellen, umbenennen & löschen ───────────────────────────────
sudo groupadd developers                        # Neue Gruppe 'developers' anlegen
sudo groupmod --new-name programmers developers # Gruppe 'developers' in 'programmers' umbenennen (-n)
sudo groupdel programmers                       # Gruppe löschen (darf keine primäre Gruppe eines Users sein)

# ── Mitglieder zu sekundären Gruppen hinzufügen & entfernen ──────────────
sudo gpasswd --add john developers              # User 'john' zur Gruppe hinzufügen (Kurzform: gpasswd -a)
sudo gpasswd --delete john developers           # User 'john' aus Gruppe entfernen (Kurzform: gpasswd -d)
sudo usermod -aG developers,docker john         # Alternative: Fügt mehrere Zusatzgruppen gleichzeitig hinzu

# ── Primäre Gruppe (Login-Gruppe) ändern ─────────────────────────────────
sudo usermod --gid developers john              # Setzt 'developers' als primäre Gruppe (Kurzform: -g)

# ── Gruppenmitgliedschaften prüfen ───────────────────────────────────────
groups john                                     # Format: 'john : primaere_gruppe sekundaere_gruppen'
id john                                         # Detaillierte Übersicht inkl. numerischer UID und GIDs
cat /etc/group                                  # Zeigt alle Gruppen inkl. GID und Mitgliederliste