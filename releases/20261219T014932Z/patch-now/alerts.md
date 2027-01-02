# Patch now

WatchmanHQ patch-now alerts, release 20261219T014932Z, built 2026-12-19 01:49 UTC.

Flaws attackers are exploiting, in equipment small firms and their IT providers run. Each one is in CISA's Known Exploited Vulnerabilities catalog, so attackers are already using it, and a report we read names it. Newest first.

**If you run one of these:** Install the vendor's update, or its workaround until there is one, then follow the advisory's steps to look for signs of compromise: an update closes the hole, it does not remove an attacker who got in first. If the device gets no more updates (past its end of life), take it off the internet and replace it.

34 alerts: 17 newly exploited, 17 older. [CISA catalog](<https://www.cisa.gov/known-exploited-vulnerabilities-catalog>) version 2026.12.18, read 2026-12-19.

## Newly exploited

CISA added these to its catalog in the last 30 days.

### CVE-2026-123890: Broadcom VMware vCenter

Virtual server host or its management console (VMware ESXi, vCenter). **VMWare vCenter Authentication Bypass Using an Alternate Path or Channel Vulnerability.** Broadcom VMware vCenter contains an authentication bypass using an alternate path or channel vulnerability in the VMware Directory Service that allows an unauthenticated attacker with network access to vCenter to bypass authentication and gain unauthorized access to the system.

- Exploited: CISA listed it on 2026-11-20.
- Vendor advisory: [support.broadcom.com](<https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39495>)
- Reported by: [Metasploit Wrapup: NemesIIS, PHP2Shell, and a plugin to use NVIDIA’s garak scanner straight from Metasploit](<https://www.rapid7.com/blog/post/pt-metasploit-wrapup-nemesiis-php2shell-nvidia-garak-plugin>) (Rapid7, 2026-12-18); [CISA: Ransomware gangs now exploiting VMware auth bypass flaw](<https://www.bleepingcomputer.com/news/security/cisa-vmware-auth-bypass-flaw-now-exploited-in-ransomware-attacks/>) (BleepingComputer, 2026-12-16); [November 2026 CVE Landscape](<https://www.recordedfuture.com/blog/november-2026-cve-landscape>) (Recorded Future Insikt Group, 2026-12-09); [CVE-2026-123903: Critical VMware Directory Service Authentication Bypass affects vCenter](<https://www.rapid7.com/blog/post/etr-cve-2026-123903-critical-vmware-directory-service-authentication-bypass-affects-vcenter>) (Rapid7, 2026-11-25); [Rapid7 Analysis: VMware vCenter SRP Authentication Bypass to Root (CVE-2026-123890)](<https://www.rapid7.com/blog/post/ra-rapid7-analysis-vmware-vcenter-srp-authentication-bypass-to-root-cve-2026-123890>) (Rapid7, 2026-11-24) and 4 more
- Details: [CVE-2026-123890 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-123890>)

### CVE-2026-151754: Barracuda Networks Email Security Gateway (ESG)

Email security gateway or other appliance (Barracuda). **Barracuda Email Security Gateway OS Command Injection Vulnerability.** Barracuda Email Security Gateway (ESG) contains an OS command injection vulnerability that allows an unauthenticated remote attacker with access to the web interface to execute arbitrary operating system commands. Successful exploitation may result in root-level access to the appliance.

- Exploited: CISA listed it on 2026-12-17.
- Vendor advisory: [trust.barracuda.com](<https://trust.barracuda.com/security/cve-2026-151754>)
- Reported by: [New Barracuda ESG vulnerability exploited in zero-day attacks](<https://www.bleepingcomputer.com/news/security/barracuda-patches-security-gateway-zero-day-exploited-in-attacks/>) (BleepingComputer, 2026-12-18)
- Details: [CVE-2026-151754 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-151754>)

### CVE-2026-123903: Broadcom VMware vCenter Server

Virtual server host or its management console (VMware ESXi, vCenter). **Broadcom VMware vCenter Server Improper Authentication Vulnerability.** Broadcom VMware vCenter Server contains an improper authentication vulnerability in VMware Directory Service (vmdir). An unauthenticated remote attacker with network access to the affected service can bypass authentication and perform unauthorized privileged directory operations, potentially allowing administrator account creation and access to sensitive vCenter SSO information.

- Exploited: CISA listed it on 2026-12-15.
- Vendor advisory: [support.broadcom.com](<https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39626>)
- Reported by: [CISA warns of critical VMware vCenter Server flaw exploited in attacks](<https://www.bleepingcomputer.com/news/security/cisa-warns-of-critical-vmware-vcenter-server-flaw-exploited-in-attacks/>) (BleepingComputer, 2026-12-16); [30th November – Threat Intelligence Report](<https://research.checkpoint.com/2026/30th-november-threat-intelligence-report/>) (Check Point Research, 2026-11-30); [CVE-2026-123903: Critical VMware Directory Service Authentication Bypass affects vCenter](<https://www.rapid7.com/blog/post/etr-cve-2026-123903-critical-vmware-directory-service-authentication-bypass-affects-vcenter>) (Rapid7, 2026-11-25)
- Details: [CVE-2026-123903 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-123903>)

### CVE-2026-131524: Cisco Secure Firewall Adaptive Security Appliance (ASA) Software and Secure Firewall Threat Defense (FTD) Software

Firewall, VPN or office router (Cisco). **Cisco Secure Firewall Adaptive Security Appliance (ASA) Software and Secure Firewall Threat Defense (FTD) Software Heap-based Buffer Overflow Vulnerability.** Cisco Secure Firewall ASA Software and Secure Firewall FTD Software contain a heap-based buffer overflow vulnerability that could allow an unauthenticated, remote attacker to execute arbitrary code on an affected device.

- Exploited: CISA listed it on 2026-12-16.
- Vendor advisory: [sec.cloudapps.cisco.com](<https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-vpn-rce-r4rHZ4QV>)
- Reported by: [CVE-2026-131524, Critical RCE Vulnerability in Cisco ASA and FTD](<https://www.rapid7.com/blog/post/etr-cve-2026-131524-critical-rce-vulnerability-in-cisco-asa-and-ftd>) (Rapid7, 2026-12-16); [Cisco warns of max severity ASA, FTD firewall flaw exploited in attacks](<https://www.bleepingcomputer.com/news/security/cisco-warns-of-max-severity-asa-ftd-firewall-flaw-exploited-in-attacks/>) (BleepingComputer, 2026-12-16)
- Details: [CVE-2026-131524 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-131524>)

### CVE-2026-142383: Fortinet FortiWeb

Firewall, VPN or other appliance (Fortinet). **Fortinet FortiWeb Path Traversal Vulnerability.** Fortinet FortiWeb contains a path traversal vulnerability in the GUI that may allow an unauthenticated remote attacker to bypass authentication and execute requests as an administrator.

- Exploited: CISA listed it on 2026-12-16.
- Vendor advisory: [www.fortiguard.com](<https://www.fortiguard.com/psirt/FG-IR-26-280>)
- Reported by: [Hackers exploit critical FortiWeb flaw to create rogue admin accounts](<https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-fortiweb-flaw-to-create-rogue-admin-accounts/>) (BleepingComputer, 2026-12-16)
- Details: [CVE-2026-142383 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-142383>)

### CVE-2026-58072: Veeam Service Provider Console

Backup server (Veeam). **Veeam Service Provider Console Path Traversal Vulnerability.** Veeam Service Provider Console contains a path traversal vulnerability that could allow an attacker to write arbitrary files to the management server, potentially resulting in remote code execution.

- Exploited: CISA listed it on 2026-12-16.
- Vendor advisory: [www.veeam.com](<https://www.veeam.com/kb4893>)
- Reported by: [Hackers now exploiting critical Veeam flaws patched in August](<https://www.bleepingcomputer.com/news/security/hackers-now-exploiting-critical-veeam-flaws-patched-in-august/>) (BleepingComputer, 2026-12-04)
- Details: [CVE-2026-58072 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-58072>)

### CVE-2026-58073: Veeam Service Provider Console

Backup server (Veeam). **Veeam Service Provider Console Authentication Bypass Using an Alternate Path or Channel Vulnerability.** Veeam Service Provider Console contains an authentication bypass using an alternate path or channel vulnerability that could allow an unauthenticated attacker to impersonate a managed agent and obtain that agent’s credentials.

- Exploited: CISA listed it on 2026-12-16.
- Vendor advisory: [www.veeam.com](<https://www.veeam.com/kb4893>)
- Reported by: [Hackers now exploiting critical Veeam flaws patched in August](<https://www.bleepingcomputer.com/news/security/hackers-now-exploiting-critical-veeam-flaws-patched-in-august/>) (BleepingComputer, 2026-12-04)
- Details: [CVE-2026-58073 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-58073>)

### CVE-2026-147577: Fortinet FortiAnalyzer and FortiManager

Firewall, VPN or other appliance (Fortinet). **Fortinet FortiAnalyzer and FortiManager Improper Authentication Vulnerability.** Fortinet FortiAnalyzer and FortiManager contain an improper authentication vulnerability that allows an unauthenticated attacker to execute administrative commands on the affected device via crafted HTTP or HTTPS requests.

- Exploited: CISA listed it on 2026-12-10.
- Vendor advisory: [www.fortiguard.com](<https://www.fortiguard.com/psirt/FG-IR-26-290>)
- Reported by: [14th December– Threat Intelligence Report](<https://research.checkpoint.com/2026/14th-december-threat-intelligence-report/>) (Check Point Research, 2026-12-14); [Fortinet warns of critical FortiManager flaw exploited in attacks](<https://www.bleepingcomputer.com/news/security/fortinet-warns-of-critical-fortimanager-flaw-exploited-in-attacks/>) (BleepingComputer, 2026-12-10)
- Details: [CVE-2026-147577 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-147577>)

### CVE-2026-0342: Palo Alto Networks PAN-OS

Firewall or VPN (Palo Alto Networks). **Palo Alto PAN-OS Improper Verification of Cryptographic Signature Vulnerability.** Palo Alto Networks PAN-OS contains an improper verification of cryptographic signature vulnerability in SAML authentication that allows an unauthenticated attacker to cause a denial of service or cause the affected firewall to make unauthorized requests to internal services.

- Exploited: CISA listed it on 2026-12-10.
- Vendor advisory: [security.paloaltonetworks.com](<https://security.paloaltonetworks.com/CVE-2026-0342>)
- Reported by: [New Palo Alto Networks PAN-OS flaw actively targeted in attacks](<https://www.bleepingcomputer.com/news/security/new-palo-alto-networks-pan-os-flaw-actively-targeted-in-attacks/>) (BleepingComputer, 2026-12-10)
- Details: [CVE-2026-0342 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-0342>)

### CVE-2026-145693: Microsoft Exchange Server

Email server (Microsoft Exchange). **Microsoft Exchange Server Improper Neutralization of Input During Web Page Generation (Cross-site Scripting) Vulnerability.** Microsoft Exchange Server contains an improper neutralization of input during web page generation vulnerability in Outlook on the web. An unauthenticated attacker can send a specially crafted email that, when viewed by a user in OWA, can execute attacker-controlled script in the user's session, allowing the attacker to read or send mail as that user.

- Exploited: CISA listed it on 2026-12-07.
- Vendor advisory: [msrc.microsoft.com](<https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145693>), [techcommunity.microsoft.com](<https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588>)
- Reported by: [Critical NemesIIS Microsoft flaw now widely exploited in attacks](<https://www.bleepingcomputer.com/news/security/critical-nemesiis-microsoft-flaw-now-widely-exploited-in-attacks/>) (BleepingComputer, 2026-12-10); [Planning for the holidays, and your next cybersecurity event](<https://blog.talosintelligence.com/planning-for-the-holidays-and-your-next-cybersecurity-event/>) (Cisco Talos, 2026-12-10); [Update Windows now to fix a flaw that lets attackers bypass sign-in](<https://www.malwarebytes.com/blog/bugs/2026/12/update-windows-now-to-fix-a-flaw-that-lets-attackers-bypass-sign-in>) (Malwarebytes Labs, 2026-12-09); [Microsoft Patches 1,300+ Flaws, Warns of Exchange Zero-Day](<https://krebsonsecurity.com/2026/12/microsoft-patches-1300-flaws-warns-of-exchange-zero-day/>) (KrebsOnSecurity, 2026-12-09); [CISA orders feds to mitigate exploited Exchange flaw by Thursday](<https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-mitigate-exploited-exchange-flaw-by-thursday/>) (BleepingComputer, 2026-12-08) and 5 more
- Details: [CVE-2026-145693 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-145693>)

### CVE-2026-133275: Mitel MiCollab

Office phone system (Mitel). **Mitel MiCollab Unrestricted Upload of File with Dangerous Type Vulnerability.** Mitel MiCollab contains an unrestricted upload of file with dangerous type vulnerability in the Audio, Web and Video Conferencing (AWV) component due to insufficient file type validation that could allow an unauthenticated attacker to upload arbitrary files.

- Exploited: CISA listed it on 2026-11-25.
- Vendor advisory: [www.mitel.com](<https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012>)
- Reported by: [November 2026 CVE Landscape](<https://www.recordedfuture.com/blog/november-2026-cve-landscape>) (Recorded Future Insikt Group, 2026-12-09)
- Details: [CVE-2026-133275 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-133275>)

### CVE-2026-133303: Mitel MiCollab

Office phone system (Mitel). **Mitel MiCollab XML Injection Vulnerability.** Mitel MiCollab contains an XML injection vulnerability in its Audio, Web, and Video Conferencing (AWV) component that could allow an unauthenticated attacker to execute arbitrary commands using pre-staged malicious content.

- Exploited: CISA listed it on 2026-11-25.
- Vendor advisory: [www.mitel.com](<https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012>)
- Reported by: [November 2026 CVE Landscape](<https://www.recordedfuture.com/blog/november-2026-cve-landscape>) (Recorded Future Insikt Group, 2026-12-09)
- Details: [CVE-2026-133303 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-133303>)

### CVE-2026-133311: Mitel MiCollab

Office phone system (Mitel). **Mitel MiCollab Weak Authentication Vulnerability.** Mitel MiCollab contains a weak authentication vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an unauthenticated attacker to access sensitive information using a specific system-generated random identifier or pre-staged content.

- Exploited: CISA listed it on 2026-11-25.
- Vendor advisory: [www.mitel.com](<https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012>)
- Reported by: [November 2026 CVE Landscape](<https://www.recordedfuture.com/blog/november-2026-cve-landscape>) (Recorded Future Insikt Group, 2026-12-09)
- Details: [CVE-2026-133311 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-133311>)

### CVE-2026-133323: Mitel MiCollab

Office phone system (Mitel). **Mitel MiCollab OS Command Injection Vulnerability.** Mitel MiCollab contains an improper neutralization of special elements used in an OS command (OS command injection) vulnerability in its Audio, Web, and Video Conferencing (AWV) component that could allow an unauthenticated attacker to execute arbitrary system commands.

- Exploited: CISA listed it on 2026-11-25.
- Vendor advisory: [www.mitel.com](<https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012>)
- Reported by: [November 2026 CVE Landscape](<https://www.recordedfuture.com/blog/november-2026-cve-landscape>) (Recorded Future Insikt Group, 2026-12-09)
- Details: [CVE-2026-133323 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-133323>)

### CVE-2026-133324: Mitel MiCollab

Office phone system (Mitel). **Mitel MiCollab Not Failing Securely Vulnerability.** Mitel MiCollab contains a not failing securely vulnerability in the Audio, Web and Video Conferencing (AWV) component that could allow an unauthenticated attacker to bypass authentication controls and perform unauthorized actions.

- Exploited: CISA listed it on 2026-11-25.
- Vendor advisory: [www.mitel.com](<https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0012>)
- Reported by: [November 2026 CVE Landscape](<https://www.recordedfuture.com/blog/november-2026-cve-landscape>) (Recorded Future Insikt Group, 2026-12-09)
- Details: [CVE-2026-133324 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-133324>)

### CVE-2026-133469: Vates Xen Orchestra

Virtual server management (Xen Orchestra). **Vates Xen Orchestra Improper Validation of Specified Type of Input Vulnerability.** Vates Xen Orchestra contains an improper validation of specified type of input vulnerability that could allow an unauthenticated attacker to bypass authentication and perform actions with administrative privileges via a specially crafted authentication token containing an empty JSON object.

- Exploited: CISA listed it on 2026-11-25.
- Vendor advisory: [docs.vates.tech](<https://docs.vates.tech/security-advisories/advisories/2026/vates-sa-2026-062/>)
- Reported by: [November 2026 CVE Landscape](<https://www.recordedfuture.com/blog/november-2026-cve-landscape>) (Recorded Future Insikt Group, 2026-12-09)
- Details: [CVE-2026-133469 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-133469>)

### CVE-2026-134624: N-able MailAssure

IT management (N-able). **N-able MailAssure (SpamExperts) Server-Side Request Forgery (SSRF) Vulnerability.** N-able MailAssure (SpamExperts) contains a server-side request forgery vulnerability in the LDAP synchronization connection check that allows an authenticated API user to connect to arbitrary internal hosts and ports, determine which are reachable, and send crafted data to internal services.

- Exploited: CISA listed it on 2026-11-23.
- Vendor advisory: [me.n-able.com](<https://me.n-able.com/s/security-advisory/aArVy0000002mrlKAA>)
- Reported by: [November 2026 CVE Landscape](<https://www.recordedfuture.com/blog/november-2026-cve-landscape>) (Recorded Future Insikt Group, 2026-12-09); [30th November – Threat Intelligence Report](<https://research.checkpoint.com/2026/30th-november-threat-intelligence-report/>) (Check Point Research, 2026-11-30)
- Details: [CVE-2026-134624 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-134624>)

## Older flaws, exploited again

CISA listed these earlier, and at least 2 publishers named them in the last 30 days: devices never updated, or past their end of life, are the targets.

### CVE-2026-111560: Barracuda Networks Multiple Products

Email security gateway or other appliance (Barracuda). **Barracuda Networks Multiple Products OS Command Injection Vulnerability.** Barracuda Networks Email Security Gateway (ESG), Load Balancer, Application Delivery Controller (ADC), Message Archiver (BMA), WAF Control Center (WCC), Web Application Firewall (WAF), and Web Security Gateway (WSG) contain an OS command injection vulnerability. This vulnerability could allow an authenticated administrator to inject OS commands that execute with root privileges when the crafted timezone value is subsequently processed. This vulnerability can be chained with CVE-2026-116606

- Exploited: CISA listed it on 2026-11-10.
- Vendor advisory: [trust.barracuda.com](<https://trust.barracuda.com/security/pre-authentication-authorization-bypass-command-injection>), [github.com](<https://github.com/mandiant/Vulnerability-Disclosures/blob/master/2026/MNDT-2026-0041.md>)
- Reported by: [New Barracuda ESG vulnerability exploited in zero-day attacks](<https://www.bleepingcomputer.com/news/security/barracuda-patches-security-gateway-zero-day-exploited-in-attacks/>) (BleepingComputer, 2026-12-18); [November 2026 CVE Landscape](<https://www.recordedfuture.com/blog/november-2026-cve-landscape>) (Recorded Future Insikt Group, 2026-12-09); [Hackers now exploit critical Barracuda ESG flaws to gain root access](<https://www.bleepingcomputer.com/news/security/hackers-exploit-barracuda-email-security-gateway-flaws-to-get-root-access/>) (BleepingComputer, 2026-11-10); [9th November – Threat Intelligence Report](<https://research.checkpoint.com/2026/9th-november-threat-intelligence-report/>) (Check Point Research, 2026-11-09); [Barracuda warns of critical flaws allowing root access to devices](<https://www.bleepingcomputer.com/news/security/barracuda-warns-of-critical-flaws-allowing-root-access-to-devices/>) (BleepingComputer, 2026-11-03)
- Details: [CVE-2026-111560 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-111560>)

### CVE-2026-116606: Barracuda Networks Barracuda Email Security Gateway (ESG)

Email security gateway or other appliance (Barracuda). **Barracuda Networks Email Security Gateway (ESG) Authentication Bypass Using an Alternate Path or Channel Vulnerability.** Barracuda Networks Email Security Gateway (ESG) contains an authentication bypass using an alternate path or channel that could allow an unauthenticated remote attacker to invoke a configuration-import function and restore a crafted, compatible backup archive, resulting in unauthorized modification of the appliance’s global configuration. This vulnerability can be chained with CVE-2026-111560.

- Exploited: CISA listed it on 2026-11-10.
- Vendor advisory: [trust.barracuda.com](<https://trust.barracuda.com/security/pre-authentication-authorization-bypass-command-injection>), [github.com](<https://github.com/mandiant/Vulnerability-Disclosures/blob/master/2026/MNDT-2026-0042.md>)
- Reported by: [New Barracuda ESG vulnerability exploited in zero-day attacks](<https://www.bleepingcomputer.com/news/security/barracuda-patches-security-gateway-zero-day-exploited-in-attacks/>) (BleepingComputer, 2026-12-18); [November 2026 CVE Landscape](<https://www.recordedfuture.com/blog/november-2026-cve-landscape>) (Recorded Future Insikt Group, 2026-12-09); [Hackers now exploit critical Barracuda ESG flaws to gain root access](<https://www.bleepingcomputer.com/news/security/hackers-exploit-barracuda-email-security-gateway-flaws-to-get-root-access/>) (BleepingComputer, 2026-11-10); [9th November – Threat Intelligence Report](<https://research.checkpoint.com/2026/9th-november-threat-intelligence-report/>) (Check Point Research, 2026-11-09); [Barracuda warns of critical flaws allowing root access to devices](<https://www.bleepingcomputer.com/news/security/barracuda-warns-of-critical-flaws-allowing-root-access-to-devices/>) (BleepingComputer, 2026-11-03)
- Details: [CVE-2026-116606 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-116606>)

### CVE-2026-15409: SonicWall SMA1000 Appliances

Firewall, VPN or other appliance (SonicWall). **SonicWall SMA1000 Appliances Server-Side Request Forgery Vulnerability.** SonicWall SMA1000 Appliances contain a server-side request forgery vulnerability that could allow a remote unauthenticated attacker to potentially cause the appliance to make requests to unintended location.

- Exploited: CISA listed it on 2026-07-14. Used in ransomware attacks.
- Vendor advisory: [psirt.global.sonicwall.com](<https://psirt.global.sonicwall.com/vuln-detail/SNWLID-2026-0008>)
- Reported by: [SonicWall warns of critical SMA1000 flaw targeted in attacks](<https://www.bleepingcomputer.com/news/security/sonicwall-warns-of-critical-sma1000-flaw-targeted-in-attacks/>) (BleepingComputer, 2026-12-18); [Exploits and vulnerabilities in Q3 2026](<https://securelist.com/vulnerabilities-and-exploits-in-q3-2026/122124/>) (Securelist, 2026-12-01); [IT threat evolution in Q3 2026. Non-mobile statistics](<https://securelist.com/malware-report-q3-2026-pc-iot-statistics/121843/>) (Securelist, 2026-11-10); [SonicWall warns of unpatched flaws in end-of-life GMS software](<https://www.bleepingcomputer.com/news/security/sonicwall-warns-of-unpatched-flaws-in-end-of-life-gms-software/>) (BleepingComputer, 2026-11-04); [Max severity SonicWall SMA1000 flaw now exploited in attacks](<https://www.bleepingcomputer.com/news/security/max-severity-sonicwall-sma1000-flaw-now-exploited-in-attacks/>) (BleepingComputer, 2026-10-09) and 3 more
- Details: [CVE-2026-15409 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-15409>)

### CVE-2023-20867: VMware Tools

Software inside each virtual machine (VMware Tools). **VMware Tools Authentication Bypass Vulnerability.** VMware Tools contains an authentication bypass vulnerability in the vgauth module. A fully compromised ESXi host can force VMware Tools to fail to authenticate host-to-guest operations, impacting the confidentiality and integrity of the guest virtual machine. An attacker must have root access over ESXi to exploit this vulnerability.

- Exploited: CISA listed it on 2023-06-23. Used in ransomware attacks.
- Vendor advisory: [www.vmware.com](<https://www.vmware.com/security/advisories/VMSA-2023-0013.html>)
- Reported by: [Pour one out for our incident response friends](<https://blog.talosintelligence.com/pour-one-out-for-our-incident-response-friends/>) (Cisco Talos, 2026-12-17); [CISA: Ransomware gangs now exploiting VMware auth bypass flaw](<https://www.bleepingcomputer.com/news/security/cisa-vmware-auth-bypass-flaw-now-exploited-in-ransomware-attacks/>) (BleepingComputer, 2026-12-16)
- Details: [CVE-2023-20867 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2023-20867>)

### CVE-2024-40766: SonicWall SonicOS

Firewall, VPN or other appliance (SonicWall). **SonicWall SonicOS Improper Access Control Vulnerability.** SonicWall SonicOS contains an improper access control vulnerability that could lead to unauthorized resource access and, under certain conditions, may cause the firewall to crash.

- Exploited: CISA listed it on 2024-09-09. Used in ransomware attacks.
- Vendor advisory: [psirt.global.sonicwall.com](<https://psirt.global.sonicwall.com/vuln-detail/SNWLID-2024-0015>), [www.sonicwall.com](<https://www.sonicwall.com/support/notices/gen-7-and-newer-sonicwall-firewalls-sslvpn-recent-threat-activity/kA1VN0000000RDG0A2>)
- Reported by: [Everyday Pests in the Huntress Tragic Quadrant \| Huntress](<https://www.huntress.com/blog/tragic-quadrant-everyday-pests>) (Huntress, 2026-12-17); [Akira ransomware disrupted in global takedown of 300 servers, domains](<https://www.bleepingcomputer.com/news/security/akira-ransomware-disrupted-in-global-takedown-of-300-servers-domains/>) (BleepingComputer, 2026-12-14)
- Details: [CVE-2024-40766 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2024-40766>)

### CVE-2023-34048: VMware vCenter Server

Virtual server host or its management console (VMware ESXi, vCenter). **VMware vCenter Server Out-of-Bounds Write Vulnerability.** VMware vCenter Server contains an out-of-bounds write vulnerability in the implementation of the DCERPC protocol that allows an attacker to conduct remote code execution.

- Exploited: CISA listed it on 2024-01-22.
- Vendor advisory: [www.vmware.com](<https://www.vmware.com/security/advisories/VMSA-2023-0023.html>)
- Reported by: [CISA: Ransomware gangs now exploiting VMware auth bypass flaw](<https://www.bleepingcomputer.com/news/security/cisa-vmware-auth-bypass-flaw-now-exploited-in-ransomware-attacks/>) (BleepingComputer, 2026-12-16); [November 2026 CVE Landscape](<https://www.recordedfuture.com/blog/november-2026-cve-landscape>) (Recorded Future Insikt Group, 2026-12-09); [Hackers compromise Check Point Servers in 22 organizations](<https://www.bleepingcomputer.com/news/security/hackers-compromise-check-point-servers-in-22-organizations/>) (BleepingComputer, 2026-11-24); [Ransomware at the hypervisor layer: how attackers use ESXi and vCenter features for malicious purposes](<https://securelist.com/esxi-ransomware/121959/>) (Securelist, 2026-11-13)
- Details: [CVE-2023-34048 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2023-34048>)

### CVE-2026-0257: Palo Alto Networks PAN-OS

Firewall or VPN (Palo Alto Networks). **Palo Alto Networks PAN-OS Authentication Bypass Vulnerability.** Palo Alto Networks PAN-OS contains an authentication bypass vulnerability that allows attackers to bypass security restrictions and establish an unauthorized VPN connection.

- Exploited: CISA listed it on 2026-05-29. Used in ransomware attacks.
- Vendor advisory: [security.paloaltonetworks.com](<https://security.paloaltonetworks.com/CVE-2026-0257>)
- Reported by: [NemesIIS: Critical Unauthenticated Vulnerability in Microsoft IIS ASP.NET Actively Exploited](<https://unit42.paloaltonetworks.com/nemesiis-cve-2026-142748/>) (Unit 42, 2026-12-10); [Exploits and vulnerabilities in Q3 2026](<https://securelist.com/vulnerabilities-and-exploits-in-q3-2026/122124/>) (Securelist, 2026-12-01); [NGINX HTTP/2 Use-After-Free: CVE-2026-123633](<https://unit42.paloaltonetworks.com/cve-2026-123633-nginx-http2-vulnerability/>) (Unit 42, 2026-11-24); [GhostFrame: A new ESXi Implant Linked to Settra Ransomware](<https://www.recordedfuture.com/blog/ghostframe-esxi-implant-settra-ransomware>) (Recorded Future Insikt Group, 2026-11-10); [IT threat evolution in Q3 2026. Non-mobile statistics](<https://securelist.com/malware-report-q3-2026-pc-iot-statistics/121843/>) (Securelist, 2026-11-10) and 6 more
- Details: [CVE-2026-0257 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-0257>)

### CVE-2026-88771: Citrix NetScaler

Remote access or file sharing (Citrix). **Citrix NetScaler Improper Input Validation Vulnerability.** Citrix NetScaler ADC and NetScaler Gateway contain an improper input validation vulnerability that could allow an unauthenticated attacker to execute arbitrary commands.

- Exploited: CISA listed it on 2026-09-27.
- Vendor advisory: [community.citrix.com](<https://community.citrix.com/techzone-blogs/110_security-updates/netscaler-adc-and-netscaler-gateway-security-bulletin-for-cve-2026-88771-through-cve-2026-88778>), [support.citrix.com](<https://support.citrix.com/support-home/kbsearch/article?articleNumber=CTX697096>), [support.citrix.com](<https://support.citrix.com/external/article/CTX694799/steps-to-take-if-netscaler-adc-is-suspec.html>)
- Reported by: [CVE-2026-142748: Pre-Authentication Remote Code Execution in IIS and ASP.NET Framework](<https://www.zscaler.com/blogs/security-research/cve-2026-142748-pre-authentication-remote-code-execution-iis-and-asp-net>) (Zscaler ThreatLabz, 2026-12-10); [NemesIIS: Critical Unauthenticated Vulnerability in Microsoft IIS ASP.NET Actively Exploited](<https://unit42.paloaltonetworks.com/nemesiis-cve-2026-142748/>) (Unit 42, 2026-12-10); [Incident Response at a Tipping Point: Why Agentic Attacks Demand Faster Decisions](<https://unit42.paloaltonetworks.com/incident-response-tipping-point/>) (Unit 42, 2026-12-01); [Black October and This Moment in Cybersecurity](<https://unit42.paloaltonetworks.com/black-october/>) (Unit 42, 2026-12-01); [NGINX HTTP/2 Use-After-Free: CVE-2026-123633](<https://unit42.paloaltonetworks.com/cve-2026-123633-nginx-http2-vulnerability/>) (Unit 42, 2026-11-24) and 18 more
- Details: [CVE-2026-88771 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-88771>)

### CVE-2021-21972: VMware vCenter Server

Virtual server host or its management console (VMware ESXi, vCenter). **VMware vCenter Server Remote Code Execution Vulnerability.** VMware vCenter Server vSphere Client contains a remote code execution vulnerability in a vCenter Server plugin which allows an attacker with network access to port 443 to execute commands with unrestricted privileges on the underlying operating system.

- Exploited: CISA listed it on 2021-11-03. Used in ransomware attacks.
- Reported by: [November 2026 CVE Landscape](<https://www.recordedfuture.com/blog/november-2026-cve-landscape>) (Recorded Future Insikt Group, 2026-12-09); [Hackers compromise Check Point Servers in 22 organizations](<https://www.bleepingcomputer.com/news/security/hackers-compromise-check-point-servers-in-22-organizations/>) (BleepingComputer, 2026-11-24); [Ransomware at the hypervisor layer: how attackers use ESXi and vCenter features for malicious purposes](<https://securelist.com/esxi-ransomware/121959/>) (Securelist, 2026-11-13)
- Details: [CVE-2021-21972 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2021-21972>)

### CVE-2021-26855: Microsoft Exchange Server

Email server (Microsoft Exchange). **Microsoft Exchange Server Remote Code Execution Vulnerability.** Microsoft Exchange Server contains an unspecified vulnerability that allows for remote code execution. This vulnerability is part of the ProxyLogon exploit chain.

- Exploited: CISA listed it on 2021-11-03. Used in ransomware attacks.
- Reported by: [November 2026 CVE Landscape](<https://www.recordedfuture.com/blog/november-2026-cve-landscape>) (Recorded Future Insikt Group, 2026-12-09); [Hackers compromise Check Point Servers in 22 organizations](<https://www.bleepingcomputer.com/news/security/hackers-compromise-check-point-servers-in-22-organizations/>) (BleepingComputer, 2026-11-24); [Inside Shadow-Earth-053: A China-Aligned Cyberespionage Campaign Against Government and Defense Sectors in Asia](<https://www.trendmicro.com/en_us/research/26/d/inside-shadow-earth-053.html>) (Trend Micro Research, 2026-04-30)
- Details: [CVE-2021-26855 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2021-26855>)

### CVE-2023-4966: Citrix NetScaler ADC and NetScaler Gateway

Remote access or file sharing (Citrix). **Citrix NetScaler ADC and NetScaler Gateway Buffer Overflow Vulnerability.** Citrix NetScaler ADC and NetScaler Gateway contain a buffer overflow vulnerability that allows for sensitive information disclosure when configured as a Gateway (VPN virtual server, ICA Proxy, CVPN, RDP Proxy) or AAA virtual server.

- Exploited: CISA listed it on 2023-10-18. Used in ransomware attacks.
- Vendor advisory: [www.netscaler.com](<https://www.netscaler.com/blog/news/cve-2023-4966-critical-security-update-now-available-for-netscaler-adc-and-netscaler-gateway/>), [support.citrix.com](<https://support.citrix.com/article/CTX579459/netscaler-adc-and-netscaler-gateway-security-bulletin-for-cve20234966-and-cve20234967>)
- Reported by: [November 2026 CVE Landscape](<https://www.recordedfuture.com/blog/november-2026-cve-landscape>) (Recorded Future Insikt Group, 2026-12-09); [Hackers compromise Check Point Servers in 22 organizations](<https://www.bleepingcomputer.com/news/security/hackers-compromise-check-point-servers-in-22-organizations/>) (BleepingComputer, 2026-11-24); [PHP2Shell Was Exploited Before the Patch](<https://www.sekoia.com/blog/php2shell-was-exploited-before-the-patch-expect-more-of-it>) (Sekoia, 2026-10-27); [BeyondTrust patches zero-day exploited in attacks since August](<https://www.bleepingcomputer.com/news/security/beyondtrust-patches-zero-day-exploited-in-attacks-since-august/>) (BleepingComputer, 2026-10-16)
- Details: [CVE-2023-4966 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2023-4966>)

### CVE-2024-21893: Ivanti Connect Secure, Policy Secure, and Neurons

VPN or device management (Ivanti). **Ivanti Connect Secure, Policy Secure, and Neurons Server-Side Request Forgery (SSRF) Vulnerability.** Ivanti Connect Secure (ICS, formerly known as Pulse Connect Secure), Ivanti Policy Secure, and Ivanti Neurons contain a server-side request forgery (SSRF) vulnerability in the SAML component that allows an attacker to access certain restricted resources without authentication.

- Exploited: CISA listed it on 2024-01-31. Used in ransomware attacks.
- Vendor advisory: [forums.ivanti.com](<https://forums.ivanti.com/s/article/KB-CVE-2023-46805-Authentication-Bypass-CVE-2024-21887-Command-Injection-for-Ivanti-Connect-Secure-and-Ivanti-Policy-Secure-Gateways?language=en_US>)
- Reported by: [November 2026 CVE Landscape](<https://www.recordedfuture.com/blog/november-2026-cve-landscape>) (Recorded Future Insikt Group, 2026-12-09); [Hackers compromise Check Point Servers in 22 organizations](<https://www.bleepingcomputer.com/news/security/hackers-compromise-check-point-servers-in-22-organizations/>) (BleepingComputer, 2026-11-24); [Ivanti patches two more Connect Secure zero-days chained in attacks](<https://www.bleepingcomputer.com/news/security/ivanti-patches-two-more-connect-secure-zero-days-chained-in-attacks/>) (BleepingComputer, 2026-11-02); [CISA warns admins to immediately fix Ivanti flaw exploited as zero-day](<https://www.bleepingcomputer.com/news/security/cisa-warns-admins-to-immediately-fix-ivanti-flaw-exploited-as-zero-day/>) (BleepingComputer, 2026-10-14); [Ivanti warns of Connect Secure zero-day exploited in attacks](<https://www.bleepingcomputer.com/news/security/ivanti-warns-of-connect-secure-zero-day-exploited-in-attacks/>) (BleepingComputer, 2026-10-13)
- Details: [CVE-2024-21893 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2024-21893>)

### CVE-2025-5777: Citrix NetScaler ADC and Gateway

Remote access or file sharing (Citrix). **Citrix NetScaler ADC and Gateway Out-of-Bounds Read Vulnerability.** Citrix NetScaler ADC and Gateway contain an out-of-bounds read vulnerability due to insufficient input validation. This vulnerability can lead to memory overread when the NetScaler is configured as a Gateway (VPN virtual server, ICA Proxy, CVPN, RDP Proxy) OR AAA virtual server.

- Exploited: CISA listed it on 2025-07-10. Used in ransomware attacks.
- Vendor advisory: [support.citrix.com](<https://support.citrix.com/support-home/kbsearch/article?articleNumber=CTX693420>)
- Reported by: [November 2026 CVE Landscape](<https://www.recordedfuture.com/blog/november-2026-cve-landscape>) (Recorded Future Insikt Group, 2026-12-09); [Hackers compromise Check Point Servers in 22 organizations](<https://www.bleepingcomputer.com/news/security/hackers-compromise-check-point-servers-in-22-organizations/>) (BleepingComputer, 2026-11-24)
- Details: [CVE-2025-5777 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2025-5777>)

### CVE-2026-123039: Check Point Multiple Products

Firewall, VPN or other appliance (Check Point). **Check Point Multiple Products Incorrect Permission Assignment for Critical Resource Vulnerability.** Check Point Firewall, Multi-Domain Security Management Server, Scalable Platforms, Security Gateway, and Security Management Server contain an incorrect permissions assignment for critical resources vulnerability when the Gaia OS DynamicCLI daemon runs as root and listens on a world-writable local socket without authenticating connecting processes. An authenticated local user can send a command to the socket and have it executed as root.

- Exploited: CISA listed it on 2026-11-13.
- Vendor advisory: [support.checkpoint.com](<https://support.checkpoint.com/results/sk/sk1000362>)
- Reported by: [November 2026 CVE Landscape](<https://www.recordedfuture.com/blog/november-2026-cve-landscape>) (Recorded Future Insikt Group, 2026-12-09); [InfraTrust warns of exploited supply chain flaws in network appliances](<https://www.bleepingcomputer.com/news/security/infratrust-warns-of-exploited-supply-chain-flaws-in-network-appliances/>) (BleepingComputer, 2026-11-25); [16th November – Threat Intelligence Report](<https://research.checkpoint.com/2026/16th-november-threat-intelligence-report/>) (Check Point Research, 2026-11-16); [Check Point warns of zero-day flaw exploited for root access](<https://www.bleepingcomputer.com/news/security/check-point-patches-zero-day-that-lets-hackers-get-root-access/>) (BleepingComputer, 2026-11-13); [Check Point gateways hacked via PHP2Shell to deploy VMware ESXi wiper](<https://www.bleepingcomputer.com/news/security/check-point-gateways-hacked-via-php2shell-to-deploy-vmware-esxi-wiper/>) (BleepingComputer, 2026-11-13) and 1 more
- Details: [CVE-2026-123039 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-123039>)

### CVE-2026-16232: Check Point SmartConsole

Firewall, VPN or other appliance (Check Point). **Check Point SmartConsole Improper Authentication Vulnerability.** Check Point SmartConsole contains an improper authentication vulnerability which could allow an unauthenticated remote attacker to obtain an application login token and use it to authenticate with full administrative privileges.

- Exploited: CISA listed it on 2026-07-22.
- Vendor advisory: [support.checkpoint.com](<https://support.checkpoint.com/results/sk/sk185169/>)
- Reported by: [November 2026 CVE Landscape](<https://www.recordedfuture.com/blog/november-2026-cve-landscape>) (Recorded Future Insikt Group, 2026-12-09); [Hackers compromise Check Point Servers in 22 organizations](<https://www.bleepingcomputer.com/news/security/hackers-compromise-check-point-servers-in-22-organizations/>) (BleepingComputer, 2026-11-24); [July 2026 CVE Landscape](<https://www.recordedfuture.com/blog/july-2026-cve-landscape>) (Recorded Future Insikt Group, 2026-08-07)
- Details: [CVE-2026-16232 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-16232>)

### CVE-2026-19868: SonicWall SonicOS SSLVPN

Firewall, VPN or other appliance (SonicWall). **SonicWall SonicOS SSLVPN Use of Single-factor Authentication Vulnerability.** SonicWall SonicOS SSLVPN contains a use of single-factor authentication vulnerability that may allow a user with valid credentials for an alternate authentication method to bypass SAML authentication controls. Successful exploitation may also bypass SAML-enforced multi-factor authentication (MFA).

- Exploited: CISA listed it on 2026-11-06.
- Vendor advisory: [psirt.global.sonicwall.com](<https://psirt.global.sonicwall.com/vuln-detail/SNWLID-2026-0014>)
- Reported by: [November 2026 CVE Landscape](<https://www.recordedfuture.com/blog/november-2026-cve-landscape>) (Recorded Future Insikt Group, 2026-12-09); [InfraTrust warns of exploited supply chain flaws in network appliances](<https://www.bleepingcomputer.com/news/security/infratrust-warns-of-exploited-supply-chain-flaws-in-network-appliances/>) (BleepingComputer, 2026-11-25); [9th November – Threat Intelligence Report](<https://research.checkpoint.com/2026/9th-november-threat-intelligence-report/>) (Check Point Research, 2026-11-09); [SonicWall warns of new SSL-VPN MFA bypass flaw exploited in attacks](<https://www.bleepingcomputer.com/news/security/sonicwall-warns-of-new-ssl-vpn-mfa-bypass-flaw-exploited-in-attacks/>) (BleepingComputer, 2026-11-07)
- Details: [CVE-2026-19868 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-19868>)

### CVE-2026-102764: BeyondTrust Remote Support

Remote support (BeyondTrust). **BeyondTrust Remote Support Authentication Bypass by Spoofing Vulnerability.** BeyondTrust Remote Support contains an authentication bypass by spoofing vulnerability that could allow a remote attacker to perform file operations on the appliance.

- Exploited: CISA listed it on 2026-10-16.
- Vendor advisory: [www.beyondtrust.com](<https://www.beyondtrust.com/trust-center/security-advisories/bt26-05>)
- Reported by: [Patching vCenter Zero-Day Is Only Step One](<https://cyble.com/blog/cve-2026-123890-vcenter-zero-day-patching/>) (Cyble, 2026-11-24); [Metasploit Wrap Up: Breaking Zimbra's Identity Boundaries](<https://www.rapid7.com/blog/post/pt-metasploit-wrap-up-breaking-zimbra-s-identity-boundaries>) (Rapid7, 2026-11-20); [VMware patches vCenter zero-day exploited in attacks since September](<https://www.bleepingcomputer.com/news/security/vmware-patches-vcenter-zero-day-exploited-in-attacks-since-september/>) (BleepingComputer, 2026-11-20); [ARMORY CASTLE Exploits vSphere](<https://cloud.google.com/blog/topics/threat-intelligence/armory-castle-exploits-vsphere/>) (Google Threat Intelligence / Mandiant, 2026-11-19); [October 2026 CVE Landscape](<https://www.recordedfuture.com/blog/october-2026-cve-landscape>) (Recorded Future Insikt Group, 2026-11-06) and 5 more
- Details: [CVE-2026-102764 at NVD](<https://nvd.nist.gov/vuln/detail/CVE-2026-102764>)

---

Published by WatchmanHQ (https://watchmanhq.com). Free, best effort, provided as is, with no warranty of any kind.
Check the vendor's advisory before you change a device. CISA's catalog is public domain (CC0); these alerts are CC BY 4.0: credit WatchmanHQ.
