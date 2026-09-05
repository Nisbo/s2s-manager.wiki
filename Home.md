# S2S Manager Wiki

**English** | [[Deutsch|DE - Startseite]]

Welcome to the complete documentation for **S2S Manager**, an interactive Bash manager for route-based IKEv2/IPsec tunnels, WireGuard remote access, UFW, packet-path diagnostics, cron jobs and Samba shares on Debian 13.

![Simulated S2S Manager main menu](images/main-menu.png)

> The terminal screenshots use simulated documentation data. Their layout, colors, labels and dialog order follow the real version shown in the image. No production addresses, names, keys or PSKs are included.

## Start here

- **New installation:** [[Getting Started]]
- **Understand the design first:** [[Architecture and Concepts]]
- **Connect UniFi and Debian:** [[IPsec - UniFi and Debian]]
- **Connect two Debian servers:** [[IPsec - Debian and Debian]]
- **Configure remote clients:** [[WireGuard]]
- **Manage or diagnose firewall paths:** [[Firewall and Packet Paths]]
- **Manage scheduled tasks:** [[Cron Management]]
- **Manage Samba shares and users:** [[Samba and File Shares]]
- **Recover or inspect files:** [[Backups, Files and Security]]
- **Something is not working:** [[Troubleshooting]]
- **Single-page offline-style reference:** [[Complete Manual]]

## Current scope

The manager handles the complete IPsec tunnel lifecycle, imports existing strongSwan/VTI, WireGuard and Samba configurations before take-over, creates safety backups, and exposes read-only diagnostics for routing and packet filtering. UFW, cron and Samba have separate guarded management workflows. The complete menu also works without IPsec: strongSwan preparation is offered only when an operation actually needs it. Provider firewalls and remote client tests remain outside the server and must be handled independently.

## Safety first

The script runs as root. Read every preview, keep an independent provider console available while changing firewall or routing settings, and protect every exported bundle or client configuration as a secret.

The source code, compact project overview and current run command are available in the [main repository](https://github.com/Nisbo/s2s-manager).
