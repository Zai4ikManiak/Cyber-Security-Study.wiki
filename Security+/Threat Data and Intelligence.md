> [!IMPORTANT]
> **Threat Intelligence** is the set of activities and resources available to cybersecurity professionals seeking to learn about changes in the threat environment. 
> 
> Threat intelligence information can also be used to *predective analysis* to identify likely risk to the organization.

There are many sources of threat intelligence, ranging from publicy available sources, to commercial services that provide proprietary or closed-source intelligence information.

Threat feeds often include techical details about threats, such as:
- IP addresses
- hostnames and domains
- email addresses
- URLs
- file hashes
- file paths
- Common Vulnerability and Exposure (CVE) record numbers
- and other details about the threat. 

Additional information is often included to help make the information relevant and understandable, including details of what may make your organization a target or vulnerable to the threat, descriptions of threat actors, and even details of their motivations and methodologies.

> [!IMPORTANT]
>
> **Vulnerability databases** are also an essential part of an organization's threat intelligence program.
> 
> Reports of vulnerabilities certainly help direct an organization's defensive efforts, but they also provide valuable insight into the types of exploits being discovered by researchers.

Threat intelligence sources may also provide **indicators of compromise (IoCs)**. These are the telltale signs that an attack has taken place an may include file signatures, log patterns, and other evidence left behind by attackers. IoCs may also be found in *file* and *code reposritories* that offer threat intelligence information.

***
# Open Source Intelligence (OSINT)

Is threat intelligence that is acquired from publicly available source.

A number of sites maintain extensive lists of open source threat information sources:
- [Senki.org](https://www.senki.org/operators-security-toolkit/open-source-threat-intelligence-feeds/)
- [MISP Threat Sharing project](https://www.misp-project.org/feeds/)
- [Threatfeeds.io](https://threatfeeds.io/)
- [VirusShare](https://virusshare.com/)

In addition to open source and community threat data sources, there are many government and public sources of threat intelligence data.

Government sites:
- [U.S. Cybersecurity & Infrastructure Security Agency \(CISA\)](https://www.cisa.gov/)
- [The U.S. Department of Defense Cyber Crime Center](https://www.dc3.mil/)
- [The CISA's Automated Indicator Sharing \(AIS\) program](https://www.cisa.gov/topics/cyber-threats-and-advisories/information-sharing/automated-indicator-sharing-ais)

Vendor websites:
- [Microsoft's threat intelligence blog](https://www.microsoft.com/en-us/security/blog/topic/threat-intelligence/)
- [Cisco Security Advisories](https://sec.cloudapps.cisco.com/security/center/publicationListing.x)

> [!NOTE]
> 
> The *dark web* is a network run over standard Internet connections but using multiple layers of encryption to provide anonymous communication.
> 
> Threat intelligence teams should familiarize themselves with the dark web and include searches of dark marketplaces for credentials belonging to their organizations or its clients. The sudden appearance of credentials on dark web marketplaces likely indicates that a successful attack tool place and requires further investigation.

***
# Proprietary and Closed-Source Intelligence

Commercial security vendors, government organizations, and other security-centric organizations also create and make use of proprietary, or *closed-source intelligence*. They do their own information gathering and research, and they may use custom tools, analysis models, or other proprietary methods to gather, curate, and maintain their threat feeds.

Commercial closed-source intelligence is often part of a service offering, which can be a compelling resource for security professionals. The sheer amount of data available via open source threat intelligence feeds can be overwhelming for many organizations. Combining through threat feeds to identify relevant threats, and then ensuring that they are both well defined and applied appropriately for the organization, can require massive amounts of effort. Validating threat data can be difficult in many cases, and once you are done making sure you have quality threat data, you still have to do something with it.

*Threat maps* provide a geographical view of threat intelligence. Many security vendors offer high-level maps that provide real-time insight into the cybersecurity threat landscape.

Organizations may also use threat mapping information to gain insight into the sources of attacks aimed directly at their networks. However, threat map information viewed skeptically because geographical attribution is notoriously unrelible. Attackers often relay their atacks through cloud services and other compromised networks, hiding their true geographical location from threat analysis tools.

***
# Assessing Threat Intelligence

Regardless of the source of threat intelligence information, you need to assess it. A number of common factors come into play when you assess a threat intelligence source or a specific threat intelligence notification.

1. ***Is it timely?***
    A feed that is operating on delay can cause you to miss a threat, or to react after the threat is no longer relevant.
2. ***Is the information accurate?***
    Can you relay on what it says, and how likely is it that the asssessment is valid? Does it rely on a single source or multiple sources? How often are those sources correct?
3. ***Is the information relevant?***
    If it describes the wrong platform, software, or reason for the organization to be targeted, the data may be very timely, very accurate, and completely irrelevant to your organization.

One way to summarize the threat intelligence assessment data is via a confidence score. Confidence scores allow organizations to filter and use threat intelligence based on how much trust they can give it. That does not mean that lower confidence information is not useful; in fact, a lot of threat intelligence starts with lower confidence score, and that score increases as the information solidifies and as additional sources of information confirm it or are able to do a full analysis. Low confidence threat information should not be completely ignored, but it also should not be relied on to make important decisions without taking the low confidence source into account.

> [!TIP]
> 
> Many threat feeds will include a confidence rating, along with a descriptive scale. For example:
> 
> - *Confirmed (90-100)*:
>   uses independent sources or direct analysis to prove that the threat is real.
> - *Probable (70-89)*:
>   relies on logical inference but does not directly confirm the threat.
> - *Possible (50-69)*:
>   is used when some information agrees with the analysis, but the assessment is not confirmed.
> - *Doubtful (30-49)*:
>   is assigned when the assessment is possible but not the most likely option, or the assessment cannot be proven or disproven by the information that is available.
> - *Improbable (2-29)*:
>   means that the assessment is possible but is not the most logical option, or it is refused by other information that is available.
> - *Discredited (1)*:
>   is used when the assessment has been confirmed to be inaccurate or incorrect.

***
# Threat Indicator Management and Exchange

Managing threat information at any scale requires standardization and tooling to allow the threat information to be processed and used in automated ways. Indicator management can be much easier with a defined set of terms.

*Structured Threat Information eXpression (STIX)* is an XML language originally sponsored by the U.S. Department of Homeland Security.

> [!TIP]
> 
> Using a single threat feed can leave you in the dark.
> 
> Many organizations leverage multiple threat feeds to get the most-up-to-date information. Thread feed combinations can also be challenging since the feeds may not use the same format, classification model, or other elements.

Since its creation, STIX has been handed off to the *Organization for the Advancement of Structured Information Standards (OASIS)*, an international nonprofit consortium that maintains many other projects related to information formatting, including XML and HTML.

A companion to STIX is the *Trusted Automated eXchange of Intelligence Information (TAXII)* protocol. TAXII is intended to allow cyber-threat information to be communicated at the application layer via HTTPS. TAXII is specifically designed to support STIX data exhange.

More information is available via [the link](https://oasis-open.github.io/cti-documentation/).

***
# Information Sharing Organizations

In addition to threat intelligence vandors and resources, threat intelligence communities have been created to share threat information. In the US, organizations known as *[Information Sharing and Analysis Centers (ISACs)](https://www.nationalisacs.org/members)* help infrastructure owners and operators share threat information and provide tools and assitance to their members.

ISACs operate on a trust model, allowing in-depth sharing of threat information for both physical and cyber threats. Most ISACs operate 24/7, providing ISAC members in their sector with incident response and threat analysis.

In [addition to ISACs](https://www.cisa.gov/topics/critical-infrastructure-security-and-resilience/critical-infrastructure-sectors), there are specific U.S. agencies or department partners for each critical infrastructure area.

Outside the United States, government bodies and agencies with similar responsibilities exist in many countries.

***
# Conducting Your Own Research

Here are sources you might consult as you build your threat research toolkit:
- Vendor security information websites.
- Vulnerability and threat feeds from vendors, government agencies, and private organizations.
- Academic journals and technical publications, such as Internet Request for Comments (RFC) documents.
- Professional conference and local industry group meetings.
- Social media accounts or prominent security professionals.

As you reference these sources, keep a particular eye out for information on adversary *tactics, techniques, and procedures (TTPs)*. Learning more about the ways the attackers function allows you to improve your own threat intelligence program.
