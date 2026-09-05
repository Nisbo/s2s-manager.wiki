# Samba und Dateifreigaben

[[English|Samba and File Shares]] | **Deutsch**

## Umfang und Sicherheit

Unter **[26] Samba / File Shares** bleibt Samba optional; das Öffnen installiert oder verändert nichts. Die in der 2.2-Reihe eingeführte und mit 2.3 erweiterte Samba-Verwaltung deckt die Grundlagen eines eigenständigen Debian-Dateiservers ab. Persönliche `[homes]`-Regeln, Drucker, Active Directory, Gastfreigaben, SMB1 und rekursive Rechteänderungen gehören bewusst nicht dazu.

Backups liegen unter `/root/s2s-manager/samba/backups/`. Manager-Shares stehen in `/etc/samba/s2s-manager-shares.conf`, einmal aus `[global]` in `/etc/samba/smb.conf` eingebunden. Vor einem Reload wird mit `testparm` geprüft; fehlgeschlagene Erstellung oder Übernahme wird automatisch zurückgerollt.

## Freigaben erkennen

- `SYSTEM`: `[homes]`, `[printers]`, `[print$]` und das zur Laufzeit erzeugte `IPC$`
- `EXTERNAL`: statischer, nicht verwalteter Share
- `S2S`: Manager-Zustand plus passender `# S2S-SHARE:`-Block

`[homes]` ist eine dynamische Vorlage. Eine Laufzeitfreigabe wie `macbook` zeigt auf das Linux-Home dieses Benutzers und wird nicht als eigener statischer Share importiert.

## Externen Share übernehmen

Eine Übernahme ist nur möglich, wenn der ursprüngliche Abschnitt in genau einer Samba-Konfigurationsquelle gefunden wird. Quelle, Hauptdatei und Manager-Include werden gesichert. Danach wird der Originalblock entfernt und der vollständige wirksame `testparm`-Block mit S2S-Marker gespeichert. Mehrdeutige und System-Shares bleiben unverändert; bei ungültiger Konfiguration erfolgt Rollback.

## Gemeinsamer Gruppenbereich

Neue Shares verwenden einen Pfad unter `/srv`, eine vorhandene oder ausdrücklich neu erstellte Linux-Gruppe und einen vorhandenen Eigentümer. Bereits von Samba-Shares verwendete Gruppen erscheinen als nummerierte Auswahl mit Mitgliederzahl; eine andere vorhandene oder eine neue sichere Gruppe kann ausdrücklich eingegeben werden. Das Profil nutzt authentifizierten Gruppenzugriff, `read only = no`, `force group`, Dateimodus `0660` und Verzeichnismodus `2770`. Gruppenmitglieder können gemeinsame Inhalte erstellen, ändern und löschen. Gastzugriff bleibt aus.

Beim Bearbeiten kann der Share-Name auf ein anderes vorhandenes Verzeichnis unter `/srv` zeigen und die erlaubte/erzwungene Gruppe geändert werden. Dabei wird kein Verzeichnis umbenannt, verschoben, erstellt oder verlinkt. Vor der Bestätigung zeigt der Manager eine Tabelle mit aktuellen/neuen Werten sowie den vollständigen bisherigen und neuen Share-Block. Speichern wandelt den Share in das Standardprofil um; Optionen, die im neuen Block fehlen, bleiben nicht erhalten. Vorhandene Inhalte, Eigentümer und Gruppenmitgliedschaften werden nicht geändert. Entfernen löscht nur Konfiguration/Zustand; Verzeichnis und Dateien bleiben.

## Benutzer

Möglich sind vorhandene Linux-Benutzer, neue normale Linux-Benutzer und Samba-only-Konten mit `/usr/sbin/nologin`. Sichere Namen mit Groß- und Kleinbuchstaben wie `Windows-BMMQTT` werden unterstützt. Liegt ein normales Konto außerhalb der standardmäßigen Kleinbuchstaben-Regel von Debian `adduser`, verwendet der Manager `--allow-bad-names` erst nach seiner eigenen strengen Prüfung; Linux- und Samba-Name behalten dieselbe Schreibweise.

Samba-only-Konten werden ohne Home-Verzeichnis erstellt. Linux speichert dennoch einen vorgesehenen Pfad wie `/home/Windows-BMMQTT`; die Übersicht zeigt `not created`, wenn dieses Verzeichnis absichtlich nicht existiert. Ein fehlendes Home eines normalen Kontos wird mit `[missing]` markiert. Die gleichnamige Gruppe eines Kontos ist normalerweise seine primäre Linux-Gruppe; `smbshare` ist die zusätzliche Gruppe des gemeinsamen Arbeitsbereichs.

Passwörter werden direkt mit `smbpasswd` eingegeben. Vorhandene Konten werden aus einer nummerierten, farblich markierten Liste gewählt. Der Manager kann Passwort und Samba-Aktivierung ändern, Mitgliedschaften über eine geführte Share-Gruppenauswahl verwalten oder nur das Samba-Konto löschen; Linux-Konto und Dateien bleiben erhalten. Eine primäre Linux-Gruppe wird durch diese Samba-Funktion nie entfernt.

## Zugriffsmatrix und Live-Aktivität

Die schreibgeschützte Zugriffsmatrix kombiniert die wirksame Share-Regel, Linux-Gruppenmitgliedschaften und die Samba-Kontendatenbank. Sie zeigt aktivierte Samba-Benutzer mit Gruppenzugriff und warnt vor deaktivierten Samba-Konten, Linux-Gruppenmitgliedern ohne Samba-Konto sowie Samba-Einträgen ohne passendes Linux-Konto. Sie erklärt die Berechtigung aus der Konfiguration, prüft aber kein Passwort und beweist keinen Netzwerkpfad.

Die schreibgeschützte Live-Ansicht führt `smbstatus` aus und zeigt aktuelle Sitzungen, Clientadressen, verbundene Shares und gesperrte/offene Dateien. Leere Dienst- oder Sperrbereiche bedeuten, dass aktuell keine entsprechende Aktivität vorhanden ist. Der Manager trennt keine Clients und verändert keine Dateien.

## Rechte, Firewall und Diagnose

Die Rechteprüfung zeigt Pfad, Zugriffsbeschränkung, Force Group sowie Eigentümer/Modus des Stammverzeichnisses. Bei Manager-Shares kann nur dessen Gruppe/Modus auf `2770` repariert werden; Inhalte werden nie rekursiv verändert.

SMB nutzt normalerweise TCP 445. Menüpunkt **13** besitzt dafür einen eigenen Samba-Firewallablauf: TCP, Port 445, permanente Laufzeit und Regelbeschreibung sind vorbelegt. Er listet konfigurierte entfernte S2S-Netze, einzelne entfernte Debian-S2S-VTI-Adressen als `/32`-Hosts sowie das verwaltete WireGuard-Clientnetz auf. Bereits erlaubte Quellen werden gekennzeichnet; alternativ kann eine eigene vertrauenswürdige IPv4/CIDR eingegeben werden. Vollständige Tunnel-Transfernetze, Docker-Netze und öffentlicher Zugriff über `any` werden bewusst nicht angeboten. Die Provider-Firewall bleibt separat.

Die Diagnose prüft smbd-Dienst/Bootstatus, `testparm`, TCP 445, Benutzerdatenbank, Manager-Include und Journal. Eine ungültige Konfiguration wird nicht neu geladen.
