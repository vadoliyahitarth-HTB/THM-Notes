In cybersecurity, **dumping** usually refers to **credential dumping** (tracked as [MITRE ATT&CK Technique T1003](https://attack.mitre.org/techniques/T1003/)), where an attacker extracts login credentials—such as password hashes, Kerberos tickets, or plaintext passwords—from a compromised device's memory or storage. It is a post-exploitation technique used to escalate privileges and move laterally across a network without cracking passwords.

How It Works

- **Target locations:** Attackers often target the Windows Local Security Authority Subsystem Service (LSASS) process in memory, the Security Account Manager (SAM) database, registry hives, or browser/application caches. 
- **Design vs. bug:** Rather than exploiting a software vulnerability, dumping often relies on reading data that the operating system legitimately caches for single sign-on and authentication.
- **Common tools:** Attackers use tools like Mimikatz or LaZagne to extract hashes, tickets, and saved credentials, or utilities like ProcDump to dump process memory
  
Why Attackers Use It

- **Lateral movement:** Stolen credentials or hashes let attackers log into other machines on the network and pass-the-hash or reuse Kerberos tickets to reach higher-value servers. 

- **Privilege escalation:** If a high-privilege account (like a domain admin) is cached on a compromised host, dumping its credentials can give attackers broad control.

- **Ransomware and intrusions:** It is a staple step in ransomware attacks and broader intrusions to expand access before deploying payloads or exfiltrating data.
How to Defend Against It

- **Protect LSASS and credentials:** Enable protections like Credential Guard, Attack Surface Reduction (ASR) rules, and the Active Directory "Protected Users" group where supported. 
- **Limit privileges and caching:** Restrict administrative privileges, avoid logging privileged accounts into lower-security machines, and enforce least privilege.

- **Monitor suspicious access:** Watch for unauthorized processes reading LSASS memory or unusual credential access activity across endpoints and domain controllers.
_(Note: "Dumping" can also mean creating a memory dump or database dump during troubleshooting, forensics, or data exfiltration.)_