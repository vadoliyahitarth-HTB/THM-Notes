# 📝 NSLOOKUP — Cybersecurity Notes

## 1. What is NSLOOKUP?

NSLOOKUP (Name Server Lookup) is a command-line tool used to query DNS (Domain Name System) servers and retrieve information about domain names and IP addresses.

Purpose: To find the IP address associated with a domain and investigate DNS records during reconnaissance.

## 2. Basic Syntax

```
nslookup <domain>
```

Example:

```
nslookup google.com
```

This displays the DNS server used for the query and the IP address(es) returned for `google.com`.

## 3. Common NSLOOKUP Commands

|Command|Purpose|
|---|---|
|`nslookup google.com`|Find the IP address of a domain|
|`nslookup -type=A google.com`|Query IPv4 address records|
|`nslookup -type=AAAA google.com`|Query IPv6 address records|
|`nslookup -type=MX google.com`|Find mail servers|
|`nslookup -type=NS google.com`|Find authoritative name servers|
|`nslookup -type=TXT google.com`|Retrieve TXT records, sometimes including SPF information|
|`nslookup -type=CNAME www.example.com`|Check a domain's canonical name|
|`nslookup 8.8.8.8`|Perform a reverse DNS lookup|

Note: Reverse lookups depend on available PTR records, so an IP address may not return a hostname.

## 4. Important DNS Records

- A: Maps a domain to an IPv4 address.
    
- AAAA: Maps a domain to an IPv6 address.
    
- MX: Identifies mail servers for a domain.
    
- NS: Identifies the domain's name servers.
    
- CNAME: Creates an alias pointing to another domain name.
    
- TXT: Stores text information, often used for domain verification and email security policies.
    
- PTR: Maps an IP address to a hostname for reverse DNS lookup.
    

## 5. Interactive Mode

Run:

```
nslookup
```

You can then enter commands interactively:

```
> server 8.8.8.8
> set type=MX
> google.com
> exit
```

- `server 8.8.8.8` — Select Google's public DNS resolver.
    
- `set type=MX` — Query mail server records.
    
- `google.com` — Query the selected domain.
    
- `exit` — Leave interactive mode.
    

## 6. Use in Bug Bounty Reconnaissance 🔎

NSLOOKUP helps you:

1. Identify domain IP addresses.
    
2. Discover DNS and mail server information.
    
3. Examine TXT records for email security configurations.
    
4. Understand a target's DNS infrastructure.
    
5. Collect preliminary information before further authorized enumeration.
    

Limitation: NSLOOKUP does not automatically discover all subdomains. Tools such as `subfinder` and `amass` are more suitable for subdomain enumeration.

## 7. Quick Practical Exercise

Run these commands in your terminal:

```
nslookup example.com
nslookup -type=NS example.com
nslookup -type=MX example.com
nslookup -type=TXT example.com
```

Observe the differences between the returned records.

### Remember this

NSLOOKUP = DNS query tool used to resolve domains and inspect DNS records.

Keep these three commands ready in your TryHackMe notes:

```
nslookup domain.com
nslookup -type=NS domain.com
nslookup -type=MX domain.com
```

Use DNS enumeration only on systems you own or are authorized to assess.