# Tunnel Operations

**English** | [[Deutsch|DE - Tunnelverwaltung]]

## Configuration

- **[1] Show tunnel configuration** displays saved values and live state. Option `A` provides a combined network/route overview.
- **[2] Add S2S tunnel** validates and stores a new definition.
- **[3]/[4]** add or remove explicit remote networks.
- **[5]** renders the matching UniFi reference.
- **[6]** changes only the human-facing display name.

## Runtime operations

- **[7] Install tunnel on Debian** creates strongSwan, VTI script and systemd configuration from a definition.
- **[8] Re-apply tunnel configuration** regenerates manager-owned system files from saved state. It is the repair/update path; it does not perform blanket migration on startup.
- **[9] Reconnect tunnel** reloads/initiates the selected connection.
- **[10] Tunnel diagnostics** inspects service, interface, routes, SA state, connectivity and logs.

These live IPsec operations check the IPsec environment only when selected. If strongSwan or its route-based preparation is missing, the manager offers a detailed pre-flight view and an explicitly confirmed setup. This does not block the non-IPsec sections of the main menu.

![Connected tunnel diagnostics with simulated data](images/tunnel-diagnostics.png)

## Removal

- **[11] Uninstall** removes active Debian integration while retaining definition and PSK.
- **[12] Delete completely** removes manager state after explicit confirmation.

Uninstall is useful when rebuilding from the saved definition. Complete deletion should only be used when the definition and stored secret are no longer needed.

## Import and take-over

**[13] Discover / import** parses existing strongSwan/VTI configuration without taking ownership. **[14] Take over imported tunnel** creates a timestamped backup under `/root/s2s-manager/backups/` before manager-owned files replace the imported arrangement. **[15]** lists these backups.

## Transfer and restore

**[16]** creates/restores portable tunnel archives under `/root/s2s-manager/exports/`. **[17]–[19]** create, transfer and import Debian peer bundles. Both archive types may contain a PSK and use mode 600.
