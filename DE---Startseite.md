# S2S Manager Wiki – Deutsch

[[English|Home]] | **Deutsch**

Willkommen bei der vollständigen Dokumentation für **S2S Manager**, den interaktiven Bash-Manager für routenbasierte IKEv2/IPsec-Tunnel, WireGuard, UFW, Paketpfad-Diagnosen, Cronjobs und Samba-Freigaben unter Debian 13.

![Simuliertes Hauptmenü des S2S Managers](images/main-menu.png)

> Die Screenshots verwenden ausschließlich simulierte Dokumentationsdaten. Aufbau, Farben, Bezeichnungen und Dialogreihenfolge entsprechen der echten Oberfläche; produktive Adressen, Namen, Schlüssel oder PSKs sind nicht enthalten.

## Einstieg

- **Installation und erster Start:** [[DE - Erste Schritte]]
- **Architektur verstehen:** [[DE - Architektur und Konzepte]]
- **UniFi mit Debian verbinden:** [[DE - IPsec UniFi und Debian]]
- **Zwei Debian-Server verbinden:** [[DE - IPsec Debian und Debian]]
- **Tunnel verwalten:** [[DE - Tunnelverwaltung]]
- **WireGuard-Clients:** [[DE - WireGuard]]
- **Firewall und Paketpfade:** [[DE - Firewall und Paketpfade]]
- **Cronjobs:** [[DE - Cron-Verwaltung]]
- **Samba-Freigaben und Benutzer:** [[DE - Samba und Dateifreigaben]]
- **Serverinformationen:** [[DE - Serverstatus]]
- **Dateien und Wiederherstellung:** [[DE - Backups Dateien und Sicherheit]]
- **Probleme untersuchen:** [[DE - Fehlerbehebung]]
- **Gesamtübersicht:** [[DE - Komplettes Handbuch]]

Das vollständige Menü einschließlich Samba funktioniert auch ohne IPsec. strongSwan wird erst angeboten, wenn eine gewählte IPsec-Operation es benötigt. Provider-Firewalls und echte Tests von Remote-Geräten bleiben außerhalb des Servers.

## Sicherheit

Das Skript läuft als root. Lies jede Vorschau, halte bei Netzwerk- und Firewalländerungen eine Provider-Konsole bereit und behandle Exporte sowie Clientkonfigurationen als Geheimnisse.

[Quellrepository](https://github.com/Nisbo/s2s-manager) · [Deutsche README](https://github.com/Nisbo/s2s-manager/blob/main/README.de.md)
