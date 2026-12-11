## 1. What is SSH?

SSH (Secure Shell) is a network protocol used to securely connect to and manage remote systems over a network.

- Problem with TELNET: Sends data, including login credentials, in cleartext.
    
- Solution: SSH encrypts communication to protect sensitive information.
    
- Default port: `22`
    
- TELNET port: `23`
    

## 2. History of SSH

|Year|Event|
|---|---|
|1995|Tatu Ylönen developed SSH-1 and released it as freeware.|
|1996|SSH-2, a more secure version, was defined.|
|1999|OpenBSD developers released OpenSSH, an open-source implementation of SSH.|

OpenSSH: A widely used open-source implementation of the SSH protocol.

## 3. Benefits of OpenSSH

- Secure Authentication: Supports password, public-key and two-factor authentication.
    
- Confidentiality: Encrypts communication to prevent eavesdropping.
    
- Integrity: Ensures data is not modified during transmission without detection.
    
- Tunneling: Routes other protocols through an encrypted SSH connection, creating a VPN-like connection.
    
- X11 Forwarding: Allows graphical applications on a remote Unix-like system to display on your local machine.
    

## 4. SSH Connection Commands

Connect using a username and hostname:

```
ssh username@hostname
```

Connect using an IP address:

```
ssh username@192.168.1.10
```

If your remote username is the same as your local username:

```
ssh hostname
```

Enable graphical application forwarding:

```
ssh -X username@hostname
```

Note: X11 forwarding requires a suitable graphical system on the local machine.

## 5. Authentication Methods

- Password-based: Log in using a password.
    
- Public-key authentication: Uses a cryptographic key pair to authenticate the user.
    
- Two-factor authentication (2FA): Requires two forms of verification.
    

With public-key authentication configured, you may log in without entering your account password.

## 6. TELNET vs SSH

|Feature|TELNET|SSH|
|---|---|---|
|Security|Insecure|Secure|
|Data transmission|Cleartext|Encrypted|
|Default port|`23`|`22`|
|Secure authentication|No built-in secure authentication|Yes|
|Main purpose|Remote access|Secure remote access|

## 7. Important Terms to Remember

- Cleartext: Data transmitted without encryption.
    
- Eavesdropping: Secretly monitoring network communication.
    
- Man-in-the-middle (MITM) attack: An attacker intercepts or potentially alters communication between two parties.
    
- SSH tunneling: Forwarding network traffic through an SSH connection.
    
- X11 forwarding: Displaying a remote graphical application on a local machine.
    

## Quick Revision ⚡

- SSH stands for Secure Shell.
    
- SSH-1 was released in 1995 by Tatu Ylönen.
    
- OpenSSH was released in 1999.
    
- SSH uses TCP port 22 by default.
    
- TELNET uses TCP port 23 by default.
    
- SSH provides authentication, confidentiality and integrity.
    
- `ssh username@hostname` connects to a remote system.
    
- `ssh -X username@hostname` enables X11 graphical forwarding.


The `ssh` command (Secure Shell) is ==a cryptographic network protocol used to securely log into and manage a remote computer over an unsecured network==. It encrypts all traffic (including passwords) to prevent eavesdropping and interception. [1, 2]

## Basic Syntax

```bash
ssh username@remote_host
```

- `username`: The account name you are logging into on the remote machine. [3]
- `remote_host`: The IP address or domain name of the remote server. [3]

---

## Common SSH Commands & Examples

|Use Case|Command Example|Explanation|
|---|---|---|
|Standard Connection|`ssh user@192.168.1.50`|Connects to the server using the default port (22).|
|Custom Port|`ssh -p 2222 user@example.com`|Connects using a non-standard port (useful for security).|
|Use Identity Key|`ssh -i ~/.ssh/id_ed25519 user@server.com`|Authenticates using a specific private key file instead of a password.|
|Run a Single Command|`ssh user@server.com 'df -h'`|Connects, executes the specified command remotely, and instantly disconnects.|
|Verbose / Debug Mode|`ssh -v user@server.com`|Prints detailed logs. Great for troubleshooting connection issues.|

---

## Key Management Basics

Using SSH keys is much more secure than relying on standard account passwords. [1]

1. Generate a Key Pair: Run `ssh-keygen -t ed25519` on your local terminal to create a secure cryptographic public/private key pair. [4]
2. Copy Key to Server: Run `ssh-copy-id user@remote_host` to copy your public key to the remote server. Once completed, you can log in securely without entering your user account password. [1, 4]

For a complete breakdown of configuration rules and advanced options, you can review the official OpenSSH Manual Page or step-by-step connection tutorials on [DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-use-ssh-to-connect-to-a-remote-server). [5, 6]

What specific task are you trying to accomplish with SSH? I can provide the exact command structure for port forwarding, resolving host key verification errors, or setting up an SSH config file.


