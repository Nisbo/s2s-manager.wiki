# IPsec - Debian and Debian

**English** | [[Deutsch|DE - IPsec Debian und Debian]]

## Overview

The manager can create one side and generate a mirrored peer bundle containing the matching endpoint/VTI values, remote networks and the same PSK. Treat the bundle as a password.

## Server A

The first screens are the same guided workflow shown in [[IPsec - UniFi and Debian]], but select **Debian / strongSwan** in step 2. The endpoint screen then requests the remote Debian IPv4 address or hostname, and the authentication ID is derived from the peer IPv4.

1. Select **[2] Add S2S tunnel**.
2. Choose **Debian / strongSwan**.
3. Enter both public IPv4 endpoints and a unique `/30` transfer network.
4. Add the networks that exist behind Server B.
5. Save and install the definition.
6. Select **[17] Create Debian peer bundle**.

The bundle is written below `/root/s2s-manager/exports/` with the suffix `.s2s-peer`.

## Transfer

Use **[18] Transfer Debian peer bundle via SCP** or another protected channel. Do not place the bundle in a public repository, ticket or chat because it contains the PSK.

## Server B

1. Run S2S Manager.
2. Select **[19] Import Debian peer bundle**.
3. Review the mirrored public endpoints, VTI addresses and networks.
4. Resolve any local overlap detected by validation.
5. Save and install the imported definition.

## Reconnection behavior

Managed Debian peers use `start_action = start`, `dpd_action = restart` and `keyingtries = 0`. This continues negotiation sequences after temporary provider/network outages. Permanent configuration errors still require correction.

## Validate both sides

![Connected tunnel diagnostics with simulated data](images/tunnel-diagnostics.png)

Run **[10] Tunnel diagnostics** on both servers. Check that the same IKE/CHILD SA is established, each VTI has the opposite usable `/30` address, table 220 contains the expected routes, and the remote VTI answers when permitted.

Use **[16] Tunnel backup / restore** for portable backups. They are stored as `/root/s2s-manager/exports/*.s2s-backup.tar.gz`.
