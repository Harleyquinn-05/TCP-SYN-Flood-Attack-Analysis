# TCP SYN Flood Attack Analysis

## Project Overview
This project investigates a simulated network security incident involving a TCP SYN Flood Denial of Service (DoS) attack against a company's web server.

The investigation uses Wireshark TCP/HTTP traffic logs to identify suspicious network activity, understand the attack mechanism, assess its impact, and recommend mitigation strategies.

## Objectives
- Analyse TCP network traffic.
- Understand the TCP three-way handshake.
- Identify abnormal SYN packet patterns.
- Differentiate between DoS and DDoS attacks.
- Assess the impact on legitimate website users.
- Recommend security controls to prevent similar attacks.

## Tools Used
- Wireshark (network traffic analysis)
- TCP/HTTP logs
- Microsoft Excel (log examination)
- GitHub (documentation and portfolio)

## Investigation Findings

**Identified Attack:** TCP SYN Flood

**Attack Category:** Denial of Service (DoS)

**Attacker IP:** 203.0.113.0

**Target Web Server:** 192.0.2.1

The logs show repeated TCP SYN requests from a single source IP address. As the traffic increases, the server struggles to process legitimate employee connections.

Observed symptoms include:
- Repeated SYN requests.
- Failed TCP connections.
- RST, ACK packets.
- HTTP 504 Gateway Time-out errors.
- Unavailability of the website.

## Business Impact
- Website service interruption.
- Employees unable to access sales information.
- Potential customer dissatisfaction.
- Lost business opportunities and revenue.

## Recommended Mitigation
- Enable TCP SYN cookies.
- Configure firewall filtering and rate limiting.
- Deploy an Intrusion Prevention System (IPS).
- Implement DDoS protection.
- Monitor abnormal network traffic.

## Learning Outcomes
This project helped develop practical understanding of network traffic analysis, TCP connection establishment, DoS attack identification, incident reporting, and network security mitigation.

## Project Source
Based on a simulated network security incident studied as part of the Google Cybersecurity Professional Certificate coursework.
