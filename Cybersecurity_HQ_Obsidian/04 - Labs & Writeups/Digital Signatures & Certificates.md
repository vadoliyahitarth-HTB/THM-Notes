

## 1. What’s a Digital Signature?

In the analogue world, we use signatures to confirm that we agree to something, authorise a transaction, or acknowledge receiving an item.

In the digital world, we use **digital signatures** to verify the authenticity and integrity of digital messages or documents.

Digital signatures use asymmetric cryptography. The sender signs the document using their private key, and the receiver verifies the signature using the sender’s public key.

The process works as follows:

1. Bob creates a document and calculates its hash.
    
2. Bob signs the hash using his private key.
    
3. Bob sends the document and its digital signature to Alice.
    
4. Alice calculates the hash of the received document.
    
5. Alice verifies the signature using Bob’s public key and checks whether it matches the document.
    

If the signature is valid, Alice can verify that the document has not been modified and that it was signed using the private key corresponding to Bob’s public key.

> Digital signatures normally sign the hash of a document rather than encrypting the entire document.

### Digital Signature vs Electronic Signature

Some articles use the terms electronic signature and digital signature interchangeably.

An electronic signature may simply be an image of a handwritten signature pasted onto a document. Anyone who obtains that image could copy and paste it, so it does not necessarily prove the document’s integrity.

A cryptographic digital signature, on the other hand, uses a private key and can verify whether the document has been modified.

## 2. Certificates: Prove Who You Are!

Certificates are an essential application of public-key cryptography and are commonly used in HTTPS.

When you visit `https://tryhackme.com`, how does your browser know that the server you are communicating with is really associated with `tryhackme.com`?

The answer lies in **digital certificates**.

A digital certificate binds an identity, such as a website's domain name, to a public key. It is issued and digitally signed by a Certificate Authority (CA).

The browser checks the certificate to verify the website's identity and determine whether the certificate is trusted.

## 3. Certificate Authority (CA)

A **Certificate Authority (CA)** is a trusted organisation that issues and signs digital certificates.

When a website wants to use HTTPS, it needs a TLS certificate. The website owner obtains a certificate from a CA, which verifies the domain or identity according to its validation process.

The CA then signs the certificate, allowing browsers to verify that it was issued by a trusted authority and has not been modified.

## 4. Chain of Trust

Certificates are trusted through a **Chain of Trust**, starting with a Root CA.

Your operating system and browser contain a list of trusted Root CAs. A certificate is trusted when its chain of signatures leads back to one of these trusted root certificates.

A typical chain looks like this:

```
Root CA
   ↓
Intermediate CA
   ↓
Website Certificate
   ↓
Browser trusts the website
```

- **Root CA:** A trusted authority included in the browser or operating system's trust store.
    
- **Intermediate CA:** An authority trusted by the Root CA and authorised to issue certificates.
    
- **Website Certificate:** Contains the website's identity and public key.
    

The browser verifies the certificate chain and other certificate details before trusting the website.

## 5. TLS Certificates and HTTPS

If you own a website and want to use HTTPS, you need a **TLS certificate**.

TLS (Transport Layer Security) protects communication between a browser and a web server.

TLS certificates help authenticate the server, while TLS provides confidentiality and integrity for the communication.

Website owners can obtain TLS certificates from various Certificate Authorities. Some provide certificates for a fee, while **Let's Encrypt** provides free TLS certificates for domains you control.

Using HTTPS is important because it protects data exchanged between websites and their users.

## Quick Revision

|Term|Meaning|
|---|---|
|Digital Signature|Verifies authenticity and integrity|
|Private Key|Used to create a digital signature|
|Public Key|Used to verify a digital signature|
|Hash|Fixed-length digest of a document|
|Certificate|Binds an identity to a public key|
|CA|Issues and signs digital certificates|
|Root CA|Trusted root of a certificate chain|
|Chain of Trust|Links a certificate to a trusted Root CA|
|TLS Certificate|Helps authenticate a server in HTTPS|
|Let's Encrypt|Provides free TLS certificates|