# Firewall und Paketpfade

[[English|Firewall and Packet Paths]] | **Deutsch**

## Provider-Firewall und UFW

Die Provider-Firewall liegt außerhalb des VPS, UFW innerhalb Debian. Jede relevante Schicht muss erlauben; UFW kann eine Provider-Sperre nicht überschreiben.

![UFW-Menü](images/ufw-menu.png)

Unter **[22] UFW** wird bei Bedarf die Installation angeboten. Der Manager erkennt zuerst den SSH-Port und bereitet dessen Regel vor, lässt UFW nach der Installation aber absichtlich deaktiviert. Vor Aktivierung: Provider-Konsole offenhalten, SSH-Abdeckung prüfen, UDP 500/4500 und WireGuard-Port sowie benötigte INPUT-/FORWARD-Regeln ergänzen und die vollständige Regelliste anzeigen.

Permanente Regeln bleiben bis zur Löschung. Temporäre Regeln verwenden einen persistenten systemd-Timer, erscheinen gelb mit Ablaufzeit und überleben einen Neustart bis zum Ablauf. Aktive UFW-Regeländerungen wirken normalerweise sofort.

![Protokoll und Zielport](images/ufw-add-1.png)

![Quelle und Beschreibung](images/ufw-add-2.png)

![Regelvorschau](images/ufw-preview.png)

## INPUT, FORWARD und Docker

- `INPUT`: Ziel ist ein Dienst auf dem Debian-Host.
- `FORWARD`: Debian routet das Paket zu Netz oder Container.
- Veröffentlichte Docker-Ports verwenden gewöhnlich zuerst DNAT und anschließend `FORWARD`.

Bei `10.200.204.1:5341 -> 172.18.0.2:80` wird mit ursprünglicher VTI-Adresse und öffentlichem Port analysiert; nach DNAT sieht die Firewall das Containerziel.

## Access Check [23]

![Access-Check-Menü](images/access-menu.png)

WireGuard-Client oder eigene Quell-CIDR mit Eingangsinterface wählen und Internet, geroutetes Ziel oder lokalen TCP/UDP-Dienst untersuchen. Geprüft werden Interface, Forwarding, Route, Peer, UFW, iptables, NAT und Listener. Es wird nichts geändert und kein Paket als Remote-Client gesendet.

![Erfolgreicher simulierter Zugriffstest](images/access-result.png)

## IPTABLES [24]

![IPTABLES-Menü](images/iptables-menu.png)

Die schreibgeschützte Ansicht zeigt Backend, Policies, Zähler, Filter/NAT, Docker-Ketten, VPN-Regeln und Tabelle 220. Die Paketpfadanalyse nimmt Quelle, Interface, ursprüngliches Ziel, Protokoll und Port entgegen und findet exaktes DNAT sowie relevante Regelkandidaten.

![Paketpfad-Eingabe](images/packet-path-input.png)

![DNAT-/Forwarding-Ergebnis](images/packet-path-result.png)

Komplexe geordnete Regeln lassen sich nicht immer garantiert bewerten. Abschließend vom echten Client mit passendem Werkzeug testen, etwa `ping`, `curl` oder `nc`; für UDP sind Anwendungslogs und Zähler häufig aussagekräftiger.
