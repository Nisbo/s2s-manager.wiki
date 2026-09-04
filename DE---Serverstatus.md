# Serverstatus

[[English|Server Status]] | **Deutsch**

Die Hauptseite zeigt Hostname, primäre öffentliche IPv4 und alle globalen Nicht-Loopback-IPv4-Adressen je Interface. Dadurch lässt sich vor Änderungen prüfen, welcher VPS bearbeitet wird.

## Detailansicht [20]

Die schreibgeschützte Ansicht zeigt DMI-Anbieter und Hardwaremodell, Virtualisierung/Hypervisor-Signatur, Betriebssystem, Kernel, Architektur, CPU-Modell, vCPUs, zugewiesenen und nutzbaren RAM, Swap, Root-Dateisystem, Uptime, Load Average und den eingebetteten S2S-Pre-Flight-Zustand.

![Server-/VM-Status mit simulierten Daten](images/server-status.png)

Der unter Linux nutzbare RAM ist wegen Firmware-, Kernel- und reservierter Bereiche meist kleiner als die gebuchte Menge; etwa 3,8 GiB bei gebuchten 4 GiB sind normal.

Ein Gast erkennt häufig KVM oder QEMU, kann aber normalerweise nicht beweisen, ob der verborgene Host durch Proxmox, OpenStack, VMware-Werkzeuge oder eine andere Plattform verwaltet wird. Der Manager kennzeichnet diese Grenze, statt zu raten.
