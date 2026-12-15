# Cybersecurity Incident Report: TCP SYN Flood Attack

## 1. Incident Overview

**Project:** TCP SYN Flood Attack Analysis  
**Incident Type:** Denial of Service (DoS)  
**Attack Method:** TCP SYN Flood  
**Target:** Company Web Server  
**Target IP:** 192.0.2.1  
**Attacker IP:** 203.0.113.0  
**Protocol:** TCP  
**Service Affected:** HTTPS (Port 443)  
**Analysis Tool:** Wireshark TCP/HTTP Logs

## 2. Incident Summary

A travel agency's website experienced a service interruption when employees attempted to access the company's sales webpage.

The monitoring system generated an alert indicating a problem with the web server. During the investigation, network traffic logs showed an unusually high number of TCP SYN requests originating from an unfamiliar IP address.

The investigation identified a TCP SYN Flood attack, a type of Denial of Service (DoS) attack. The excessive connection requests overwhelmed the server's available resources and prevented legitimate users from accessing the website.

## 3. Investigation and Analysis

### 3.1 Network Traffic Analysis

The provided Wireshark TCP/HTTP logs were examined to identify unusual network activity.

The following observations were made:

- Multiple TCP SYN packets originated from IP address 203.0.113.0.
- The destination IP address was 192.0.2.1.
- The destination port was 443, commonly used for HTTPS traffic.
- The web server initially responded to connection requests.
- As the attack continued, legitimate employee connections started failing.
- RST, ACK packets and HTTP 504 Gateway Time-out errors appeared in the logs.
- From log entry 125 onward, the server stopped responding to legitimate traffic.

### 3.2 Identified Attack

The observed traffic patterns indicate a TCP SYN Flood attack.

A SYN Flood attack exploits the TCP three-way handshake by sending excessive SYN requests to a target server.

The server attempts to process these requests and reserve resources for pending connections. When the number of requests exceeds the server's available capacity, legitimate connection requests cannot be handled properly.

Since the logs identify a single attacking IP address, this incident is classified as a direct DoS attack rather than a DDoS attack.

## 4. TCP Three-Way Handshake

A normal TCP connection is established through three steps:

1. **SYN:** The client sends a SYN packet to request a connection with the server.
2. **SYN-ACK:** The server responds with a SYN-ACK packet to acknowledge the request.
3. **ACK:** The client sends an ACK packet to confirm the connection.

After these three steps, the TCP connection is established.

In a SYN Flood attack, the attacker sends excessive SYN requests, consuming the server's resources and affecting its ability to handle legitimate connections.

## 5. Impact on the Organization

The attack negatively affected the company's network and website availability.

Potential consequences include:

- Employees could not access the sales webpage.
- Customers could experience website connection failures.
- The company could lose potential business opportunities.
- Website downtime could affect customer trust.
- Business operations could be interrupted.

## 6. Recommended Mitigation Strategies

The following security measures can help prevent similar attacks:

1. **SYN Cookies:** Enable SYN cookies to reduce resource exhaustion caused by excessive SYN requests.
2. **Firewall Configuration:** Configure firewall rules to filter suspicious network traffic.
3. **Rate Limiting:** Restrict excessive connection requests.
4. **Intrusion Prevention System (IPS):** Detect and block suspicious network activity.
5. **DDoS Protection:** Implement a suitable DDoS protection service.
6. **Network Monitoring:** Continuously monitor network traffic for unusual patterns.

## 7. Conclusion

The investigation identified a direct TCP SYN Flood Denial of Service attack targeting the company's web server.

The analysis of network traffic logs revealed repeated SYN requests from a single source IP address. As the attack continued, the server became overwhelmed and stopped responding to legitimate employee connections.

This investigation demonstrates the importance of network traffic monitoring, attack identification, incident documentation, and implementing appropriate security controls to maintain website availability.

## 8. Learning Outcomes

Through this project, I developed an understanding of:

- TCP/IP network communication.
- TCP three-way handshake.
- Network traffic analysis using Wireshark logs.
- Identification of TCP SYN Flood attacks.
- Difference between DoS and DDoS attacks.
- Incident investigation and documentation.
- Network security mitigation techniques.

## 9. References

- Google Cybersecurity Professional Certificate – Network Security Coursework.
- Course activity: Analyze Network Attacks.
- Supporting material: How to Read a Wireshark TCP/HTTP Log.
