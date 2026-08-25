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
%%{init: { "theme": "base", "themeVariables": { "primaryColor": "#ff000000", "primaryTextColor": "#000000" } }}%%

flowchart LR
    Monitor@{ shape: odd, label: "Monitoring Server" }

    Zabbix_ser@{ shape: processes, label: "- zabbix-server\n- zabbix-agent2.service" }
    Zabbix_Server@{ shape: doc, label: "Zabbix Server"}

    Wazuh_ser@{ shape: processes, label: "- Wazuh Server
    - Wazuh Manager" }

    Ansible_ser@{ shape: processes, label: "- Ansible Server"}

    Monitor --> Zabbix_ser --> Zabbix_Server
    Monitor --> Wazuh_ser
    Monitor --> Ansible_ser

```

***
