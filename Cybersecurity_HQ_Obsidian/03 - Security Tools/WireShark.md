# TryHackMe Notes: Wireshark — Detailed Beginner's Guide 🦈

These notes cover the topics shown in your image — Tool Overview, Packet Dissection, Packet Navigation, and Packet Filtering — plus other important Wireshark concepts you'll need for networking and cybersecurity labs.

## 1. What is Wireshark?

Wireshark is a free, open-source network protocol analyzer used to capture and inspect network traffic.

It allows you to examine how devices communicate over a network by looking at individual packets.

### Why is Wireshark used?

- Troubleshooting network connectivity problems.
    
- Understanding protocols such as TCP, UDP, DNS, HTTP and TLS.
    
- Investigating suspicious network activity.
    
- Analyzing packet captures during cybersecurity investigations.
    
- Learning how network communication works.
    
- Examining `.pcap` and `.pcapng` capture files.
    

Example: When you open a website, Wireshark can help you inspect DNS queries, TCP connections, TLS handshakes and other network activity associated with that connection.

## 2. Basic networking terms

Before using Wireshark, understand these terms.

|Term|Easy meaning|
|---|---|
|Network traffic|Data travelling between devices|
|Packet|A unit of data transmitted across a network|
|Protocol|Rules that devices follow to communicate|
|Packet capture|A recorded collection of network packets|
|Interface|A network connection, such as Wi-Fi or Ethernet|
|Source IP|The IP address from which a packet originates|
|Destination IP|The IP address to which a packet is sent|
|Port|A number identifying a service or application endpoint|
|Payload|The data carried inside a packet|
|PCAP|A common format for saved packet captures|
|PCAPNG|An extended packet-capture file format supported by Wireshark|

Remember: A packet capture is like a recording of network conversations. Wireshark helps you examine each conversation in detail.

## 3. Task 2 — Tool Overview

This section introduces the Wireshark interface and the main tools you'll use while analyzing packets.

![](https://www.google.com/s2/favicons?domain=https://www.wireshark.org&sz=32)

Wireshark

![2. Capturing Packets | Packet Analysis with Wireshark](https://images.openai.com/static-rsc-4/4hxt5YiTpOf2UP7rLR0W9pU8qp6LaZdHiOUBzNKEbr9eL8BI5APTiGakRsR2k0tNyJKHz_0XS6NcTwIrDy_XBjB0emU6uJDF5pb8lTJeyFeHF0m_-1HzKRCnwtf7QT_Ct0SafOD7dw5b3MWzoX0l5eCLZbUblDvuy5448dj421c?purpose=inline)

[subscription.packtpub.com](https://subscription.packtpub.com/book/cloud-and-networking/9781785887819/2/ch02lvl1sec09/wireshark-user-interface?utm_source=chatgpt.com)

### Main parts of the Wireshark interface

|Component|Purpose|
|---|---|
|Menu bar|Access File, Edit, View, Capture, Analyze, Statistics and other tools.|
|Main toolbar|Shortcuts for common actions, such as starting and stopping captures.|
|Filter toolbar|Enter display filters to show specific packets.|
|Packet List|Shows a summary of each packet.|
|Packet Details|Shows the selected packet's protocol layers and fields.|
|Packet Bytes|Shows the packet's raw bytes in hexadecimal and ASCII.|
|Status bar|Shows information about the capture and current display state.|

### The three panes you must understand

![Explore and Customize Wireshark Interface | LabEx](https://images.openai.com/static-rsc-4/XFIuz7e1n14zA3c5VY25rs3sLnO_dol0MOSqw8xYK20dmpROEJFOsOZPvQcv9_QdqMB1T6j-gSA1sk4ELzgGFC9_bDwBP4-pddxaKWc_EQ0iGhKCaPled-QhQ26-ME_2rU7na2LsnnU1zx7IPxzV_p0J1DSOdkfwts46sPciUwY?purpose=inline)

1. Packet List Pane

Each row represents a packet. You can quickly see who sent it, where it went, which protocol it uses and what it appears to be doing.

![All About Wireshark (Part-4). What are TCP flags? | by Vijay Pradeep | Medium](https://images.openai.com/static-rsc-4/yFMB3eTyH7Ew58BuOtKJN0jYgAWtp6SeKe08Q38BmDrML2A7d18uYZwZdDwA4FC2DMHoQT8T2kqCrZRUonWipxA7PuLGT7xUvdV16vf6m92ng7I3xR-XsZNrkKwyLgKwyhNhNKzLTeFYX9Lb4clMaMdwew6ymQ5azewzvqtXhs4?purpose=inline)

2. Packet Details Pane

Select a packet to inspect its protocol layers. Expand a layer to examine fields such as IP addresses, TCP ports, flags and sequence numbers.

![Activity: Analyze your first packet with Wireshark | Google Skills](https://images.openai.com/static-rsc-4/lPbitYMN9JMoFdOBAoktW-xfcCtWCzd_pcS9c-XKfKNxKiuQoGV4n5QejtWovu2rfG7lp-TJn_EEQXUHR6fpChKQhiUb0qLmlRB0lPqUOkC1xcztKBnX0hW5bvcP5YybtFdLHPU8gFkfMVGEybcsvchw7Qm16e78bdla7z9AFmY?purpose=inline)

3. Packet Bytes Pane

Displays the packet's raw data as hexadecimal values and readable ASCII characters when possible. Selecting a field in Packet Details highlights its corresponding bytes.

### Important Packet List columns

- No.: Packet number in the capture.
    
- Time: When the packet was recorded.
    
- Source: Originating address.
    
- Destination: Target address.
    
- Protocol: Detected protocol, such as DNS, TCP or TLS.
    
- Length: Packet length in bytes.
    
- Info: A brief description of the packet.
    

Example: If you see a packet with source `192.168.1.5`, destination `192.168.1.1` and protocol `DNS`, it may be a DNS request from your computer to a DNS resolver. Inspect Packet Details to confirm what the packet contains.

## 4. Task 3 — Packet Dissection

### What is packet dissection?

Packet dissection is the process of examining a packet and interpreting its contents according to the protocols it contains.

Wireshark automatically recognizes supported protocols and organizes their fields into readable sections. This is called protocol dissection.

![](https://www.google.com/s2/favicons?domain=https://www.wireshark.org&sz=32)

Wireshark

### Example of packet dissection

Imagine your computer sends a DNS query. The packet may contain several layers:

Frame

Capture information, length and timing

Ethernet II

Source and destination MAC addresses

Internet Protocol (IPv4)

Source and destination IP addresses

UDP

Source and destination ports

DNS

Requested domain name and query information

This is a common example of a DNS query over UDP and Ethernet. Other packets may use TCP, IPv6, Wi-Fi framing or different protocols.

### How to dissect a packet

1. Open a capture file or start a capture.
    
2. Select a packet in Packet List.
    
3. Look at Packet Details.
    
4. Expand each protocol layer using the arrow beside it.
    
5. Examine the fields and their values.
    
6. Select a field to highlight the corresponding bytes in Packet Bytes.
    

### What should you look for?

|Protocol layer|Important fields|
|---|---|
|Ethernet|Source MAC, destination MAC, EtherType|
|IPv4 / IPv6|Source IP, destination IP, TTL or Hop Limit|
|TCP|Source port, destination port, flags, sequence and acknowledgment numbers|
|UDP|Source port, destination port, length|
|DNS|Query name, query type, response records|
|HTTP|Methods, paths, headers and status codes when visible|
|TLS|Handshake information and encrypted application traffic|

### Understanding TCP flags

TCP flags help explain what is happening during a connection.

- SYN: Requests to establish a TCP connection.
    
- ACK: Acknowledges received TCP data or connection information.
    
- FIN: Indicates that a side is closing its connection.
    
- RST: Resets a connection.
    
- PSH: Requests prompt delivery of data to the receiving application.
    
- URG: Indicates that the urgent pointer field is significant.
    

A typical TCP handshake is:

```
Client  → Server : SYN
Server  → Client : SYN, ACK
Client  → Server : ACK
```

This is how a TCP connection is normally established.

### What is packet payload?

The payload is the data carried by a protocol, excluding that protocol's own header.

For example, a DNS packet's payload contains DNS query or response information. With encrypted HTTPS traffic, the application data is generally not readable as ordinary text without the necessary decryption information.

Important: Wireshark can interpret only what is available in the capture and what its protocol dissectors can recognize. A packet is not necessarily malicious just because it looks unusual.

## 5. Task 4 — Packet Navigation

Packet navigation means moving through captured traffic, finding related packets and examining conversations.

### A. Select and inspect packets

- Click any row in Packet List.
    
- Inspect the selected packet in Packet Details.
    
- Select a field to highlight its raw bytes.
    
- Use the Up and Down arrow keys to move between packets.
    

### B. Find a specific packet

Useful methods include:

- Find Packet: Search for matching packet content or fields.
    
- Go to Packet: Jump to a packet by its number.
    
- Display Filters: Narrow the packet list to relevant traffic.
    
- Follow Stream: View related communication as a conversation.
    

### C. Follow a TCP stream

This is one of Wireshark's most useful features.

A TCP conversation often consists of many packets travelling in both directions. Follow TCP Stream groups the associated data into a conversation view, making the communication easier to understand.

Typical workflow:

1. Find a TCP packet of interest.
    
2. Right-click the packet.
    
3. Select Follow → TCP Stream.
    
4. Inspect the reconstructed conversation, if the available data permits it.
    
5. Close the stream view to return to the main packet list.
    

This can help you understand client-server communication, inspect readable application data and investigate unusual exchanges.

Note that encrypted TLS application data generally cannot be reconstructed as readable plaintext without appropriate decryption.

### D. Understand request and response pairs

Many protocols involve requests and responses.

Example of DNS:

```
Client → DNS Server : DNS Query
DNS Server → Client : DNS Response
```

Wireshark may identify the relationship between the packets. When investigating, compare the query and response to see whether the request was answered and what result was returned.

### E. Mark packets and set time references

- Mark Packet: Flag an interesting packet for later review.
    
- Set Time Reference: Use a packet as a reference point when comparing event timings.
    
- Packet Comments: Add notes to individual packets in supported capture files.
    

These features are especially useful when documenting a security investigation.

## 6. Task 5 — Packet Filtering

Packet filtering helps you focus on the traffic that matters instead of examining every packet individually.

Wireshark has two important types of filters: capture filters and display filters. They serve different purposes.

![](https://www.google.com/s2/favicons?domain=https://wiki.wireshark.org&sz=32)

Wireshark Wiki

+1

### A. Capture filters

Capture filters determine which packets are collected while a capture is running.

They are set before starting the capture. Packets excluded by the capture filter are not recorded in that capture.

Examples:

```
tcp
```

Capture TCP traffic.

```
port 53
```

Capture traffic using port 53.

```
host 192.168.1.10
```

Capture traffic to or from the specified host.

These filters use the capture-filter syntax supported by libpcap.

### B. Display filters

Display filters control which packets are shown from an existing capture. They do not delete packets from the capture file.

Examples:

```
dns
```

Show DNS packets.

```
tcp
```

Show TCP packets.

```
udp
```

Show UDP packets.

```
http
```

Show packets dissected as HTTP.

```
ip.addr == 192.168.1.10
```

Show IPv4 packets with the specified address as source or destination.

```
tcp.port == 443
```

Show TCP packets with source or destination port 443.

```
dns.qry.name == "example.com"
```

Show DNS queries whose query name matches `example.com`.

```
ip.src == 192.168.1.10
```

Show IPv4 packets originating from the specified address.

```
ip.dst == 192.168.1.10
```

Show IPv4 packets addressed to the specified destination.

### C. Combining display filters

Use logical operators to build more specific filters.

| Operator | Meaning | Example | |---|---|---| | `&&` | AND — both conditions must be true | `tcp && ip.addr == 192.168.1.10` | | `||` | OR — either condition may be true | `dns || dhcp` | | `!` | NOT — exclude matching packets | `!dns` | | `==` | Equal to | `tcp.port == 443` | | `!=` | Not equal to | `tcp.port != 443` | | `>` | Greater than | `frame.len > 1000` | | `<` | Less than | `frame.len < 100` |

For example:

```
tcp && ip.src == 192.168.1.10
```

This displays TCP packets originating from the specified IPv4 address.

```
dns && !dns.flags.response
```

This displays DNS packets that are not marked as responses, which commonly identifies DNS queries.

Remember: Use `&&` and `||` to combine display-filter conditions. Capture filters use a different syntax.

### D. Capture filters vs display filters

|Feature|Capture filter|Display filter|
|---|---|---|
|When applied|Before/during capture|While viewing traffic|
|Purpose|Controls which packets are recorded|Controls which recorded packets are shown|
|Can change during analysis?|Not for an already-recorded capture|Yes|
|Syntax|Capture-filter / libpcap syntax|Wireshark display-filter syntax|
|Example|`port 53`|`dns`|

A common beginner mistake is using capture-filter syntax in the display-filter bar.

For example:

- Capture filter: `port 53`
    
- Display filter: `udp.port == 53`
    

These are not interchangeable.

### E. How to apply a display filter

1. Open a capture file or start a capture.
    
2. Locate the display-filter bar near the top.
    
3. Enter a filter such as `dns`.
    
4. Press Enter or click Apply.
    
5. Inspect the remaining packets.
    
6. Clear the filter to return to the full packet list.
    

If a filter is invalid, Wireshark will indicate that it cannot be applied. Check the field name and syntax.

## 7. Important Wireshark concepts beyond the image

These concepts are worth adding to your notes because they make packet analysis much more effective.

### A. Live capture vs saved capture

- Live capture: Wireshark collects packets from a selected network interface in real time.
    
- Saved capture: Wireshark reads previously recorded packets from a file, commonly `.pcap` or `.pcapng`.
    

You can save a capture for later analysis and share it with an authorized teammate.

### B. Choosing a network interface

Before starting a live capture, select the appropriate interface:

- Wi-Fi
    
- Ethernet
    
- A virtual network interface
    
- A VPN interface, depending on what traffic you want to inspect
    

Capturing on the wrong interface may mean you do not see the traffic you expect.

Also, ordinary capture permissions and network hardware limit what traffic you can observe. Wireshark does not automatically expose every packet travelling across an entire network.

### C. Protocol hierarchy

The Protocol Hierarchy statistics view summarizes the protocols present in a capture and their relative traffic volumes.

Find it through Statistics → Protocol Hierarchy.

This is useful when you first open a large capture and want to understand whether it mainly contains TCP, UDP, DNS, TLS or other protocols.

### D. Conversations and endpoints

Wireshark can summarize communication between hosts and endpoints.

- Endpoints: Individual network addresses involved in the traffic.
    
- Conversations: Communication between two endpoints, often distinguished by protocol and ports.
    

Look under the Statistics menu for endpoint and conversation summaries. These can help identify which hosts communicate most frequently and where traffic is concentrated.

### E. Packet colorization

Wireshark uses coloring rules to help distinguish traffic types and flag patterns quickly. Colors are visual aids, not proof that a packet is malicious.

Always inspect the packet and its context rather than relying on color alone.

### F. Encrypted vs unencrypted traffic

- HTTP: Application data may be readable in a capture.
    
- HTTPS: Application data is protected by TLS encryption, although some connection metadata may remain visible.
    
- DNS: Traditional unencrypted DNS queries may reveal requested domain names; encrypted DNS protocols provide different protections.
    

Encryption does not make all metadata invisible, and Wireshark cannot automatically decrypt every encrypted connection.

### G. TCP retransmissions and expert information

Wireshark may flag patterns such as retransmissions, duplicate acknowledgments or malformed packets.

These observations can help with troubleshooting, but they require context. For example, a retransmission may indicate packet loss or delayed acknowledgments; it does not automatically mean an attack is occurring.

## 8. Practical workflow for analyzing a PCAP file

Use this repeatable method when working through TryHackMe packet-analysis exercises.

Step 1 — Open the capture

Load the provided `.pcap` or `.pcapng` file.

Step 2 — Get an overview

Check the packet list, protocol hierarchy, endpoints and conversations.

Step 3 — Apply a filter

Start with `dns`, `tcp`, `udp` or another relevant protocol.

Step 4 — Dissect a packet

Expand its layers and inspect addresses, ports, flags and payload.

Step 5 — Follow the conversation

Follow a TCP stream or compare related requests and responses.

Step 6 — Record your findings

Note the packet number, timestamp, source, destination, protocol, evidence and conclusion.

## 9. Quick revision sheet

|Task|What you must know|
|---|---|
|Task 2: Tool Overview|Understand the Packet List, Packet Details and Packet Bytes panes.|
|Task 3: Packet Dissection|Expand protocol layers and inspect their fields.|
|Task 4: Packet Navigation|Find packets, follow streams and compare related traffic.|
|Task 5: Packet Filtering|Use capture and display filters correctly.|

Five commands and filters to memorize first:

```
dns
tcp
ip.addr == 192.168.1.10
tcp.port == 443
dns.qry.name == "example.com"
```

The IP address and domain are examples; replace them with the values relevant to your capture.

For additional reference, the official Wireshark User's Guide explains the interface, packet dissection, navigation and filtering in more detail.

![](https://www.google.com/s2/favicons?domain=https://www.wireshark.org&sz=32)

Wireshark

My recommendation: Practise using one small PCAP file first. Identify a DNS query, inspect its packet layers, find the corresponding response, and then apply a display filter. Once you can do those four things confidently, analysing larger captures becomes much easier. 🦈