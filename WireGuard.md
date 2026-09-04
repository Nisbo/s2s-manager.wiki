# WireGuard

**English** | [[Deutsch|DE - WireGuard]]

## Section start

![WireGuard section menu](images/wireguard-menu.png)

## New server

Select **[21] WireGuard** and create a server. The wizard asks for the private `/24` VPN network, server address, UDP listen port, public endpoint, client DNS and Internet egress interface. It enables IPv4 forwarding, generates a protected server key and configures full-tunnel NAT.

![WireGuard server inputs and final plan](images/wireguard-setup.png)

Review the plan before confirming. The endpoint may be a plain IPv4 address or hostname; it is not an HTTP/HTTPS URL.

Manager-created clients receive individual `/32` addresses inside the server `/24`. For example, server `10.250.0.1/24` and client `10.250.0.5/32` are correct together.

## Existing server

The manager discovers `/etc/wireguard/*.conf`. Import is read-only and records what can safely be reconstructed. Take-over is separate and creates a backup under `/root/s2s-manager/wireguard/backups/`. If the generated managed configuration fails to start, the manager attempts rollback.

Existing peer public keys, PSKs and addresses can be preserved. A remote client's private key is normally not stored on the server, so a complete client configuration/QR code cannot be regenerated for such an imported peer.

## Client management

For managed servers you can:

- add a client without restarting `wg0`
- display or export its `.conf`
- display a QR code after optional `qrencode` installation
- rename the display name without changing keys/address
- remove a peer from live and saved configuration

![Managed WireGuard client overview and actions](images/wireguard-clients.png)

Generated client files are under `/root/s2s-manager/wireguard/exports/`. They contain private keys and must be protected.

## Full-tunnel behavior

Manager-generated clients use:

```ini
AllowedIPs = 0.0.0.0/0
```

This sends IPv4 Internet traffic through the server. It does not automatically authorize every IPsec LAN. Routing and firewall permission are separate decisions.

## Change the VPN network

The managed `/24` can be changed while preserving server/client keys and client host numbers. A client ending in `.5` remains `.5` in the new network. Existing devices stop connecting until their local configuration is updated or reimported. A safety backup is created under `/root/s2s-manager/wireguard/backups/`.

## Diagnostics

Check service state, interface address, listen port, endpoint, forwarding, table-220 route, handshakes and counters. `Handshake: Never` after restart can simply mean the client has not sent traffic yet.


## Reset

The reset workflow removes manager-owned WireGuard server/client state after confirmation while leaving Debian packages and IPsec tunnels intact. Review UFW rules separately.
