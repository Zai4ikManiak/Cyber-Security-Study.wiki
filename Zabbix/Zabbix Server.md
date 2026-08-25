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


