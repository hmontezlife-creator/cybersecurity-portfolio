# Analyzing network structure and security

**Status:** Complete

**Course:** Google Cybersecurity Professional Certificate, Course 3: Connect and Protect: Networks and Network Security

## Scenario
Several customers of the company yummyrecipesforme.com reported that they could not access the website and received the error "destination port unreachable" after waiting for the page to load. As a cybersecurity analyst, I analyzed the DNS and ICMP traffic in the tcpdump log to determine the cause of the issue and documented my findings in a cybersecurity incident report.

## What I did
- Reviewed the tcpdump packet capture of the DNS and ICMP traffic between the client and the DNS server.
- Identified the protocol and port involved in the failed connection attempts.
- Analyzed the ICMP error messages returned in response to the client's DNS queries.
- Determined the most likely cause of the incident and documented the analysis using the incident report template.

## Results
- The client (`192.51.100.15`) sent repeated DNS A-record queries for `yummyrecipesforme.com` over UDP to the DNS server at `203.0.113.2`, starting at 13:24:32.
- Each query received an ICMP error response: `udp port 53 unreachable`. Port 53 is the port used for DNS queries and responses.
- No DNS response was ever received, so the domain name could not be resolved to an IP address and the website was unreachable.
- Likely cause: the DNS service on server `203.0.113.2` was not running or was not listening on UDP port 53 (alternatively, a firewall may have been blocking or rejecting traffic to that port).

## Skills demonstrated
- Analyzing network traffic captured with tcpdump
- Understanding DNS queries and the roles of UDP and ICMP
- Interpreting ICMP error messages such as "udp port 53 unreachable"
- Identifying the root cause of a network connectivity incident
- Documenting findings in a cybersecurity incident report

## Files
- [Cybersecurity incident report: Network traffic analysis (PDF)](Cybersecurity-incident-report-network-traffic-analysis.pdf)
