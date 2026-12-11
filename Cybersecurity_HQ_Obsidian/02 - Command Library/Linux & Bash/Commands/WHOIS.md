# 📝 WHOIS — Cybersecurity Notes

## 1. What is WHOIS?

WHOIS is a query protocol and lookup service used to retrieve registration information about domain names and certain IP address resources.

Purpose: To gather information about a domain and its registration during cybersecurity reconnaissance.

## 2. Basic Command

```
whois example.com
```

This queries a WHOIS service and displays available registration information about the domain.

Example:

```
whois google.com
```

## 3. Important Information in WHOIS Results

|Field|Meaning|
|---|---|
|`Registrar`|Company through which the domain was registered|
|`Registrant`|Person or organization that registered the domain, if disclosed|
|`Creation Date`|Date the domain was first registered|
|`Updated Date`|Date the registration information was last updated|
|`Expiry Date`|Date the domain registration is scheduled to expire|
|`Name Server`|DNS servers associated with the domain|
|`Status`|Current registration or transfer restrictions|
|`Registrant Organization`|Organization associated with the registration, if available|

Note: Some information may be hidden due to privacy protection, registry policies, or data protection laws.

## 4. Common WHOIS Commands

|Command|Purpose|
|---|---|
|`whois example.com`|Retrieve domain registration information|
|`whois google.com`|Look up Google's domain registration|
|`whois 8.8.8.8`|Find registration/allocation information for an IP address|
|`whois 1.1.1.1`|Check IP address allocation information|

The availability and output of the `whois` command depend on your operating system and installed tools.

## 5. WHOIS in Bug Bounty Reconnaissance 🔎

WHOIS helps you:

1. Identify ownership: Find the organization associated with a domain.
    
2. Check domain age: Review its creation date.
    
3. Identify infrastructure clues: Discover associated name servers and registrar information.
    
4. Investigate IP ownership: Identify the organization responsible for an IP address range.
    
5. Support scope verification: Gather clues about whether a domain or IP range belongs to the target organization.
    

WHOIS information is useful for reconnaissance, but it does not independently prove that an asset is in scope for a bug bounty program.

## 6. WHOIS vs NSLOOKUP

|Feature|WHOIS|NSLOOKUP|
|---|---|---|
|Main purpose|Registration and allocation information|DNS queries|
|Finds IP addresses|Not its primary purpose|Yes|
|Shows registrar|Usually|No|
|Shows domain creation date|Often|No|
|Retrieves DNS records|Not its primary purpose|Yes|
|Useful for recon|Ownership and registration clues|DNS and infrastructure details|

## 7. Practical Exercise

Run these commands in your terminal:

```
whois example.com
whois google.com
whois 8.8.8.8
```

Observe the registrar, dates, name servers, and organization information.

### Remember this

WHOIS = Domain and IP registration lookup used to gather ownership and registration information during reconnaissance.

Quick revision:

- `whois` → Who registered or manages the resource?
    
- `nslookup` → What DNS information does the domain return?
    
- Both → Useful starting points for authorized reconnaissance.