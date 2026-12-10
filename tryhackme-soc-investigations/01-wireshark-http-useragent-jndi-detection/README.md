# Wireshark Traffic Analysis — HTTP User-Agent & JNDI Exploit Detection

| Field | Detail |
|---|---|
| **Platform** | TryHackMe — SOC Level 1 Path (Wireshark: Traffic Analysis) |
| **Tools** | Wireshark, CyberChef (Base64 decoding) |
| **Data Source** | Provided PCAP capture(s) |
| **Threat** | Web reconnaissance tooling and Log4Shell (CVE-2021-44228) JNDI injection |
| **MITRE ATT&CK** | T1595.002 Vulnerability Scanning · T1190 Exploit Public-Facing Application · T1105 Ingress Tool Transfer |
| **Severity (assessed)** | High — remote code execution attempt against a web service |

## 1. Executive Summary
Analysis of HTTP traffic in the provided captures identified requests carrying **anomalous User-Agent strings** associated with automated scanning tools and **JNDI lookup payloads** (`${jndi:ldap://...}`) characteristic of Log4Shell exploitation. The source host, targeted server, exploitation timeline, and callback infrastructure were identified and documented as indicators of compromise (IOCs).

## 2. Objectives
- Baseline HTTP traffic and identify User-Agent strings that deviate from legitimate browser patterns.
- Detect and extract JNDI injection payloads in HTTP requests.
- Decode any obfuscated (Base64) commands embedded in the payloads.
- Produce IOCs and detection recommendations.

## 3. Methodology

### Step 1 — Scope the capture
`Statistics → Capture File Properties`, `Statistics → Protocol Hierarchy`, and `Statistics → Conversations` were used to understand capture duration, protocol mix, and the top talkers before filtering.

### Step 2 — Enumerate HTTP User-Agents
```
http.request
http.user_agent
```
Applied `http.user_agent` as a column and sorted it to group identical values. Legitimate browser traffic shares consistent `Mozilla/5.0 (...)` patterns; the following were treated as anomalies:

| Anomaly type | What to look for |
|---|---|
| Scanner/tool signatures | `Nmap Scripting Engine`, `sqlmap`, `Wfuzz`, `Nikto` |
| Malformed browser strings | Misspellings or wrong versions such as `Mozilla/5.00` or `Mozlila` |
| Payloads in the header | `${`, `jndi`, `==` (Base64 padding) inside the User-Agent field |

```
(http.user_agent contains "Nmap") or (http.user_agent contains "sqlmap") or (http.user_agent contains "Wfuzz") or (http.user_agent contains "Nikto")
```

### Step 3 — Hunt for JNDI exploitation
```
http.request.method == "POST"
(frame contains "jndi") or (frame contains "Exploit")
(http.user_agent contains "$") or (http.user_agent contains "==")
```
Matching packets were investigated with `Follow → HTTP Stream` to view the full request, the injected header/field, and the server response.

### Step 4 — Decode the payload
The Base64 segment of the JNDI string was copied and decoded in CyberChef (`From Base64`) to reveal the command the attacker attempted to execute on the target.

### Step 5 — Timeline and callback analysis
Correlated the first exploit request with subsequent outbound connections from the victim (e.g., LDAP to the attacker's server, follow-on HTTP download) to confirm whether the exploit triggered a callback.

## 4. Findings

| Finding | Value |
|---|---|
| Attacker source IP | `<ATTACKER_IP>` |
| Target server IP / port | `<TARGET_IP>:<PORT>` |
| Anomalous User-Agent(s) observed | `<USER_AGENT_STRINGS>` |
| First exploitation attempt (frame / time) | `<FRAME_NO>` / `<TIMESTAMP>` |
| JNDI lookup destination | `<LDAP_CALLBACK_HOST:PORT>` |
| Decoded command | `<DECODED_COMMAND_SUMMARY>` |
| Evidence of successful callback | `<YES/NO + supporting frames>` |

**Evidence**

![User-Agent column sorted](./screenshots/01-useragent-anomalies.png)
![JNDI filter results](./screenshots/02-jndi-filter.png)
![Follow HTTP stream](./screenshots/03-http-stream-payload.png)
![CyberChef decoded payload](./screenshots/04-cyberchef-decode.png)

## 5. Indicators of Compromise

| Type | Indicator | Context |
|---|---|---|
| IP | `<ATTACKER_IP>` | Scanning and exploit source |
| IP / Domain | `<CALLBACK_HOST>` | JNDI/LDAP callback server |
| String | `${jndi:ldap://` | Log4Shell payload pattern |
| User-Agent | `<MALICIOUS_UA>` | Tool or payload-bearing UA |

## 6. Response & Detection Recommendations
1. **Contain:** Block the attacker IP and callback infrastructure at the perimeter firewall/proxy.
2. **Remediate:** Identify and patch vulnerable Log4j versions (2.17.1 or later); where patching is delayed, apply vendor mitigations.
3. **Detect:** Add SIEM/IDS alerts for `jndi:` (including obfuscated forms such as `${${lower:j}ndi:`) in HTTP headers, and for known scanner User-Agents.
4. **Hunt:** Review web server logs and outbound LDAP/RMI traffic from servers for the same exposure window.

## 7. Lessons Learned
- Sorting a single header field (User-Agent) quickly separates automated tooling from human traffic.
- Exploit payloads hide in headers that applications log — anything an app logs is attack surface.
- Confirming the callback is what separates an *attempted* exploit from a *successful* compromise when assigning severity.

[← Back to investigations](../README.md)
