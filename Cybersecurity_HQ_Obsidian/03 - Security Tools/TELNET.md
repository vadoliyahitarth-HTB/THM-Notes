The TELNET (Teletype Network) protocol is a network protocol for remote terminal connection. In simpler words, `telnet`, a TELNET client, allows you to connect to and communicate with a remote system and issue text commands. Although initially it was used for remote administration, we can use `telnet` to connect to any server listening on a TCP port number.

(unsecure version of ssh)

On the target lab machine, different services are running. We will experiment with three of them:

- Echo server: This server echoes everything you send it. By default, it listens on port 7.
- Daytime server: This server listens on port 13 by default and replies with the current day and time.
- Web (HTTP) server: This server listens on TCP port 80 by default and serves web pages.

Before continuing, we should mention that the echo and daytime servers are considered security risks and should not be run; however, we started them explicitly to demonstrate communication with the server using `telnet`. In the terminal below, we connect to the target VM at the echo server’s TCP port number 7. To close the connection, press the `CTRL` + `]` keys simultaneously.

Terminal

```
user@TryHackMe$ telnet 10.49.172.160 7
telnet 10.49.172.160 7
Trying 10.49.172.160...
Connected to 10.49.172.160.
Escape character is '^]'.
Hi
Hi
How are you?
How are you?
Bye
Bye
^]

telnet> quit
Connection closed.
```



#### ==Telnet is an obsolete network protocol used to virtually access and manage a remote computer or network device through a text-based interface.== Developed in **1969**, it allows a user to open a command-line interface on a client machine and execute commands directly on a remote server as if they were sitting right in front of it.
---

How Telnet Works

Telnet operates on a **client-server model** over reliable transmission control connections:
- **Connection Establishment:** The user launches a Telnet client on their local machine and requests a connection to a remote device's IP address or hostname. 

- **Port Communication:** By default, the connection is initiated over **TCP port 23**.
- **Data Transmission:** Once authenticated, a virtual terminal session opens. Keystrokes typed into the local client are packaged and sent over the network to the Telnet server, which executes the commands and sends the text output back to the client screen.

- **The Flaw:** Telnet transmits **all data in unencrypted plain text**. This includes usernames, passwords, and commands, making it incredibly vulnerable to packet sniffing or interception. 
---

Key Differences: Telnet vs. SSH

**SSH (Secure Shell)** was created as a secure replacement for Telnet. While they serve the same fundamental purpose—remote command-line administration—they handle security and data packaging entirely differently.

|Feature|Telnet|SSH (Secure Shell)|
|---|---|---|
|**Security & Encryption**|**None.** Transmits everything in plain, clear text.|**Fully Encrypted.** Uses public-key cryptography to secure all traffic.|
|**Default Port**|**TCP Port 23**|**TCP Port 22**|
|**Authentication**|Basic username/password, unverified server identity.|Robust security using cryptographic keys or multi-factor auth.|
|**Network Suitability**|Restricted to trusted, isolated private LANs.|Built for untrusted, public networks like the Internet.|
|**Additional Features**|Strictly text terminal execution.|Supports secure file transfers (SFTP/SCP) and port tunneling.|
|**Modern Status**|**Obsolete.** Rarely used outside of legacy testing.|**Industry Standard.** Used universally across modern infrastructure.|

If you are setting up or managing a network device today, you should **always use SSH** to prevent unauthorized access and credential theft