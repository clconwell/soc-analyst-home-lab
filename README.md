# SOC Analyst Home Lab — Detection & Investigation Project

## Overview
This repository documents a self-built Security Operations Center (SOC) home lab, built to practice endpoint detection, threat investigation, and incident documentation. The lab simulates real attacker behavior (C2 deployment, credential dumping, ransomware-style activity) against a Windows endpoint monitored by an EDR platform, and documents the detection and response process end to end.

**Goal:** Demonstrate practical, hands-on SOC Tier 1/2 analyst skills — log analysis, alert triage, threat hunting, and incident write-ups — for entry-level SOC Analyst roles.

## Lab Environment
| Component | Role | Tool |
|---|---|---|
| Windows 11 VM | Target / victim endpoint | VMware Workstation |
| Ubuntu VM | Attacker machine | VMware Workstation |
| EDR / Telemetry | Endpoint monitoring & detection | LimaCharlie (free tier) |
| Logging | System-level telemetry | Sysmon |
| C2 Framework | Simulated attack tooling | Sliver (open-source) |

## Repo Structure
```
soc-lab-project/
├── README.md              <- you are here
├── docs/
│   └── lab-setup.md        <- how the environment was built
├── playbooks/
│   └── *.md                 <- triage/response playbooks (phishing, malware, brute force, C2)
├── incidents/
│   └── incident-XX-*.md    <- individual investigation write-ups (the core resume artifacts)
└── screenshots/
    └── incident-XX/         <- supporting evidence per incident
```

## Incident Write-ups
| # | Scenario | Status | Link |
|---|---|---|---|
| 01 | Sliver C2 implant detection | ✅ Complete | [incidents/incident-01-c2-detection.md](incidents/incident-01-c2-detection.md) |
| 02 | LSASS credential dumping | 🔲 Planned | |
| 03 | Volume Shadow Copy deletion (ransomware behavior) | 🔲 Planned | |

## Skills Demonstrated
- Endpoint telemetry analysis (LimaCharlie / Sysmon)
- Process tree and file system investigation
- Malware hash lookups (VirusTotal)
- Detection & Response (D&R) rule writing
- MITRE ATT&CK technique mapping
- Incident documentation and reporting

## About Me
Built by Caleb Conwell — CS student at the University of Alabama, studying for CompTIA Security+, pursuing a SOC Analyst role.
