# Firewall and Packet Paths

**English** | [[Deutsch|DE - Firewall und Paketpfade]]

## Provider firewall versus UFW

The provider firewall is outside the VPS. UFW is inside Debian. A port must pass every relevant layer; an UFW allow rule cannot override a provider-side block.

## UFW workflow

![UFW management start screen](images/ufw-menu.png)

Select **[22] UFW**. If missing, installation is offered with explicit warnings. The manager detects the current SSH server port and prepares its allow rule first, but intentionally leaves UFW disabled so all required rules can be reviewed.

Before enabling UFW:

1. Keep the provider console open.
2. Confirm the SSH port and current source are covered.
3. Add UDP 500/4500 for IPsec.
4. Add the WireGuard UDP port when used.
5. Add application INPUT or routed FORWARD rules.
6. Display the complete stored rules.
7. Use the guarded activation action.

Permanent rules remain until deleted. Temporary rules use a persistent systemd timer, are shown in yellow with their expiration, and survive reboot until expiry. Ordinary active-UFW rule changes take effect immediately; reload is normally unnecessary.

### Add an ALLOW rule

The same four-step form is used for permanent and temporary rules. A temporary rule adds the duration dialog before the final preview.

![UFW protocol and destination-port steps](images/ufw-add-1.png)

![UFW source and description steps](images/ufw-add-2.png)

![UFW final rule preview](images/ufw-preview.png)

The example permits only `192.0.2.0/24`, not the entire Internet. Always compare the displayed source, protocol and destination port before confirming.

## INPUT versus FORWARD

- `INPUT`: destination is a service listening on the Debian host.
- `FORWARD`: packet is routed through Debian to another network/container.
- Docker published ports normally DNAT first and traverse `FORWARD`, not `INPUT`.

An application published as `10.200.204.1:5341 -> 172.18.0.2:80` therefore needs analysis using the original VTI address/port; after DNAT the firewall sees the translated container destination.

## Access Check [23]

![Access Check section start](images/access-menu.png)

Choose a managed WireGuard client or a custom source CIDR and ingress interface. Then test configuration evidence for:

- complete IPv4 Internet access
- one routed host/network
- one local TCP/UDP service

The manager checks interface state, forwarding, route selection, WireGuard peer data, UFW policy, iptables rules, NAT and listeners where applicable. It makes no changes and cannot send traffic as the remote client.

![Successful simulated WireGuard Internet access check](images/access-result.png)

## IPTABLES diagnostics [24]

![IPTABLES read-only section menu](images/iptables-menu.png)

The read-only packet-filter menu shows backend, policies, counters, complete filter/NAT views, Docker chains, VPN-related rules and table 220. Packet-path analysis accepts source, ingress interface, original destination, protocol and port, then identifies exact DNAT and relevant rule candidates.

Rules are ordered and may include nftables compatibility chains. The tool presents evidence rather than claiming a guaranteed verdict for arbitrary complex rules.

### Analyze a Docker/DNAT packet path

Enter the address and port used by the client before translation. Select the interface on which the packet arrives.

![Packet-path input with simulated interface list](images/packet-path-input.png)

The result then shows the detected DNAT target and forwarding path:

![Read-only DNAT and forwarding result](images/packet-path-result.png)

## Useful external checks

From the real originating client, use the protocol appropriate to the service:

```bash
ping -c 3 10.200.204.2
curl --max-time 5 -I http://10.200.204.1:5341
nc -vz 10.200.204.1 22
```

UDP reachability is harder to prove with a generic probe; prefer application logs and packet counters.
