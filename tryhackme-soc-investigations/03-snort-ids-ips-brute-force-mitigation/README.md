# Snort IDS/IPS — Live Brute-Force Detection & Mitigation

| Field | Detail |
|---|---|
| **Platform** | TryHackMe — SOC Level 1 Path (Snort Challenge — Live Attacks) |
| **Tools** | Snort (sniffer, packet logger, and inline IPS modes), Linux CLI |
| **Data Source** | Live network traffic on the lab host |
| **Threat** | Ongoing brute-force attack against a network service |
| **MITRE ATT&CK** | T1110 Brute Force (T1110.001 Password Guessing) |
| **Outcome** | Attack source and target service identified; custom drop rule deployed; attack blocked in IPS mode |

## 1. Executive Summary
A live brute-force attack was in progress against a service on the protected host. Snort was first run in **sniffer/packet logger mode** to capture and analyze the traffic, identify the attacking source and targeted port, and confirm the brute-force pattern. A **custom drop rule** was then written and Snort was redeployed in **inline IPS mode**, which stopped the attack.

## 2. Methodology

### Step 1 — Capture live traffic (sniffer / packet logger mode)
```bash
sudo snort -dev -l .
```
Traffic was logged for a short period, then stopped with `Ctrl+C`. This writes a `snort.log.<timestamp>` file in the current directory.

### Step 2 — Analyze the captured traffic
```bash
# Review captured packets with payloads
sudo snort -r snort.log.<timestamp> -X | less

# Focus on a suspected port
sudo snort -r snort.log.<timestamp> 'tcp and port <TARGET_PORT>'
```
Indicators of brute force:
- A single source repeatedly opening new TCP connections to the same destination port.
- Short, regular intervals between attempts.
- Repeated authentication exchanges with no sustained successful session.

### Step 3 — Write a custom drop rule
Added to `/etc/snort/rules/local.rules`:
```
drop tcp any any -> $HOME_NET <TARGET_PORT> (msg:"Brute-force attempt blocked on port <TARGET_PORT>"; sid:1000001; rev:1;)
```
A narrower version scoped to the attacker reduces the risk of blocking legitimate users:
```
drop tcp <ATTACKER_IP> any -> $HOME_NET <TARGET_PORT> (msg:"Brute-force source blocked"; sid:1000002; rev:1;)
```

Validate the configuration before deploying:
```bash
sudo snort -c /etc/snort/snort.conf -T
```

### Step 4 — Deploy Snort in inline IPS mode
```bash
sudo snort -c /etc/snort/snort.conf -q -Q --daq afpacket -i eth0:eth1 -A full
```
| Flag | Purpose |
|---|---|
| `-Q` | Enable inline mode so `drop` rules actively block traffic |
| `--daq afpacket` | Use the AFPacket data acquisition module for inline operation |
| `-i eth0:eth1` | Bridge the interface pair |
| `-A full` | Full alert output |
| `-q` | Quiet mode (suppress banner/stats) |

Snort was left running and the alerts confirmed that the attacker's packets were being dropped and the attack had stopped.

## 3. Findings

| Finding | Value |
|---|---|
| Attacker source IP | `<ATTACKER_IP>` |
| Targeted service / port | `<SERVICE>` / `<TARGET_PORT>` |
| Attack pattern | `<e.g., repeated SSH authentication attempts at ~N per second>` |
| Rule deployed | `sid:1000001` (see above) |
| Time to mitigation | `<DURATION>` |

**Evidence**

![Sniffer mode capture](./screenshots/01-sniffer-capture.png)
![Log analysis showing repeated attempts](./screenshots/02-log-analysis.png)
![local.rules drop rule](./screenshots/03-drop-rule.png)
![IPS mode alerts / drops](./screenshots/04-ips-mode-blocking.png)

## 4. Recommendations
1. **Keep** the drop rule in place and review it for false positives after the incident.
2. **Harden the service:** disable password authentication (use key-based auth for SSH), enforce account lockout, and restrict access by source IP.
3. **Rate-limit detection:** use Snort `detection_filter` (e.g., N connections in N seconds from one source) to alert on brute force without blocking an entire port.
4. **Escalate:** check authentication logs on the target to confirm whether any attempt succeeded before mitigation.

## 5. Lessons Learned
- IDS mode tells you *what* is happening; IPS mode (`-Q` + `drop`) is what actually *stops* it.
- Blocking a whole port is fast during an active attack but can disrupt legitimate users; scoping rules to the source is the better steady-state control.
- Always test configuration (`-T`) before deploying an inline sensor — a broken config in inline mode can take the network down.

[← Back to investigations](../README.md)
