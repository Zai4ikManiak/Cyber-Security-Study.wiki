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
# Data Minimization

Data minimization techniques seek to reduce risk by reducing the amount of sensitive information that we maintain on a regular basis. The best way to achieve data minimization is to simply destroy data when it is not longer necessary to meet the original business purpose.

If we cannot completely remove data from a dataset, we can transform it into a format where the original sensitive information is deidentified. The ***deidentification*** process removes the ability to link data back to an individual, reducing its sensitivity.

An alternative to deidentifying data is transforming it into a format where the original information cannot be retrieved. This is a process called ***data obfuscation***, and we have several tools at our disposal to assist with it:

- ***Hashing***
    uses a hash function to transform a value in our dataset to a corresponding hash value.
- ***Tokenization***
    replaces sensitive values with unique identifier using a lookup table.
- ***Masking***
    partially redacts sensitive information by replacing some or all sensitive fields with blank characters.

Although it is not possible to retrieve the original value directly from the hashed value, there is one major flaw to this approach. If someone has a list of possible values for a field, they can conduct something called a ***rainbow table attack***. In this attack, the attacker computes the hashes of those candidate values and then checks to see if those hashes exist in our data file.

***
# Access Restrictions

Access restrictions are security measures that limit the ability of individuals or systems to access sensitive information or resources. 2 common types of access restrictions are ***geographical restrictions*** and ***permission restrictions***.

***
# Segmentation and Isolation

Organizations may also limit the access to sensitive systems based on their network location. 

***Segmentation*** places sensitive systems on separate networks where they may communicate with each other but have strict restrictions on their ability to communicate with systems on other networks.

***Isolation*** goes a step further and completely cuts a system off from access to or from outside networks.
