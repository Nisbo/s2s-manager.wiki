# Samba und Dateifreigaben

[[English|Samba and File Shares]] | **Deutsch**

## Umfang und Sicherheit

Unter **[26] Samba / File Shares** bleibt Samba optional; das Öffnen installiert oder verändert nichts. Version 2.2.0 verwaltet die Grundlagen eines eigenständigen Debian-Dateiservers. Persönliche `[homes]`-Regeln, Drucker, Active Directory, Gastfreigaben, SMB1 und rekursive Rechteänderungen gehören bewusst nicht dazu.

Backups liegen unter `/root/s2s-manager/samba/backups/`. Manager-Shares stehen in `/etc/samba/s2s-manager-shares.conf`, einmal aus `[global]` in `/etc/samba/smb.conf` eingebunden. Vor einem Reload wird mit `testparm` geprüft; fehlgeschlagene Erstellung oder Übernahme wird automatisch zurückgerollt.

## Freigaben erkennen

- `SYSTEM`: `[homes]`, `[printers]`, `[print$]` und das zur Laufzeit erzeugte `IPC$`
- `EXTERNAL`: statischer, nicht verwalteter Share
- `S2S`: Manager-Zustand plus passender `# S2S-SHARE:`-Block

`[homes]` ist eine dynamische Vorlage. Eine Laufzeitfreigabe wie `macbook` zeigt auf das Linux-Home dieses Benutzers und wird nicht als eigener statischer Share importiert.

## Externen Share übernehmen

Eine Übernahme ist nur möglich, wenn der ursprüngliche Abschnitt in genau einer Samba-Konfigurationsquelle gefunden wird. Quelle, Hauptdatei und Manager-Include werden gesichert. Danach wird der Originalblock entfernt und der vollständige wirksame `testparm`-Block mit S2S-Marker gespeichert. Mehrdeutige und System-Shares bleiben unverändert; bei ungültiger Konfiguration erfolgt Rollback.

## Gemeinsamer Gruppenbereich

Neue Shares verwenden einen Pfad unter `/srv`, eine vorhandene oder ausdrücklich neu erstellte Linux-Gruppe und einen vorhandenen Eigentümer. Das Profil nutzt authentifizierten Gruppenzugriff, `read only = no`, `force group`, Dateimodus `0660` und Verzeichnismodus `2770`. Gruppenmitglieder können gemeinsame Inhalte erstellen, ändern und löschen. Gastzugriff bleibt aus.

Bearbeiten wandelt den Manager-Share in dieses Standardprofil um, verändert aber keine vorhandenen Inhalte. Entfernen löscht nur Konfiguration/Zustand; Verzeichnis und Dateien bleiben.

## Benutzer

Möglich sind vorhandene Linux-Benutzer, neue normale Linux-Benutzer und Samba-only-Konten mit `/usr/sbin/nologin`. Passwörter werden direkt mit `smbpasswd` eingegeben. Der Manager kann Passwort, Samba-Aktivierung und Gruppenmitgliedschaften ändern oder nur das Samba-Konto löschen; Linux-Konto und Dateien bleiben erhalten.

## Rechte, Firewall und Diagnose

Die Rechteprüfung zeigt Pfad, Zugriffsbeschränkung, Force Group sowie Eigentümer/Modus des Stammverzeichnisses. Bei Manager-Shares kann nur dessen Gruppe/Modus auf `2770` repariert werden; Inhalte werden nie rekursiv verändert.

SMB nutzt normalerweise TCP 445. Menüpunkt **13** besitzt dafür einen eigenen Samba-Firewallablauf: TCP, Port 445, permanente Laufzeit und Regelbeschreibung sind vorbelegt. Er listet konfigurierte entfernte S2S-Netze sowie das verwaltete WireGuard-Clientnetz auf, kennzeichnet bereits erlaubte Quellen und akzeptiert alternativ eine eigene vertrauenswürdige IPv4/CIDR. Tunnel-Transfernetze, Docker-Netze und öffentlicher Zugriff über `any` werden bewusst nicht angeboten. Die Provider-Firewall bleibt separat.

Die Diagnose prüft smbd-Dienst/Bootstatus, `testparm`, TCP 445, Benutzerdatenbank, Manager-Include und Journal. Eine ungültige Konfiguration wird nicht neu geladen.
