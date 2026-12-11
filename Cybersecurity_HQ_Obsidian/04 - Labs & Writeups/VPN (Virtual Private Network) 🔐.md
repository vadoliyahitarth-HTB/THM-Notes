
## 1. What is a VPN?

A VPN (Virtual Private Network) creates a secure connection over a public network, such as the Internet, allowing devices or networks to communicate privately.

Main purpose: Connect remote users or office branches to a private network while protecting data in transit.

- V — Virtual: Connects devices or networks through existing Internet infrastructure.
    
- P — Private: Protects data from disclosure and alteration using encryption and other security mechanisms.
    
- N — Network: Connects devices and networks to share resources.
    

## 2. Why is a VPN needed?

The TCP/IP protocol suite focuses on delivering packets between devices. However, it does not automatically ensure that all data is protected against disclosure or alteration.

A VPN helps by:

- Encrypting traffic travelling through the VPN tunnel.
    
- Protecting data against network eavesdropping.
    
- Connecting remote users and branch offices to private resources.
    
- Providing a relatively economical alternative to dedicated private network connections.
    

Basic requirements: Internet connectivity, a VPN server and a VPN client.

## 3. How does a VPN work?

1. A VPN client connects to a VPN server.
    
2. The client encrypts traffic intended to travel through the VPN.
    
3. The encrypted traffic travels through the Internet inside a VPN tunnel.
    
4. The VPN server receives and decrypts the traffic.
    
5. The traffic reaches its intended destination on the private network.
    

The VPN tunnel protects traffic while it travels between the VPN endpoints. Traffic outside that tunnel may not receive the same protection.

## 4. Types of VPN connections

![¿Qué es una VPN de sitio a sitio? - Palo Alto Networks](https://images.openai.com/static-rsc-4/KzqsqXJPRyFaTh5zNbgBJbpwKWCEwNXBm1RvI6hNSfbuBLeFZojS9cGNa3Ae2q6Y7PJQjo4URul6AjzV7G7dVdnXyo43iY1HTOrm7pp_mFEXi5PXulKnKf-7_NBI9KEL7x_PLHpge7OVJDtj3QLn2NUtwJ9vXL2L5rv4GoB9OXg?purpose=inline)

Site-to-Site VPN

Connects entire office networks across different geographical locations. Devices in remote branches can access shared resources at the main branch.

![Types of VPN Explained: How Each Works and Which Is Best for You - Outbyte Official Blog](https://images.openai.com/static-rsc-4/6tly50XwljuXs3VZC1dG27xG1_Ms-nIbkY9dHV3-EHiZEMOfSFRIpAezjOSA7161zXsgZ5C14uxCvvPhESt68x4rNCeiCpj-yqIkXonUZAluD9hEQ433qM0voIbmgRTy-XCxVyKDyBJIqB1kltLPR03FX88MhgQ6A5x-RBpfyv0?purpose=inline)

Remote-Access VPN

Connects an individual device, such as an employee's laptop, to a company's private network through a VPN client.

## 5. What happens to your IP address?

When all Internet traffic is routed through a VPN:

- Websites generally see the VPN server's public IP address, rather than your original public IP.
    
- Your apparent location may change to the VPN server's location.
    
- Your local ISP can generally see that you are communicating with a VPN server, but cannot normally read the contents of properly encrypted VPN traffic.
    

Example: If you connect to a VPN server in Japan, websites may treat your connection as coming from Japan. You might see Japanese-language content or region-specific versions of websites.

## 6. VPN limitations and risks

- DNS leaks: DNS requests may travel outside the VPN, potentially revealing which domains you access.
    
- IP leaks: Your actual public IP address may be exposed if the VPN is misconfigured or traffic bypasses the tunnel.
    
- Split tunneling: Only selected traffic uses the VPN; other traffic uses your normal Internet connection.
    
- Legal restrictions: VPN use is restricted or regulated in some countries. Check local laws before using one, especially while travelling.
    
- Privacy limitations: A VPN does not make you completely anonymous or protect you from every online threat.
    

Important: Use a DNS leak test and an IP address check when you need to verify whether your VPN is routing traffic as expected.

## 7. Quick Revision ⚡

|Term|Meaning|
|---|---|
|VPN|Virtual Private Network|
|VPN tunnel|Protected connection carrying VPN traffic|
|VPN client|Software or device that connects to a VPN server|
|VPN server|Endpoint that receives VPN connections and provides access to configured networks|
|Site-to-site VPN|Connects entire networks|
|Remote-access VPN|Connects an individual device|
|DNS leak|DNS requests escape the intended VPN protection|
|Split tunneling|Only selected traffic passes through the VPN|

### Remember this for TryHackMe

- Virtual = uses existing network infrastructure.
    
- Private = protects traffic in transit.
    
- Site-to-site = office network to office network.
    
- Remote access = individual device to private network.
    
- VPN IP masking works when traffic is routed through the VPN server.
    
- A VPN is not complete anonymity; leaks and misconfiguration can expose information.