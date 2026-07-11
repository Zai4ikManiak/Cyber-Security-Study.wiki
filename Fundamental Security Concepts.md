## Confidentiality, Integrity, and Availability

> [!IMPORTANT]
> **Confidentiality** ensures that information is accessible only to those with the proper authorization.

This principle is enforced through:

- Access controls
- Encryption
- Authentication mechanisms such as MFA.

Cybercriminals target weak confidentiality controls through tactics such as:

- Phishing
- Credential theft
- Unauthorized access attempts

***

> [!IMPORTANT]
> **Integrity** focuses on maintaining the accuracy and trustworthiness of data.

This principle is enforced through:

- Hashing
- Digital signatures
- Access control mechanisms

***

> [!IMPORTANT]
> **Availability** ensures that authorized users can access information and resources when needed.

Downtime caused by cyberattacks, system failures, or natural disasters can severly impact business operations.
Redundancy failover systems, and distributed denial-of-service (DDoS) protection are key strategies for maintaining availability.

***
## Non-repudiation

> [!IMPORTANT]
> Prevents individuals from denying their actions, ensuring accountabiliy in digital transactions and communications.

This includes:

- Digital signatures
- Cryptographic hashing
- Logging mechanisms

Without non-repudiation, disputes over transactions, document authenticity, or data modifications would be difficult to resolve.

***
## Authentication, Authorization, and Accounting

> [!IMPORTANT]
> **Authenticating people** ensures that the users who are accessing a specific system are who they claim to be.

This includes:

- Passwords
- PINs
- Smart cards
- Authentication apps
- Biometrics
- Fingerprints
- Facial recognition

MFA (Multi-Factor Authentication) strengthens authentication by requiring multiple factors, reducing the risk of unauthorized access due to stolen credentials.

***

> [!IMPORTANT]
> **Authenticating systems** ensures that devices, applications, and services communicating within a network are legitimate.

This includes:

- Certificates
- Mutual authentication
- Secure protocols (like TLS)

Without proper system authentication, attackers can launch Man-In-The-Middle (MITM) attacks and spoof trusted devies or they infiltrate the networks by posing as legitimate systems.

***

> [!IMPORTANT]
> **Authorization models** determine what authenticated users and systems are allowed to do within a network or application.

This includes:

- **RBAC (Role-Based Access Control)** - assigns permissions based on job roles.
- **ABAC (Attribute-Based Access Control)** - evaluates attributes like location, time, or device type before granting access.
- **PoLP (Principle of least Privilege)** - ensures users and systems only have the minimum access necessary, reducing the attack surface and preventing unauthorized actions.

***
## Gap Analysis

> [!IMPORTANT]
> Is a strategic process used to identify weaknesses in an organization's security posture by comparing its current state to a desired security framework or standard.

This evaluation helps uncover deficiencies in policies, controls, and procedures, allowing organizations to prioritize improvements and allocate resources effectively.

By assesing gaps against industry standards like:

- **The National Institute of Standards and Technology (NIST)**
- **Cybersecurity Framework (CSF)**
- **International Organization for Standardization (ISO) 27001**
- **Center of Internet Security (CIS) Controls**

***
## Zero Trust

> [!IMPORTANT]
> This security mmodel operates on the principle of <ins>"never trust, always verify"</ins>, requiring continious authentication and strict controls for all users, devices, and applications.

Unlike traditional perimeter-based security, which assumes everything inside the network is trusted, Zero Trust eliminates implicit trust and enforces verification at every level. By focusing on identity, device posture, and real-time access policies, Zero Trust minimizes the risk of unauthorized access and lateral movement within a network.

### Adaptive Identity

Plays a crucial role in this framework by continiously verifying user and device attributes before granting access. Instead of relying on static credentials, adaptive identity incorporates factors such as behavior analysis, risk scoring, and device health to dynamically adjust access permissions. This approach reduces reliance on passwords alone and strengthens authentication against evolving threats.

### Threat scope reductio

It limits the exposure of critical resources by segmenting access based on identity, context, and security posture. **Microsegmentation**, least privilege access, and just-in-time permissions ensure that users and devices only have access to what is necessary. By restricting lateral movement, organizations can contain breaches and prevent attackers from escalating their access within the environment.

### Policiy-driven access control

Ensure access decisions are based on predefined security policies rather than broad trust assumptions. Before granting access, these policies evalute multiple factors, such as user roles, device status, geolocation, and risk levels. Dynamic access enforcement helps organizations respond to threats in real time by adjusting permissions based on evolving risk conditions.

> [!NOTE]
> The ***Policy Administrator*** acts as the enforcement mechanism in a Zero Trust architecture by applying and managing security policies across all access requests. It ensures that authentication, authorization, and compliance requirements are met before allowing users or devices to interact with protected resources. By automating policy enforcement, organizations can reduce administrative overhead while maintaining strict security controls.

> [!NOTE]
> The ***Policy Engine*** is the decisions-making component that evaluates and determines whether an access request should be approved or denied. It considers various inputs, including identity assessments. By continiously analyzing access requests and adjusting permissions accordingly, the Policy Engine strengthens Zero Trust security by preventing unauthorized access and reducing the attack surface.

> [!NOTE]
> The ***Poiciy Enforcement Point (PEP)*** is the mechanism responsible for executing Zero Trust security policies at the data level. Acting as a gatekeeper, the PEP evaluates access requests in real time, ensuring that all interactions comply with defined security rules. Whether verifying encryption, monitoring file transfer, or enforcing least privilege access, the PEP ensures that security policies are applied consistently. By placing enforcement mechanisms close to the data, organizations can prevent unauthorized access and maintain tight control over sensitive information.

### Data Plane

In a Zero Trust architecture focuses on the movement, access, and security of data across, ensuring that every request is validated before access is granted. Unlike traditional models where networks are segmented into trusted and untrusted zones, Zero Trust eliminates implicit trust and enforces strict verification at every layer. This ensures that data remains secure, regardless of its location, and that access is continiously evaluated based on dynamic risk conditions.

The ***subject/system*** model in the data plane ensures that access is controlled based on user identities, devices, and applications. A subject can be a user, device, or services requesting access, while the system represents the resource being accessed. Zero Trust policies enforce authentication and authorization at every interaction, ensuring that subjects are continiously validated before being granted permissions. This model prevents unauthorized access and ensures that only legitimate, verified entities interact with sensitive data.

### Implicit trust zones

Are a common weakness in legacy security models, are removed in Zero Trust to prevent attackers from exploiting preapproved access paths. Traditional networks often assume that internal traffic is safe, leading to vulnerabilities when attackers gain initial foothold. By eliminating these trusted zones, Zero Trust ensures that every data request is scrutinized, regardless of its source or destination. This approach significantly reduces the attack surface and prevents unauthorized lateral movement.

***
## Physical Security

> [!NOTE]
> **Bollards** are study, short posts placed in strategic locations to prevent unauthorized vehicle access to restricted areas. These physical barriers protect building, pedestrian zones, and critical infrastructure from vehicle-based threats, such as ramming attacks or accidental colisions. Bollards come in various forms, including fixed, removable, and retractable designs, allowing organizations to adapt security based on threat levels and operational needs.

> [!NOTE]
> An **Access Control Vestibule**, commonly known as a mantrap, is a small, enclosed space with two interlocking door designed to regulate entry. This security measure requires individuals to authenticate their identity before gaining access to sensitive areas, preventing tailgating and unauthorized entry. Some vestibules include additional verification methods, such as biometric scanners or badge readers, to enforce strict access controls.

> [!NOTE]
> **Fencing** serves as a fundamental perimeter security measure, creating a physical boundary to deter intruders and unauthorized access. High-security fencing often incorporates features like anti-climb designs, razor wire, and intrusion detection sensors to enhance protection. While fencing alone may not stop determine attackers, it serves as a crucial first line of defense by increasing the effort and time required to breach a secured area.

> [!NOTE]
> **Video surveillance** is an essential component of physical security, providing real-time monitoring and recorded evidence of security events. Modern surveillance systems use high-definition cameras, motion detection, and artificial intelligence-based analytics to enhance threat detection and response. Proper placement and continious monitoring of surveillance feeds help security teams identify suspicious activity, deter potential threats, and support investigations in case of security incidents.

> [!NOTE]
> A **Security Guard** provides a human element to physical security, offering situational awareness and immediate response capabilities that automated systems cannot match. Guards deter unauthorized access, perform identity verification, and intervene during security incidents. Well-trained security personnel can adapt to dynamic threats, enforce policies, and coordinate with law enforcement when necessary, making them a crucial layer of protection.

> [!NOTE]
> An **Access Badge** is a credential used to authenticate an individual's authorization to enter restricted areas within a facility. These badges often include embedded RFID chips, magnetic stripes, or biometric integration to enhance security and prevent counterfeiting. Access control systems log each badge scan, creating an audit trail that helps monitor movement and identify unauthorized access attempts.

> [!NOTE]
> **Lighting** plays a crucial role in deterring criminal activity security by detecting unauthorized movement or environmental changes. These devices are often integrated with alarm systems, surveillance, and access controls to enhance security monitoring. Different types of sensors provide various detection capabilities, ensuring that security measures remain adaptive and effective against multiple intrusion methods.

> [!NOTE]
> **Sensors** play a crucial role in modern physical security by detecting unauthorized movement or environmental changes. These devices are often integrated with alarm systems, surveillance, and access controls to enhance security monitoring. Different types of sensors provide various detection capabilities, ensuring that security measures remain adaptive and effective against multiple instrusion methods.

> [!NOTE]
> **Infrared** sensors detect changes in weight of force applied to surface, making them effective for securing floors, entryways, and restricted areas. These sensors can trigger alarms when someone steps on a monitored area, helping to detect intrusions in locations where traditional motion sensors may not be effective. Pressure-based detection is commonly used in vaults and safes and underneath sensitive equipment to monitor unauthorized access.

> [!NOTE]
> **Microwave** sensors emit radio waves that detect movement by measuring the frequency shifts caused by object or individuals moving within their range. These sensors are highly effective in large, open areas and can penetrate certain materials, making them useful for securing walls, glass partitions, and nonvisible zones. However, because they cover a broad detection range, they require careful calibration to minimize false alarms caused by environmental interference.

> [!NOTE]
> **Ultrasonic** sensors use high-frequency sound waves to detect motion by measuring the time it takes for sound waves to reflect off objects. These sensors ca detect subtle movements, making them useful in spaces where other sensors may struggle, such as rooms with irregular layouts. Because ultrasonic waves can be affected by airflow and temperature changes, they are often combined with other security measures and enhanced accuracy.

***
## Deception and Disruption Technology

> [!NOTE]
> A **honeypot** is a decoy system designed to lure attackers by mimicking real network resources while isolating them from critical infrastructure. By deploying honeypots, security teams can observe attack methods, gather intelligence, and detect unauthorized activity without exposing actual systems. These traps serve as an early warning systems, allowing organizations to refine their defense based on real-world attack patterns.

> [!NOTE]
> A **honeynet** is an advanced version of honeypot, consisting of multiple decoy systems designed to stimulate an entire network environment. This setup provides deeper insights into attack techniques, allowing security analysts to study how attackers move laterally within a network. Honeynets are particularly valuable in understanding sophisticated threats, such as <ins>Advanced Persistent Threats (APTs)</ins>, by capturing their <ins>Tactics, Techniques, and Procedures (TTPs)</ins>.

> [!NOTE]
> A **honeyfile** is a fake document or data file strategically placed to attact attackers and trigger alerts when accessed. These files often contain fictions but seemingly valuable information, such as fake credentials or sensitive records, to entice unauthorized users. When an attacker interacts with a honeyfile, security teams can immediately detect and respond to potential data breaches.

> [!NOTE]
> A **honeytoken** is a deceptive piece of data, such as fake username, API key, or database record embeddd within systems to detect unauthorized access. Unlike honeypots and honeynets, which focus on system-level deception, honeytokens serve as digital tripwires to catch attackers in the act. If a honeytoken is accessed or used, it signals that an intruder has breach security, providing an early detection mechanism for insider threats and external attacks.

***
