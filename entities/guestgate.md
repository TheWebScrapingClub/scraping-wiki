---
name: guestgate
type: entity
category: tool
first_seen: 2026-12-01
last_updated: 2026-12-01
sources:
  - threatexpert-GuestGate.md
---

# GuestGate

## What it is

GuestGate is a transparent proxy gateway designed for VMware Workstation and Fusion virtual machines. It routes all VM traffic through a specified upstream proxy, preventing direct internet access. It offers features such as traffic recording and TLS decryption.

## How it works

GuestGate operates by first isolating the virtual machine's network, typically by setting it to a Host-Only or isolated network mode. This removes the VM's ability to directly access the internet. It then acts as a bridge, reading and writing data packets on the virtual network the VM's adapter is connected to. Using tun2socks, it transparently forwards outgoing traffic to a designated upstream proxy.

This architecture ensures that GuestGate is the sole pathway for the VM's internet access. If the proxy service stops, the application exits, or the upstream node fails, the VM will be completely disconnected from the network.

## TWSC experience

Not yet tested by TWSC.

## Known limitations

GuestGate does not continuously monitor or disconnect VMs if their network settings are manually changed to NAT or bridged mode after the gateway is running. If a VM's network adapter is manually reconfigured to NAT or bridged mode, or if a new network adapter is added, the VM might gain direct internet access, and GuestGate will not automatically detect or prevent this.

## Related

*   [3rd-party-proxy](../entities/3rd-party-proxy.md)
*   [mitmproxy](../entities/mitmproxy.md)
*   [proxy-server](../entities/proxy-server.md)


## Sources

- [https://github.com/threatexpert/GuestGate](https://github.com/threatexpert/GuestGate)
