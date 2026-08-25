# Overview

Zabbix server is the central process of Zabbix software.

The functioning of a basic Zabbix server is broken into three distinct components: 
 - Zabbix server, 
 - Web frontend,
 - Database storage.

All of the configuration information for Zabbix is stored in the database, which both the server and the web frontend interact with.

***

# Process user

Zabbix server is designed to run as a non-root user. It will run as whatever non-root user it is started as.

If you will <ins>try to run it as 'root'</ins>, it will switch to a hardcoded 'zabbix' user, which must be present on your system. You can only run server as 'root' if you modify the `AllowRoot` parameter in the server configuration file accordingly.

If Zabbix server and agent are run on the same machine it is recommended to use a different user for running the server than for running the agent. Otherwise, if both are run as the same user, the agent can access the server configuration file and any Admin level user in Zabbix can quite easily retrieve, for example, the database password.

***

# Configuration file

The default path to the configuration file depends on the operating system and Zabbix installation method:
- **For installation from sources**: `/usr/local/etc/zabbix_server.conf`, or as set by compile-time variables `--sysconfdir` or `--prefix`.
- **For installation from packages**: `/etc/zabbix/zabbix_server.conf`.

Check the [configuration file options](https://www.zabbix.com/documentation/current/en/manual/appendix/config/zabbix_server) for details on configuration.

***

# History syncer transaction statistics

The history syncer process title displays detailed statistics about history syncer transactions:

```
205182 ?        S      0:00  zabbix_server: history syncer #2 [processed 0 values, 0+0 triggers in 0.000021 (0.000000,0.000000,0.000000,0.000000,0.000000) sec, idle 1 sec]
205183 ?        S      0:00  zabbix_server: history syncer #3 [processed 18 values, 7+0 triggers in 0.002612 (0.001108,0.000000,0.000000,0.001208,0.000014) sec, idle 1 sec]
205184 ?        S      0:00  zabbix_server: history syncer #4 [processed 0 values, 0+0 triggers in 0.000027 (0.000000,0.000000,0.000000,0.000000,0.000000) sec, idle 1 sec]
```

In "A+B triggers":

- A - triggers processed because of history values;
- B - triggers processed because of timers.

The timings, in `processed...in N (<timings>) sec`, are:

- Time spent writing item values into database;
- Time spent updating item data (state, errors, host inventory, etc);
- Time spent flushing trends to database;
- Time spent calculating triggers;
- Time spent processing events and actions.
