# TryHackMe SOC Level 1 — Investigations

SOC-style write-ups of hands-on labs from the TryHackMe SOC Level 1 path (in progress — 46% complete). Room answers and flags are intentionally omitted; each write-up documents methodology, findings, and response actions the way an analyst would in an incident ticket.

| # | Investigation | Tools | MITRE ATT&CK |
|---|---|---|---|
| A | [HTTP User-Agent & JNDI Exploit Detection](./01-wireshark-http-useragent-jndi-detection/) | Wireshark | T1595.002, T1190 |
| B | [PCAP Forensics & Host Fingerprinting](./02-networkminer-pcap-forensics/) | NetworkMiner | T1040, T1552 |
| C | [Live Brute-Force Mitigation](./03-snort-ids-ips-brute-force-mitigation/) | Snort IDS/IPS | T1110 |

**Adding evidence:** drop screenshots into each project's `screenshots/` folder using the filenames referenced in its README, then replace every `<placeholder>` with your own values.

[← Back to portfolio home](../README.md)
