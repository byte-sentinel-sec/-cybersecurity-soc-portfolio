# NIST CSF Incident Response — ICMP Flood (DoS)

**Course:** Connect and Protect: Networks and Network Security · **Type:** Incident report analysis
**Framework:** NIST Cybersecurity Framework (CSF)
**Skills:** Incident response, DoS mitigation, firewall hardening, recovery planning

| NIST CSF Function | Analysis |
|---|---|
| **Summary** | The organization experienced a DoS attack this morning that compromised the internal network for two hours until it was resolved. During the attack, network services suddenly stopped responding due to an incoming flood of ICMP packets. Normal internal network traffic could not access any network resources. |
| **Identify** | The investigation found that a malicious actor sent a flood of ICMP pings into the company's network through an **unconfigured firewall**. This vulnerability allowed the attacker to overwhelm the network through a denial of service (DoS) attack. |
| **Protect** | To prevent a recurrence, the team will implement: (1) a new firewall rule to **rate-limit incoming ICMP packets**; (2) **source IP address verification** on the firewall to detect spoofed IP addresses on incoming ICMP packets; (3) **network monitoring software** to detect abnormal traffic patterns. |
| **Detect** | Network monitoring software will baseline normal traffic patterns and flag unusual spikes immediately. An **IDS/IPS** will also be deployed to filter out suspicious ICMP traffic before it can cause damage. |
| **Respond** | The incident management team responded immediately to contain the damage: all incoming ICMP packets were **blocked at the firewall** to stop the flood, and **non-critical network services were taken offline** so the team could focus entirely on resolving the threat. |
| **Recover** | Once the attack was stopped, critical network services were restored so day-to-day operations could resume and internal traffic could securely access resources. Future recovery will follow a phased approach, prioritizing core infrastructure (firewall, primary servers) before bringing non-critical services back online. **Automated configuration backups** for network devices will be set up so clean settings can be restored instantly if an asset is compromised. IT staff will receive real-time updates through a dedicated out-of-band channel, and an all-clear email will be sent to end users once resources are confirmed safe. |

## Reflections / Notes
This incident exposed a critical gap in perimeter defense: an unconfigured firewall left the network open to a basic ICMP flood. While the manual response contained the threat within two hours, relying on reactive measures slows recovery and impacts productivity. Proactive firewall configuration and automated detection are the key improvements.

[← Back to labs](../README.md)
