# TCPdump Log Analysis: DNS and ICMP

## Overview
A network traffic analysis exercise focused on investigating DNS resolution failures using tcpdump logs and identifying the likely cause of a simulated cybersecurity incident.

## Objectives
- Analyze DNS queries sent over UDP port 53.
- Examine ICMP error responses associated with failed DNS requests.
- Identify the likely cause of the incident and document the findings.

## Key Findings
- DNS queries for `yummyrecipesforme.com` were sent to the DNS server over UDP port 53.
- The server returned ICMP **Port Unreachable** errors in response to the requests.
- The repeated failures indicated that DNS resolution was unsuccessful.
- The likely cause was an inactive or unavailable DNS service. Server misconfiguration or a potential DoS attack were considered possible explanations.

## Tools Used
- tcpdump
- Network traffic log analysis

## Report and Evidence
The full incident report, including the investigation timeline, traffic analysis, and findings, is documented in this directory.

Screenshots of the relevant tcpdump log entries are included as supporting evidence.

## Skills Practiced
- DNS and ICMP traffic analysis
- UDP and port-level troubleshooting
- Network incident investigation
- Technical reporting and evidence-based analysis

## Disclaimer
This exercise is for educational purposes and represents a simulated network incident.
