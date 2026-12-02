## What are Chains ?

Chains are containers that hold rules within an nftables table. They determine how rules are organized and processed.

There are two types of chains:

* **Base chains**: Connected to the Netfilter packet-processing infrastructure. They define the chain type, priority, and optional default policy.
* **Regular chains**: Used to organize rules into reusable logical sections. They are invoked from other chains using jump or goto statements.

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

### Base chain parameters

| Parameter | Description |
|---|---|
| `type` | Defines the purpose of the chain. |
| `hook` | Connects the chain to a Netfilter processing point. |
| `device` | Specifies the network interface associated with the chain, where required. |
| `priority` | Determines the execution order relative to other base chains and Netfilter operations. |
| `policy` | Defines the default verdict for packets reaching the end of the chain. |
| `comment` | Adds a descriptive comment to the chain. |

## Base Chain Types

The chain type determines the purpose and processing behavior of a base chain.

| Type | Description |
|---|---|
| `filter` | General-purpose packet filtering. |
| `route` | Used for locally generated packets when changes to relevant packet fields require route re-evaluation. |
| `nat` | Performs Network Address Translation (NAT) using connection tracking. |

**Note:** The availability of chain types depends on the nftables family and supported kernel functionality.

NAT chains process the first packet of a connection to establish the NAT mapping. Subsequent packets use the established connection-tracking information. NAT chains should not be used for general packet filtering.

## Base Chain Priority

Priority determines the execution order of base chains and their position relative to other Netfilter operations.

- Lower numerical values are processed first.
- Higher numerical values are processed later.
- Multiple base chains can share the same priority, although their relative execution order is not guaranteed.

An `accept` verdict does not necessarily terminate packet processing. Another base chain may still process and drop the packet.

A `drop` verdict immediately terminates packet processing for that packet.

## Base Chain Policy

The policy defines the default verdict applied when a packet reaches the end of a base chain without matching a rule that produces another verdict.

| Policy | Description |
|---|---|
| `accept` | Allows the packet to continue through the network stack. |
| `drop` | Discards the packet. |

If no policy is explicitly specified, `accept` is used by default.

## Regular Chains

Regular chains are not connected directly to Netfilter processing points. They are invoked from other chains and help organize rules into reusable logical sections.

Two statements can be used to transfer packet processing to another chain:

| Statement | Description |
|---|---|
| `jump` | Transfers processing to the specified chain. When that chain finishes, processing returns to the rule following the `jump` statement. |
| `goto` | Transfers processing to the specified chain without returning to the next rule in the calling chain when the target chain finishes. |
