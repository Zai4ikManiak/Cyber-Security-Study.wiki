## What are Chains ?

As in {ip, ip6}\_tables, chains are containers that store the rules.

There are 2 types of chains:
- **Basic chains**:
Base chains are directly attached to Netfilter hooks, allowing them to process packets as they flow through the network stack.</br>
**Characteristics**:</br>
    - <ins>Processing</ins>: They evaluate packets directly and can accept or drop them based on defined rules.
    - <ins>Hooks</ins>: Must be linked to specific hooks such as input, output, or forward.
    - <ins>Priority</ins>: Each base chain has a priority that determines the order of processing among multiple chains at the same hook.
- **Regular chains**:
</br>Regular chains are not attached to any Netfilter hooks and do not process packets directly. Instead, they are called from base chains.</br>
**Characteristics**:</br>
    - <ins>Usage</ins>: Primarily used for organizing rules and can be invoked using jump or goto commands from base chains.
    - <ins>No Direct Processing</ins>: They do not see packets unless called by a base chain.

## Syntax

Command line syntax

```bash
# Shell mode
nft (add | create) chain [<family>] <table> <name> [ '{ type <type> hook <hook> [device <device>] priority <priority> \; [policy <policy> \;] }' ] [comment <comment>]
nft (delete | list | flush) chain [<family>] <table> <name>
nft rename chain [<family>] <table> <name> <newname>'

# Interactive mode
nft -i

add chain [<family>] <table_name> <chain_name> { type <type> hook <hook> [device <device>] priority <priority> ; [policy <policy> ;] [comment <comment> ;] }
```

### Base Chain Types

| Chain Types | Description | Supported Families | 
| :---: | :--- | :--- |
| `filter` | Used to filter packets. | `ip`</br>`ip6`</br>`inet` |
| `route` | Used to reroute packets if any relevant IP header field or the packet mark is modified.</br></br>If you are familiar with *iptables*, this chain type provides equivalent semantics to the *mangle* table but only for *output* hook (for other hooks use type *filter* instead).| `ip`</br>`ip6`</br>`inet` |
| `nat` | Used to perform Networking Address Translation (NAT).</br></br>Only the first packet of a given flow hits this chain; subsequent packets bypass it.</br>Therefore, never use this chain for filtering. | `ip`</br>`ip6`</br>`inet` |

### Base Chain Hooks

| Hooks | Description |
| :---: | :--- |
| `ingress` | Sees packets immediately after they are passed up from the NIC driver, before even prerouting.</br></br>An alternative to `tc` |
| `prerouting` | Sees all incoming packets, before any routing decision has been made.</br></br>Packets may be addressed to the local or remote systems. |
| `input` | Sees incoming that are addressed to and have now been routed to the local system and processes running there. |
| `forward` | Sees incoming packets that are not addressed to the local system. |
| `output` | Sees packets that originated from processes in the local machine. |
| `postrouting` | Sees all packets after routing, just before they leave the local system. |

### Base Chain Priority

Each nftables base chain is assigned a [priority](https://wiki.nftables.org/wiki-nftables/index.php/Netfilter_hooks#Priority_within_hook:~:text=Priority%20within%20hook) that defines its ordering among other base chains flowtables, and Netfilter internal operations at the same hook.

> [!NOTE]
> If a packet is accepted and there is another chain, bearing the same hook type and with a later priority, then the packet will subsequently traverse this other chain. Hence, an accept verdict - be it by way of a rule or the default chain policy - isn't necessarily final. However, the same is not true of packets that are subjected to a drop verdict. Instead, drops take immediate effect, with no further rules or chains being evaluated.

### Base Chain Policy

This is the default verdict that will be applied to packets reaching the end of the chain (i.e., no more rule to be evaluated against).

Currently there are 2 policies:
- **accept** verdict:</br>the packets will keep traversing the network stack (default).</br>
- **drop** verdict:</br>the packet is discarded if the packet reaches the end of the base chain.

> [!NOTE]
> If no policy is explicitly selected, the default policy **accept** will be used.

### Regular Chains

Regular Chains can be added using the below syntax:

```bash
nft add chain [family] <table_name> <chain_name> [comment <comment>]
```

The chain name is an arbitrary string, with arbitrary case.

> [!NOTE]
> No hook keyword is included when adding a regular chain. Because it is not attached to a Netfilter hook, by itself a regular chain does not see any traffic.
> 
> But one or more base chains can include rules that jump or goto this chain - following which, the regular chain processes packets in exctly the same way as the calling base chain.

There are several mechanism that allow moving between chains in Verdict Maps.

---
