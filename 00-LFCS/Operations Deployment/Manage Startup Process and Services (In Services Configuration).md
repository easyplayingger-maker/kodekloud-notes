## Init-System & Dienstverwaltung (`systemd`, `systemctl`)

> [!NOTE] Grundlagen: Init-System & Service Units
> * **`systemd`** ist das moderne Init-System und der Service-Manager unter Linux (PID 1). Es steuert den gesamten Systemstart (*Boot-Prozess*) und überwacht Dienste (*Daemons*) während der gesamten Laufzeit.
> * **Service Units (`*.service`)** sind Konfigurationsdateien, die definieren, wie ein Dienst gestartet, gestoppt, neu geladen und überwacht wird *(Dokumentation: `man systemd.service`)*.

### 1. Status prüfen & Unit-Dateien bearbeiten (`status`, `cat`, `edit`)

| Status-Begriff | Bedeutung in `systemctl status` |
| :--- | :--- |
| **`enabled` / `disabled`** | Autostart beim Systemboot **aktiv** (`enabled`) bzw. **deaktiviert** (`disabled`) |
| **`active (running)`** | Der Hintergrunddienst (*Daemon*) läuft aktuell mit einer eigenen Prozess-ID (**PID**) |
| **`active (exited)`** | Einmaliger Dienst (*Oneshot*), der seine Aufgabe erfolgreich erledigt hat und als aktiv gilt, ohne dass dauerhaft ein Prozess läuft |
| **`inactive (dead)`** | Der Dienst ist aktuell gestoppt |
| **`masked`** | Der Dienst ist komplett gesperrt und kann weder manuell noch durch andere Dienste gestartet werden |

```bash
# ── Status, Konfiguration & Unit-Übersicht prüfen ────────────────────────
systemctl status ssh.service                  # Zeigt Autostart-Status, PID, Startbefehl & letzte Log-Zeilen
systemctl cat ssh.service                     # Zeigt den vollständigen Inhalt der Unit-Datei & Overrides
systemctl list-units --type=service --all     # Listet alle geladenen Services auf (inkl. inaktiver; '=' beachten!)
systemctl list-unit-files --type=service      # Zeigt alle installierten Services inkl. Autostart-Status (enabled/disabled)

# ── Service-Konfiguration sicher anpassen & Handbuch öffnen ──────────────
man systemd.service                           # Handbuch zu den Direktiven in .service-Dateien
sudo systemctl edit ssh.service               # Erstellt eine saubere Override-Datei (Empfohlen: überlebt Updates!)
sudo systemctl edit --full ssh.service        # Bearbeitet eine vollständige Kopie der gesamten Unit-Datei
```

---

### 2. Dienste steuern: Start, Stop, Reload & Autostart

> [!TIP] `reload` vs. `restart` & `enable --now`
> * **`reload` statt `restart`:** Bei Konfigurationsänderungen lädt `reload` die Konfiguration neu, ohne bestehende Verbindungen zu trennen. Da das nicht jeder Dienst unterstützt, ist **`reload-or-restart`** die beste Wahl.
> * **Nach Installationen:** Dienste starten unter RHEL/Debian nicht automatisch. Mit **`sudo systemctl enable --now dienst`** aktivierst du den Autostart **und** startest den Dienst in einem einzigen Schritt.

```bash
# ── Dienste im laufenden Betrieb steuern ─────────────────────────────────
sudo systemctl start ssh.service              # Startet den Dienst sofort
sudo systemctl stop ssh.service               # Stoppt den Dienst sofort
sudo systemctl restart ssh.service            # Startet den Dienst komplett neu (trennt aktive Sitzungen)
sudo systemctl reload ssh.service             # Lädt nur die Konfiguration neu (unterbrechungsfrei)
sudo systemctl reload-or-restart ssh.service  # Lädt neu falls möglich, macht sonst automatisch einen Restart

# ── Autostart beim Booten verwalten (enable / disable) ───────────────────
sudo systemctl enable ssh.service             # Aktiviert Autostart beim Booten (startet ihn noch NICHT sofort!)
sudo systemctl disable ssh.service            # Deaktiviert Autostart beim Booten (stoppt ihn noch NICHT sofort!)
sudo systemctl enable --now ssh.service       # Aktiviert Autostart UND startet den Dienst sofort
sudo systemctl disable --now ssh.service      # Deaktiviert Autostart UND stoppt den Dienst sofort
systemctl is-enabled ssh.service              # prüft ob der service enabled ist
```

---

### 3. Dienste komplett sperren (`mask` & `unmask`)

> [!WARNING] Warum reicht `disable` + `stop` manchmal nicht?
> Auch ein gestoppter und deaktivierter Dienst (`disabled`) kann jederzeit manuell oder **automatisch durch Abhängigkeiten anderer Dienste** wieder gestartet werden. **`mask`** verlinkt die Unit-Datei auf `/dev/null` – dadurch ist jeder Start (manuell, beim Booten oder über andere Dienste) komplett blockiert, bis der Dienst wieder mit **`unmask`** freigegeben wird.

```bash
# ── Dienst vollständig sperren & wieder freigeben ────────────────────────
sudo systemctl mask ssh.service               # Sperrt den Dienst komplett (verlinkt Unit auf /dev/null)
sudo systemctl unmask ssh.service             # Hebt die Sperre wieder auf
```