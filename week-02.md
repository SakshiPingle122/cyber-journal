# Week 02 - Website Network Traffic Analysis

**Project:** Capturing a Website Visit  
**Website:** https://example.com  
**Tool Used:** Wireshark  
**Protocols Analyzed:** DNS, TCP, TLS and HTTPS

## 1. Objective

The objective of this practical was to capture and analyze the network traffic generated while visiting a website and understand how DNS, TCP, and TLS work together to establish a secure connection.

## 2. DNS - Domain Name System

DNS converts a website's domain name into an IP address.

**Steps observed:**
- The browser needed the IP address of example.com.
- My computer performed a DNS lookup.
- A DNS query was sent to a DNS resolver.
- The resolver returned the IP address (if not already cached).

**Observation:** [Enter the DNS IP address and query result observed in Wireshark.]

## 3. TCP - Transmission Control Protocol

TCP establishes a reliable connection between the client and server.

**Three-way handshake:**
1. SYN - Client requests a connection.
2. SYN-ACK - Server acknowledges the request.
3. ACK - Client confirms the connection.

**Observation:** I examined TCP packets and identified the connection establishment process.

## 4. TLS - Transport Layer Security

TLS provides encryption and authentication for secure communication.

**Handshake process:**
1. Client Hello - Client starts TLS negotiation.
2. Server Hello - Server selects security parameters.
3. Certificate - Server provides its digital certificate.
4. Finished - Handshake verification is completed.

**Observation:** I examined TLS handshake packets and learned how secure communication is established.

## 5. HTTPS Communication

After the TLS handshake, the browser and server exchange encrypted application data using HTTPS.

This protects sensitive information during communication.

## 6. Tools and Filters Used

| Tool / Filter | Purpose |
|---|---|
| Wireshark | Network packet analysis |
| dns | Identify DNS packets |
| tcp.port == 443 | Identify TCP traffic on HTTPS port |
| tls.handshake | Identify TLS handshake messages |

## 7. Conclusion

This practical helped me understand how a browser connects to a website using DNS, TCP, and TLS.

I learned how domain names are resolved, how TCP establishes a connection, and how TLS provides encryption for secure communication.

**Week 02 Learning Status: Completed.**
