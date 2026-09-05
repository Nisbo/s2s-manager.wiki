# Erste Schritte

[[English|Getting Started]] | **Deutsch**

## Voraussetzungen

- Debian 13 und eine root-Shell
- Internetzugriff nur dann, wenn Pakete installiert werden müssen
- passende öffentliche oder geroutete/NAT-Umgebung für VPN-Funktionen
- UDP 500/4500 für IPsec und der gewählte UDP-Port für WireGuard
- separat konfigurierte Provider-Firewall

Halte vor Änderungen am Remote-Netzwerk oder vor einer Firewall-Aktivierung die Browser-/Seriell-Konsole des Providers offen.

## Aktuelle Version direkt starten

```bash
bash <(curl -fsSL "https://raw.githubusercontent.com/Nisbo/s2s-manager/main/s2s-manager.sh?nocache=$(date +%s)")
```

Der aktuelle Stand wird bei jedem Aufruf neu geladen und nicht als lokale Skriptdatei gespeichert.

## Lokale Kopie behalten

```bash
curl -fsSL "https://raw.githubusercontent.com/Nisbo/s2s-manager/main/s2s-manager.sh?nocache=$(date +%s)" -o s2s-manager.sh
chmod +x s2s-manager.sh
./s2s-manager.sh
```

Zur Aktualisierung dieselben Befehle im Verzeichnis der Datei wiederholen. Zustand unter `/root/s2s-manager/` und installierte Systemdateien bleiben erhalten.

## Erster Start

Das vollständige Hauptmenü öffnet sich sofort. strongSwan wird weder installiert noch vorausgesetzt. Cron, UFW, IPTABLES, WireGuard, Samba und Systeminformationen funktionieren unabhängig. Erst eine live benötigte IPsec-Aktion öffnet die Abfrage für Detailprüfung oder ausdrücklich bestätigte Installation/Reparatur. **Back** verändert nichts.

![Hauptmenü mit simulierten Daten](images/main-menu.png)

## Empfohlener Ablauf

1. Unter **[20] Show system status** den richtigen Server prüfen.
2. Peer-Typ UniFi oder Debian festlegen.
3. [[DE - Architektur und Konzepte]] lesen, insbesondere Transfernetze und Tabelle 220.
4. Tunnel mit **[2] Add S2S tunnel** definieren.
5. Vollständige Vorschau kontrollieren.
6. Debian-Seite mit **[7]** installieren.
7. Gegenstelle konfigurieren beziehungsweise Bundle importieren.
8. Beide Seiten mit **[10] Tunnel diagnostics** prüfen.
9. UFW-/Provider-Regeln erst nach Ermittlung aller Ports setzen.

Eine neuere Skriptversion löscht Definitionen, Geheimnisse, Routen oder Backups nicht automatisch. Migrationen bleiben explizite Aktionen mit eigener Vorschau.
