## Eigene `systemd` Service Unit erstellen & Logs prüfen (`systemd-cat`, `journalctl`)

> [!NOTE] Speicherorte für Service Units
> * **Systemeigene Units:** Liegen unter `/lib/systemd/system/` bzw. `/usr/lib/systemd/system/` (als Vorlagen nutzbar, nicht direkt bearbeiten).
> * **Eigene Services:** Gehören immer nach **`/etc/systemd/system/`** (z. B. `/etc/systemd/system/myapp.service`), damit System-Updates sie nicht überschreiben.

### 1. Beispiel-Skript mit `systemd-cat` Logging erstellen

Mit **`systemd-cat`** leitest du Ausgaben aus eigenen Skripten direkt in das `systemd`-Journal weiter:
* **`-t` (*identifier / tag*):** Legt den Namen fest, unter dem der Eintrag im Log erscheint (z. B. `MyApp`).
* **`-p` (*priority*):** Bestimmt die Dringlichkeitsstufe – **`info`** (normal), **`warning`** (gelb) oder **`err`** (rot hervorgehoben im Log).

```bash
# ── 1. Skript anlegen und ausführbar machen ──────────────────────────────
sudo vim /usr/local/bin/myapp.sh
sudo chmod +x /usr/local/bin/myapp.sh

# ── Inhalt von /usr/local/bin/myapp.sh ───────────────────────────────────
#!/bin/sh
echo "MyApp started!" | systemd-cat -t MyApp -p info
sleep 5
echo "MyApp Crashed!" | systemd-cat -t MyApp -p err
```

---

### 2. Eigene `.service`-Datei anlegen (`/etc/systemd/system/myapp.service`)

Du kannst entweder eine bestehende Unit aus `/usr/lib/systemd/system/` als Vorlage kopieren (dabei `Description` sowie `ExecStart` anpassen und nicht benötigte `Documentation=`-Zeilen entfernen) oder eine neue Datei anlegen (`man systemd.service` listet alle verfügbaren Optionen):

| Sektion / Option | Bedeutung & Wirkung |
| :--- | :--- |
| **`[Unit]`** | Metadaten und Startreihenfolge |
| `Description=...` | Kurzbeschreibung des Dienstes (erscheint in `systemctl status`) |
| `After=network.target` | Startet den Dienst erst, nachdem das Netzwerk initialisiert wurde |
| **`[Service]`** | Eigentlicher Lebenszyklus (*Lifecycle*) der Anwendung |
| `Type=simple` | Standardtyp: Der unter `ExecStart` angegebene Prozess ist der Hauptdienst |
| `ExecStart=...` | Vollständiger Pfad zum Startbefehl / Skript *(Pflichtfeld)* |
| `Restart=always` | Startet den Dienst automatisch neu, sobald er beendet wird oder abstürzt *(Alternativen: `on-failure`, `no`)* |
| `RestartSec=3` | Wartet 3 Sekunden vor dem automatischen Neustart *(verhindert hohe CPU-Last bei Absturzschleifen)* |
| `User=...` | *(Optional)* Führt den Dienst aus Sicherheitsgründen als normaler Benutzer statt `root` aus |
| **`[Install]`** | Steuert das Verhalten bei `systemctl enable` |
| `WantedBy=multi-user.target` | Verknüpft den Dienst mit dem normalen Mehrbenutzer-Systemstart (Autostart beim Booten) |

```bash
# ── 2. Service-Unit erstellen (oder Vorlage aus /usr/lib/systemd/system/ kopieren) ──
sudo vim /etc/systemd/system/myapp.service

# ── Inhalt von /etc/systemd/system/myapp.service ─────────────────────────
[Unit]
Description=Meine eigene Beispiel-Anwendung (MyApp)
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/myapp.sh
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

---

### 3. Service aktivieren & Logs in Echtzeit verfolgen (`journalctl -f`)

> [!TIP] Nach Änderungen an Unit-Dateien immer `daemon-reload` ausführen
> Jedes Mal, wenn du eine `.service`-Datei neu anlegst oder manuell bearbeitest, musst du `systemd` mit **`sudo systemctl daemon-reload`** anweisen, die Konfiguration neu einzulesen.

```bash
# ── 3. systemd neu laden, Service aktivieren & starten ───────────────────
sudo systemctl daemon-reload                  # Pflicht nach jeder Änderung an .service-Dateien
sudo systemctl enable --now myapp.service     # Aktiviert Autostart beim Booten UND startet sofort
sudo systemctl status myapp.service           # Prüft Status, Neustart-Zähler und letzte Log-Zeilen

# ── 4. Logs live verfolgen (-f = follow) ─────────────────────────────────
sudo journalctl -u myapp.service -f           # Verfolgt alle Logs der Unit 'myapp.service' in Echtzeit
sudo journalctl -t MyApp -f                   # Filtert live nach dem systemd-cat Identifier (-t MyApp)
```