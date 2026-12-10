# NetworkMiner PCAP Forensics & Host Fingerprinting

| Field | Detail |
|---|---|
| **Platform** | TryHackMe — SOC Level 1 Path (NetworkMiner) |
| **Tools** | NetworkMiner (compared across versions), Wireshark for validation |
| **Data Source** | Provided PCAP capture(s) |
| **Focus** | Host inventory, OS fingerprinting, session analysis, DNS review, cleartext credential discovery |
| **MITRE ATT&CK** | T1040 Network Sniffing · T1552 Unsecured Credentials |

## 1. Executive Summary
Network captures were processed with NetworkMiner to build a host-centric picture of the environment: which hosts were present, what operating systems they ran, who they talked to and how much data moved, what domains they resolved, and whether any **credentials crossed the network in cleartext**. Cleartext credentials and unencrypted protocols were identified as the primary risk.

## 2. Objectives
- Inventory hosts (IP, MAC, vendor, hostname, OS fingerprint, open ports).
- Quantify sessions and bytes sent/received per host.
- Review DNS queries for suspicious or unexpected domains.
- Extract cleartext credentials and transferred files.

## 3. Methodology

### Step 1 — Load the capture
`File → Open` the PCAP. NetworkMiner parses the full capture passively and populates its tabs without generating traffic.

### Step 2 — Host inventory and fingerprinting (Hosts tab)
For each host, expanded the node to record IP and MAC address, NIC vendor, hostname, **OS fingerprint** (passive fingerprinting from TTL, TCP window size, and other packet attributes), open TCP ports, and **bytes sent/received**.

### Step 3 — Session analysis (Sessions tab)
Reviewed client/server pairs, ports, and start times to identify the busiest conversations and unusual service use.

### Step 4 — DNS review (DNS tab)
Sorted DNS queries to identify the domains resolved by each host and flag anything unexpected (random-looking names, unusual TLDs, uncommon record types).

### Step 5 — Credentials, files, and parameters
- **Credentials tab:** usernames, passwords, and hashes captured from cleartext protocols (e.g., HTTP, FTP, NTLM challenge/response, Kerberos).
- **Files / Images tabs:** reconstructed files transferred over the network, with hashes and source/destination.
- **Parameters / Keywords tabs:** form fields and keyword searches across the capture.

### Step 6 — Validate in Wireshark
Spot-checked key findings in Wireshark (e.g., `ftp`, `http.authbasic`, `ntlmssp`) to confirm NetworkMiner's parsing.

## 4. Findings

| Finding | Value |
|---|---|
| Total hosts identified | `<COUNT>` |
| Host of interest — IP / MAC | `<IP>` / `<MAC>` |
| NIC vendor | `<VENDOR>` |
| OS fingerprint | `<OS_GUESS>` |
| Bytes sent / received (host of interest) | `<BYTES_SENT>` / `<BYTES_RECEIVED>` |
| Notable sessions | `<CLIENT → SERVER:PORT>` |
| Notable DNS queries | `<DOMAINS>` |
| Cleartext credentials found (protocol, count) | `<PROTOCOL>, <COUNT>` — *values redacted* |
| Files extracted | `<FILENAMES + MD5/SHA256>` |

> Credential values are redacted in this write-up. Only the protocol, account type, and exposure are documented.

**Evidence**

![Hosts tab with OS fingerprint](./screenshots/01-hosts-fingerprint.png)
![Sessions tab](./screenshots/02-sessions.png)
![DNS tab](./screenshots/03-dns-queries.png)
![Credentials tab (redacted)](./screenshots/04-credentials-redacted.png)

## 5. Risk Assessment
| Risk | Impact |
|---|---|
| Credentials transmitted in cleartext | Anyone able to sniff the network can capture and reuse valid accounts |
| Unencrypted file transfer | Sensitive data exposed in transit |
| Accurate passive OS fingerprinting | Attackers can identify outdated/vulnerable systems without active scanning |

## 6. Recommendations
1. Replace cleartext protocols with encrypted alternatives (HTTPS, SFTP/FTPS, LDAPS).
2. Force a password reset for every account exposed in the capture.
3. Enforce NTLMv2/Kerberos hardening and disable legacy authentication where possible.
4. Alert in the SIEM/IDS on cleartext authentication (FTP `USER/PASS`, HTTP Basic auth).
5. Investigate unexpected DNS lookups against threat intelligence.

## 7. Lessons Learned
- NetworkMiner's host-centric view is faster than Wireshark for building an inventory; Wireshark is better for packet-level validation — they complement each other.
- Different NetworkMiner versions present data differently; verifying with a second tool avoids reporting parsing errors as findings.

[← Back to investigations](../README.md)
