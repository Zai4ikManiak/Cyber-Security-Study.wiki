# Network Topology For Monitoring Local Servers/VMs

![Netwokr Topology](assets/Monitoring\Monitoring%20Topology.png)

***

The above topology is a base conecpt that splits the traffic between 3 main components:
* **Internet**
    No filtering is applied to clean traffic.
* **IDS**
    The traffic from VMs are duplicated to the IDS server.
* **Blackhole**
    The traffic is forwarded to the Blackhole VM and cannot leave it.
