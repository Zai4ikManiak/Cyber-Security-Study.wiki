# nftables Families

## What is a family?

In nftables, a family defines the type of network traffic that a table is responsible for processing. It determines which network protocols and packet types can be handled by the rules within that table.

Unlike the legacy iptables framework, which uses separate utilities for different protocol families, nftables provides a unified command-line interface (`nft`) for managing all supported families.

## Available families

| Family | Traffic handled | Legacy equivalent | Description |
|---|---|---|---|
| `ip` | IPv4 | `iptables` | Processes IPv4 packets. |
| `ip6` | IPv6 | `ip6tables` | Processes IPv6 packets. |
| `inet` | IPv4 and IPv6 | None | Allows both IP versions to be handled within the same table, reducing duplicated firewall rules. Protocol-specific matching is also supported. |
| `arp` | IPv4 ARP | `arptables` | Handles ARP packets used to resolve IPv4 addresses into link-layer addresses. |
| `bridge` | Ethernet frames | `ebtables` | Handles traffic traversing Linux bridge devices, independently of the Layer 3 protocol carried by the frames. Supports connection tracking integration on Linux kernel 5.3 and newer. |
| `netdev` | Interface-level traffic | None | Provides filtering at individual network interfaces, independently of specific Layer 2 or Layer 3 protocols. |

***
### Additional information

**inet family**

The `inet` family supports protocol-specific matching when rules need to distinguish between IPv4 and IPv6 traffic. The `meta l4proto` expression identifies transport-layer protocols independently of the underlying IP version, including when IPv6 extension headers are present.

> [!NOTE]
>  Feature availability may depend on the Linux kernel and nftables userspace versions.
