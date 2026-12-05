## Zu `root` wechseln & `root`-Passwort verwalten (`sudo -i`, `su -`, `passwd`)

### Schnellübersicht: `sudo -i` vs. `su -`

| Befehl | Benötigtes Passwort | Voraussetzung & Verhalten |
| :--- | :--- | :--- |
| **`sudo -i`** *(oder `sudo --login`)* | **Dein eigenes Benutzer-Passwort** | Öffnet eine vollständige `root`-Login-Shell inkl. `root`-Umgebung (`/root`, `$PATH`) – funktioniert auch, wenn der `root`-Account selbst gesperrt ist |
| **`su -`** *(oder `su -l` / `su - root`)* | **Das `root`-Passwort** | Wechselt zum `root`-Benutzer inkl. Login-Shell (`-`) – funktioniert **nur**, wenn für `root` ein Passwort gesetzt und der Account nicht gesperrt (*locked*) ist |
| **`logout`** *(oder `exit` / `Strg+D`)* | — | Beendet die `root`-Sitzung und kehrt zurück zu deinem normalen Benutzer |

> [!WARNING] Wichtige Korrektur zum Sperren des `root`-Accounts
> * **Syntax-Korrektur:** Bei `passwd` steht **kein Bindestrich** vor dem Befehlsnamen (`sudo passwd --lock root`, nicht `sudo -passwd`).
> * **Bedeutung von `--lock`:** `sudo passwd --lock root` (Kurzform `-l`) **sperrt** den passwortbasierten Login für `root` (setzt ein `!` vor den Hash in `/etc/shadow`) – es erzeugt ihn also nicht, sondern **deaktiviert** ihn wieder (z. B. nach Wartungsarbeiten).
> * **Passwort-Login aktivieren:** Um `su -` auf Systemen mit deaktiviertem `root`-Konto (wie Ubuntu) nutzbar zu machen, vergibst du zuerst mit **`sudo passwd root`** ein `root`-Passwort (entsperrt den Account meist automatisch) und führst bei Bedarf zusätzlich **`sudo passwd --unlock root`** aus.

### Praxis-Befehle

```bash
# ── Als root anmelden & Sitzung wieder verlassen ─────────────────────────
sudo -i                         # Login als root mit deinem eigenen User-Passwort (oder: sudo --login)
su -                            # Login als root mit dem root-Passwort (oder: su -l / su - root)
logout                          # Verlässt die root-Shell (alternativ: exit oder Strg + D)

# ── root-Passwort aktivieren, entsperren & wieder sperren ────────────────
sudo passwd root                # Setzt ein root-Passwort (aktiviert den Passwort-Login für root)
sudo passwd --unlock root       # Entsperrt den root-Account explizit (Kurzform: sudo passwd -u root)
sudo passwd --lock root         # Sperrt den passwortbasierten root-Login wieder (Kurzform: -l)
sudo passwd -S root             # Prüft den aktuellen Status (L = Locked, P = Password set)
```