# IPsec – Debian und Debian

[[English|IPsec - Debian and Debian]] | **Deutsch**

Der Manager erstellt eine Seite und erzeugt ein gespiegeltes Peer-Bundle mit passenden Endpunkten, VTI-Werten, Netzen und demselben PSK. Das Bundle ist wie ein Passwort zu behandeln.

## Server A

1. **[2] Add S2S tunnel** und **Debian / strongSwan** wählen.
2. Beide öffentlichen Endpunkte und ein eindeutiges `/30` eingeben.
3. Netze hinter Server B hinzufügen.
4. Definition speichern und installieren.
5. Mit **[17] Create Debian peer bundle** das Bundle unter `/root/s2s-manager/exports/*.s2s-peer` erstellen.

## Übertragung und Server B

Bundle über **[18]**, SCP oder einen anderen geschützten Kanal übertragen. Niemals in öffentliche Repositories, Tickets oder Chats legen. Auf Server B **[19] Import Debian peer bundle** wählen, gespiegelte Werte und lokale Überschneidungen prüfen, anschließend speichern und installieren.

## Wiederverbindung

Verwaltete Debian-Peers verwenden `start_action = start`, `dpd_action = restart` und `keyingtries = 0`. Nach vorübergehenden Provider-/Netzstörungen beginnen weitere Verhandlungsfolgen; dauerhafte PSK-, ID- oder Proposal-Fehler müssen korrigiert werden.

![Verbundene Tunneldiagnose](images/tunnel-diagnostics.png)

**[10]** auf beiden Servern ausführen. IKE/CHILD SA, gegenüberliegende `/30`-Adressen, Tabelle-220-Routen und erlaubte Remote-VTI-Erreichbarkeit vergleichen. Portable Backups aus **[16]** liegen unter `/root/s2s-manager/exports/*.s2s-backup.tar.gz`.
