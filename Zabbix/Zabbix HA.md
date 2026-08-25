
# Overview

High availability (HA) is typically required in critical infrastructures that can afford virtually no downtime. So for any service that may fail there must be a failover option in place to take over should the current service fail.

Zabbix offers a native high-availability solution that is easy to set up and does not require any previous HA expertise. Native Zabbix HA may be useful for an extra layer of protection against software/hardware failures of Zabbix server or to have less downtime due to maintenance.

In the Zabbix high availability mode multiple Zabbix servers are run as nodes in a cluster. While one Zabbix server in the cluster is active, others are on standby, ready to take over if necessary.

Switching to Zabbix HA is non-committal. You may switch back to standalone operation at any point.

***

# Enabling high availability

Two parameters are required in the server configuration to start a Zabbix server as cluster node:
- `HANodeName` parameter must be specified for each Zabbix server that will be an HA cluster node.
- `NodeAddress` parameter must be specified for each node.

>[!NOTE]
> The `HANodeName` is a unique node identifier (e.g., zabbix-node-01) that the server will be referred to in agent and proxy configurations. If you do not specify HANodeName, then the server will be started in standalone mode.

>[!NOTE]
> The `NodeAddress` parameter (`address:port`) will be used by Zabbix frontend to connect to the active server node. NodeAddress must match the IP or FQDN name of the respective Zabbix server.

Restart all Zabbix servers after making changes to the configuration files. They will now be started as cluster nodes. The new status of the servers can be seen by running:

```
zabbix_server -R ha_status
```
