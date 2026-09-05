# Backups, Dateien und Sicherheit

[[English|Backups, Files and Security]] | **Deutsch**

## Manager-Zustand

```text
/root/s2s-manager/tunnels/              Tunneldefinitionen
/root/s2s-manager/routes/               entfernte Netze
/root/s2s-manager/secrets/              IPsec-PSKs
/root/s2s-manager/backups/              IPsec-Übernahme-Backups
/root/s2s-manager/exports/              Tunnelarchive und Peer-Bundles
/root/s2s-manager/wireguard/            WireGuard-Zustand
/root/s2s-manager/wireguard/backups/    WireGuard-Backups
/root/s2s-manager/wireguard/exports/    Clientdateien
/root/s2s-manager/firewall/             temporäre UFW-Regeln
/root/s2s-manager/cron/backups/         Cron-Quellbackups
/root/s2s-manager/samba/backups/        Samba-Konfigurationsbackups
```

Installierte Dateien liegen unter anderem in `/etc/swanctl/conf.d/`, `/usr/local/sbin/`, `/etc/systemd/system/`, `/etc/strongswan.d/s2s-manager-route-based.conf`, `/etc/wireguard/wg0.conf` und `/etc/sysctl.d/99-s2s-manager-wireguard.conf`.

| Vorgang | Ort | Zweck |
|---|---|---|
| IPsec-Übernahme | `/root/s2s-manager/backups/` | Originalkonfiguration bewahren |
| Portables Tunnelbackup | `/root/s2s-manager/exports/*.s2s-backup.tar.gz` | Definition, Routen und PSK wiederherstellen |
| Debian-Peer-Bundle | `/root/s2s-manager/exports/*.s2s-peer` | gespiegelte Peer-Konfiguration |
| WireGuard-Änderung | `/root/s2s-manager/wireguard/backups/` | Rollback/Sicherheitskopie |
| Cron-Änderung | `/root/s2s-manager/cron/backups/` | vollständige betroffene Quelle |
| Samba-Änderung/Übernahme | `/root/s2s-manager/samba/backups/` | betroffene Quellen und Manager-Include |

Backups werden nicht automatisch bereinigt. PSKs, private Schlüssel, Clientexporte, QR-Codes und Archive sind geheim und gehören nicht in öffentliche Issues.

## Wiederherstellung

1. Vor weiteren Änderungen aktuellen Zustand sichern.
2. Exakten Vorgang und angezeigten Backup-Pfad bestimmen.
3. Wenn vorhanden Manager-Restore/Rollback bevorzugen.
4. Systemdateien vor manueller Rückkopie vergleichen.
5. Provider-Konsole für Netzwerk-/Firewall-Rettung bereithalten.
