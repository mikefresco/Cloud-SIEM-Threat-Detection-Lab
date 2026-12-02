# Cloud SIEM & Threat Detection Lab (Microsoft Sentinel & Sysmon)

## Overview
Built a cloud-connected Security Operations Center (SOC) lab ingesting Windows Security Events and Sysmon telemetry into Microsoft Sentinel to detect, investigate, and respond to simulated MITRE ATT&CK techniques.

## Architecture
- **SIEM / SOAR:** Microsoft Sentinel & Log Analytics Workspace
- **Endpoints:** Windows 11 Victim VM + Kali Linux Attack VM (isolated virtual network)
- **Telemetry:** Azure Monitor Agent (AMA) + Sysmon (SwiftOnSecurity modular configuration)

## Detection Engineering & Incident Response
1. **Brute-Force Detection (`T1110`):** Simulated Hydra RDP brute-force attacks from Kali Linux; authored KQL analytics rule triggering high-severity alerts upon 10+ failed logons (`Event ID 4625`) within 5 minutes.
2. **Obfuscated PowerShell Execution (`T1059.001`):** Configured Sysmon `Event ID 1` (Process Creation) to detect Base64-encoded PowerShell commands (`-enc`) and mapped automated incident triage playbooks.
3. **Incident Documentation:** Authored structured SOC incident response reports (`incident-reports/IR-001-BruteForce-Simulation.md`) detailing IOCs, timeline reconstruction, containment steps, and remediation.
