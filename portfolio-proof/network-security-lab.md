# Network Security Assessment Lab

**Personal cybersecurity project | Authorized, isolated virtual environment**

[← Portfolio profile](../README.md) · [Public LinkedIn projects](https://www.linkedin.com/in/mumair-cyber-expert/) · [TryHackMe](https://tryhackme.com/p/shadowattackers)

## Overview

Security failures often begin with exposed services, weak access controls or insecure configurations. I built a controlled virtual lab to understand how those issues can be discovered, evaluated and communicated responsibly. The purpose was to practice a complete security assessment in an isolated environment and produce useful remediation recommendations.

## Environment and scope

- Virtualization with VMware and a host-only lab network.
- Kali Linux as the assessment workstation.
- A deliberately vulnerable target system (Eyes of Network) for authorized practice.
- No external organization or production system was included in the assessment.

## My work

| Assessment area | Learning and evidence |
| --- | --- |
| Network mapping | Identified active lab hosts and mapped exposed services. |
| Service review | Examined SSH, HTTP/HTTPS, MySQL and other available services to understand access and configuration risks. |
| Configuration assessment | Identified the risk of an improperly exposed database service and insufficient access controls. |
| Web application review | Reviewed application structure and unintended information exposure in the lab. |
| Authentication & recovery | Evaluated why physical access, recovery paths and credential protections matter. |
| Reporting | Recorded findings, their security impact and prioritized practical fixes. |

I used Nmap, VMware, Kali Linux, Metasploit and Gobuster in the approved laboratory, with vulnerability research and password-security exercises conducted on lab assets only.

## Methodology

**Scope and prepare → Discover → Review configuration → Validate findings in the lab → Document impact → Recommend fixes**

The emphasis was on reliable evidence and communicating an issue clearly enough that a defender could act on it. My CV records a security assessment report with findings and remediation guidance.

## Defensive outcomes and recommendations

- Restrict administrative and database services to trusted networks.
- Require strong authentication and review the least-privilege configuration of sensitive services.
- Patch applications and remove unnecessary services.
- Improve logging, monitoring, backup and access control.
- Record findings with context and prioritize them by risk.

The lab demonstrated the importance of layered defenses; it is not a claim of a production penetration test or work for an external client.

## Public evidence

My LinkedIn lists the March 2026 security assessment project, as well as a separate February 2026 Metasploit learning lab. Both were educational and controlled. The CV summarizes the environment, findings and report. Sensitive target addresses, credentials, private artifacts and operational exploit instructions are not published.

[View LinkedIn project details](https://www.linkedin.com/in/mumair-cyber-expert/) · [TryHackMe practice profile](https://tryhackme.com/p/shadowattackers)
