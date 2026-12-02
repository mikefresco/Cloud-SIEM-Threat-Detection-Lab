# Incident Report: IR-001 — Simulated RDP Brute-Force Attack

- **Severity:** High
- **MITRE ATT&CK Technique:** T1110.001 (Brute Force: Password Guessing)
- **Target Host:** `WIN11-CLIENT01.corp.fernandezlab.local`
- **Source IP (Attacker):** `10.0.2.15` (Kali Linux Lab VM)

## Executive Summary
Microsoft Sentinel triggered an automated alert after detecting 47 failed RDP authentication attempts (`Event ID 4625`, `LogonType 10`) targeting the local Administrator account within a 3-minute window.

## Containment & Remediation
1. **Containment:** Isolated the target endpoint via Intune/Defender host isolation and blocked source IP `10.0.2.15` at the Windows Defender Firewall.
2. **Hardening:** Disabled direct RDP exposure, enforced Network Level Authentication (NLA), and applied GPO account lockout policies (5 failed attempts / 30-minute lockout).
