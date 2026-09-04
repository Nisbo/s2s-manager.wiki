# Server Status

**English** | [[Deutsch|DE - Serverstatus]]

## Main-screen identity

The main screen shows hostname, primary public IPv4 and non-loopback global IPv4 addresses per interface. This makes it easier to confirm which VPS is being managed before changing a tunnel.

## Detailed status [20]

The read-only system view reports:

- DMI vendor and virtual hardware model
- detected virtualization and hypervisor signature
- operating system, kernel and architecture
- CPU model and online virtual CPUs
- DMI-assigned and Linux-usable memory
- used/available RAM and swap
- root filesystem size and usage
- uptime and load averages
- embedded S2S pre-flight state

![Server and virtual-machine status with simulated VPS data](images/server-status.png)

Linux usable memory is usually lower than the advertised VPS amount because firmware/kernel/reserved regions are excluded. For example, a booked 4 GiB VPS showing approximately 3.8 GiB is normal.

The guest can often identify KVM or QEMU but usually cannot prove whether the hidden host is controlled by Proxmox, OpenStack, VMware tooling or another platform. The manager reports this limitation instead of guessing.
