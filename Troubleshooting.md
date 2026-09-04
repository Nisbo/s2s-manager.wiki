# Troubleshooting

**English** | [[Deutsch|DE - Fehlerbehebung]]

## Start with evidence

Record the selected tunnel/client, manager version, service state and exact error. Use the relevant built-in diagnostics before changing configuration.

## IPsec definition exists but is not connected

- `DEFINED` means saved but not installed: use **[7]**.
- Verify strongSwan is active.
- Check UDP 500/4500 at provider and UFW layers.
- Compare endpoint and authentication ID.
- Use **[9] Reconnect** and **[10] Diagnostics**.

## VTI exists but no IKE/CHILD SA

The interface service and cryptographic session are separate. A present VTI proves only interface preparation. Inspect `swanctl --list-sas` and recent strongSwan logs. Debian peers retry indefinitely after temporary outages; permanent proposal/PSK/ID errors require correction.

## Tunnel connected but a LAN is unreachable

- Confirm the destination CIDR is configured on the correct tunnel.
- Use the all-networks overview from **[1]**.
- Verify table 220 points the CIDR to the correct VTI.
- Check forwarding and UFW route rules.
- Check the return route on the remote gateway.
- Test the remote VTI before testing a LAN host.

## Docker service became unreachable

Check that table 220 has no catch-all default. A container address should resolve through its local bridge:

```bash
ip route show table 220
ip route get 172.18.0.2
```

Use **[24] IPTABLES / Packet Filter** to inspect DNAT and FORWARD candidates.

## WireGuard handshake is missing

- Generate traffic from the client.
- Confirm endpoint and UDP listen port.
- Check provider firewall and UFW.
- Confirm the peer public key and assigned `/32`.
- A `Never` handshake immediately after restart may be normal until the client sends.

## WireGuard connects but Internet fails

Check IPv4 forwarding, the default egress route, MASQUERADE for the VPN `/24`, and FORWARD rules. Use **[23] Access Check** with the actual client and Internet destination.

## UFW activation risk

Do not enable UFW outside the guarded manager workflow while connected only through SSH. If locked out, use the provider console and disable UFW. Provider firewall blocks must be fixed at the provider.

## Cron job did not run

- Confirm `cron.service` is active and enabled.
- Confirm the job is `ENABLED`.
- Check the execution user exists.
- Use absolute command paths when environment differences matter.
- Review `journalctl -u cron`.
- Redirect output to a known log file.
- Run the command through the manager to inspect its immediate exit code.

## Collect commands

```bash
systemctl is-active strongswan
swanctl --list-sas
ip -br address
ip rule show
ip route show table 220
systemctl is-active wg-quick@wg0
wg show
ufw status numbered
journalctl -u strongswan -n 100 --no-pager
journalctl -u cron -n 100 --no-pager
```

Remove secrets before sharing output.
