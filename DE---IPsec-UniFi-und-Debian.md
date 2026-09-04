# IPsec – UniFi und Debian

[[English|IPsec - UniFi and Debian]] | **Deutsch**

## Benötigte Angaben

Debian- und UniFi-Endpunkt, eindeutiges `/30`-Transfernetz, LAN/VLAN-Netze beider Seiten, Authentication ID, PSK sowie Erreichbarkeit von UDP 500/4500.

## Debian-Definition erstellen

1. **[2] Add S2S tunnel** öffnen und Namen vergeben.

   ![Start und Tunnelname](images/ipsec-add-start.png)

2. **UniFi Gateway** und statische IPv4, DDNS oder dynamisch/unbekannt wählen. Dynamisch ist passend, wenn UniFi von einer wechselnden Adresse initiiert; statisch/DDNS erzeugt ein peerspezifisches VTI.

   ![Peer-Typ und Endpunktmodus](images/ipsec-add-peer.png)

3. Debian-Endpunkt und privates, nicht überlappendes `/30` bestätigen.

   ![Endpunkt und Transfernetz](images/ipsec-add-network.png)

4. Authentication ID, entfernte CIDR-Netze und PSK eingeben beziehungsweise erzeugen.

   ![ID, Netze und PSK-Auswahl](images/ipsec-add-routes.png)

5. Endpunkte, `/30`, Interface und jedes Remote-Netz in der Vorschau prüfen; speichern und mit **[7]** installieren.

   ![Konfigurationsvorschau](images/ipsec-add-summary.png)

Der erzeugte PSK wird bewusst nicht in Screenshots gezeigt.

## UniFi konfigurieren

Unter **[5] Show UniFi configuration** IKE-Version, Verschlüsselung, Integrität, DH/PFS, Laufzeiten, Authentication ID, PSK, VTI-Adressen und Netze exakt übernehmen. Endpunkt und Authentication ID nicht eigenmächtig gleichsetzen.

## Routen, Firewall und Prüfung

Der VTI-Dienst erzeugt Interface und explizite Tabelle-220-Routen. Provider/UFW müssen UDP 500 und 4500 zulassen; ohne NAT-T kann ESP relevant sein. Anwendungen benötigen zusätzlich eigene INPUT- oder FORWARD-Regeln.

![Verbundene Tunneldiagnose](images/tunnel-diagnostics.png)

Mit **[10]** strongSwan, VTI-Dienst, `/30`, Routen, IKE/CHILD SA und optional den Remote-VTI-Ping prüfen. Bei Problemen: [[DE - Fehlerbehebung]].
