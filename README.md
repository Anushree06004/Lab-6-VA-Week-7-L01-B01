# Lab 6 – Vulnerability Assessment

## Overview

This repository contains the practical work completed for Lab 6: Vulnerability Assessment. The lab focuses on network scanning, service detection, packet analysis, OS fingerprinting and vulnerability assessment using Nmap, Metasploit, Wireshark and Nessus.

---

# Lab A – Nmap Scanning

## 1. Localhost Port Scanning

<img width="885" height="237" alt="Screenshot 2026-12-04 170057" src="https://github.com/user-attachments/assets/31e7318c-a173-4625-90bb-40cb299c1c79" />
<img width="673" height="643" alt="Screenshot 2026-12-04 165621" src="https://github.com/user-attachments/assets/c5e2b893-ec65-4313-bd2f-59920d705079" />

### Explanation

The command `nmap -p 8000 localhost` was used to scan port 8000 on localhost. The result showed that port 8000/TCP was open and identified as HTTP-alt.

The `-sV` option was used for service and version detection, identifying SimpleHTTPServer 0.6 running on Python 3.14.7.

The `-v` option provides additional scan progress, timing and diagnostic information, while `-sT` performs a TCP connect scan using the full TCP connection handshake.

### Interpretation

The port state remained open across the different scans.

- `-sV` provides service and version information.
- `-v` displays additional scanning details.
- `-sT` performs a full TCP connection scan.

---

## 2. Scanning an External Host

<img width="885" height="237" alt="Screenshot 2026-12-04 170057" src="https://github.com/user-attachments/assets/85265969-29cb-4b0d-a71a-8ea17dbf513b" />
<img width="891" height="436" alt="Screenshot 2026-12-04 170230" src="https://github.com/user-attachments/assets/56175962-d5d1-4fab-b0f6-737d2567cce3" />

### Explanation

The target `103.148.105.96` was scanned using Nmap.

Scanning ports 1–100 identified ports 80/TCP (HTTP) and 81/TCP (hosts2-ns) as open, while the remaining ports were filtered.

Scanning ports 1–1000 showed all 1000 ports as filtered.

The command `nmap -p 1-100 -A 103.148.105.96` was also used. The `-A` option enables OS detection, service version detection, script scanning and traceroute.

### Interpretation

Filtered ports indicate that probes did not receive responses that allowed Nmap to determine whether the ports were open or closed. This may occur due to firewall filtering.

---

# Lab B – Metasploit SYN Port Scan


### Explanation

Metasploit was used to perform a SYN scan through the auxiliary module:

<img width="1300" height="757" alt="Screenshot 2026-12-04 210953" src="https://github.com/user-attachments/assets/07e3703a-e47b-4185-8829-ad1853b97558" />
<img width="1309" height="295" alt="Screenshot 2026-12-04 211021" src="https://github.com/user-attachments/assets/f1cc9efb-94bd-4f82-ba1c-ceaf29f5807b" />


The scanner was configured with:

- RHOSTS: 103.148.105.96
- PORTS: 8000
- THREADS: 20

The scan did not display a TCP OPEN result for port 8000.

### Interpretation

Since no open-port result was displayed, port 8000 was not confirmed as open by this scan. It may be closed or filtered by a firewall.

A corresponding Nmap scan can help determine whether the port is closed or filtered.

<img width="1296" height="295" alt="Screenshot 2026-12-04 211050" src="https://github.com/user-attachments/assets/a0b0a177-1fe8-41b0-9dad-cc0bfffef8d2" />


# Lab C – Network Analysis and Vulnerability Assessment

## Question 1 – Analyse packet1.pcap

<img width="1299" height="465" alt="Screenshot 2026-12-04 212217" src="https://github.com/user-attachments/assets/ef7af3f4-70e0-4bf4-aedd-bf77a8e4909d" />

### Explanation

Wireshark was used to analyse `packet1.pcap`.

The filters `icmp` and `icmp && data` were applied to isolate ICMP Echo traffic and examine packet data.

The Base64 string was reconstructed and decoded to reveal the flag.

### Result
<img width="1309" height="145" alt="Screenshot 2026-12-04 212241" src="https://github.com/user-attachments/assets/e1988919-eb3f-4571-adf5-986981533bb6" />


`SUCTF2023{ai_is_cool}`

---

## Question 2 – Analyse packet2.pcap

<img width="1294" height="607" alt="Screenshot 2026-12-04 212349" src="https://github.com/user-attachments/assets/f3d243c8-c054-4f69-ac12-51ba63b378e7" />


### Explanation

The second packet capture was analysed by examining non-ICMP traffic and filtering using `tcp.stream eq 2`.

The FTP-related traffic and TCP stream revealed the URL:
<img width="1330" height="172" alt="Screenshot 2026-12-04 220911" src="https://github.com/user-attachments/assets/596ffece-1c7c-45f7-9dc4-a095f99e9a34" />


https://tinyurl.com/yr5zprz4

The information retrieved from the URL was decoded using the character mapping provided in the report.

### Result
<img width="1186" height="613" alt="Screenshot 2026-12-04 221030" src="https://github.com/user-attachments/assets/530e963e-ddc1-4d93-a039-e16b9e520f14" />

**Flag: EXMACHIMCAXA**

---

## Question 3 – Interpret Nmap Output


### Explanation

The Nmap output identified the following open services:
<img width="1132" height="301" alt="Screenshot 2026-12-04 221120" src="https://github.com/user-attachments/assets/fb7cb8df-7390-413b-9515-b99419620e10" />


### 1. What can an attacker do with each port?

- **21/TCP:** Brute-force attempts, file access and exploitation of vulnerable FTP software.
- **22/TCP:** Credential brute-forcing and unauthorized remote shell access.
- **80/TCP:** Web directory discovery and web application vulnerability exploitation.
- **139/TCP:** NetBIOS enumeration and information gathering.
- **445/TCP:** SMB enumeration, relay attacks and exploitation of SMB vulnerabilities.

### 2. What vulnerabilities are likely present based on the version?

- **vsftpd 2.3.4:** Associated with a historical backdoor.
- **OpenSSH 5.3p1:** Historical vulnerabilities and weak credential or cryptographic configurations.
- **Apache 2.2.8:** End-of-life software with historical vulnerabilities.
- **Windows 7 SP1:** Unsupported operating system with potential SMB-related vulnerabilities.

###  Which one is the highest risk and why?

445/tcp (SMB on Windows 7 SP1):In windows-based systems, the SMB (port 445) port would
be considered the most risky port to exploit as there exist vulnerabilities such as eternalblue
which give unauthenticated remote code execution with SYSTEM rights just as the 21/tcp
(vsftpd 2.3.4) does in metasploitable.

### 4. What attack path can be built from this?

1. Reconnaissance and identification of open services.
2. Enumeration of SMB shares, users, web directories and FTP access.
3. Identification of vulnerable software and misconfigurations.
4. Potential privilege escalation through operating system vulnerabilities.

### 5. What should be the remediation?

-Upgrade & Patch Everything: Upgrade or remove Windows 7 SP1 from use and install current OS and patch it and upgrade vsftpd, OpenSSH, and Apache to supported versions.
- Disable Unneeded Services:: If SFTP/SCP via SSH (22) can substitute FTP (21), then turn off FTP (21). Also disable any SMBv1 or unnecessary NetBIOS/SMB services.
- Network Segmentation & Firewalling: Limit access for ports 445, 139, 22, and 21 only to management and client computers.

---

## Question 4 – OS Fingerprinting Using TTL

### Image 1 – TTL 64

<img width="1149" height="415" alt="Screenshot 2026-12-04 221454" src="https://github.com/user-attachments/assets/e15ed6af-6287-4258-a7a2-2891fac9749e" />

### Explanation

Five ICMP Echo replies from localhost showed TTL values of 64.

A default TTL of 64 is commonly associated with Linux or Unix-like operating systems.

**Interpretation:** The TTL value suggests a Linux/Unix-like host.

### Image 2 – TTL 255

<img width="987" height="673" alt="Screenshot 2026-12-04 221613" src="https://github.com/user-attachments/assets/03c4eae5-1d8a-474f-8df5-55dec818526a" />

### Explanation

The packet capture showed ICMP communication between 10.1.4.100 and 10.1.4.4, with an IPv4 TTL value of 255.

TTL 255 may indicate a network device such as a Cisco router or Layer-3 switch.

**Interpretation:** The TTL value suggests a network device.

### Image 3 – TTL 128

<img width="1131" height="265" alt="Screenshot 2026-12-04 221650" src="https://github.com/user-attachments/assets/31bb099c-da6a-4058-a31b-f91128f5c105" />

### Explanation

Five ICMP Echo replies from 192.168.122.239 consistently showed TTL 128.

A default TTL of 128 is commonly associated with Windows operating systems.

**Interpretation:** The TTL value suggests a Windows host.

### TTL Summary



---

## Question 5 – Nessus Vulnerability Analysis

<img width="1048" height="310" alt="Screenshot 2026-12-04 221736" src="https://github.com/user-attachments/assets/d1eff70e-3fc8-4a70-9b5b-6d4646bdf03a" />

### Explanation

The Nessus file `Network_Scan.nessus` was analysed, focusing on the critical vulnerability named Apache Tomcat AJP Connector Request Injection, also known as Ghostcat.

. What is the affected Port number
8009 on target host 192.168.232.139
<img width="685" height="159" alt="Screenshot 2026-12-04 221755" src="https://github.com/user-attachments/assets/47e13aec-45e0-4afd-bc71-8baa6a380326" />

2. What is the Affected protocol
TCP (tcp)

3. What is the CVSS Score of vulnerability found
CVSS v3.0 Base Score: 9.8
<img width="559" height="505" alt="Screenshot 2026-12-04 221826" src="https://github.com/user-attachments/assets/ea4333d8-4655-4b8b-9560-28ba09eefffb" />

4. Can you find any exploit related to this vulnerability?
Yes .Nessus marks Exploit Available: true and Exploit Ease: Exploits are available.
There is public PoC code for scripts and modules, Ghostcat Metasploit module, and LFI
PoC scripts written in Python for CNVD-2020-10487/CVE-2020-1938) which exploit this
bug in AJP connector in order to read files or gain code execution based on specific
configurations.

<img width="1134" height="339" alt="Screenshot 2026-12-04 221852" src="https://github.com/user-attachments/assets/a97ac0e7-c080-4b22-82ca-6915573eec0f" />

5. Find CVE for this vulnerability.
CVE-2020-1938
