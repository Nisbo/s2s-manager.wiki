# Tunnelverwaltung

[[English|Tunnel Operations]] | **Deutsch**

## Konfiguration

- **[1]** zeigt gespeicherte Werte und Live-Zustand; `A` zeigt alle Netze und Routen gemeinsam.
- **[2]** prüft und speichert eine neue Definition.
- **[3]/[4]** fügt entfernte Netze hinzu oder entfernt sie.
- **[5]** erzeugt die passende UniFi-Referenz.
- **[6]** ändert nur den Anzeigenamen.

## Live-Operationen

- **[7] Install tunnel on Debian:** erzeugt strongSwan-, VTI- und systemd-Konfiguration.
- **[8] Re-apply:** generiert Manager-Dateien erneut; keine pauschale Migration beim Start.
- **[9] Reconnect:** lädt und initiiert die Verbindung erneut.
- **[10] Diagnostics:** prüft Dienst, Interface, Routen, SA, Verbindung und Logs.

Fehlt die IPsec-Umgebung, wird sie erst bei diesen Operationen angeboten. Die übrigen Hauptmenüs bleiben frei nutzbar.

![Verbundene Tunneldiagnose mit simulierten Daten](images/tunnel-diagnostics.png)

## Entfernen, Import und Transfer

- **[11] Uninstall** entfernt die Debian-Integration, behält Definition und PSK.
- **[12] Delete completely** entfernt nach Bestätigung auch den Manager-Zustand.
- **[13] Discover/import** liest vorhandene Konfiguration schreibgeschützt.
- **[14] Take over** sichert zuerst nach `/root/s2s-manager/backups/` und übernimmt danach.
- **[15]** zeigt Übernahme-Backups.
- **[16]** erstellt/wiederherstellt portable Archive unter `/root/s2s-manager/exports/`.
- **[17]–[19]** erzeugt, überträgt und importiert Debian-Peer-Bundles.

Archive und Peer-Bundles können PSKs enthalten und werden mit restriktiven Rechten gespeichert.
