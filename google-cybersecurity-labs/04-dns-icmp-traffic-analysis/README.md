# DNS & ICMP Network Traffic Analysis (tcpdump)

**Course:** Connect and Protect: Networks and Network Security · **Type:** Cybersecurity incident report
**Tools:** tcpdump
**Skills:** Packet analysis, DNS troubleshooting, ICMP error interpretation

## Part 1 — Summary of the Problem in the DNS and ICMP Traffic Log

- **What the UDP traffic shows:** A client computer attempted to send a DNS query to a DNS server to resolve `yummyrecipesforme.com` into an IP address.
- **What came back:** The server returned an ICMP error message — `udp port 53 unreachable` — at timestamp `13:24:32.192571`, meaning the query could not be delivered.
- **Port involved:** Port **53** is used by DNS, which normally listens for incoming queries on that port.
- **Most likely issue:** The DNS service on the server is turned off, crashed, or blocked by a firewall, so the website name cannot be translated into an IP address.

## Part 2 — Analysis and Cause of the Incident

| Field | Detail |
|---|---|
| Time of incident | `13:24:32` (1:24 PM) |
| How the IT team became aware | Several customers reported they could not access the company website |
| DNS server | `203.0.113.2` |
| Protocols | UDP (DNS query), ICMP (error response) |

**Investigation steps:** A cybersecurity analyst attempted to visit the website and confirmed the error, then used the network analyzer **tcpdump** to capture packets while loading the webpage again.

**Key findings:** The browser sent a UDP request to the DNS server (`203.0.113.2`) but received an ICMP error packet stating that UDP port 53 was unreachable. This failure repeated **three times consecutively**, showing that the DNS service itself was down.

**Likely cause:** The DNS service on the server was turned off, crashed, or blocked by a firewall, preventing the website name from being translated into an IP address.

**Next steps:** Check the DNS server's service status and recent configuration or firewall changes, restart the service, and confirm resolution with a follow-up capture.

[← Back to labs](../README.md)
