# Task 5 - Capture and Analyze Network Traffic Using Wireshark

## Objective

The objective of this task is to capture live network packets and analyze different network protocols using Wireshark. This helps in understanding how data flows across a network.

---

## Tools Used

* Wireshark (Network Packet Analyzer)
* Command Prompt (for generating traffic using ping)

---

## Project Structure

Task5_wireshark/
│
├── capture.pcap
├── README.md
└── screenshots/
    ├── 1_capture_running.png
    ├── 2_generating_traffic.png
    ├── 3_dns_filter.png
    ├── 4_tcp_filter.png
    ├── 5_tls_filter.png
    └── 6_packet_details.png

## Steps Performed

1. Installed Wireshark and required dependencies (Npcap).
2. Launched Wireshark and selected the active network interface.
3. Started packet capture.
4. Generated network traffic by:
   * Running `ping google.com` in Command Prompt
5. Captured packets for a short duration.
6. Stopped the capture.
7. Applied filters to analyze specific protocols:
   * DNS
   * TCP
   * TLS
8. Inspected packet details such as source, destination, and protocol structure.
9. Saved the captured file in `.pcap` format.
10. Took screenshots of important steps.

---

## Protocols Identified

### 1. DNS (Domain Name System)

* Used to resolve domain names into IP addresses.
* Example: Request to find IP of a website.

### 2. TCP (Transmission Control Protocol)

* Connection-oriented protocol.
* Ensures reliable data transfer.

### 3. TLS

* Encrypted using TLS.

---

## Observations

* DNS requests occur before accessing websites.
* TCP establishes connections before data transfer.
* TLS traffic is encrypted and cannot be easily read.
* Multiple protocols work together in network communication.

---

## Conclusion

This task provided hands-on experience in capturing and analyzing network traffic. It improved understanding of how different protocols interact and how Wireshark can be used for network troubleshooting and security analysis.

---
