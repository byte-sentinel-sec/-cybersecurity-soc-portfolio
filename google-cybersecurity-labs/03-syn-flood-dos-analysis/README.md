# SYN Flood DoS Attack Analysis

**Course:** Connect and Protect: Networks and Network Security · **Type:** Cybersecurity incident report
**Skills:** TCP three-way handshake, DoS identification, network log analysis

## Section 1 — Type of Attack

**Symptom:** Website visitors received a connection timeout error. A connection timeout occurs when a browser or gateway tries to reach a web server, but the server fails to respond or accept the connection within a set time limit. This usually happens when the server is crashed, offline, or blocked by a firewall.

**Log findings:** The logs show the web server struggling to keep up with an abnormal volume of rapid SYN requests. The attacker is flooding the system with multiple SYN requests every second, overwhelming the server's capacity to respond.

**Conclusion:** This event is a **SYN flood attack**, a type of Denial of Service (DoS) attack.

## Section 2 — How the Attack Causes the Website to Malfunction

### Normal TCP three-way handshake
1. **SYN** — The client sends a synchronization (SYN) packet to the server requesting a connection.
2. **SYN-ACK** — The server responds with a SYN-ACK packet, accepting the request and reserving resources for the connection.
3. **ACK** — The client sends a final ACK packet, and the connection is established.

### What happens during a SYN flood
The attacker floods the server with thousands of SYN connection requests. The server responds to each one and sets aside memory while waiting for the final ACK. Because the attacker never completes the handshake, the server fills up with thousands of **half-open connections**, rapidly draining its resources until it can no longer accept legitimate visitors.

### What the logs indicate
The network logs show an abnormal, rapid spike in incoming SYN packets arriving every second **without any completed connections**. As the server's connection resources are exhausted, legitimate requests time out — which matches the error customers reported.

### Recommended mitigations
- Rate-limit or filter excessive SYN traffic at the firewall.
- Block the offending source IP(s) and monitor for spoofed addresses.
- Enable SYN cookies on the web server and deploy IDS/IPS alerting for SYN floods.

[← Back to labs](../README.md)
