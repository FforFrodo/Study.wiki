### HTTP response codes:

- **Informational responses** ( 100 – 199 )
- **Successful responses** ( 200 – 299 )
- **Redirection messages** ( 300 – 399 )
- **Client error responses** ( 400 – 499 )
- **Server error responses** ( 500 – 599 )

### **Domain Name System**
**DNS** is the hierarchical and decentralised naming system which identifies servers and resources reachable through **Internet Protocol (IP)** networks.
They are used to map human friendly domain names to the numerical IP addresses which computers use to locate computers and devices across underlying network protocols.
Resource Records
DNS specifies a database of information elements for network resources categorised as **DNS records** and organised as **Record Types (Resource Records (RRs))**.
Each Record has a type- Name & Number, an expiration time, a class, and type specific data.

### **Routing / Privacy / Security**
DNS protocol has no confidentiality controls. User queries and nameserver responses are sent unencrypted which enables packet sniffing, DNS cache poisoning and man in middle attacks.

#### **Counter privacy/Counter Surveillance**
- **VPN**s move DNS resolution to a VPN operator and hide user traffic from local ISP.
Tor replaces traditional DNS resolution with anonymous .onion domains, hiding name resolution and user traffic behind onion routing.
- **Proxies and public DNS servers** move actual DNS resolution to 3rd party providers, who usually promise little or no request logging. 
- **Public DNS servers** can be queried using traditional DNS protocol, so they provide no protection from local surveillance. Or DNSoverHTTPS, DNSoverTLS, and DNScrypt which do provide some protection.

### **Transport Layer Security (TSL) [Formally SSL]**
#### **TSL encrypts data which is transmitted across the Web**
- TSL or SSL initiates an authentication process called Handshaking between two devices to ensure both devices are who they say they are.
- TSL/SSL digitally signs data to ensure data integrity, verifying that the data is not tampered with before reaching its destination.

#### **TSL certificate** 
SSL or TSL can only be implemented by websites which have an SSL certificate (Padlock ID badge stored by the website/server) (HTTPS).
**The Public Key** makes encryption possible.
A user’s device views the public key and uses it to establish secure encryption keys with the server
**The Private key** is kept secret by the web server and decrypts data which has been encrypted by the public key.
Certificate Authorities are responsible for issuing SSL certificates
- **Single domain certificates** apply only to one Domain.
- **Wildcard domain certificates** apply to one domain including all of it’s subdomains.
- **Multi domain certificates** apply to multiple unrelated domains.

### **Secure Shell Protocol (SSH)**
Is an **encryption protocol** for operating network services securely over an unsecured network. It’s most notable applications are **remote login** and **command line** execution.
Server-client architecture- connecting SSH client instances with an SSH server.

#### 3 Principal hierarchical components:
- **The Transport layer** provides server authentication, confidentiality and integrity.
- **The User authentication** protocol validates the user to the server.
- **The connection protocol** multiplexes the encrypted tunnel into multiple logical communication channels.

### **TCP v UDP**
- TCP is a **connection-oriented protocol**.
- UDP is a **connectionless protocol**.
TCP is slower than UDP.
TCP sequences data and can retransmit lost packets. It is used for HTTP, HTTPS, FTP, etc.
UDP cannot guarantee delivery and does not sequence data with minimal error checking.
It is used for Video streaming, DNS, VoIP, etc.