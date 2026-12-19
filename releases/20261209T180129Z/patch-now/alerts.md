# Patch now

WatchmanHQ patch-now alerts, release 20261209T180129Z, built 2026-12-09 18:01 UTC.

Flaws attackers are exploiting, in equipment small firms and their IT providers run. Each one is in CISA's Known Exploited Vulnerabilities catalog, so attackers are already using it, and a report we read names it. Newest first.

**If you run one of these:** Install the vendor's update, or its workaround until there is one, then follow the advisory's steps to look for signs of compromise: an update closes the hole, it does not remove an attacker who got in first. If the device gets no more updates (past its end of life), take it off the internet and replace it.

15 alerts: 7 newly exploited, 8 older. [CISA catalog](<https://www.cisa.gov/known-exploited-vulnerabilities-catalog>) version 2026.12.08, read 2026-12-09.

## Newly exploited

CISA added these to its catalog in the last 30 days.

### CVE-2026-145693: Microsoft Exchange Server

Email server (Microsoft Exchange). **Microsoft Exchange Server Improper Neutralization of Input During Web Page Generation (Cross-site Scripting) Vulnerability.** Microsoft Exchange Server contains an improper neutralization of input during web page generation vulnerability in Outlook on the web. An unauthenticated attacker can send a specially crafted email that, when viewed by a user in OWA, can execute attacker-controlled script in the user's session, allowing the attacker to read or send mail as that user.

- Exploited: CISA listed it on 2026-12-07.
- Vendor advisory: [msrc.microsoft.com](<https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693>), [techcommunity.microsoft.com](<https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588?utm_source=chatgpt.com>)
- Reported by: [Update Windows now to fix a flaw that lets attackers bypass sign-in](<https://www.malwarebytes.com/blog/bugs/2026/12/update-windows-now-to-fix-a-flaw-that-lets-attackers-bypass-sign-in>) (Malwarebytes Labs, 2026-12-09); [Microsoft Patches 1,300+ Flaws, Warns of Exchange Zero-Day](<https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/>) (KrebsOnSecurity, 2026-12-09); [CISA orders feds to mitigate exploited Exchange flaw by Thursday](<https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-mitigate-exploited-exchange-flaw-by-thursday/>) (BleepingComputer, 2026-12-08); [Microsoft Patch Tuesday: December 2026, (Tue, Dec 8th)](<https://isc.sans.edu/diary/rss/33588>) (SANS Internet Storm Center, 2026-12-08); [Microsoft Patch Tuesday for December 2026 — Snort rules and prominent vulnerabilities](<https://blog.talosintelligence.com/microsoft-patch-tuesday-for-december-2026/>) (Cisco Talos, 2026-12-08) and 3 more
- Details: [CVE-2026-145693 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-145693>)

### CVE-2026-134624: N-able MailAssure

IT management (N-able). **N-able MailAssure (SpamExperts) Server-Side Request Forgery (SSRF) Vulnerability.** N-able MailAssure (SpamExperts) contains a server-side request forgery vulnerability in the LDAP synchronization connection check that allows an authenticated API user to connect to arbitrary internal hosts and ports, determine which are reachable, and send crafted data to internal services.

- Exploited: CISA listed it on 2026-11-23.
- Vendor advisory: [me.n-able.com](<https://me.n-able.com/s/security-advisory/aArVy0000002mrlKAA>)
- Reported by: [30th November – Threat Intelligence Report](<https://research.checkpoint.com/2026/30th-november-threat-intelligence-report/>) (Check Point Research, 2026-11-30)
- Details: [CVE-2026-134624 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-134624>)

### CVE-2026-123039: Check Point Multiple Products

Firewall, VPN or other appliance (Check Point). **Check Point Multiple Products Incorrect Permission Assignment for Critical Resource Vulnerability.** Check Point Firewall, Multi-Domain Security Management Server, Scalable Platforms, Security Gateway, and Security Management Server contain an incorrect permissions assignment for critical resources vulnerability when the Gaia OS DynamicCLI daemon runs as root and listens on a world-writable local socket without authenticating connecting processes. An authenticated local user can send a command to the socket and have it executed as root.

- Exploited: CISA listed it on 2026-11-13.
- Vendor advisory: [support.checkpoint.com](<https://support.checkpoint.com/results/sk/sk1000362>)
- Reported by: [InfraTrust warns of exploited supply chain flaws in network appliances](<https://www.bleepingcomputer.com/news/security/infratrust-warns-of-exploited-supply-chain-flaws-in-network-appliances/>) (BleepingComputer, 2026-11-25); [16th November – Threat Intelligence Report](<https://research.checkpoint.com/2026/16th-november-threat-intelligence-report/>) (Check Point Research, 2026-11-16); [Check Point warns of zero-day flaw exploited for root access](<https://www.bleepingcomputer.com/news/security/check-point-patches-zero-day-that-lets-hackers-get-root-access/>) (BleepingComputer, 2026-11-13); [Check Point gateways hacked via PHP2Shell to deploy VMware ESXi wiper](<https://www.bleepingcomputer.com/news/security/check-point-gateways-hacked-via-php2shell-to-deploy-vmware-esxi-wiper/>) (BleepingComputer, 2026-11-13); [PHP2Shell Exploitation on Check Point Gateway](<https://research.checkpoint.com/2026/php2shell-exploitation-on-check-point-gateway/>) (Check Point Research, 2026-11-12)
- Details: [CVE-2026-123039 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-123039>)

### CVE-2026-123890: Broadcom VMware vCenter

Virtual server host or its management console (VMware ESXi, vCenter). **VMWare vCenter Authentication Bypass Using an Alternate Path or Channel Vulnerability.** Broadcom VMware vCenter contains an authentication bypass using an alternate path or channel vulnerability in the VMware Directory Service that allows an unauthenticated attacker with network access to vCenter to bypass authentication and gain unauthorized access to the system.

- Exploited: CISA listed it on 2026-11-20.
- Vendor advisory: [support.broadcom.com](<https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39495>)
- Reported by: [CVE-2026-123903: Critical VMware Directory Service Authentication Bypass affects vCenter](<https://www.rapid7.com/blog/post/etr-cve-2026-123903-critical-vmware-directory-service-authentication-bypass-affects-vcenter>) (Rapid7, 2026-11-25); [Rapid7 Analysis: VMware vCenter SRP Authentication Bypass to Root (CVE-2026-123890)](<https://www.rapid7.com/blog/post/ra-rapid7-analysis-vmware-vcenter-srp-authentication-bypass-to-root-cve-2026-123890>) (Rapid7, 2026-11-24); [Patching vCenter Zero-Day Is Only Step One](<https://cyble.com/blog/cve-2026-123890-vcenter-zero-day-patching/>) (Cyble, 2026-11-24); [VMware patches vCenter zero-day exploited in attacks since September](<https://www.bleepingcomputer.com/news/security/vmware-patches-vcenter-zero-day-exploited-in-attacks-since-september/>) (BleepingComputer, 2026-11-20); [CVE-2026-123890: Critical Authentication Bypass in VMware vCenter](<https://www.rapid7.com/blog/post/etr-cve-2026-123890-critical-authentication-bypass-vmware-vcenter>) (Rapid7, 2026-11-19) and 1 more
- Details: [CVE-2026-123890 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-123890>)

### CVE-2024-10441: Synology DiskStation Manager (DSM)

File storage (Synology). **Synology DiskStation Manager (DSM) Improper Encoding or Escaping of Output Vulnerability.** Synology DSM contains an improper encoding or escaping of output vulnerability in the system plugin daemon in Synology BeeStation OS (BSM) that could allow a remote attacker to execute arbitrary code via unspecified vectors.

- Exploited: CISA listed it on 2026-11-18. Used in ransomware attacks.
- Vendor advisory: [www.synology.com](<https://www.synology.com/zh-tw/security/advisory/Synology_SA_24_20>)
- Reported by: [Synology warns of C3RB3R ransomware attacks targeting NAS devices](<https://www.bleepingcomputer.com/news/security/synology-warns-customers-of-ongoing-c3rb3r-ransomware-attacks/>) (BleepingComputer, 2026-11-02)
- Details: [CVE-2024-10441 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2024-10441>)

### CVE-2026-111560: Barracuda Networks Multiple Products

Email security gateway or other appliance (Barracuda). **Barracuda Networks Multiple Products OS Command Injection Vulnerability.** Barracuda Networks Email Security Gateway (ESG), Load Balancer, Application Delivery Controller (ADC), Message Archiver (BMA), WAF Control Center (WCC), Web Application Firewall (WAF), and Web Security Gateway (WSG) contain an OS command injection vulnerability. This vulnerability could allow an authenticated administrator to inject OS commands that execute with root privileges when the crafted timezone value is subsequently processed. This vulnerability can be chained with CVE-2026-116606

- Exploited: CISA listed it on 2026-11-10.
- Vendor advisory: [trust.barracuda.com](<https://trust.barracuda.com/security/pre-authentication-authorization-bypass-command-injection>), [github.com](<https://github.com/mandiant/Vulnerability-Disclosures/blob/master/2026/MNDT-2026-0041.md>)
- Reported by: [Hackers now exploit critical Barracuda ESG flaws to gain root access](<https://www.bleepingcomputer.com/news/security/hackers-exploit-barracuda-email-security-gateway-flaws-to-get-root-access/>) (BleepingComputer, 2026-11-10); [9th November – Threat Intelligence Report](<https://research.checkpoint.com/2026/9th-november-threat-intelligence-report/>) (Check Point Research, 2026-11-09); [Barracuda warns of critical flaws allowing root access to devices](<https://www.bleepingcomputer.com/news/security/barracuda-warns-of-critical-flaws-allowing-root-access-to-devices/>) (BleepingComputer, 2026-11-03)
- Details: [CVE-2026-111560 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-111560>)

### CVE-2026-116606: Barracuda Networks Barracuda Email Security Gateway (ESG)

Email security gateway or other appliance (Barracuda). **Barracuda Networks Email Security Gateway (ESG) Authentication Bypass Using an Alternate Path or Channel Vulnerability.** Barracuda Networks Email Security Gateway (ESG) contains an authentication bypass using an alternate path or channel that could allow an unauthenticated remote attacker to invoke a configuration-import function and restore a crafted, compatible backup archive, resulting in unauthorized modification of the appliance’s global configuration. This vulnerability can be chained with CVE-2026-111560.

- Exploited: CISA listed it on 2026-11-10.
- Vendor advisory: [trust.barracuda.com](<https://trust.barracuda.com/security/pre-authentication-authorization-bypass-command-injection>), [github.com](<https://github.com/mandiant/Vulnerability-Disclosures/blob/master/2026/MNDT-2026-0042.md>)
- Reported by: [Hackers now exploit critical Barracuda ESG flaws to gain root access](<https://www.bleepingcomputer.com/news/security/hackers-exploit-barracuda-email-security-gateway-flaws-to-get-root-access/>) (BleepingComputer, 2026-11-10); [9th November – Threat Intelligence Report](<https://research.checkpoint.com/2026/9th-november-threat-intelligence-report/>) (Check Point Research, 2026-11-09); [Barracuda warns of critical flaws allowing root access to devices](<https://www.bleepingcomputer.com/news/security/barracuda-warns-of-critical-flaws-allowing-root-access-to-devices/>) (BleepingComputer, 2026-11-03)
- Details: [CVE-2026-116606 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-116606>)

## Older flaws, exploited again

CISA listed these earlier, and at least 2 publishers named them in the last 30 days: devices never updated, or past their end of life, are the targets.

### CVE-2024-40711: Veeam Backup & Replication

Backup server (Veeam). **Veeam Backup and Replication Deserialization Vulnerability.** Veeam Backup and Replication contains a deserialization vulnerability allowing an unauthenticated user to perform remote code execution.

- Exploited: CISA listed it on 2024-10-17. Used in ransomware attacks.
- Vendor advisory: [www.veeam.com](<https://www.veeam.com/kb4649>)
- Reported by: [Hackers now exploiting critical Veeam flaws patched in August](<https://www.bleepingcomputer.com/news/security/hackers-now-exploiting-critical-veeam-flaws-patched-in-august/>) (BleepingComputer, 2026-12-04); [Ransomware at the hypervisor layer: how attackers use ESXi and vCenter features for malicious purposes](<https://securelist.com/esxi-ransomware/121959/>) (Securelist, 2026-11-13)
- Details: [CVE-2024-40711 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2024-40711>)

### CVE-2025-25257: Fortinet FortiWeb

Firewall, VPN or other appliance (Fortinet). **Fortinet FortiWeb SQL Injection Vulnerability.** Fortinet FortiWeb contains a SQL injection vulnerability that may allow an unauthenticated attacker to execute unauthorized SQL code or commands via crafted HTTP or HTTPs requests.

- Exploited: CISA listed it on 2025-07-18.
- Vendor advisory: [fortiguard.fortinet.com](<https://fortiguard.fortinet.com/psirt/FG-IR-25-151>)
- Reported by: [Exploits and vulnerabilities in Q3 2026](<https://securelist.com/vulnerabilities-and-exploits-in-q3-2026/122124/>) (Securelist, 2026-12-01); [Inside The Server: 14 Months of Offensive Cyber Operations Targeting Europe](<https://www.group-ib.com/blog/offensive-cyber-operations-europe/>) (Group-IB, 2026-11-11); [Break the silence: Kazakhstan-nexus UAT-6275 targets CIS government organizations](<https://blog.talosintelligence.com/break-the-silence-kazakhstan-nexus-uat-6275-targets-cis-government-organizations/>) (Cisco Talos, 2026-10-14)
- Details: [CVE-2025-25257 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2025-25257>)

### CVE-2026-0257: Palo Alto Networks PAN-OS

Firewall or VPN (Palo Alto Networks). **Palo Alto Networks PAN-OS Authentication Bypass Vulnerability.** Palo Alto Networks PAN-OS contains an authentication bypass vulnerability that allows attackers to bypass security restrictions and establish an unauthorized VPN connection.

- Exploited: CISA listed it on 2026-05-29. Used in ransomware attacks.
- Vendor advisory: [security.paloaltonetworks.com](<https://security.paloaltonetworks.com/CVE-2026-0257>)
- Reported by: [Exploits and vulnerabilities in Q3 2026](<https://securelist.com/vulnerabilities-and-exploits-in-q3-2026/122124/>) (Securelist, 2026-12-01); [NGINX HTTP/2 Use-After-Free: CVE-2026-123633](<https://unit42.paloaltonetworks.com/cve-2026-123633-nginx-http2-vulnerability/>) (Unit 42, 2026-11-24); [GhostFrame: A new ESXi Implant Linked to Settra Ransomware](<https://www.recordedfuture.com/blog/ghostframe-esxi-implant-settra-ransomware>) (Recorded Future Insikt Group, 2026-11-10); [IT threat evolution in Q3 2026. Non-mobile statistics](<https://securelist.com/malware-report-q3-2026-pc-iot-statistics/121843/>) (Securelist, 2026-11-10); [October 2026 CVE Landscape](<https://www.recordedfuture.com/blog/october-2026-cve-landscape>) (Recorded Future Insikt Group, 2026-11-06) and 5 more
- Details: [CVE-2026-0257 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-0257>)

### CVE-2026-19868: SonicWall SonicOS SSLVPN

Firewall, VPN or other appliance (SonicWall). **SonicWall SonicOS SSLVPN Use of Single-factor Authentication Vulnerability.** SonicWall SonicOS SSLVPN contains a use of single-factor authentication vulnerability that may allow a user with valid credentials for an alternate authentication method to bypass SAML authentication controls. Successful exploitation may also bypass SAML-enforced multi-factor authentication (MFA).

- Exploited: CISA listed it on 2026-11-06.
- Vendor advisory: [psirt.global.sonicwall.com](<https://psirt.global.sonicwall.com/vuln-detail/SNWLID-2026-0014>)
- Reported by: [InfraTrust warns of exploited supply chain flaws in network appliances](<https://www.bleepingcomputer.com/news/security/infratrust-warns-of-exploited-supply-chain-flaws-in-network-appliances/>) (BleepingComputer, 2026-11-25); [9th November – Threat Intelligence Report](<https://research.checkpoint.com/2026/9th-november-threat-intelligence-report/>) (Check Point Research, 2026-11-09); [SonicWall warns of new SSL-VPN MFA bypass flaw exploited in attacks](<https://www.bleepingcomputer.com/news/security/sonicwall-warns-of-new-ssl-vpn-mfa-bypass-flaw-exploited-in-attacks/>) (BleepingComputer, 2026-11-07)
- Details: [CVE-2026-19868 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-19868>)

### CVE-2021-21972: VMware vCenter Server

Virtual server host or its management console (VMware ESXi, vCenter). **VMware vCenter Server Remote Code Execution Vulnerability.** VMware vCenter Server vSphere Client contains a remote code execution vulnerability in a vCenter Server plugin which allows an attacker with network access to port 443 to execute commands with unrestricted privileges on the underlying operating system.

- Exploited: CISA listed it on 2021-11-03. Used in ransomware attacks.
- Reported by: [Hackers compromise Check Point Servers in 22 organizations](<https://www.bleepingcomputer.com/news/security/hackers-compromise-check-point-servers-in-22-organizations/>) (BleepingComputer, 2026-11-24); [Ransomware at the hypervisor layer: how attackers use ESXi and vCenter features for malicious purposes](<https://securelist.com/esxi-ransomware/121959/>) (Securelist, 2026-11-13)
- Details: [CVE-2021-21972 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2021-21972>)

### CVE-2023-34048: VMware vCenter Server

Virtual server host or its management console (VMware ESXi, vCenter). **VMware vCenter Server Out-of-Bounds Write Vulnerability.** VMware vCenter Server contains an out-of-bounds write vulnerability in the implementation of the DCERPC protocol that allows an attacker to conduct remote code execution.

- Exploited: CISA listed it on 2024-01-22.
- Vendor advisory: [www.vmware.com](<https://www.vmware.com/security/advisories/VMSA-2023-0023.html>)
- Reported by: [Hackers compromise Check Point Servers in 22 organizations](<https://www.bleepingcomputer.com/news/security/hackers-compromise-check-point-servers-in-22-organizations/>) (BleepingComputer, 2026-11-24); [Ransomware at the hypervisor layer: how attackers use ESXi and vCenter features for malicious purposes](<https://securelist.com/esxi-ransomware/121959/>) (Securelist, 2026-11-13)
- Details: [CVE-2023-34048 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2023-34048>)

### CVE-2026-102764: BeyondTrust Remote Support

Remote support (BeyondTrust). **BeyondTrust Remote Support Authentication Bypass by Spoofing Vulnerability.** BeyondTrust Remote Support contains an authentication bypass by spoofing vulnerability that could allow a remote attacker to perform file operations on the appliance.

- Exploited: CISA listed it on 2026-10-16.
- Vendor advisory: [www.beyondtrust.com](<https://www.beyondtrust.com/trust-center/security-advisories/bt26-05>)
- Reported by: [Patching vCenter Zero-Day Is Only Step One](<https://cyble.com/blog/cve-2026-123890-vcenter-zero-day-patching/>) (Cyble, 2026-11-24); [Metasploit Wrap Up: Breaking Zimbra's Identity Boundaries](<https://www.rapid7.com/blog/post/pt-metasploit-wrap-up-breaking-zimbra-s-identity-boundaries>) (Rapid7, 2026-11-20); [VMware patches vCenter zero-day exploited in attacks since September](<https://www.bleepingcomputer.com/news/security/vmware-patches-vcenter-zero-day-exploited-in-attacks-since-september/>) (BleepingComputer, 2026-11-20); [ARMORY CASTLE Exploits vSphere](<https://cloud.google.com/blog/topics/threat-intelligence/armory-castle-exploits-vsphere/>) (Google Threat Intelligence / Mandiant, 2026-11-19); [October 2026 CVE Landscape](<https://www.recordedfuture.com/blog/october-2026-cve-landscape>) (Recorded Future Insikt Group, 2026-11-06) and 5 more
- Details: [CVE-2026-102764 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-102764>)

### CVE-2026-84869: ConnectWise ScreenConnect

Remote support or IT management (ConnectWise). **ConnectWise ScreenConnect Improper Privilege Management and Missing Authorization Vulnerability.** ConnectWise ScreenConnect contains both an improper privilege management and missing authorization vulnerability that may allow an attacker to transfer and execute files through an active remote session without authorization or host confirmation.

- Exploited: CISA listed it on 2026-09-11.
- Vendor advisory: [www.connectwise.com](<https://www.connectwise.com/company/trust/security-bulletins/2026-09-08-screenconnect-bulletin>)
- Reported by: [A Buffet of ClickFix: Lures, Infrastructure & Payloads](<https://www.huntress.com/blog/tradecraft-tuesday-clickfix-lures-and-infrastructure>) (Huntress, 2026-11-23); [What Business Email Compromise (BEC) Looks Like & How to Catch It](<https://www.huntress.com/blog/what-bec-looks-like>) (Huntress, 2026-11-18); [Huntress Delivers 24/7 Response for Microsoft Defender Incidents Across Endpoints and Microsoft 365](<https://www.huntress.com/blog/huntress-response-for-microsoft-defender-incidents-across-endpoints-and-microsoft-365>) (Huntress, 2026-11-17); [New Huntress Security Insights Report & Reporting Center](<https://www.huntress.com/blog/security-insights-report>) (Huntress, 2026-11-16); [CVE-2026-84869 in ScreenConnect Exploited to Run Malicious Files on MSP Technician Accounts](<https://www.huntress.com/blog/cve-2026-84869-screenconnect-technician-exploitation>) (Huntress, 2026-11-16) and 9 more
- Details: [CVE-2026-84869 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-84869>)

---

Published by WatchmanHQ (https://watchmanhq.com). Free, best effort, provided as is, with no warranty of any kind.
Check the vendor's advisory before you change a device. CISA's catalog is public domain (CC0); these alerts are CC BY 4.0: credit WatchmanHQ.
