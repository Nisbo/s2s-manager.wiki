# Architektur und Konzepte

[[English|Architecture and Concepts]] | **Deutsch**

## Gespeicherter und installierter Zustand

- `DEFINED`: gespeichert, aber nicht installiert
- `MANAGED`: installiert und vom Manager verwaltet
- `IMPORTED`: aus vorhandener Systemkonfiguration erkannt, noch nicht übernommen

Import ist absichtlich schreibgeschützt. Die Übernahme ist eine getrennte, bestätigte Aktion mit Backup.

## Routenbasiertes IPsec

Jede Verbindung verwendet ein Linux-VTI wie `ipsec0`. IKE/ESP schützt die Pakete; das VTI stellt eine normale Schnittstelle für Routen und Firewallregeln bereit. Jeder Tunnel benötigt ein eindeutiges `/30`-Transfernetz:

```text
10.200.204.0/30  Netz
10.200.204.1     Debian-VTI
10.200.204.2     Peer-VTI
10.200.204.3     Broadcast
```

Transfernetze dürfen nicht wiederverwendet werden oder sich überschneiden.

## Routingtabelle 220

Nur VPN-Transfernetze und ausdrücklich konfigurierte entfernte Netze gehören in Tabelle 220. Der Manager hält dort bewusst keine Default-Route, da diese Docker-, Podman- oder VM-Brückennetze fälschlich zum öffentlichen Gateway umleiten könnte.

```text
10.200.204.0/30 dev ipsec0 scope link
192.168.178.0/23 dev ipsec0 scope link
```

Andere Ziele fallen dadurch auf die normale Haupttabelle zurück.

## Endpunkte und Authentifizierung

Der öffentliche Endpunkt beantwortet „Wo ist der Peer?“, die Authentication ID „Wer ist der Peer?“. Beide Werte können besonders bei dynamischen UniFi-Endpunkten verschieden sein. Debian-Peers nutzen üblicherweise feste Adressen und dauerhafte Start-/Wiederholungslogik.

## Firewall-Schichten

Provider-Firewall, UFW, iptables/nftables, Docker-DNAT, Kernel-Routing und der eigentliche Dienst sind unabhängige Schichten. Das Öffnen einer Schicht öffnet keine andere. [[DE - Firewall und Paketpfade]] zeigt die serverseitigen Hinweise.

Eine schreibgeschützte Analyse kann keinen echten Remote-Client simulieren. Der End-to-End-Test muss vom tatsächlichen Ursprungsgerät kommen.
