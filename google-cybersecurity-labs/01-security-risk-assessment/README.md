# Security Risk Assessment & System Hardening

**Course:** Connect and Protect: Networks and Network Security · **Type:** Security risk assessment report
**Skills:** Risk assessment, network hardening, MFA, firewall ACLs, password policy

## Scenario
A social media organization suffered a data breach. An audit found several weaknesses: employees share passwords, the database admin password was left at its default, firewalls have no rules filtering inbound/outbound traffic, and multi-factor authentication (MFA) is not in use.

## Part 1 — Hardening Tools and Methods to Implement

Three controls should be implemented as soon as possible:

1. **Multi-Factor Authentication (MFA)** — Enforce mandatory MFA for all employee and administrative accounts to prevent unauthorized access.
2. **Firewall Access Control Lists (ACLs)** — Configure strict firewall rules to block unauthorized traffic entering or leaving the network.
3. **Password Management & Credential Policy** — Require unique individual user accounts (no password sharing) and replace the default database admin password with a strong passphrase of 12 or more characters mixing letters, numbers, and symbols.

## Part 2 — Recommendations Explained

### Why these techniques are effective
- **MFA and password policies stop credential-based attacks.** Even if an attacker steals or guesses a password, MFA blocks them because they cannot provide the second verification factor (such as a one-time code from an authenticator app or a hardware token).
- **Firewall rules block unauthorized network entry,** creating a barrier that stops attackers from scanning internal databases for weaknesses.

### How often they need to be implemented

| Control | Frequency |
|---|---|
| MFA | Active permanently; required on every login attempt |
| Firewall configuration | Audited and updated monthly to remove outdated rules |
| Administrative passwords | Rotated every 60 days |

[← Back to labs](../README.md)
