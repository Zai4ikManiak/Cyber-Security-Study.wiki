# What is `nftables` ?

NFTables is an open-source packet filtering and classification framework within the Linux kernel's Netfilter subsystem. 
It was introduced as a replacement for the legacy Netfilter frameworks, providing a unified and more flexible approach to network traffic filtering.

Some key features that make nftables a replacement for legacy Netfilter tools:

- **Unified framework:** Replaces the separate `iptables`, `ip6tables`, `arptables`, and `ebtables` rule-management interfaces.
- **Flexible configuration:** Tables and chains are fully configurable, without predefined tables or chains.
- **Multiple actions:** A single rule can contain multiple expressions and statements. A terminating verdict ends rule evaluation.
- **Optional counters:** Counters are not enabled by default for every rule and can be configured when needed.
- **Dual-stack support:** The `inet` family allows IPv4 and IPv6 traffic to be managed within the same table and ruleset.
- **Improved sets and maps:** Native set and map infrastructure allows efficient matching against collections of addresses, ports, and other values.
