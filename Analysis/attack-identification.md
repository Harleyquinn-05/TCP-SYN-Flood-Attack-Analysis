# Attack Identification – TCP SYN Flood

## 1. Objective

The objective of this analysis is to identify the network attack affecting the company's web server by examining the TCP/HTTP traffic logs provided in the Coursera activity.

## 2. Identified Attack

- **Attack:** TCP SYN Flood
- **Attack category:** Denial of Service (DoS)
- **Attacker IP:** 203.0.113.0
- **Target server IP:** 192.0.2.1
- **Target port:** 443 (HTTPS)

## 3. Evidence from the Logs

The following observations indicate a TCP SYN Flood attack:

1. Log entries 52–54 show the initial interaction between the attacker's IP address and the web server.
2. The attacker repeatedly sends SYN packets to the server instead of completing normal connection requests.
3. Log entries 73, 77 and 80 show failed communications, including RST, ACK packets and an HTTP 504 Gateway Time-out error.
4. The colour-coded log identifies failed legitimate visitor connections with yellow highlighting.
5. From log entry 125 onward, the log shows attack traffic without further responses to legitimate visitors.

## 4. Why This Is a DoS Attack

The repeated SYN requests originate from a single source IP address, 203.0.113.0. The server becomes overwhelmed and cannot respond properly to legitimate website visitors.

Since the observed attack comes from one source, the evidence supports classifying it as a direct Denial of Service (DoS) attack rather than a Distributed Denial of Service (DDoS) attack.

## 5. Conclusion

The provided traffic logs indicate that a TCP SYN Flood attack disrupted the company's web server. Repeated SYN requests affected the server's ability to handle legitimate connections, resulting in connection failures and timeout errors.
