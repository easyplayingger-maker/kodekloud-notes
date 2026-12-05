## `sudo`-Rechte & `/etc/sudoers` verwalten (`gpasswd`, `visudo`)

### 1. Gruppen & `sudo`-Berechtigung (`gpasswd`)

| Distribution | Admin-Gruppe | Befehle zum Hinzufügen & Entfernen |
| :--- | :--- | :--- |
| **Debian / Ubuntu** | **`sudo`** | `sudo gpasswd -a trinity sudo` · `sudo gpasswd -d trinity sudo` |
| **RHEL / Fedora / Rocky** | **`wheel`** | `sudo gpasswd -a trinity wheel` · `sudo gpasswd -d trinity wheel` |

```bash
groups                                  # Zeigt Gruppen des aktuellen Users (alle Systemgruppen: /etc/group)
groups trinity                          # Zeigt Gruppen von 'trinity'
sudo gpasswd -a trinity sudo            # Fügt 'trinity' zur sudo-Gruppe hinzu (wirksam nach neuem Login)
sudo gpasswd -d trinity sudo            # Entfernt 'trinity' wieder aus der sudo-Gruppe
```

---

### 2. Aufbau & Syntax der `/etc/sudoers` (`sudo visudo`)

> [!WARNING] Sicherheit & Syntax-Regeln
> * Bearbeite `/etc/sudoers` **immer** über **`sudo visudo`** (prüft Syntax vor dem Speichern; eigene Dateien idealerweise unter `/etc/sudoers.d/name` via `sudo visudo -f /etc/sudoers.d/name`).
> * Das Schlüsselwort **`ALL`** muss immer **komplett großgeschrieben** sein *(nicht `All` oder `all`)*, sonst wird es als User- oder Befehlsname gewertet.

#### Anatomie: `%sudo ALL=(ALL:ALL) ALL`

| Feld | Wert | Bedeutung |
| :--- | :--- | :--- |
| **1. Wer** | `%sudo` / `trinity` | Benutzername (`trinity`) oder Gruppe mit führendem **`%`** (`%sudo`, `%developers`) |
| **2. Host** | `ALL` | Auf welchen Hosts / IP-Adressen die Regel gilt *(meist `ALL`)* |
| **3. Run-as User** *(optional)* | `(ALL:...)` | Als welche(r) **Benutzer** Befehle ausgeführt werden dürfen *(ohne Angabe = `root`)* |
| **4. Run-as Group** *(optional)* | `(...:ALL)` | Als welche **Gruppe** Befehle ausgeführt werden dürfen *(mit `:` getrennt)* |
| **5. Befehle** | `ALL` / `/bin/ls` | Kommagetrennte Liste erlaubter Befehle mit **vollständigem Pfad** *(oder `ALL`)* |

```bash
# ── Datei sicher bearbeiten ──────────────────────────────────────────────
sudo visudo                                      # Öffnet /etc/sudoers mit Syntax-Check
sudo visudo -f /etc/sudoers.d/trinity            # Separate Regel-Datei anlegen (Best Practice)

# ── Beispiel-Regeln in der sudoers-Datei ─────────────────────────────────
trinity     ALL=(ALL:ALL) ALL                    # User 'trinity' darf alles als jeder User & jede Gruppe
%developers ALL=(ALL) ALL                        # Alle Mitglieder der Gruppe 'developers' haben volle sudo-Rechte
trinity     ALL=(aaron, john) ALL                # 'trinity' darf Befehle nur als 'aaron' oder 'john' ausführen
trinity     ALL=(ALL) /bin/ls, /bin/stat         # 'trinity' darf per sudo nur ls und stat ausführen
trinity     ALL=(ALL) NOPASSWD: /bin/ls          # Befehl ohne Passwortabfrage erlauben
```