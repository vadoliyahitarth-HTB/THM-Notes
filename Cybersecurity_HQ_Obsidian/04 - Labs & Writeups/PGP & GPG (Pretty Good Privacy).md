# PGP / GPG (GNU Privacy Guard)

## 1. What is PGP?

**PGP (Pretty Good Privacy)** is a program used to encrypt, decrypt, digitally sign, and verify files or messages.

**GPG (GNU Privacy Guard)** is an open-source implementation of the OpenPGP standard.

GPG is commonly used for:

- Encrypting emails and files.
    
- Protecting confidential information.
    
- Creating and verifying digital signatures.
    
- Checking the authenticity and integrity of downloaded files.
    

## 2. How does PGP/GPG work?

PGP uses both symmetric and asymmetric cryptography.

- **Public key:** Shared with other people. Used to encrypt data for you.
    
- **Private key:** Kept secret. Used to decrypt data encrypted for you.
    
- **Passphrase:** Protects your private key locally.
    

### Public-key encryption

1. The sender encrypts a message using the recipient's public key.
    
2. The recipient decrypts it using their private key.
    

### Digital signatures

1. The sender signs a message using their private key.
    
2. The receiver verifies the signature using the sender's public key.
    

A digital signature helps verify authenticity and integrity. It does not encrypt the message.

## 3. Generate a GPG key pair

```
gpg --full-gen-key
```

During key generation, GPG asks for:

- Key type and algorithm.
    
- Key size or curve, depending on the algorithm.
    
- Expiration date.
    
- User ID (name and email).
    
- Passphrase to protect the private key.
    

To view your keys:

```
gpg --list-keys
gpg --list-secret-keys
```

Example output:

```
pub   ed25519 ... [SC]
uid   User Name <user@email.com>
sub   cv25519 ... [E]
```

- `pub` = Public primary key.
    
- `uid` = User identity.
    
- `sub` = Subkey.
    
- `[SC]` = Signing and certification capabilities.
    
- `[E]` = Encryption capability.
    

## 4. Practical uses of GPG

### A. Encrypt a file using a passphrase

```
gpg -c confidential.txt
```

Creates `confidential.txt.gpg`.

Decrypt it:

```
gpg -d confidential.txt.gpg
```

Save decrypted output:

```
gpg -o recovered.txt -d confidential.txt.gpg
```

This uses symmetric encryption, so the same passphrase is needed to decrypt.

### B. Encrypt a file using someone's public key

First, import their public key:

```
gpg --import friend_public.key
```

Encrypt the file:

```
gpg -e -r friend@email.com confidential.txt
```

The recipient can decrypt it using their private key:

```
gpg -d confidential.txt.gpg
```

### C. Digitally sign a file

Create a readable signed message:

```
gpg --clearsign document.txt
```

Verify it:

```
gpg --verify document.txt.asc
```

For a separate signature file:

```
gpg --detach-sign document.txt
```

Verify the detached signature:

```
gpg --verify document.txt.sig document.txt
```

The receiver needs the signer's public key to verify the signature.

## 5. Importing and exporting keys

Import a public key:

```
gpg --import public_key.asc
```

Export your public key:

```
gpg --export -a user@email.com
```

Export it into a file:

```
gpg --export -a user@email.com > public_key.asc
```

Your public key can be shared with others. Never share your private key.

## 6. GPG in cybersecurity

GPG is useful in cybersecurity for:

- Verifying downloaded software and files.
    
- Checking digital signatures.
    
- Encrypting sensitive files.
    
- Secure communication.
    
- CTF challenges and authorized security labs.
    

### TryHackMe practical example

Navigate to the provided lab directory:

```
cd ~/Public-Crypto-Basics/Task-7
ls
```

Import the provided key:

```
gpg --import key_file
```

Decrypt the provided message:

```
gpg --decrypt message.gpg
```

GPG may ask for the private-key passphrase if the key is protected.

## 7. Useful GPG commands

|Command|Purpose|
|---|---|
|`gpg --full-gen-key`|Generate a key pair|
|`gpg --list-keys`|List public keys|
|`gpg --list-secret-keys`|List private keys|
|`gpg --import key.asc`|Import a key|
|`gpg --export -a email`|Export public key|
|`gpg -c file.txt`|Encrypt with passphrase|
|`gpg -e -r email file.txt`|Encrypt for recipient|
|`gpg -d file.gpg`|Decrypt a file|
|`gpg --clearsign file.txt`|Create a readable signed file|
|`gpg --verify file.asc`|Verify a clearsigned file|

## 8. Quick revision

|Concept|Meaning|
|---|---|
|PGP|Pretty Good Privacy|
|GPG|GNU Privacy Guard|
|OpenPGP|Standard used for PGP-compatible encryption and signatures|
|Public key|Shared; encrypts data for its owner|
|Private key|Secret; decrypts data and creates signatures|
|Passphrase|Protects the private key|
|Encryption|Protects confidentiality|
|Digital signature|Helps verify authenticity and integrity|

**Remember:**

- Encrypt using the recipient's public key.
    
- Decrypt using your own private key.
    
- Sign using your own private key.
    
- Verify using the signer's public key.
    
- Keep your private key and its passphrase secure.