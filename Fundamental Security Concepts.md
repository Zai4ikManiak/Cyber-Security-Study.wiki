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

***
## Deception and Disruption Technology

***
