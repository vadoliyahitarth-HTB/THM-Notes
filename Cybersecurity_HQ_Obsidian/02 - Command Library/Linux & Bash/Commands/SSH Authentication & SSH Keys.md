# TryHackMe - Hashing Basics: Tools

---
tags:
  - cybersecurity
  - tryhackme
  - cryptography
  - hashing
  - tools
aliases:
  - Hashing Tools
  - Hashcat and John
---

# Hashing Tools

> [!info] Related note
> [[02 - Hashing Concepts]]

## 1. Hashing Commands

| Algorithm | Command |
|---|---|
| MD5 | `md5sum file.txt` |
| SHA-1 | `sha1sum file.txt` |
| SHA-256 | `sha256sum file.txt` |
| SHA-512 | `sha512sum file.txt` |

Hash a string:

```bash
echo -n "TryHackMe" | sha256sum
```

> [!important] Why `-n`?
> Prevents `echo` from adding a newline. A newline changes the input and therefore changes the hash.

Hash multiple files:

```bash
sha256sum *.txt
md5sum *.txt
```

## 2. Inspecting Files

Display contents:

```bash
cat file1.txt
```

View hexadecimal bytes:

```bash
hexdump -C file1.txt
```

Example:

| Character | Hex | Binary |
|---|---|---|
| T | `54` | `01010100` |
| U | `55` | `01010101` |

T and U differ by one bit, but their hashes differ significantly. This demonstrates the avalanche effect.

## 3. File Integrity

Calculate a file's SHA-256 hash:

```bash
sha256sum downloaded.iso
```

Compare it with the official hash from a trusted source.

Verify a checksum file:

```bash
sha256sum -c CHECKSUM
```

> [!warning] Important
> A hash proves integrity only relative to a trusted reference. If an attacker replaces both the file and its checksum, the comparison alone does not prove authenticity.

## 4. rockyou.txt

Common Kali Linux wordlist:

```bash
/usr/share/wordlists/rockyou.txt
```

Count entries:

```bash
wc -l rockyou.txt
```

Display first 10 entries:

```bash
head rockyou.txt
```

Display the 20th entry:

```bash
sed -n '20p' rockyou.txt
```

TryHackMe answer: `qwerty`

If compressed:

```bash
gzip -d rockyou.txt.gz
```

## 5. Hash Identification

| Hash | Typical appearance | Hashcat mode |
|---|---|---:|
| MD5 | 32 hex characters | `0` |
| SHA-1 | 40 hex characters | `100` |
| SHA2-256 | 64 hex characters | `1400` |
| bcrypt | `$2a$`, `$2b$`, `$2y$` | `3200` |
| sha512crypt | Starts with `$6$` | `1800` |
| HMAC-SHA512 (key = $pass) | Format-dependent | `1750` |

> [!tip] Hash identification
> Length and prefix are clues, not absolute proof. Different algorithms can produce hashes of the same length.

## 6. Hashcat

Hashcat is a password-recovery tool supporting many hash algorithms and attack modes.

### Syntax

```bash
hashcat -m <hash_mode> -a <attack_mode> <hash_file> <wordlist>
```

| Option | Meaning |
|---|---|
| `-m` | Hash algorithm mode |
| `-a` | Attack mode |
| `-a 0` | Straight / wordlist attack |

### Examples

MD5:

```bash
hashcat -m 0 -a 0 hash.txt rockyou.txt
```

SHA-256:

```bash
hashcat -m 1400 -a 0 hash.txt rockyou.txt
```

bcrypt:

```bash
hashcat -m 3200 -a 0 hash.txt rockyou.txt
```

sha512crypt:

```bash
hashcat -m 1800 -a 0 hash.txt rockyou.txt
```

Show recovered results:

```bash
hashcat -m 1400 hash.txt --show
```

Hashcat stores recovered results in its potfile. `--show` displays previously recovered hashes and passwords.

## 7. John the Ripper

John the Ripper is another password-recovery tool. It commonly uses the CPU and works well in many VMs.

Basic syntax:

```bash
john --wordlist=wordlist.txt hash.txt
```

Example for sha512crypt:

```bash
john --format=sha512crypt \
--wordlist=/usr/share/wordlists/rockyou.txt \
hash3.txt
```

Show recovered passwords:

```bash
john --show hash3.txt
```

John also stores recovered results in a pot file.

## 8. Online Hash Lookup

- [CrackStation](https://crackstation.net/)
- [Hashes.com](https://hashes.com/)

These services look up hashes against large databases of known password/hash pairs.

> [!warning] Privacy
> Never submit real personal passwords or sensitive hashes from private systems to public cracking websites.

## 9. Base64

Encode:

```bash
echo -n "TryHackMe" | base64
```

Decode:

```bash
echo "VHJ5SGFja01l" | base64 -d
```

Decode a file:

```bash
base64 -d decode-this.txt
```

TryHackMe answer: `ENcodeDEcode`

## 10. TryHackMe Answers

| Question | Answer |
|---|---|
| 20th password in rockyou.txt | `qwerty` |
| Rainbow table example | `inS3CyourP4$$` |
| Hash `5b31f93c09ad1d065c0491b764d04933` | `tryhackme` |
| bcrypt example | `85208520` |
| SHA2-256 example | `halloween` |
| sha512crypt example | `spaceman` |
| MD5 example | `funforyou` |
| HMAC-SHA512 mode | `1750` |
| Base64 decoded word | `ENcodeDEcode` |

SHA-256 of `libgcrypt-1.11.0.tar.bz2`:

```text
09120c9867ce7f2081d6aaa1775386b98c2f2f246135761aae47d81f58685b9c
```

## 11. Quick Workflow

1. Identify the hash type.
2. Choose the correct Hashcat mode or John format.
3. Save the hash in a file.
4. Use an appropriate wordlist.
5. Run the tool.
6. Check the result.
7. Use `--show` or `john --show` if needed.

## References

- [[02 - Hashing Concepts]]
- [Hashcat documentation](https://hashcat.net/wiki/)
- [John the Ripper documentation](https://www.openwall.com/john/)
## 1. Authenticating the Server

When connecting to an SSH server for the first time, SSH asks us to verify its identity using its **host key fingerprint**.

```
ssh 10.10.244.173
```

```
The authenticity of host '10.10.244.173' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting?
```

- SSH client does not recognise the server's host key.
    
- Verify the fingerprint if possible.
    
- Type `yes` to trust and store the host key.
    
- The key is saved in `~/.ssh/known_hosts`.
    
- Future connections use the stored key for verification.
    

**Security:** If the server's key changes unexpectedly, SSH warns us. This may indicate a legitimate change or a possible Man-in-the-Middle (MITM) attack.

## 2. Authenticating the Client

SSH client authentication identifies the user connecting to the server.

Common methods:

- Password authentication
    
- Public-key authentication
    

Public-key authentication uses a **private key** and a **public key**.

## 3. Generate SSH Key Pair

```
ssh-keygen -t ed25519
```

Common key algorithms:

|Algorithm|Description|
|---|---|
|DSA|Digital Signature Algorithm|
|ECDSA|Elliptic Curve Digital Signature Algorithm|
|ECDSA-SK|ECDSA with hardware security key|
|Ed25519|Modern elliptic-curve signature algorithm|
|Ed25519-SK|Ed25519 with hardware security key|
|RSA|Widely supported public-key algorithm|

Generated files:

```
~/.ssh/id_ed25519      # Private key
~/.ssh/id_ed25519.pub  # Public key
```

View the public key:

```
cat ~/.ssh/id_ed25519.pub
```

**Never share the private key.**

## 4. SSH Private Key

- Treat private keys like passwords.
    
- A passphrase encrypts the private key locally.
    
- The passphrase is not sent to the SSH server.
    
- A strong passphrase protects the key if the file is stolen.
    

Set correct permissions:

```
chmod 600 id_ed25519
```

Only the file owner can read and write the private key.

## 5. Keys Trusted by the Remote Host

The remote server stores authorised public keys in:

```
~/.ssh/authorized_keys
```

This file contains public keys allowed to authenticate to that account.

To copy your public key to a remote account:

```
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@TARGET_IP
```

Then connect:

```
ssh user@TARGET_IP
```

## 6. Connect Using a Private Key

Use `-i` to specify the private key:

```
ssh -i id_ed25519 user@TARGET_IP
```

Example:

```
ssh -i ~/.ssh/id_ed25519 strategos@10.10.10.10
```

If SSH rejects the key due to permissions:

```
chmod 600 id_ed25519
```

## 7. SSH Keys in CTFs

SSH keys can provide a more stable shell when you already have authorised access to a target account.

General concept:

1. Generate an SSH key pair on your own machine.
    
2. Add the public key to the target user's `authorized_keys` file, if you have permission.
    
3. Connect using the corresponding private key.
    

```
ssh -i id_ed25519 user@TARGET_IP
```

Benefits:

- Stable interactive shell
    
- Tab completion
    
- Better terminal functionality
    
- Less reliance on fragile reverse shells
    

**Note:** Only use this technique on machines and accounts where you have explicit authorisation.

## Quick Revision

|Term|Meaning|
|---|---|
|Host key|Identifies the SSH server|
|`known_hosts`|Stores trusted server host keys|
|Public key|Stored on the server|
|Private key|Kept secret by the client|
|`authorized_keys`|Public keys authorised to log in|
|`ssh-keygen`|Generates SSH key pairs|
|`ssh-copy-id`|Installs public key on remote account|
|`ssh -i`|Specifies private key for connection|
|`chmod 600`|Restricts private key permissions|