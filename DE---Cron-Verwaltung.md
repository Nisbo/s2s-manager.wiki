# Cron-Verwaltung

[[English|Cron Management]] | **Deutsch**

![Cron-Menü](images/cron-menu.png)

## Übersicht und Kennzeichnung

**[25] Cron / Scheduled Tasks** liest Benutzer-Crontabs, `/etc/crontab`, `/etc/cron.d/*` und periodische Skriptverzeichnisse:

- `S2S`: verwalteter Metadatenblock
- `EXTERNAL`: aktiver, nicht verwalteter Eintrag
- `POSSIBLE`: auskommentierter Text, der nach Entfernen eines Kommentarzeichens syntaktisch wie Cron aussieht

Normale Kommentare und Debians Beispielkopf werden nicht als Jobs behandelt.

![Cron-Gesamtübersicht](images/cron-overview.png)

```cron
# S2S-JOB: Database backup
# S2S-ENABLED: yes
# S2S-READABLE: Every day at 03:30
30 3 * * * /usr/local/bin/backup-db
```

Deaktiviert bleibt der Job mit `# S2S-DISABLED: ...` erkennbar. Der Cron-Ausdruck ist maßgeblich; eine veraltete `S2S-READABLE`-Zeile wird angezeigt und beim Bearbeiten/Umschalten neu erzeugt.

## Wochentage und externe Jobs

Cron akzeptiert Sonntag als `0` oder `7`, Montag bis Samstag als `1` bis `6`. Der Assistent akzeptiert die englischen Namen `MON`/`MONDAY` bis `SUN`/`SUNDAY`, ohne Beachtung der Großschreibung. Listen dürfen Leerzeichen enthalten, Duplikate werden entfernt und Bereiche wie `MON-FRI` normalisiert.

Externe Jobs bleiben unangetastet, bis sie bewusst übernommen werden. Bei plausibel auskommentierten Einträgen warnt der Manager zusätzlich, da es auch Dokumentation sein könnte. Die erste Änderung ergänzt exakt:

```text
# S2S-MANAGER-CRON-FILE: 1
```

Unabhängige Variablen, Kommentare und Jobs bleiben erhalten. Beschädigte, doppelte oder unbekannte Marker blockieren Schreibvorgänge in dieser Quelle.

## Anlegen, bearbeiten und ausführen

Der Assistent fragt Name, Zeitplan, Kommando, Ausgabeziel, Benutzer und Anfangsstatus ab. root ist Standard; ein existierender anderer Benutzer ist möglich. Beim Verschieben zwischen Benutzer-Crontabs wird zuerst das Ziel installiert und bei einem Fehler zurückgerollt.

![Name und Zeitplan](images/cron-add.png)

![Kommando, Logging, Benutzer und Status](images/cron-command.png)

![Vorschau und Backup-Pfad](images/cron-preview.png)

Manuelles Ausführen verlangt `RUN`, zeigt Ausgabe, Exitcode und Laufzeit und aktiviert einen deaktivierten Job nicht. Es beweist die Ausführbarkeit des Kommandos, nicht den Cron-Zeitpunkt. Echte Cron-Ausführung prüfen mit:

```bash
journalctl -u cron --since "today" --no-pager
```

Cron-Ausgabe wird üblicherweise per Mail zugestellt und kann ohne MTA verloren gehen; wichtige Ausgabe in eine Datei umleiten. Jede Änderung sichert die vollständige Quelle unter `/root/s2s-manager/cron/backups/` und bricht ab, falls sich die Quelle seit der Auswahl extern geändert hat.
