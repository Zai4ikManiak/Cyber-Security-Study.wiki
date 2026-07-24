It's helpful to consider the 3 states where data might exist:

- ***Data at rest***
    <ins>is stored data that resides on hard drives, tapes, in the cloud, or on other storage media</ins>.
    
    This data is prone to theft by insiders or external attackers who gain access to systems and are able to browse through their contents.
- ***Data in transit***
    <ins>is data that is in motion/transit over a network</ins>.

     When data travvels on an untrusted network, it is open to eavesdropping attacks by anyone with access to those networks.
- ***Data in use***
    <ins>is data that is actively in use by a computer system</ins>. 
    
    This includes the data stored in memory while processing takes place. An attacker with control of the system may be able to read the contents of memory and steal sensitive information.

***

# Data Encryption

Encryption technology uses mathematical algorithms to protect information from prying eyes, both while it is in transit over a network and while it is rest state.

***

# Data Loss Prevention

Data loss prevention (DLP) systems help organizations enforce information handling policies and procedures to prevent data loss and theft. They search systems for stores of sensitive information that might be unsecured and monitor network traffic for potential attempts to remove sensitive information from the organization.

DLP systems work in 2 different environments:
- ### Agent-based DLP
    uses software agents installed on systems that search those systems for the presence of sensitive information.
    
    Detecting the presence of stored sensitive information allows security professionals to take action to either remove it or secure it with encryption.

    Agent-based DLP can also monitor system configuration and user actions, blocking undesirable actions.
- ### Agentless (network-based) DLP
    are dedicated devices that sit on the network and monitor outbound network traffic, watching for any transmissions that contain unencrypted sensitive information. They can then block those transimssions, preventing the unsecured loss of sensitive information.
    
    DLP systems may simply block traffic that violates the organization's policy, or in some cases, they may automatically apply encryption to the content.

DLP systems have 2 mechanisms of action:
- ### Pattern matching
    where they watch for the telltale signs of sensitive information.
- ### Watermarking
    where systems or administrators apply electronic tags to sensitive documents and then the DLP system can monitor systems and networks for unencrypted content containing those tags.

***
