## Netzwerk & Remote-Zugriff (`ip`, `ssh`)

### Schnellübersicht: Befehle & Zweck

| Befehl | Zweck | Wichtige Ausgabe / Details |
| :--- | :--- | :--- |
| **`ip a`** *(oder `ip addr`)* | Netzwerkschnittstellen & IP-Adressen anzeigen | **`inet`** = IPv4-Adresse (lokale IP), **`inet6`** = IPv6-Adresse, **`lo`** = Loopback (`127.0.0.1`) |
| **`ssh user@host`** | Verschlüsselte Remote-Verbindung aufbauen | Verbindet sich über Port 22 mit dem Zielsystem |

> [!NOTE] Syntax-Hinweis zu `ip a`
> Anders als bei klassischen Linux-Befehlen ist `a` (kurz für `address`) bei `ip` ein **Unterbefehl**, keine Option – daher wird es **ohne Bindestrich** (`ip a` statt `ip -a`) geschrieben.

### Praxis-Befehle

```bash
# ── Netzwerkkonfiguration prüfen ─────────────────────────────────────────
ip a                         # Zeigt alle Interfaces und IP-Adressen (nach 'inet' suchen)
ip -br a                     # Kompakte Übersicht (Brief-Modus: Interface, Status, IP)

# ── Per SSH auf Remote-Server verbinden ──────────────────────────────────
ssh julian@192.168.184.128   # Verbindet als User 'julian' mit der Ziel-IP