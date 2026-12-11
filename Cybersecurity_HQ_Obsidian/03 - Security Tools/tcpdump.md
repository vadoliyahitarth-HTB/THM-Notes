
## 1. What is TCPdump?

TCPdump is a command-line packet analyzer used to capture, filter, display, and save network traffic. It commonly uses `libpcap` and PCAP-filter (BPF syntax).

Uses:

- Network troubleshooting
    
- Packet analysis
    
- DNS and TCP investigation
    
- Security monitoring
    
- Capturing traffic for later analysis
    

## 2. Basic Commands

|Command / Option|Purpose|
|---|---|
|`tcpdump -D`|List available interfaces|
|`-i eth0`|Select network interface|
|`-c 10`|Stop after 10 matching packets|
|`-nn`|Disable address and port name resolution|
|`-v`, `-vv`, `-vvv`|Increase output detail|
|`-e`|Display link-layer information|
|`-X`|Display packet data in hex and ASCII|
|`-A`|Display payload as ASCII where possible|
|`-w file.pcap`|Save captured packets|
|`-r file.pcap`|Read a saved capture|
|`-s 0`|Capture full packets, subject to system limits|

Example:

```
sudo tcpdump -i eth0 -nn -c 10
```

## 3. PCAP Filtering (BPF Syntax)

PCAP filters select packets during live capture or when reading a saved capture.

### Protocol filters

|Filter|Purpose|
|---|---|
|`tcp`|TCP traffic|
|`udp`|UDP traffic|
|`icmp`|IPv4 ICMP traffic|
|`arp`|ARP traffic|
|`ip`|IPv4 traffic|
|`ip6`|IPv6 traffic|

### Host and network filters

|Filter|Purpose|
|---|---|
|`host 192.168.1.10`|Traffic to or from a host|
|`src host 192.168.1.10`|Traffic from a host|
|`dst host 192.168.1.20`|Traffic to a host|
|`net 192.168.1.0/24`|Traffic involving a subnet|
|`ether host aa:bb:cc:dd:ee:ff`|Ethernet traffic involving a MAC address|

### Port filters

|Filter|Purpose|
|---|---|
|`port 53`|Traffic involving port 53|
|`tcp port 443`|TCP traffic involving port 443|
|`udp port 53`|UDP traffic involving port 53|
|`src port 22`|Source port 22|
|`dst port 443`|Destination port 443|
|`portrange 1000-2000`|Traffic involving a port range|

### Logical operators

|Operator|Meaning|
|---|---|
|`and`|Both conditions must match|
|`or`|Either condition can match|
|`not` / `!`|Exclude matching packets|
|`( )`|Group conditions|

Examples:

```
sudo tcpdump -nn 'tcp and port 443'
sudo tcpdump -nn 'port 53 or port 443'
sudo tcpdump -nn 'not port 22'
```

## 4. Advanced Filtering

### TCP flags

TCP flags indicate connection-related events.

|Flag|Meaning|
|---|---|
|SYN|Initiate a connection|
|ACK|Acknowledgment|
|FIN|Finish sending|
|RST|Reset connection|
|PSH|Request prompt delivery of buffered data|
|URG|Urgent pointer is significant|

Capture SYN packets:

```
sudo tcpdump -nn 'tcp[tcpflags] & tcp-syn != 0'
```

Capture initial SYN packets without ACK:

```
sudo tcpdump -nn 'tcp[tcpflags] & (tcp-syn|tcp-ack) == tcp-syn'
```

Capture reset packets:

```
sudo tcpdump -nn 'tcp[tcpflags] & tcp-rst != 0'
```

### Packet length

|Filter|Purpose|
|---|---|
|`greater 1000`|Packets larger than 1,000 bytes|
|`less 100`|Packets smaller than 100 bytes|

### IP protocol numbers

|Filter|Purpose|
|---|---|
|`ip proto 6`|TCP over IPv4|
|`ip proto 17`|UDP over IPv4|
|`ip proto 1`|ICMP over IPv4|

## 5. Saving and Reading PCAP Files

|Command / Option|Purpose|
|---|---|
|`-w traffic.pcap`|Save captured packets|
|`-r traffic.pcap`|Read a saved capture|
|`-G 60`|Rotate files every 60 seconds|
|`-C 50`|Rotate by file size|
|`-W 5`|Limit the number of files in supported rotation modes|

Save a capture:

```
sudo tcpdump -i eth0 -nn -w traffic.pcap
```

Read and filter a saved capture:

```
tcpdump -nn -r traffic.pcap 'tcp port 443'
```

Extract DNS packets into a new file:

```
tcpdump -r traffic.pcap -w dns-only.pcap 'port 53'
```

## 6. Displaying Packets

|Option|Purpose|
|---|---|
|`-e`|Show Ethernet-level information|
|`-X`|Show packet data in hexadecimal and ASCII|
|`-A`|Show payload as ASCII where possible|
|`-tttt`|Show human-readable absolute timestamps|
|`-S`|Show absolute TCP sequence numbers|

Example output:

```
IP 192.168.1.10.51524 > 142.250.190.14.443: Flags [S], seq 123456, win 65535, length 0
```

- `IP` — IPv4 packet
    
- `192.168.1.10.51524` — source IP and port
    
- `>` — source-to-destination direction
    
- `142.250.190.14.443` — destination IP and port
    
- `Flags [S]` — SYN flag set
    
- `seq` — TCP sequence number
    
- `win` — advertised TCP window
    
- `length` — TCP payload length in this output
    

## 7. Common Ports

|Port|Service|
|---|---|
|20/21|FTP|
|22|SSH|
|25|SMTP|
|53|DNS|
|67/68|DHCP|
|80|HTTP|
|110|POP3|
|143|IMAP|
|443|HTTPS|
|445|SMB|
|3306|MySQL|
|3389|RDP|

## 8. TCPdump vs Wireshark

|TCPdump|Wireshark|
|---|---|
|Command-line packet analyzer|Graphical packet analyzer|
|Uses PCAP-filter syntax|Uses capture and display filters|
|Useful for quick captures and remote servers|Useful for detailed interactive analysis|
|Saves and reads PCAP files|Saves and reads PCAP files|

## 9. Important Notes

- PCAP filters are not Wireshark display filters.
    
- DNS can use both UDP and TCP.
    
- HTTPS content is encrypted unless suitable decryption is configured.
    
- TCPdump only captures traffic available to the selected interface.
    
- Capture files may contain sensitive data.
    
- Use TCPdump only on networks you own or are authorized to monitor.
    

> Remember: `-i` = interface · `-c` = count · `-nn` = no name resolution · `-w` = write · `-r` = read · `-X` = hex + ASCII · `host` = endpoint · `port` = port filter · `net` = subnet.
# THM
[tcpdump](https://www.tcpdump.org/) is ==a powerful, lightweight command-line packet analyzer used to capture, inspect, and troubleshoot live network traffic==.

### Specify the Network Interface

The first thing to decide is which network interface to listen to using `-i INTERFACE`. You can choose to listen on all available interfaces using `-i any`; alternatively, you can specify an interface you want to listen on, such as `-i eth0`.

A command such as `ip address show` (or merely `ip a s`) would list the available network interfaces. In the terminal below, we see one network card, `ens5`, in addition to the loopback address.

Terminal

```shell-session
user@TryHackMe$ ip a s
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
[...]
2: ens5: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq state UP group default qlen 1000
[...]
```

The table below provides a summary of the command line options that we covered.

| Command                | Explanation                                                       |
| ---------------------- | ----------------------------------------------------------------- |
| `tcpdump -i INTERFACE` | Captures packets on a specific network interface                  |
| `tcpdump -w FILE`      | Writes captured packets to a file                                 |
| `tcpdump -r FILE`      | Reads captured packets from a file                                |
| `tcpdump -c COUNT`     | Captures a specific number of packets                             |
| `tcpdump -n`           | Don’t resolve IP addresses                                        |
| `tcpdump -nn`          | Don’t resolve IP addresses and don’t resolve protocol numbers     |
| `tcpdump -v`           | Verbose display; verbosity can be increased with `-vv` and `-vvv` |

Consider the following examples:

- `tcpdump -i eth0 -c 50 -v` captures and displays 50 packets by listening on the `eth0` interface, which is a wired Ethernet, and displays them verbosely.
- `tcpdump -i wlo1 -w data.pcap` captures packets by listening on the `wlo1` interface (the WiFi interface) and writes the packets to `data.pcap`. It will continue till the user interrupts the capture by pressing CTRL-C.
- `tcpdump -i any -nn` captures packets on all interfaces and displays them on screen without domain name or protocol resolution.

### Logical Operators

Three logical operators that can be handy:

- `and`: Captures packets where both conditions are true. For example, `tcpdump host 1.1.1.1 and tcp` captures `tcp` traffic with `host 1.1.1.1`.
- `or`: Captures packets when either one of the conditions is true. For instance, `tcpdump udp or icmp` captures UDP or ICMP traffic.
- `not`: Captures packets when the condition is not true. For example, `tcpdump not tcp` captures all packets except TCP segments; we expect to find UDP, ICMP, and ARP packets among the results.

### Summary and Examples

The table below offers a summary of the command line options that we covered.

|Command|Explanation|
|---|---|
|`tcpdump host IP` or `tcpdump host HOSTNAME`|Filters packets by IP address or hostname|
|`tcpdump src host IP` or|Filters packets by a specific source host|
|`tcpdump dst host IP`|Filters packets by a specific destination host|
|`tcpdump port PORT_NUMBER`|Filters packets by port number|
|`tcpdump src port PORT_NUMBER`|Filters packets by the specified source port number|
|`tcpdump dst port PORT_NUMBER`|Filters packets by the specified destination port number|
|`tcpdump PROTOCOL`|Filters packets by protocol; examples include `ip`, `ip6`, and `icmp`|

Consider the following examples:

- `tcpdump -i any tcp port 22` listens on all interfaces and captures `tcp` packets to or from `port 22`, i.e., SSH traffic.
- `tcpdump -i wlo1 udp port 123` listens on the WiFi network card and filters `udp` traffic to `port 123`, the Network Time Protocol (NTP).
- `tcpdump -i eth0 host example.com and tcp port 443 -w https.pcap` will listen on `eth0`, the wired Ethernet interface and filter traffic exchanged with `example.com` that uses `tcp` and `port 443`. In other words, this command is filtering HTTPS traffic related to `example.com`.
  
Remember that you can count the lines by piping the output via the `wc` command. In the terminal below, we can see that we have 910 packets with the source IP address set to `192.168.124.1`. Please note that we add `-n` to avoid unnecessary delays in attempting to resolve IP addresses. In the example below, we didn’t use `sudo` as reading from a packet capture file does not require `root` privileges.

```shell-session
user@TryHackMe$ tcpdump -r traffic.pcap src host 192.168.124.1 -n | wc
reading from file traffic.pcap, link-type EN10MB (Ethernet)
    910   17415  140616
```

Using pcap-filter, Tcpdump allows you to refer to the contents of any byte in the header using the following syntax `proto[expr:size]`

, where:

- `proto`
    
    refers to the protocol. For example, `arp`
    
    , `ether`
    
    , `icmp`
    
    , `ip`
    
    , `ip6`
    
    , `tcp`
    
    , and `udp`
    
    refer to ARP, Ethernet, ICMP, IPv4, IPv6, TCP, and UDP respectively.
- `expr`
    
    indicates the byte offset, where `0`
    
    refers to the first byte.
- `size`
    
    indicates the number of bytes that interest us, which can be one, two, or four. It is optional and is one by default.

To better understand this, consider the following two examples from the pcap-filter manual page (and don’t worry if you find them difficult):

- `ether[0] & 1 != 0`
    
    takes the first byte in the Ethernet header and the decimal number 1 (i.e., `0000 0001`
    
    in binary) and applies the `&`
    
    (the And binary operation). It will return true if the result is not equal to the number 0 (i.e., `0000 0000`
    
    ). The purpose of this filter is to show packets sent to a multicast address. A multicast Ethernet address is a particular address that identifies a group of devices intended to receive the same data.  
    
- `ip[0] & 0xf != 5`
    
    takes the first byte in the IP header and compares it with the hexadecimal number F (i.e., `0000 1111`
    
    in binary). It will return true if the result is not equal to the (decimal) number 5 (i.e., `0000 0101`
    
    in binary). The purpose of this filter is to catch all IP packets with options.

Don’t worry if you find the above two examples complex. We included them so you know what you can achieve with this; however, fully understanding the above examples is not necessary to finish this task. Instead, we will focus on filtering TCP packets based on the set TCP flags.

You can use `tcp[tcpflags]`

to refer to the TCP flags field. The following TCP flags are available to compare with:

- `tcp-syn`
    
    TCP SYN (Synchronize)
- `tcp-ack`
    
    TCP ACK (Acknowledge)
- `tcp-fin`
    
    TCP FIN (Finish)
- `tcp-rst`
    
    TCP RST (Reset)
- `tcp-push`
    
    TCP Push

Based on the above, we can write:

- `tcpdump "tcp[tcpflags] == tcp-syn"`
    
    to capture TCP packets with **only** the SYN (Synchronize) flag set, while all the other flags are unset.
- `tcpdump "tcp[tcpflags] & tcp-syn != 0"`
    
    to capture TCP packets with **at least** the SYN (Synchronize) flag set.
- `tcpdump "tcp[tcpflags] & (tcp-syn|tcp-ack) != 0"`
    
    to capture TCP packets with **at least** the SYN (Synchronize) **or** ACK (Acknowledge) flags set.

You can write your own filter depending on what you are looking for.

### Summary and Examples

The table below provides a summary of the command line options that we covered.

| Command       | Explanation                                        |
| ------------- | -------------------------------------------------- |
| `tcpdump -q`  | Quick and quite: brief packet information          |
| `tcpdump -e`  | Include MAC addresses                              |
| `tcpdump -A`  | Print packets as ASCII encoding                    |
| `tcpdump -xx` | Display packets in hexadecimal format              |
| `tcpdump -X`  | Show packets in both hexadecimal and ASCII formats |
