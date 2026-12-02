## What is a table?

Tables are the top-level containers within an nftables ruleset. They provide a way to organize and manage chains, sets, maps, flowtables, and other stateful objects.

Each table belongs to exactly one address family, which determines the type of network traffic it can process. Multiple tables can exist within the same family, each serving a different organizational purpose.

## Basic Syntax:

```Syntax
nft list tables [<family>]
nft [-n] [-a] list table [<family>] <name>
nft (add | delete | flush) table [<family>] <name>

# [-n] -> shows the addresses and other information that use names in numeric format.
# [-a] -> used to display each rule's handle (i.e., a numeric identifier).
```
