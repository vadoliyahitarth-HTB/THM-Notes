**Pass the hash (PtH)** is ==a cybersecurity attack where an intruder authenticates to remote systems using a stolen password hash—most often an NTLM hash—instead of the actual plaintext password==. Because authentication protocols like NTLM accept the hash directly without requiring a password crack or guess, attackers can impersonate users and move laterally across a network. [[1](https://attack.mitre.org/techniques/T1550/002/), [2](https://en.wikipedia.org/wiki/Pass_the_hash), [3](https://www.proofpoint.com/us/threat-reference/pass-the-hash)]

How It Works

- **Initial Access:** An attacker gains a foothold on a machine, commonly via phishing, malware, or an unpatched vulnerability.
- **Hash Extraction:** With sufficient privileges (often local admin), they pull password hashes from memory or credential stores such as LSASS, the SAM database, or Active Directory (`ntds.dit`). 

- **Authentication & Lateral Movement:** They replay the hash directly to services (like SMB or RDP) on other machines using tools like Mimikatz, CrackMapExec, or Cobalt Strike. If the same account or local admin password is reused across hosts, access spreads quickly. [[1]
How to Defend Against It

- **Enforce Least Privilege:** Limit local administrator rights so attackers cannot easily dump credentials from memory.

- **Separate Admin Accounts:** Never use privileged or domain admin accounts to log into standard workstations or browse the web.

- **Use Unique Passwords (LAPS):** Avoid password reuse across machines and use solutions like Windows LAPS to randomize local admin passwords.

- **Enable Credential Guard & Protected Users:** Protect LSASS memory with Windows Credential Guard and add sensitive accounts to the Active Directory Protected Users group to restrict NTLM.

- **Phase Out NTLM & Rotate Credentials:** Move toward stronger authentication like Kerberos/MFA and rotate passwords when compromise is suspected. 