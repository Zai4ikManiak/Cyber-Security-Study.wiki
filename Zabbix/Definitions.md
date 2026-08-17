
| Definitions | Descriptions |
| :---: | :--- |
| `host` | Any physical or virtual device, application, or any other logically-related collection of monitored parameters. |
| `host group` | A logical grouping hosts.<br><br>Host group are used when assigining access rights to hosts for different user gourps. |
| `item` | A particular piece of data that you want to receive from a host, a metric of data. |
| `value processing` | A transformation of received metric value before saving it to the database. |
| `trigger` | A logical expression that defines a problem threshold and is used to *evaluate* data received in items. |
| `template` | A set of entities (items, triggers, graphs, low-level discovery rules, web scenarios) ready to be applied to one or several hosts. |
| `template group` | A logical grouping of templates. Template groups are used when assigning access rights to template for different user groups. |
| `event` | A single occurence of something that deserves attention such as trigger changing state or a discovery/agent autoregistration taking place. |
| `event tag` | A method of correlating problems to their resolutions flexibly and precisely. |
| `problem` | A trigger that is in **Problem** state. |
| `problem update` | Problem management actions provided by Zabbix, such as *adding comment*, *acknowledging*, *changing severity* or *closing manually* |
| `action` | A predefined meand of reacting to an event. |
| `escalation` | A custom scenario for executin operations within an action; a sequence of sending notifications/executing remote commands. |
| `macro` | A variable placeholder that resolves to a specific value depending on the context. |
| `media` | A means of delivering notifications; delivery channel. |
| `notification` | A message about some event sent to a user via the chosen media channel. |
| `remote command` | A pre-defined command that is automatically executed on a monitored host upon some condition. |
| `web-scenario` | One or several HTTP requests to check the availability of a web site. |
| `frontend` | The web interface provided with Zabbix |
| `dashboard` | Customizable section of the web interface displaying summaries and visualizations of important information in visual units called widgets. |
| `widget` | Visual unit displaying information of a certain kind and source (a summary, a map, a graph, the clock, etc.), used in the dashboard. |
| `Zabbix API` | Zabbix API allows to use the JSON RPC protocol to create, update and fetch Zabbix objecs or perform any other custom tasks. |
| `Zabbix server` | A central process of Zabbix software that performs monitoring, interacts with Zabbix proxies and agents, calculates triggers, sends notifications; a central repository of data. |
| `Zabbix proxy` | A process that may collect data on behalf of Zabbix server, taking some processing load from the server. |
| `Zabbix agent` | A process deployed on monitoring targets to actively monitor local resources and applications. |
| `Encryption` | Support of encrypted communications between Zabbix components (server, proxy, agent, zabbix_sender and zabbix_get utilities) using TLS protocol. |
| `Agent autoregistration` | Automated process whereby a Zabbix agent itself is registered as a host and started to monitor. |
| `Network discovery` | Automated discovery of network devices. |
| `Low-level discovery rule` | Set of definitions for automated discovery of low-level entities on a device. |
| `Item prototype` | A metric with certain parameters as variables, ready for low-level discovery. After low-level discovery the variables are automatically substituted with the real discovered parameters and the metric automatically starts gathering data. |
| `Trigger prototype` | A trigger with certain parameters as variables, ready for low-level discovery. After low-level discovery the variables are automatically substituted with the real discovered parameters and the trigger automatically starts evaluating data. |
