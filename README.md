# Lab 6 – Vulnerability Assessment

## Overview

This repository contains practical exercises and findings from Lab 6: Vulnerability Assessment. The lab focuses on network reconnaissance, port scanning, packet analysis, operating system fingerprinting, and vulnerability identification using cybersecurity tools.

The exercises demonstrate how security professionals identify exposed services, analyse network traffic, detect potential vulnerabilities, and recommend remediation measures.

## Objectives

- Perform network reconnaissance and port scanning.
- Identify open, closed, and filtered ports.
- Understand service and version detection.
- Conduct SYN scanning using Metasploit.
- Analyse network packets using Wireshark.
- Identify operating systems using TTL fingerprinting.
- Analyse vulnerabilities using Nessus.
- Evaluate security risks and recommend remediation.

## Tools Used

| Tool | Purpose |
|---|---|
| Nmap | Network discovery, port scanning, service detection and OS fingerprinting |
| Metasploit Framework | Network scanning using auxiliary modules |
| Wireshark | Packet capture and network traffic analysis |
| Nessus | Vulnerability scanning and assessment |
| Kali Linux | Penetration testing and security assessment environment |

---

# Lab A – Nmap Scanning

## 1. Port Scanning

Nmap was used to identify open ports and services on the target systems.

Example command:
<img width="852" height="361" alt="ifconfig" src="https://github.com/user-attachments/assets/a88fe758-cbd7-45c1-baa7-7ef25039444c" />




This scan identified port 8000/TCP as open.

## 2. Service Version Detection

```bash
nmap -p 8000 -sV localhost
```

Service detection identified a Python SimpleHTTPServer service on port 8000.

## 3. Verbose Scanning

```bash
nmap -p 8000 -v localhost
```

Verbose mode provides additional information about scan progress, timing and diagnostic output.

## 4. TCP Connect Scan

```bash
nmap -p 8000 -sT localhost
```

A TCP connect scan performs a full TCP connection handshake to determine port accessibility.

## Findings

- Port 8000/TCP was accessible on localhost.
- Service detection provided additional service information.
- Different scan techniques produced different levels of diagnostic detail.
- External scans showed open and filtered ports depending on the target and firewall behaviour.

---

# Lab B – Metasploit Port Scanning

The Metasploit Framework was used to perform a SYN port scan using an auxiliary scanner module.

Module:

```text
auxiliary/scanner/portscan/syn
```

## Configuration

The scanner was configured with:

- RHOSTS: Authorized lab target
- PORTS: 8000
- THREADS: 20

The scan did not report port 8000 as open.

## Interpretation

The absence of an open-port result indicates that the port was not confirmed as open by this scan. It may be closed or filtered by firewall rules.

A separate Nmap scan can help distinguish between these conditions.

---

# Lab C – Network Traffic Analysis

## Question 1: ICMP Packet Analysis

Wireshark was used to analyse `packet1.pcap`.

Display filters:

```text
icmp
```

```text
icmp && data
```

The ICMP traffic was examined to identify encoded information within packet data.

A Base64-encoded string was reconstructed and decoded.

Result:

```text
SUCTF2023{ai_is_cool}
```

## Question 2: TCP and FTP Traffic Analysis

The file `packet2.pcap` was analysed to identify suspicious or unusual network communications.

The TCP stream was examined using:

```text
tcp.stream eq 2
```

Analysis of the FTP-related traffic revealed a URL containing encoded or hidden information.

The retrieved information was subsequently analysed to identify the exercise result.

## Question 3: Nmap Output Interpretation

The provided Nmap output contained several exposed services.

| Port | Service | Potential Security Concern |
|---|---|---|
| 21/TCP | FTP | Weak authentication, insecure file transfers and outdated service vulnerabilities |
| 22/TCP | SSH | Weak credentials and outdated cryptographic configurations |
| 80/TCP | HTTP | Web application vulnerabilities and information disclosure |
| 139/TCP | NetBIOS | Information exposure and legacy SMB-related risks |
| 445/TCP | SMB | SMB vulnerabilities, unauthorized access and lateral movement |

### Potential Vulnerabilities

- **vsftpd 2.3.4:** Associated with a historical backdoor vulnerability.
- **OpenSSH 5.3p1:** Outdated software with historical security concerns.
- **Apache 2.2.8:** End-of-life software with multiple historical vulnerabilities.
- **Windows 7 SP1:** Unsupported operating system with significant security risks if unpatched.

### Highest Risk

SMB on port 445 was identified as a significant risk because vulnerable implementations may allow remote exploitation and privilege escalation.

The risk depends on the actual software configuration, patch status and network exposure.

### Attack Path Overview

1. Reconnaissance and service discovery.
2. Enumeration of exposed services.
3. Identification of outdated software and misconfigurations.
4. Vulnerability validation in an authorized environment.
5. Potential privilege escalation or lateral movement if exploitation succeeds.

### Recommended Remediation

- Upgrade unsupported operating systems.
- Patch vulnerable services.
- Disable unnecessary services.
- Restrict access to SMB and other sensitive ports.
- Implement network segmentation.
- Apply firewall rules.
- Enforce strong authentication.

---

# OS Fingerprinting – TTL Analysis

Time To Live (TTL) values were analysed to estimate the operating system of different hosts.

| Observed TTL | Possible Operating System / Device |
|---|---|
| 64 | Linux / Unix-like |
| 128 | Windows |
| 255 | Network devices such as routers |

## Interpretation

- TTL 64 was observed in ICMP responses from localhost.
- TTL 255 was observed in network traffic between devices.
- TTL 128 was observed in responses from a Windows host.

TTL fingerprinting is a heuristic technique and cannot definitively identify an operating system.

Firewalls, routing, NAT devices and manual configuration may affect TTL values.

---

# Nessus Vulnerability Analysis

## Ghostcat – CVE-2020-1938

The Nessus scan identified a critical vulnerability associated with the Apache Tomcat AJP Connector.

| Attribute | Finding |
|---|---|
| Vulnerability | Apache Tomcat AJP Connector Request Injection (Ghostcat) |
| CVE | CVE-2020-1938 |
| Severity | Critical |
| CVSS v3.0 | 9.8 |
| Affected Port | 8009/TCP |
| Protocol | TCP |
| Vulnerability Type | File Read / Inclusion |
| Exploit Availability | Public exploits available |

## Description

Ghostcat is a vulnerability affecting Apache Tomcat's AJP Connector.

Under vulnerable configurations, an attacker may exploit the AJP interface to access sensitive files. Depending on the application configuration and conditions, the vulnerability may also contribute to remote code execution.

## Potential Impact

- Unauthorized access to sensitive files.
- Exposure of application configuration.
- Disclosure of credentials and confidential information.
- Potential compromise of application security.

## Remediation

- Upgrade Apache Tomcat to a supported and patched version.
- Disable the AJP Connector if it is not required.
- Restrict AJP access to trusted hosts.
- Review server configuration and permissions.
- Monitor suspicious traffic targeting AJP services.

---

# Key Findings

| Finding | Risk | Recommended Action |
|---|---|---|
| Exposed network ports | Increased attack surface | Restrict unnecessary ports |
| Outdated FTP service | Potential backdoor and exploitation risk | Upgrade or disable FTP |
| Legacy SSH service | Weak authentication and cryptographic risks | Upgrade and enforce secure authentication |
| Outdated HTTP server | Historical vulnerabilities | Upgrade Apache |
| SMB exposure | Remote exploitation and lateral movement | Patch, restrict and segment SMB |
| Ghostcat vulnerability | Critical file disclosure risk | Patch Tomcat and restrict AJP |

---

# Conclusion

This lab demonstrated the importance of network reconnaissance, vulnerability identification and security assessment.

Nmap and Metasploit were used to examine exposed services, while Wireshark enabled detailed analysis of network traffic and encoded information. TTL analysis provided preliminary operating system identification, and Nessus highlighted critical vulnerabilities such as Ghostcat.

The findings demonstrate that outdated services, unnecessary open ports and insecure configurations can increase an organization's attack surface.

Effective remediation includes regular patching, service hardening, network segmentation, access control and continuous vulnerability assessment.

## Disclaimer

This repository is intended for educational and authorized cybersecurity testing purposes only. All scanning and vulnerability assessment activities should be conducted within systems and networks for which explicit permission has been obtained.

## Author

Cybersecurity Lab – Vulnerability Assessment
