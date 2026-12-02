# What is `nftables` ?

NFTables is an open source, kernel packet classification framework, that came in replacement for legacy x\_tables infrastructure, presenting a more elegant way of filtering the network traffic.

Some key features why nftables could replace the default x\_tables formats:

- **Tables and chains are fully configurable**, meaning no default pre-defined tables or chains are presented.
- **A single nftables rule can take multiple actions**, making the filtering more precise. However, do note that a verdict statment by its nature ends the rule.
- **No built-in counter per chain and rule**, by defualt. It is optional.
- **Simplified dual stack IPv4/IPv6 administration**, making posible to write one rule for both stacks, and avoid duplication and inconsistencies.
- **Faster packet classification** through enganced generic set and map infrastructure.

