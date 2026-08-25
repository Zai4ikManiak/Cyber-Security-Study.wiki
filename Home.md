Welcome to the Cyber-Security-Study wiki!

# Theory Wiki Pages

## Security+

- [Cybersecurity Objectives](https://github.com/Zai4ikManiak/Cyber-Security-Study/wiki/Cybersecurity-Objectives)
- [Data Breach Risks](https://github.com/Zai4ikManiak/Cyber-Security-Study/wiki/Data-Breach-Risks#financial-risk)
- [Implementing Security Controls](https://github.com/Zai4ikManiak/Cyber-Security-Study/wiki/Implementing-Security-Controls)
- [Data Protection](https://github.com/Zai4ikManiak/Cyber-Security-Study/wiki/Data-Protection)
- [Exploring Cybersecurity Threats](https://github.com/Zai4ikManiak/Cyber-Security-Study/wiki/Exploring-Cybersecurity-Threats)
- [Threat Data and Intelligence](https://github.com/Zai4ikManiak/Cyber-Security-Study/wiki/Threat-Data-and-Intelligence)
- [Malware](https://github.com/Zai4ikManiak/Cyber-Security-Study/wiki/Malicious-Code)

## Wazuh

- [Wazuh](https://github.com/Zai4ikManiak/Cyber-Security-Study/wiki/Wazuh-Infrastructure)

## Zabbix

- [Definitions](https://github.com/Zai4ikManiak/Cyber-Security-Study/wiki/Definitions)

***
# Practical Wiki Pages

```mermaid
---
config:
    htmlLables: false
---
flowchart LR
    Monitor@{ shape: odd, label: "Monitoring Server" }

    Zabbix_docs@{ shape: docs, label: "Zabbix Server Docs."}
    Zabbix_ser@{ shape: processes, label: "- zabbix-server\n- zabbix-agent2.service" }

    Wazuh_docs@{ shape: docs, label: "Wazuh Server Docs."}

    Ansible_docs@{ shape: docs, label: "- Ansible Server Docs"}

    Zabbix_docs e1@--x Zabbix_ser e2@--> Monitor
    Wazuh_docs e1@--x Monitor
    Ansible_docs e1@--x Monitor

    e1@{ curve: stepBefore }
    e2@{ curve: stepBefore, animate: true}

```

***
