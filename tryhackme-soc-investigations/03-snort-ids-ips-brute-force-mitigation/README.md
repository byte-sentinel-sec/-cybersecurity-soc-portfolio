# Snort IDS/IPS — Live SSH Brute-Force Detection & Mitigation

| Field | Detail |
|---|---|
| **Platform** | TryHackMe — SOC Level 1 Path (Snort Challenge — Live Attacks, Scenario 1) |
| **Tools** | Snort (packet logger, offline reader, inline IPS), Linux CLI (`grep`, `awk`, `sort`, `uniq`) |
| **Data Source** | Live traffic on the lab sensor |
| **Threat** | Ongoing SSH brute-force attack |
| **MITRE ATT&CK** | T1110.001 Brute Force: Password Guessing · T1021.004 Remote Services: SSH |
| **Outcome** | Attacker and target identified from captured traffic; custom drop rule written and validated; attack blocked in inline IPS mode |

## 1. Executive Summary
A live brute-force attack was running against the protected network. Snort was used in packet-logger mode to capture traffic, and the capture was then analyzed from the command line to rank destinations and sources by packet count. This identified **`10.10.245.36`** repeatedly opening new connections to **SSH (TCP 22) on `10.10.140.29`**. A custom `drop` rule was written, the configuration was validated, and Snort was redeployed in **inline IPS mode**, where the alert log confirmed the attacker's connection attempts were being blocked.

## 2. Detection

### Step 1 — Capture live traffic (packet logger mode)
```bash
sudo snort -dev -l .
```
Traffic was logged for about 15 seconds and stopped with `Ctrl+C`. Snort captured **3,552 packets**. The high bad-checksum count in the summary is typical of virtual network adapters that offload checksum calculation, and was not treated as malicious.

![Capture summary](./01-sniffer-capture.png)

### Step 2 — Rank traffic to find the attack
Instead of scrolling through thousands of packets, the log was read back and summarized by endpoint.

**Top destinations** (field 4 = destination `IP:port`):
```bash
sudo snort -r snort.log.<timestamp> -q | grep -- "->" | awk '{print $4}' | sort | uniq -c | sort -nr | head
```

**Top sources** (field 2 = source `IP:port`):
```bash
sudo snort -r snort.log.<timestamp> -q | grep -- "->" | awk '{print $2}' | sort | uniq -c | sort -nr | head
```

![Log analysis](./02-log-analysis.png)

### Step 3 — Interpret the results

| Observation | Interpretation |
|---|---|
| `10.10.140.29:22` received 631 packets and sent 793 | An SSH server under heavy, sustained load |
| `10.10.245.36` appears on many different high ports (46608, 46860, 46862, 46864, ...), about 15 packets each | Each port is a **separate, short-lived connection** — one login attempt, then disconnect, then a new attempt. This fan-out across source ports is the signature of brute force |
| `10.48.136.250:80`, `10.48.123.255`, `172.31.x.x` | Lab sensor, its management/web console, and cloud infrastructure traffic — identified as benign noise and excluded |

**Conclusion:** `10.10.245.36` is brute-forcing SSH on `10.10.140.29`.

## 3. Mitigation

### Step 4 — Write a drop rule
Added to `/etc/snort/rules/local.rules`:
```
drop tcp any any <> any 22 (msg:"Brute-force attempt blocked"; sid:1000001; rev:1;)
```

| Part | Meaning |
|---|---|
| `drop` | Block the packet (takes effect in inline IPS mode) and log an alert |
| `tcp any any <> any 22` | Any TCP traffic, in either direction, involving port 22 |
| `msg` | Text written to the alert log |
| `sid:1000001` | Unique rule ID (local rules use 1,000,000+) |
| `rev:1` | Rule revision number |

![Drop rule](./03-drop-rule.png)

### Step 5 — Validate the configuration
```bash
sudo snort -c /etc/snort/snort.conf -T
```
Result: `Snort successfully validated the configuration!`

### Step 6 — Deploy inline IPS mode
```bash
sudo snort -c /etc/snort/snort.conf -q -Q --daq afpacket -i eth0:eth1 -A full
```

| Flag | Purpose |
|---|---|
| `-Q` | Inline mode, so `drop` rules actively block traffic |
| `--daq afpacket` | AFPacket data acquisition module for inline operation |
| `-i eth0:eth1` | Bridge the interface pair, placing Snort in the traffic path |
| `-A full` | Full alert detail written to `/var/log/snort/alert` |
| `-q` | Quiet mode |

Alerts were monitored live from a second terminal:
```bash
sudo tail -f /var/log/snort/alert
```

### Result
The alert log shows the rule firing against the attacker:
```
[**] [1:1000001:1] Brute-force attempt blocked [**]
[Priority: 0]
12/11-09:59:27.176232 10.10.245.36:46596 -> 10.10.140.29:22
TCP TTL:64 TOS:0x0 ID:12629 IpLen:20 DgmLen:60 DF
******S* Seq: 0x26213F68  Ack: 0x0  Win: 0xF507  TcpLen: 40
```
The `S` flag shows these were **SYN packets** — the attacker's *new* connection requests — so each login attempt was stopped before a TCP session could be established. The lab's success indicator confirmed the attack had been stopped.

![IPS mode blocking](./04-ips-mode-blocking.png)

## 4. Findings Summary

| Finding | Value |
|---|---|
| Attacker | `10.10.245.36` |
| Target | `10.10.140.29` — SSH, TCP 22 |
| Attack pattern | Many short-lived connections from rotating source ports (about 15 packets each) |
| Rule deployed | `sid:1000001` — drop TCP port 22 |
| Result | New attacker connections (SYN) blocked in inline IPS mode |

## 5. Recommendations
1. **Narrow the rule.** Blocking all of port 22 stops the attack but also blocks legitimate administrators. A steady-state rule should target the attacker:
   ```
   drop tcp 10.10.245.36 any -> 10.10.140.29 22 (msg:"SSH brute-force source blocked"; sid:1000002; rev:1;)
   ```
2. **Detect by rate, not just port.** Use a `detection_filter` to alert on many connections from one source in a short time, which catches brute force from any IP:
   ```
   alert tcp any any -> $HOME_NET 22 (msg:"Possible SSH brute force"; flags:S; detection_filter:track by_src, count 5, seconds 30; sid:1000003; rev:1;)
   ```
3. **Harden SSH.** Disable password authentication in favor of keys, disable root login, and add fail2ban or account lockout.
4. **Check for success.** Review `/var/log/auth.log` on `10.10.140.29` for any successful logins from `10.10.245.36` before the block, and reset credentials if found.

## 6. Lessons Learned
- Summarizing a capture with `grep | awk | sort | uniq -c` turns thousands of packets into a ranked list in seconds.
- Brute force shows up as **many connections**, not just many packets — the rotating source ports were the key clue.
- Knowing which traffic belongs to the lab itself (sensor console, cloud infrastructure) prevents chasing false leads.
- IDS mode observes; inline IPS mode with `drop` is what actually stops an attack — and validating the config (`-T`) first avoids taking the network down with a broken rule.

[← Back to investigations](../README.md)
