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

    Zabbix@{ shape: processes, label: "- Zabbix Server" }

    Wazuh@{ shape: processes, label: "- Wazuh Server
    - Wazuh Manager" }

    Ansible@{ shape: processes, label: "- Ansible Server"}

    Monitor --> Zabbix
    Monitor --> Wazuh
    Monitor --> Ansible

```

***
