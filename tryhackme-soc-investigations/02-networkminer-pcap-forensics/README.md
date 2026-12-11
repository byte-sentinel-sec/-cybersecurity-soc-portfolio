# NetworkMiner PCAP Forensics & Host Fingerprinting

| Field | Detail |
|---|---|
| **Platform** | TryHackMe — SOC Level 1 Path (NetworkMiner) |
| **Tool** | NetworkMiner 2.7.2 |
| **Data Source** | `case2.pcap` (lab capture, 2015-03-06, 13:59–19:35 UTC) |
| **Focus** | Host fingerprinting, session analysis, DNS review, cleartext credential discovery, file carving |
| **MITRE ATT&CK** | T1040 Network Sniffing · T1552 Unsecured Credentials |
| **Severity (assessed)** | Medium — email account credentials exposed in cleartext |

## 1. Executive Summary
A network capture containing 472 hosts and 2,828 sessions was analyzed with NetworkMiner. The most active host, **`192.168.0.51` (`homer-xubuntu`)**, authenticated to an external email provider over **unencrypted POP3 twice**, exposing its email credentials to anyone able to observe the network. The same host downloaded a driver archive (`USB2-LAN.zip`) over plain HTTP and then generated a burst of DNS queries treating the **filename as a domain name**. The host's OS fingerprint also alternated between Linux and Windows across sessions, which should be explained before the host is considered fully identified.

## 2. Capture Overview

| Tab | Count |
|---|---|
| Hosts | 472 |
| Sessions | 2,828 |
| DNS queries | 8,940 |
| Files carved | 2,190 |
| Images | 612 |
| Credentials (excluding cookies) | 2 |

## 3. Host Fingerprinting — `192.168.0.51`
Hosts were sorted by **Received Bytes (descending)** to surface the most active internal host.

| Attribute | Value |
|---|---|
| IP / Hostname | `192.168.0.51` / `homer-xubuntu` |
| MAC / NIC vendor | `EC:F4:BB:4F:B2:45` / Dell Inc. |
| OS fingerprint | Linux (TTL 64) |
| Default gateway | `192.168.0.1` |
| Sent | 27,273 packets (2,940,411 bytes) |
| Received | 26,080 packets (16,427,937 bytes) |
| Sessions | 1,881 outgoing / 0 incoming |
| User-Agents | `Wget/1.15 (linux-gnu)`; `Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:33.0) Gecko/20100101 Firefox/33.0` |

**Analyst note:** The host details show a Linux machine (Xubuntu hostname, Firefox on Ubuntu, Wget), but the Sessions tab labels some connections from the same IP as **Windows**. Possible explanations include a Windows virtual machine sharing the host's network connection (NAT), a dual-boot system, or the IP being reassigned via DHCP to another device. This would need to be confirmed with DHCP logs or asset inventory.

![Host fingerprint](./01-hosts-fingerprint.png)

## 4. Session Analysis
Filtering the Sessions tab on `192.168.0.51` shows web browsing over HTTP (80) and HTTPS (443) to sites including `www.deltaco.se`, Google services, and `tomshardware.co.uk`, plus a **POP3 session on port 110 to `pop.gmx.com` (`212.227.17.171`) at 14:03:11 UTC**.

![Sessions](./02-sessions.png)

## 5. DNS Analysis
Every DNS query from `192.168.0.51` went to the local resolver `192.168.0.1` on port 53.

| Time (UTC) | Queries | Observation |
|---|---|---|
| 14:00:35–14:01:09 | `www.deltaco.se` | Normal lookup before visiting the vendor site |
| 14:01:48–14:01:49 | `usb2-lan.zip`, `usb2-lan.zip.pwned.se`, `www.usb2-lan.zip`, `www.usb2-lan.zip.pwned.se` | Dozens of repeated lookups within about one second |
| 14:01:52 onward | `www.google.com` and other Google domains | Normal browsing |

**Analyst note:** The `usb2-lan.zip` queries begin seconds after the host downloaded `USB2-LAN.zip` (see Section 7). The filename was resolved as if it were a hostname, with the local search domain `pwned.se` appended. This is a known risk: `.zip` is now a real top-level domain, so an attacker who registers a domain matching a common filename could receive this traffic or serve malicious content to users who click it.

![DNS queries](./03-dns-queries.png)

## 6. Cleartext Credentials
With cookies hidden and passwords masked, the Credentials tab shows two POP3 logins:

| Client | Server | Protocol | Username | Time (UTC) |
|---|---|---|---|---|
| `192.168.0.51` (homer-xubuntu) | `212.227.17.171` (pop.gmx.com) | POP3 | `homer.pwned.se@gmx.com` | 2015-03-06 14:03:11 |
| `192.168.0.51` (homer-xubuntu) | `212.227.17.187` (pop.gmx.com) | POP3 | `homer.pwned.se@gmx.com` | 2015-03-06 19:35:42 |

POP3 on port 110 sends the username and password in plain text. The password was captured both times; it is masked in this write-up.

![Credentials (passwords masked)](./04-credentials-redacted.png)

## 7. File Carving
NetworkMiner reassembled 2,190 files from unencrypted HTTP traffic, including:
- **`USB2-LAN.zip`** (1,008 bytes) from `194.237.134.20` (`www.deltaco.se`) — a driver archive delivered over HTTP with no integrity protection.
- Web page, script, and tracking files (`.html`, `.js`) from Bing, ad networks, and analytics services.
- Bing traffic to a second internal host, **`192.168.0.53` (`password-ned-xp`)**, whose hostname suggests a legacy Windows XP system.

![Carved files](./05-files.png)

## 8. Risk Assessment

| Risk | Impact |
|---|---|
| Email credentials sent over cleartext POP3 | Anyone on the network path can capture and reuse the account |
| Software downloaded over HTTP | Files can be swapped or tampered with in transit |
| Filenames resolved as domain names | Traffic can leak to, or be hijacked by, look-alike `.zip` domains |
| Possible legacy Windows XP host (`192.168.0.53`) | Unsupported OS with no security patches |
| Conflicting OS fingerprints on one IP | Asset identity uncertain, which weakens attribution |

## 9. Recommendations
1. **Reset** the password for `homer.pwned.se@gmx.com` and enable multi-factor authentication.
2. **Require encrypted mail protocols** (POP3S on 995 / IMAPS on 993) and block outbound port 110 at the firewall.
3. **Download software over HTTPS only** and verify vendor checksums before installing.
4. **Monitor DNS** for queries to domains ending in common file extensions (`.zip`, `.mov`) and block or sinkhole them.
5. **Confirm** the identity of `192.168.0.51` using DHCP logs, and investigate `192.168.0.53` as a possible unsupported XP system.

## 10. Lessons Learned
- Sorting hosts by received bytes quickly identifies the busiest endpoint to investigate first.
- Hiding cookies in the Credentials tab separates real logins from session tokens.
- Correlating tabs tells a story that no single tab shows: the file download in *Files* explains the strange queries in *DNS*.
- Fingerprints are evidence, not proof — when they conflict, the conflict is itself a finding.

[← Back to investigations](../README.md)
