# Fehlerbehebung

[[English|Troubleshooting]] | **Deutsch**

Zuerst Tunnel/Client, Manager-Version, Dienststatus und exakten Fehler festhalten. Vor Änderungen die passende integrierte Diagnose verwenden.

## Häufige Fälle

### IPsec definiert, aber nicht verbunden

`DEFINED` bedeutet gespeichert, nicht installiert: **[7]** verwenden. strongSwan, UDP 500/4500 auf Provider- und UFW-Ebene, Endpunkt, Authentication ID und PSK prüfen; danach **[9]** und **[10]**.

### VTI vorhanden, aber keine IKE/CHILD SA

Interface-Dienst und Kryptositzung sind getrennt. `swanctl --list-sas` und Logs prüfen. Temporäre Störungen werden bei Debian-Peers dauerhaft erneut versucht; Konfigurationsfehler müssen korrigiert werden.

### Tunnel verbunden, LAN nicht erreichbar

Ziel-CIDR und Tunnelzuordnung, Gesamtübersicht aus **[1]**, Tabelle 220, Forwarding/UFW-Route-Regeln und Rückroute am Remote-Gateway prüfen. Zuerst Remote-VTI, dann LAN-Host testen.

### Docker-Dienst nicht erreichbar

Tabelle 220 darf keine pauschale Default-Route enthalten. Containerziel muss sein lokales Bridge-Interface verwenden:

```bash
ip route show table 220
ip route get 172.18.0.2
```

Danach unter **[24]** DNAT- und FORWARD-Kandidaten prüfen.

### WireGuard ohne Handshake oder Internet

Clientverkehr erzeugen; Endpunkt, UDP-Port, Provider/UFW, öffentlichen Peer-Schlüssel und `/32` prüfen. `Never` direkt nach Neustart kann normal sein. Für Internet zusätzlich Forwarding, Standardausgang, MASQUERADE fürs VPN-`/24` und FORWARD-Regeln prüfen; **[23]** verwenden.

### UFW- oder Cron-Problem

UFW nicht ungeschützt über eine einzige SSH-Verbindung aktivieren; bei Aussperrung Provider-Konsole verwenden. Bei Cron Dienst/Bootstatus, Jobstatus, Benutzer, absolute Pfade, Journal und Logumleitung prüfen. Manuelle Ausführung zeigt den direkten Exitcode.

```bash
systemctl is-active strongswan
swanctl --list-sas
ip -br address
ip rule show
ip route show table 220
systemctl is-active wg-quick@wg0
wg show
ufw status numbered
journalctl -u strongswan -n 100 --no-pager
journalctl -u cron -n 100 --no-pager
```

Vor dem Teilen Geheimnisse entfernen.
