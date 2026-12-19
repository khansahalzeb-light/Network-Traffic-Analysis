# Project 01: Network Traffic Analysis with Wireshark

**Author:** Sahal Zeb Khan  
**Tool:** Wireshark with Npcap  
**Dataset:** Public sample capture `http.cap`  
**Project type:** Beginner network protocol analysis

## Objective
Analyze an offline sample packet capture to identify protocols, inspect TCP communication, interpret an HTTP request and response, and review DNS resolution evidence. The exercise uses a supplied sample rather than intercepting live third-party communications.

## Key findings
- Total capture: **43 packets**.
- IPv4: **43 packets (100%)**.
- TCP: **41 packets (95.3%)**.
- UDP: **2 packets (4.7%)**.
- DNS: **2 packets**.
- HTTP: **4 packets**.
- TCP endpoints: `145.254.160.237:3372` and `65.208.228.223:80`.
- HTTP request: `GET /download.html HTTP/1.1`.
- Host header: `www.ethereal.com`.
- HTTP response: `HTTP/1.1 200 OK`.
- Content type: `text/html`; content length: `18,070` bytes.
- DNS query: `pagead2.googlesyndication.com`, type A. The response included a CNAME to `pagead2.google.com`; displayed TTL: `48,321` seconds.

## Protocol hierarchy
| Protocol / layer | Packets | Packet share | Bytes |
|---|---:|---:|---:|
| Frame / Ethernet | 43 | 100.0% | 25,091 |
| IPv4 | 43 | 100.0% | 25,091 |
| UDP | 2 | 4.7% | 602 |
| DNS (within UDP) | 2 | 4.7% | 193 |
| TCP | 41 | 95.3% | 24,489 |
| HTTP (within TCP) | 4 | 9.3% | 1,812 |
| Line-based text | 1 | 2.3% | 3,608 |
| XML | 1 | 2.3% | 18,070 |

**Important:** Protocol hierarchy rows are nested. Do not add parent and child packet/byte counts together as independent totals; DNS is within UDP and HTTP is within TCP.

## Method
1. Open `http.cap` in Wireshark.
2. Inspect TCP handshake and HTTP packet details.
3. Apply the `dns` display filter and inspect query/response fields.
4. Review **Statistics → Conversations → TCP**.
5. Use **Follow → TCP Stream** to inspect the HTTP exchange.
6. Review **Statistics → Protocol Hierarchy**.

## Security observation
The sample uses HTTP, so application headers and response content are readable in the reconstructed stream. HTTPS uses TLS to protect application data in transit. This is a protocol observation, not evidence that the sample is malicious or that a system was compromised.

## Screenshots / evidence
The screenshots below document the setup and analysis steps.

### 1. Wireshark interface
![Wireshark interface](screenshots/02-wireshark-interface.jpg)

### 2. Packet list and HTTP traffic
![Packet list and HTTP traffic](screenshots/03-packet-list-and-http-traffic.jpg)

### 3. DNS query and answer details
![DNS query and answer](screenshots/04-dns-query-and-answer.jpg)

### 4. TCP conversations view
![TCP conversations view](screenshots/05-tcp-conversations-empty-view.jpg)

### 5. TCP conversations results
![TCP conversations results](screenshots/06-tcp-conversations-results.jpg)

### 6. Follow TCP Stream: HTTP request and response
![Follow TCP Stream](screenshots/07-follow-tcp-stream-http.jpg)

### 7. Protocol hierarchy statistics
![Protocol hierarchy](screenshots/08-protocol-hierarchy.jpg)

## Scope and ethics
This project used a public sample capture for offline learning. Only analyze traffic you own or have explicit permission to inspect. Review screenshots and files for sensitive information before publishing.

## Report
See [`Sahal_Zeb_Khan_Project_01_Network_Traffic_Analysis.pdf`](Sahal_Zeb_Khan_Project_01_Network_Traffic_Analysis.pdf) for the detailed report.
