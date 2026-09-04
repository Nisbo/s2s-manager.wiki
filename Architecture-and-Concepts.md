# Architecture and Concepts

**English** | [[Deutsch|DE - Architektur und Konzepte]]

## Saved state versus installed state

S2S Manager separates its saved definitions from active Debian configuration:

- `DEFINED`: stored by the manager but not installed
- `MANAGED`: installed and owned by the manager
- `IMPORTED`: discovered from existing system configuration but not yet taken over

Import is intentionally read-only. Take-over is a separate confirmed operation with a backup.

## Route-based IPsec

Each IPsec connection uses a Linux VTI such as `ipsec0`. The IKE/ESP security association protects packets, while the VTI provides an interface that normal Linux routes and firewall rules can reference.

Each tunnel receives a unique `/30` transfer network. A `/30` contains four addresses: network, two usable VTI addresses and broadcast. For example:

```text
10.200.204.0/30  network
10.200.204.1     Debian VTI side
10.200.204.2     peer VTI side
10.200.204.3     broadcast
```

Do not reuse or overlap transfer networks.

## Routing table 220

VPN transfer networks and explicitly configured remote networks are placed in table 220. The manager deliberately does not keep a default route there. A catch-all default can incorrectly divert Docker, Podman or VM bridge networks through the public gateway instead of their local bridge.

Typical healthy contents look like:

```text
10.200.204.0/30 dev ipsec0 scope link
192.168.178.0/23 dev ipsec0 scope link
```

Unrelated destinations then fall through to the normal main routing table.

## Authentication and endpoints

The public endpoint answers the question “where is the peer?” The authentication ID answers “who is the peer?” They may differ, especially with dynamic UniFi endpoints. Debian-to-Debian tunnels normally use fixed peer addresses and persistent initiation/retry settings. Dynamic UniFi mode lets the UniFi side initiate toward Debian.

## Firewall layers

Several independent layers may affect the same connection:

1. Provider/cloud firewall
2. Local UFW INPUT/FORWARD rules
3. iptables/nftables chains
4. Docker DNAT and forwarding chains
5. Kernel routes and policy-routing rules
6. Application listener and application authentication

Opening one layer does not automatically open another. Use [[Firewall and Packet Paths]] to inspect the server-side evidence.

## Read-only does not mean end-to-end

The manager can inspect configuration, routes, listeners, rules and counters. It cannot generate a packet as a remote laptop, UniFi gateway or remote LAN host. A successful read-only check is strong server-side evidence; the final proof is a real test from the originating device.
