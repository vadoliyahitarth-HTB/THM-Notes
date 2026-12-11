| Layer Number | Layer Name         | Main Function                                         | Example Protocols and Standards           |
| ------------ | ------------------ | ----------------------------------------------------- | ----------------------------------------- |
| Layer 7      | Application layer  | Providing services and interfaces to applications     | HTTP, FTP, DNS, POP3, SMTP, IMAP          |
| Layer 6      | Presentation layer | Data encoding, encryption, and compression            | Unicode, MIME, JPEG, PNG, MPEG            |
| Layer 5      | Session layer      | Establishing, maintaining, and synchronising sessions | NFS, RPC                                  |
| Layer 4      | Transport layer    | End-to-end communication and data segmentation        | UDP, TCP,TLS                              |
| Layer 3      | Network layer      | Logical addressing and routing between networks       | IP, ICMP, IPSec                           |
| Layer 2      | Data link layer    | Reliable data transfer between adjacent nodes         | Ethernet (802.3), WiFi (802.11),MAC       |
| Layer 1      | Physical layer     | Physical data transmission media                      | Electrical, optical, and wireless signals |
MAC addresses are used at Layer 2, the Data Link layer, because Ethernet frames use them to identify devices on the local network link and deliver frames to the next hop. IP addresses are Layer 3: they identify network endpoints across networks, while routers replace the Layer 2 frame as traffic moves between links. In the room’s Wireshark packet details, the Ethernet II source and destination MAC fields appear before the IPv4 fields.