# Getting Started

**English** | [[Deutsch|DE - Erste Schritte]]

## Requirements

- Debian 13
- A root shell
- Internet access when Debian packages must be installed
- A public IPv4 address or a suitable routed/NAT setup
- UDP 500 and 4500 reachable for IPsec
- The selected WireGuard UDP port reachable when WireGuard is used
- Provider firewall rules configured independently from UFW

Keep the provider's browser/serial console available before changing remote networking or enabling a firewall.

## Run the current version directly

```bash
bash <(curl -fsSL "https://raw.githubusercontent.com/Nisbo/s2s-manager/main/s2s-manager.sh?nocache=$(date +%s)")
```

This downloads the current script on every run and does not retain a local script file.

## Keep a local copy

```bash
curl -fsSL "https://raw.githubusercontent.com/Nisbo/s2s-manager/main/s2s-manager.sh?nocache=$(date +%s)" -o s2s-manager.sh
chmod +x s2s-manager.sh
./s2s-manager.sh
```

To update the local copy, repeat the same three commands from its directory. Manager state under `/root/s2s-manager/` and installed system files are preserved.

## First start

The complete main menu opens immediately; starting the manager does not install or require strongSwan. Cron, UFW, IPTABLES, WireGuard, Samba and system information can be used independently. When a live IPsec operation needs strongSwan, the manager opens a dedicated setup screen that can display the detailed pre-flight result or offer explicitly confirmed installation/repair. Returning to the main menu changes nothing. UFW, WireGuard, `qrencode`, cron and Samba dependencies remain confined to their respective workflows and are also installed only after confirmation.

The main screen shows the hostname, primary IPv4, interface addresses, configured tunnels and all feature menus. Viewing inventories does not install a tunnel or enable a firewall.

![S2S Manager main screen with simulated server and tunnel data](images/main-menu.png)

The menu is grouped by purpose. The colored headings are navigation aids; selecting an entry still requires its displayed number. The tunnel table combines saved manager state with the current connection state.

## Recommended first workflow

1. Open **[20] Show system status** and verify the detected server.
2. Decide whether the peer is UniFi or another Debian server.
3. Read [[Architecture and Concepts]], especially transfer networks and table 220.
4. Create the tunnel with **[2] Add S2S tunnel**.
5. Review the complete preview before saving.
6. Install the Debian side with **[7]**.
7. Configure/import the peer side.
8. Use **[10] Tunnel diagnostics** on both ends.
9. Configure UFW/provider rules only after identifying every required port.

## Updating safely

The script version is shown in the banner. Running a new script version does not automatically delete definitions, secrets, routes or backups. Feature migrations are explicit and display their own preview and rollback information.

Next: [[Architecture and Concepts]] or one of the two IPsec walkthroughs.
