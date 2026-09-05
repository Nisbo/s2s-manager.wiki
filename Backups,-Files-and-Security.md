# Backups, Files and Security

**English** | [[Deutsch|DE - Backups Dateien und Sicherheit]]

## Manager state

```text
/root/s2s-manager/tunnels/              tunnel definitions
/root/s2s-manager/routes/               configured remote networks
/root/s2s-manager/secrets/              stored IPsec PSKs
/root/s2s-manager/backups/              IPsec take-over safety backups
/root/s2s-manager/exports/              tunnel archives and peer bundles
/root/s2s-manager/wireguard/            WireGuard manager state
/root/s2s-manager/wireguard/backups/    WireGuard safety backups
/root/s2s-manager/wireguard/exports/    generated client files
/root/s2s-manager/firewall/             temporary UFW rule state
/root/s2s-manager/cron/backups/         cron source backups
/root/s2s-manager/samba/backups/        Samba configuration backups
```

## Installed system files

```text
/etc/swanctl/conf.d/s2s-manager-<tunnel>.conf
/usr/local/sbin/s2s-manager-vti-<tunnel>.sh
/etc/systemd/system/s2s-manager-vti-<tunnel>.service
/etc/strongswan.d/s2s-manager-route-based.conf
/etc/wireguard/wg0.conf
/etc/sysctl.d/99-s2s-manager-wireguard.conf
```

## Backup types

| Operation | Location | Purpose |
|---|---|---|
| Imported IPsec take-over | `/root/s2s-manager/backups/` | Preserve original system configuration |
| Portable tunnel backup | `/root/s2s-manager/exports/*.s2s-backup.tar.gz` | Restore manager definition, routes and PSK |
| Debian peer bundle | `/root/s2s-manager/exports/*.s2s-peer` | Create mirrored peer configuration |
| WireGuard migration/change | `/root/s2s-manager/wireguard/backups/` | Rollback/safety copy |
| Cron write | `/root/s2s-manager/cron/backups/` | Preserve complete affected cron source |
| Samba create/edit/take-over | `/root/s2s-manager/samba/backups/` | Preserve affected Samba sources and manager include |

Safety backups are retained until manually removed.

## Secrets

IPsec PSKs, WireGuard private keys, preshared keys, client exports, QR codes, peer bundles and portable backups are sensitive. Do not publish them or paste them into public issues. Restrictive file permissions reduce local exposure but do not protect a copied file.

## Recovery principles

1. Stop and preserve the current state before making additional changes.
2. Identify the exact operation and displayed backup path.
3. Prefer the manager's restore/rollback workflow where available.
4. Compare system files before manual replacement.
5. Keep a provider console available for network/firewall recovery.

The manager never automatically prunes safety backups.
