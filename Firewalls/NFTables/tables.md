## What is a table?

Tables are the top-level containers within an nftables ruleset

Each table belongs to exactly one family. So your ruleset requires at least one table for each family you want to filter.

## Basic Syntax:

```Syntax
nft list tables [<family>]
nft [-n] [-a] list table [<family>] <name>
nft (add | delete | flush) table [<family>] <name>

# [-n] -> shows the addresses and other information that use names in numeric format.
# [-a] -> used to display each rule's handle (i.e., a numeric identifier).
```
