## 1. Brief explanation

Earlier, attackers could use packet-capturing tools in promiscuous mode to capture network traffic and potentially steal passwords, emails, and chats sent in plain text.

To solve this problem, SSL and TLS were developed to secure communication over networks.

- SSL (Secure Sockets Layer): Older protocol for securing communication.
    
- TLS (Transport Layer Security): Improved successor to SSL. TLS 1.3 is a modern version released in 2018.
    
- TLS provides confidentiality and integrity, protecting transmitted data from being read or modified by attackers.
    
- Digital certificates help verify the identity of a server or client.
    
- Certificate Authorities (CAs) issue certificates that other systems can verify using trusted CA certificates.
    

## 2. TryHackMe notes — TLS

TLS (Transport Layer Security)

- Purpose: Secure communication over an insecure network.
    
- OSI layer: Transport layer (Layer 4).
    
- Confidentiality: Prevents unauthorised parties from reading transmitted data.
    
- Integrity: Helps detect unauthorised modification of transmitted data.
    
- SSL: Older predecessor of TLS; deprecated due to security weaknesses.
    
- TLS 1.3: Modern TLS version released in 2018.
    

Promiscuous mode

- A network interface mode that allows it to capture packets beyond those normally addressed to it, subject to network visibility.
    
- Attackers may analyse captured traffic to find exposed credentials if the traffic is unencrypted.
    

TLS certificates

- CSR (Certificate Signing Request): Request containing information used to obtain a certificate.
    
- CA (Certificate Authority): Trusted entity that issues or signs certificates.
    
- Digital certificate: Helps verify a server's identity.
    
- Self-signed certificate: Signed by its own creator rather than a trusted third-party CA; browsers generally cannot establish trust in it by default.
    
- Let's Encrypt: Provides free TLS certificates.
    

## 3. Protocols that use TLS

|Protocol|Secure version|
|---|---|
|HTTP|HTTPS|
|DNS|DoT (DNS over TLS)|
|SMTP|SMTPS|
|POP3|POP3S|
|IMAP|IMAPS|
|MQTT|MQTTS|
|SIP|SIPS|

Remember: The letter S generally indicates a secure version using SSL/TLS, although the exact security mechanism depends on the protocol.

## 4. How certificate verification works

1. Server creates a CSR

2. CA verifies and signs the certificate

3. Server presents its certificate

4. Client checks the certificate's validity and trust

Note: Certificate validation also checks factors such as the hostname, validity period, and certificate chain.
![Certificate authorities installed by default on a web browser](https://cdn-images.tryhackme.com/user-uploads/5f04259cf9bf5b57aed2c476/room-content/5f04259cf9bf5b57aed2c476-1721903285393.png)  

Generally speaking, getting a certificate signed requires paying an annual fee. However, [Let’s Encrypt](https://letsencrypt.org/) allows you to get your certificate signed for free.

Finally, we should mention that some users opt to create a self-signed certificate. A self-signed certificate cannot prove the server’s authenticity as no third party has confirmed it.