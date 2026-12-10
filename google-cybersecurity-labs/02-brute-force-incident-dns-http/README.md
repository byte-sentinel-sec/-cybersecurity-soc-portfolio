# Brute-Force Incident Report — DNS & HTTP Analysis

**Course:** Connect and Protect: Networks and Network Security · **Type:** Security incident report
**Target:** `yummyrecipesforme.com`
**Skills:** Protocol identification, incident documentation, brute-force remediation

## Section 1 — Network Protocols Involved
The investigation identified two network protocols involved in the incident:

1. **DNS** (Domain Name System)
2. **HTTP** (Hypertext Transfer Protocol)

## Section 2 — Incident Documentation
An unauthorized threat actor executed a successful **brute-force password attack** against the administrative portal of `yummyrecipesforme.com`. The attacker exploited a weak, default credential configuration to gain full control of the system, then changed the administrative password to lock out authorized internal administrators.

| Field | Detail |
|---|---|
| Attack type | Brute-force credential attack |
| Entry point | Website administrative portal |
| Root cause | Weak / default administrator credentials |
| Impact | Full administrative compromise; legitimate admins locked out |

## Section 3 — Remediation for Brute-Force Attacks
- **Account lockout policy and login attempt limits** — lock or throttle an account after a set number of failed attempts.
- **Strong password requirements** — prohibit default and easily guessed passwords.
- **Login attempt monitoring** — alert on repeated failed authentications against the admin portal.

[← Back to labs](../README.md)
