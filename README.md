---
title: README
tags: [index, moc]
updated: 2026-12-03
---

# The Hacker's Notebook

A complete, lab-oriented penetration testing curriculum written in class-note style: definition → mechanism → commands → detection → practice box. Built around the HackerSploit YouTube curriculum and expanded into modern offensive security (Active Directory, cloud, containers, ADCS, LLM attacks).

> Everything here is for authorized testing: your own lab, HackTheBox/TryHackMe, or a client engagement with signed scope. The techniques are the same ones used in real assessments; the legality comes from permission, not from the technique.

## Start here

1. [[How To Use This Vault]]
2. [[Lab Setup]] — build the range; download targets from [[Lab Downloads and Vulnerable Apps]]
3. [[Pentesting Methodology]] — the loop you repeat on every box
4. [[Scope and Rules of Engagement]]
5. [[HackerSploit Video Index]] — every playlist mapped to these notes

## The curriculum

### Foundations
- [[Networking Fundamentals]] — OSI, TCP/IP, the three-way handshake, TCP flags
- [[Linux Fundamentals]] · [[Windows Fundamentals]] · [[Python for Pentesting]]
- [[Cryptography and Hashing]] · [[InfoSec Terminology]]

### Recon → exploitation
- [[Passive Reconnaissance]] · [[Google Dorks]] · [[DNS Enumeration]]
- [[Nmap Fundamentals]] · [[Service Enumeration]] · [[SMB and NetBIOS Enumeration]] · [[Web Content Discovery]]
- [[Vulnerability Scanning]]
- [[Metasploit Framework]] · [[Msfvenom and Payloads]] · [[Reverse and Bind Shells]]
- [[File Transfer Techniques]] · [[Password Attacks]] · [[Antivirus Evasion]]
- [[Stack Buffer Overflow]] · [[Client-Side Attacks and VBA]]

### Web application vulnerabilities
[[Web Pentesting Methodology]] · [[SQL Injection]] · [[NoSQL Injection]] · [[Command Injection]] · [[Cross-Site Scripting]] · [[Cross-Site Request Forgery]] · [[Server-Side Request Forgery]] · [[XML External Entity Injection]] · [[Server-Side Template Injection]] · [[File Inclusion and Path Traversal]] · [[File Upload Vulnerabilities]] · [[IDOR and BOLA]] · [[Authentication and Session Attacks]] · [[JWT Attacks]] · [[Insecure Deserialization]] · [[Open Redirect]] · [[CORS Misconfiguration]] · [[Race Conditions]] · [[Prototype Pollution]] · [[GraphQL and API Security]] · [[LDAP Injection]] · [[XPath Injection]] · [[Request Smuggling and Cache Poisoning]] · [[Clickjacking and Host Header Injection]] · [[Business Logic Flaws]] · [[Subdomain Takeover]] · [[Log4Shell]]

### Juice Shop (hands-on labs)

Start here: [[Juice Shop - Start Here]] — runs in Docker, explains each bug like you are new, then exploits it.

[[Juice Shop - SQL Injection]] · [[Juice Shop - XSS]] · [[Juice Shop - Broken Authentication]] · [[Juice Shop - Broken Access Control]] · [[Juice Shop - Sensitive Data Exposure]] · [[Juice Shop - Security Misconfiguration]] · [[Juice Shop - XXE]] · [[Juice Shop - SSRF and Chatbot]] · [[Juice Shop - Challenge Checklist]]

### Linux privilege escalation
[[Linux Enumeration]] · [[SUID and SGID]] · [[Sudo Misconfigurations]] · [[Cron Job Exploitation]] · [[Linux Capabilities]] · [[PATH Hijacking]] · [[NFS Exploitation]] · [[Linux Kernel Exploits]] · [[Linux Credential Hunting]] · [[Linux Persistence]]

### Windows privilege escalation
[[Windows Enumeration]] · [[Unquoted Service Paths]] · [[Insecure Service Permissions]] · [[DLL Hijacking]] · [[AlwaysInstallElevated]] · [[Scheduled Tasks and Startup Apps]] · [[Stored Credentials]] · [[Token Impersonation]] · [[UAC Bypass]] · [[Windows Kernel Exploits]] · [[Credential Dumping]] · [[Pass the Hash]] · [[Windows Persistence]] · [[SMB Exploitation]]

### Active Directory
[[Active Directory Fundamentals]] · [[AD Enumeration]] · [[LLMNR and NBT-NS Poisoning]] · [[SMB Relay and mitm6]] · [[Password Spraying]] · [[Kerberoasting]] · [[AS-REP Roasting]] · [[ACL and GPO Abuse]] · [[DCSync]] · [[Kerberos Ticket Attacks]] · [[Delegation Attacks]] · [[ADCS Attacks]] · [[ZeroLogon]] · [[PrintNightmare]] · [[NoPac]] · [[AD Persistence]]

### Post-exploitation and modern tradecraft
[[Pivoting and Tunneling]] · [[Data Exfiltration]] · [[C2 Frameworks]] · [[Living Off the Land]] · [[Defense Evasion and Logging]]
[[Cloud Pentesting AWS]] · [[Azure and Entra ID]] · [[Microsoft 365 and Exchange]] · [[Docker and Kubernetes]] · [[CI CD and Supply Chain]] · [[Phishing and Initial Access]] · [[Wireless and IoT]] · [[Mobile Attacks]] · [[Physical and Social Engineering]] · [[AI and LLM Attacks]] · [[Modern CVE Case Studies]]

### Defense, career, practice
[[Detection Engineering]] · [[Snort]] · [[WAF ModSecurity]] · [[Hardening Checklist]] · [[Incident Response]]
[[Certification Roadmap]] · [[Bug Bounty Workflow]] · [[Report Writing and CVSS]]
[[HackTheBox Getting Started]] · [[HTB Box Recommendations]] · [[HTB Academy and Pro Labs]] · [[Walkthrough Template]]
[[Command Cheat Sheet]] · [[Reverse Shell Cheat Sheet]] · [[Wordlists and Tools]] · [[Glossary]] · [[MITRE ATT&CK Mapping]]

## The channel

- Channel: https://www.youtube.com/@HackerSploit
- Playlists: https://www.youtube.com/@HackerSploit/playlists
- GitHub (tools and PoCs): https://github.com/AlexisAhmed
- Blog: https://hsploit.com

Every note ends with the exact HackerSploit videos that cover it, pulled from his playlist catalog.

## Progress tracker

- [ ] Foundations — networking, Linux, Windows, Python
- [ ] Recon and enumeration on 5 boxes
- [ ] Web vulnerabilities — all 25 notes, Burp + a lab per class
- [ ] Linux privesc — 10 boxes
- [ ] Windows privesc — 10 boxes
- [ ] Active Directory — 8 boxes or one Pro Lab
- [ ] Modern attacks — cloud, container, LLM
- [ ] Report writing — one full mock engagement
"# GOD_DORKS" 
