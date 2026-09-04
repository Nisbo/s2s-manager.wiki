# IPsec - UniFi and Debian

**English** | [[Deutsch|DE - IPsec UniFi und Debian]]

## Information to collect

- Debian public IPv4
- UniFi public IPv4, DDNS hostname or dynamic endpoint mode
- Unique `/30` transfer network
- LAN/VLAN networks behind UniFi that Debian must reach
- Networks behind Debian that UniFi must reach
- Authentication ID and pre-shared key
- UDP 500/4500 reachability at both firewalls

## Create the Debian definition

The following screenshots show one complete example using documentation-only addresses.

### 1. Start the wizard and name the tunnel

![Add S2S tunnel, introduction and display name](images/ipsec-add-start.png)

### 2. Select the peer type and endpoint mode

![Select UniFi and its endpoint mode](images/ipsec-add-peer.png)

Dynamic/unknown is appropriate when UniFi initiates from a changing public address. Static IPv4 or DDNS creates a peer-specific VTI and is needed for some multi-tunnel arrangements.

### 3. Confirm the Debian endpoint and transfer network

![Confirm local endpoint and choose the private transfer network](images/ipsec-add-network.png)

### 4. Enter the authentication ID, remote networks and PSK

![Authentication ID, remote networks and PSK selection](images/ipsec-add-routes.png)

The generated PSK is deliberately never shown in a screenshot. Copy it only through the manager's intended configuration output.

### 5. Review, save and optionally install

![Final S2S tunnel configuration preview](images/ipsec-add-summary.png)

Only confirm the final preview when endpoint, `/30`, interface allocation and every remote CIDR are correct.

### Condensed checklist

1. Select **[2] Add S2S tunnel**.
2. Choose **UniFi Gateway** as peer type.
3. Enter a descriptive display name and review the generated internal name.
4. Confirm the detected Debian public IPv4.
5. Select static, DDNS or dynamic/unknown mode for the UniFi endpoint.
6. Enter a unique `/30` transfer network.
7. Add every remote UniFi LAN/VLAN as a CIDR network.
8. Enter or generate the PSK and review the final preview.
9. Save the definition, then install it with **[7]**.

## Configure UniFi

Open **[5] Show UniFi configuration** for the selected tunnel. Transfer the displayed values exactly into UniFi: IKE version, encryption/integrity, DH/PFS groups, lifetimes, authentication ID, PSK, route-based interface addresses and remote networks.

Do not substitute the public endpoint for the authentication ID unless the generated reference explicitly shows the same value.

## Routes and firewall

The Debian VTI service creates the VTI interface and explicit table-220 routes. Provider/UFW firewalls need UDP 500 and UDP 4500. ESP may be relevant when NAT-T is not used. Application ports across the tunnel require their own INPUT or FORWARD rules.

## Validate

![Connected tunnel diagnostics with simulated data](images/tunnel-diagnostics.png)

Use **[10] Tunnel diagnostics** and check:

- strongSwan active
- VTI service active
- VTI present with the expected `/30`
- transfer/remote routes point to the selected VTI
- IKE and CHILD SA installed
- remote VTI address responds when ICMP is allowed

If the UniFi tunnel is disconnected after a provider outage, reconnect from the initiating UniFi side or use the available manager reconnect/diagnostic information. Continue with [[Troubleshooting]].
