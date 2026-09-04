# WireGuard

[[English|WireGuard]] | **Deutsch**

![WireGuard-Menü](images/wireguard-menu.png)

## Neuer oder vorhandener Server

Unter **[21] WireGuard** fragt der Assistent `/24`-VPN-Netz, Serveradresse, UDP-Port, öffentlichen Endpunkt, Client-DNS und Internet-Ausgangsinterface ab. Er richtet IPv4-Forwarding, geschützten Serverschlüssel und Full-Tunnel-NAT ein.

![Servereingaben und Plan](images/wireguard-setup.png)

Ein Endpunkt ist IPv4 oder Hostname, keine HTTP(S)-URL. Einzelne Clients erhalten korrekt eine `/32` innerhalb des Server-`/24`, etwa Server `10.250.0.1/24` und Client `10.250.0.5/32`.

Vorhandene `/etc/wireguard/*.conf` werden zunächst schreibgeschützt importiert. Die getrennte Übernahme sichert nach `/root/s2s-manager/wireguard/backups/` und versucht bei fehlgeschlagenem Start ein Rollback. Private Schlüssel fremder Clients liegen normalerweise nicht auf dem Server; deren vollständige Konfiguration oder QR-Code kann daher nicht rekonstruiert werden.

## Clients und Full Tunnel

Bei verwalteten Servern lassen sich Clients ohne Neustart von `wg0` hinzufügen, anzeigen/exportieren, optional als QR-Code darstellen, ohne Schlüsseländerung umbenennen und live entfernen.

![Clientübersicht](images/wireguard-clients.png)

Exporte unter `/root/s2s-manager/wireguard/exports/` enthalten private Schlüssel. `AllowedIPs = 0.0.0.0/0` leitet IPv4-Internetverkehr über den Server, erlaubt aber nicht automatisch jedes IPsec-LAN; Routing und Firewall bleiben getrennt.

## Netzänderung, Diagnose und Reset

Das verwaltete `/24` kann unter Beibehaltung von Schlüsseln und Client-Hostnummern geändert werden. Clients müssen danach ihre Adresse ändern oder die neue Konfiguration importieren. Vorher entsteht ein Backup.

Die Diagnose zeigt Dienst, Adresse, Port, Endpunkt, Forwarding, Tabelle 220, Handshakes und Zähler. `Never` direkt nach einem Neustart kann bedeuten, dass der Client noch nichts gesendet hat. Reset entfernt nur Manager-WireGuard-Zustand, nicht Pakete oder IPsec-Tunnel; UFW-Regeln separat prüfen.
