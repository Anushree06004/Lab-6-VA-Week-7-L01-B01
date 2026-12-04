# Lab 6 – Vulnerability Assessment

This repository contains the screenshots and explanations from the Lab 6 Vulnerability Assessment report. The screenshots are included as **full report pages**; individual commands and terminal sections have not been cropped out.

## Lab A – Nmap Scanning

### Page 1 – Localhost scanning

![Lab A – Page 1](images/page-01.jpg)

The commands shown scan port 8000 on localhost. The port is reported as open (`http-alt`). Service/version detection identifies `SimpleHTTPServer 0.6 (Python 3.14.7)`. Verbose output displays scan progress, timing and packet counters, while the TCP connect scan (`-sT`) uses a full TCP connection handshake. The interpretation in the report notes that the port remains open across the scans and that `-sV` and `-v` provide additional service and diagnostic information.

### Page 2 – Scanning the target and interpreting results

![Lab A – Page 2](images/page-02.jpg)

The report scans `103.148.105.96`. Scanning ports 1–100 shows ports 80/tcp (HTTP) and 81/tcp (hosts2-ns) open, while the remaining ports in that range are filtered. Scanning ports 1–1000 reports all 1,000 ports as filtered. The `-A` scan shown enables OS detection, version detection, script scanning and traceroute.

## Lab B – Metasploit SYN Scan

### Page 3 – Auxiliary SYN port scanner

![Lab B – Page 3](images/page-03.jpg)

The report uses Metasploit's `auxiliary/scanner/portscan/syn` module against `103.148.105.96`, with port 8000 and 20 threads. No `TCP OPEN` result appears for port 8000. The report interprets this as the port not being confirmed open and possibly closed or filtered. It notes that an Nmap scan can help distinguish a closed response from filtering.

## Lab C – Packet Capture Analysis

### Page 4 – packet1.pcap

![Lab C – Page 4](images/page-04.jpg)

Wireshark filters `icmp` and `icmp && data` are used to isolate ICMP Echo traffic and inspect packet data. The Base64 string reconstructed in the report decodes to `SUCTF2023{ai_is_cool}`. The flag recorded in the report is `ai_is_cool`.

### Page 5 – packet2.pcap

![Lab C – Page 5](images/page-05.jpg)

The report examines non-ICMP traffic and the TCP stream (`tcp.stream eq 2`) associated with FTP data connections. This reveals the URL `https://tinyurl.com/yr5zprz4`. The character mapping shown in the screenshot is used to obtain the reported flag: `EXMACHIMCAXA`.

## Nmap Output Interpretation

### Page 6 – Services, risks and version observations

![Nmap Interpretation – Page 6](images/page-06.jpg)

The Nmap output lists FTP (21/tcp, vsftpd 2.3.4), SSH (22/tcp, OpenSSH 5.3p1), HTTP (80/tcp, Apache 2.2.8), NetBIOS (139/tcp) and Microsoft-ds (445/tcp, Windows 7 Professional 7601 SP1). The report discusses possible enumeration, credential attacks and exploitation risks for these exposed services. It identifies SMB on port 445 as the highest risk in its analysis because of potential SMB vulnerabilities such as EternalBlue.

### Page 7 – Attack path and remediation; TTL image 1

![Nmap Interpretation – Page 7](images/page-07.jpg)

The report outlines reconnaissance and enumeration of the exposed services, followed by potential privilege escalation through vulnerable software or OS-level misconfigurations. Suggested remediation includes upgrading and patching, disabling unneeded services, and restricting access to sensitive ports through network segmentation and firewalling. The first TTL example shows replies with TTL 64, interpreted as consistent with a Linux/Unix-like system.

## OS Fingerprinting – TTL

### Page 8 – TTL images 2 and 3

![TTL Fingerprinting – Page 8](images/page-08.jpg)

The second example shows an IPv4 TTL value of 255 in traffic between `10.1.4.100` and `10.1.4.4`, which the report associates with a network device such as a router or Layer-3 switch. The third example shows TTL 128 from `192.168.122.239`, interpreted as consistent with Windows. The report notes that TTL fingerprinting is heuristic: settings, firewalls and NAT devices can alter TTL, so it is not definitive OS identification.

## Nessus Vulnerability Analysis

### Page 9 – Ghostcat finding

![Nessus – Page 9](images/page-09.jpg)

The Nessus scan file `Network_Scan.nessus` is examined, focusing on the critical finding **Apache Tomcat AJP Connector Request Injection (Ghostcat)**. The report identifies the affected host as `192.168.232.139`, port `8009/tcp`, and records a CVSS v3.0 base score of 9.8.

### Page 10 – Exploit availability and CVE

![Nessus – Page 10](images/page-10.jpg)

The report states that Nessus marks exploit availability as true and that public proof-of-concept references exist for the vulnerability. The CVE recorded is **CVE-2020-1938**. The report describes potential file read/inclusion and, under certain configurations, code-execution impact.

## Conclusion

The lab demonstrates port and service scanning with Nmap, SYN scanning with Metasploit, packet inspection in Wireshark, TTL-based OS estimation, and Nessus vulnerability analysis. The findings emphasize the value of identifying exposed services and reviewing critical vulnerabilities such as Ghostcat.

## Disclaimer

These materials document educational lab activities. Scanning and vulnerability assessment should only be performed on systems for which authorization has been granted.
