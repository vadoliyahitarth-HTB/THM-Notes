# Nmap – The Basics

> Quick reference for host discovery, port scanning, service detection, timing and output.

## 1. Target Specification

|Format|Example|
|---|---|
|IP range|`192.168.1.1-10`|
|Subnet (CIDR)|`192.168.1.0/24`|
|Hostname|`example.thm`|

## 2. Host Discovery

|Option|Purpose|
|---|---|
|`-sn`|Discover live hosts without port scanning|
|`-sL`|List targets without scanning|
|`-PS[ports]`|TCP SYN discovery|
|`-PA[ports]`|TCP ACK discovery|
|`-PU[ports]`|UDP discovery|

```
nmap -sn 192.168.1.0/24
nmap -sL 192.168.1.0/24
```

**Important:**

- Local network → Nmap uses ARP requests.
    
- Remote network → Uses ICMP and TCP discovery probes.
    
- MAC addresses and vendors may appear during local scans.
    

## 3. Port Scanning

|Option|Purpose|
|---|---|
|`-sT`|TCP Connect scan|
|`-sS`|TCP SYN scan|
|`-sU`|UDP scan|
|`-F`|Scan 100 most common ports|
|`-p 80`|Scan specific port|
|`-p 10-100`|Scan port range|
|`-p-`|Scan all 65,535 TCP ports|
|`-p1-1023`|Scan well-known ports|

**Note:**

- `-sS` is the default TCP scan with root/sudo privileges.
    
- `-sT` is the default TCP scan for regular users.
    
- UDP scans can take longer.
    

## 4. Service & OS Detection

| Option | Purpose                                                |
| ------ | ------------------------------------------------------ |
| `-sV`  | Detect service versions, who is answering the door     |
| `-O`   | Detect operating system                                |
| `-A`   | OS detection + version detection + additional features |
| `-Pn`  | Skip host discovery and treat targets as online        |
| `-n`   | Disable DNS resolution                                 |

```
nmap -sV TARGET
nmap -O TARGET
nmap -A TARGET
nmap -sS -sV -n TARGET
```

## 5. Timing & Performance

| Option | Name       | Speed     |
| ------ | ---------- | --------- |
| `-T0`  | Paranoid   | Slowest   |
| `-T1`  | Sneaky     | Very slow |
| `-T2`  | Polite     | Slow      |
| `-T3`  | Normal     | Default   |
| `-T4`  | Aggressive | Fast      |
| `-T5`  | Insane     | Fastest   |

Additional options:

|Option|Purpose|
|---|---|
|`--min-parallelism <n>`|Minimum parallel probes|
|`--max-parallelism <n>`|Maximum parallel probes|
|`--min-rate <n>`|Minimum packets per second|
|`--max-rate <n>`|Maximum packets per second|
|`--host-timeout <time>`|Maximum time allowed per host|

```
nmap -sS -T4 TARGET
```

## 6. Verbosity & Debugging

| Option | Purpose                              |
| ------ | ------------------------------------ |
| `-v`   | Verbose output more real time output |
| `-vv`  | Increased verbosity                  |
| `-v4`  | Set verbosity level 4                |
| `-d`   | Enable debugging                     |
| `-dd`  | Increased debugging                  |
| `-d9`  | Maximum debugging level              |

## 7. Saving Scan Results

|Option|Format|
|---|---|
|`-oN file`|Normal output|
|`-oX file`|XML output|
|`-oG file`|Grepable output|
|`-oA name`|Save all three formats|

```
nmap -sV TARGET -oA scan_result
```

Generates:

- `scan_result.nmap`
    
- `scan_result.xml`
    
- `scan_result.gnmap`
    

## 8. Important Port States

|State|Meaning|
|---|---|
|Open|Service is listening|
|Closed|No service listening|
|Filtered|Firewall/filter prevents determination|
|Unfiltered|Accessible, but open/closed unknown|
|Open\|Filtered|Open or filtered|
|Closed\|Filtered|Closed or filtered|

## 9. Common Scanning Workflow

```
# Host discovery
nmap -sn TARGET

# Common TCP ports
nmap -sS TARGET

# All TCP ports
nmap -sS -p- TARGET

# Service detection
nmap -sV TARGET

# OS detection
nmap -O TARGET

# Combined detection
nmap -A TARGET

# Save results
nmap -sV -oA results TARGET
```

## 10. TryHackMe – Answer Reference

|Question|Answer|
|---|---|
|Open TCP ports|`6`|
|Web server|`lighttpd 1.4.74`|
|Timing name for T4|`-T aggressive`|
|Debugging|`-d`|
|Regular-user TCP scan|`TCP Connect`|

---

**Remember:**

- `-sn` → Hosts
    
- `-sS` → TCP ports
    
- `-sU` → UDP ports
    
- `-sV` → Service versions
    
- `-O` → Operating system
    
- `-A` → Advanced detection
    
- `-p-` → All TCP ports
    
- `-oA` → All output formats
  
  
  TCP port scans are ==techniques used to determine the state of TCP ports (open, closed, or filtered) on a target host by sending specialized packets and analyzing the responses==. [1, 2, 3]

The main types of TCP port scans include:

## 1. TCP Connect Scan (`-sT`)

- How it works: Completes a full 3-way TCP handshake (`SYN` -> `SYN-ACK` -> `ACK`) with the target port.
- Characteristics: Reliable and available to unprivileged users (does not require root access) because it relies on the operating system's `connect()` API.
- Drawback: Loud and easily detected; target systems log the full connection attempt. [2, 4, 5]

## 2. TCP SYN Scan / Half-Open Scan (`-sS`)

- How it works: Sends a `SYN` packet to initiate a connection, receives a `SYN-ACK` if the port is open, and immediately sends a `RST` (reset) packet instead of completing the handshake. [2, 5]
- Characteristics: Default and fast scan type for privileged users (requires root/administrator access). Because the handshake is never finished, it is often called a "half-open" scan. [2, 4, 5]
- Drawback: Modern Intrusion Detection Systems (IDS) and firewalls easily log or flag SYN scan patterns. [4, 6]

## 3. TCP FIN, NULL, and Xmas Scans (`-sF`, `-sN`, `-sX`)

- How it works: Exploits behavior defined in RFC 793 by sending packets with abnormal or empty TCP flag combinations:
    
    - FIN (`-sF`): Only sets the FIN flag.
    - NULL (`-sN`): Turns off all flags (the flag field is 0).
    - Xmas (`-sX`): Lights up the FIN, PSH, and URG flags like a Christmas tree. [4, 7]
    
- Characteristics: Closed ports typically respond with a `RST`, while open ports ignore the packet. Designed to sneak past stateless firewalls or packet filters. [4]

## 4. TCP ACK and Window Scans (`-sA`, `-sW`)

- How it works: Sends a packet with only the `ACK` flag set (`-sA`) or checks the TCP window field (`-sW`).
- Characteristics: Used primarily to map out firewall rule sets, stateful filters, and determine whether ports are filtered rather than finding out if a service is actively listening. [4, 8]

## 5. Idle Scan (`-sI`)

- How it works: A completely stealthy, asynchronous scan where the attacker spoofs their IP address by using a third-party "zombie" host on the network to probe the target. [4, 9]
- Characteristics: The attacker monitors the IP ID changes on the zombie host to infer whether the target port is open or closed, leaving no trace of the attacker's actual IP address on the target logs.

You can explore detailed technical syntax and options via the [Nmap Port Scanning Techniques Manual](https://nmap.org/book/man-port-scanning-techniques.html). [4]

Would you like to know more about how to interpret specific port states (such as _filtered_ vs. _closed_) or how to detect these scans using tools like Wireshark?

  

[1] [https://www.geeksforgeeks.org](https://www.geeksforgeeks.org/ethical-hacking/port-scan-in-ethical-hacking/)

[2] [https://tryhackme.com](https://tryhackme.com/room/nmap02)

[3] [https://www.paloaltonetworks.com](https://www.paloaltonetworks.com/cyberpedia/what-is-a-port-scan)

[4] [https://nmap.org](https://nmap.org/book/man-port-scanning-techniques.html)

[5] [https://www.manageengine.com](https://www.manageengine.com/products/oputils/what-is-network-port-scanner.html)

[6] [https://www.youtube.com](https://www.youtube.com/watch?v=ZAv2PSWML6M&t=21)

[7] [https://medium.com](https://medium.com/@kawsaruddin238/tryhackme-com-nmap-basic-port-scans-writeups-817a4ff1bc40)

[8] [https://www.youtube.com](https://www.youtube.com/watch?v=bab9IysXd78)

[9] [https://attaxion.com](https://attaxion.com/blog/port-scanning-attacks/)