Welcome to the Cyber-Security-Study wiki!

# Practical Wiki Pages

```mermaid
---
config:
    htmlLables: false
---
flowchart LR

    %% Nodes

    Monitor@{ shape: odd, label: "Monitoring Server" }

    Zabbix_docs@{ shape: docs, label: "<a href='https://github.com/Zai4ikManiak/Cyber-Security-Study/wiki#zabbix'>Zabbix Docs</a>
    <a href='https://github.com/Zai4ikManiak/Cyber-Security-Study/wiki#zabbix-server-docs'>Zabbix Server Docs</a>"}
    Zabbix_ser@{ shape: processes, label: "- zabbix-server\n- zabbix-agent2.service" }

    Wazuh_docs@{ shape: docs, label: "Wazuh Server Docs."}

    Ansible_docs@{ shape: docs, label: "- Ansible Server Docs"}

    %% Graph

    Zabbix_docs e1@--x Zabbix_ser e2@--> Monitor
    Wazuh_docs e1@--x Monitor
    Ansible_docs e1@--x Monitor

    %% Animations

    e1@{ curve: stepBefore }
    e2@{ curve: linear, animate: true}
```

***

# Theoretical Wiki Pages

## Google Cybersecurity

- [Cybersecurity Terminology](https://github.com/Zai4ikManiak/Cyber-Security-Study/wiki/Cybersecurity-Terminology)
- [Transferable and Technical cybersecurity Skills](https://github.com/Zai4ikManiak/Cyber-Security-Study/wiki/Transferable-and-technical-cybersecurity-skills)

## Zabbix

### Zabbix Docs
- [Definitions](https://github.com/Zai4ikManiak/Cyber-Security-Study/wiki/Zabbix-Definitions)

### Zabbix Server Docs
- [Zabbix Server](https://github.com/Zai4ikManiak/Cyber-Security-Study/wiki/Zabbix-Server#overview)
- [Zabbix HA](https://github.com/Zai4ikManiak/Cyber-Security-Study/wiki/Zabbix-HA)
