# Incident 01: Sliver C2 Implant Detection

**Date:** [date]
**Analyst:** Caleb Conwell
**Severity:** [Low / Medium / High — your assessment and why]
**Status:** [Contained / Resolved]

## 1. Summary
One to two sentences: what happened, what you found, what you did about it.

## 2. Detection
- How was the activity first identified? (e.g., manually reviewing the LimaCharlie process list, an unsigned process, an alert)
- What initially stood out as suspicious?

## 3. Investigation
Walk through your actual analyst steps, in order:
1. Located the process in LimaCharlie's process view — noted it was unsigned
2. Identified the file system path the implant was running from
3. Extracted the file hash and checked it against VirusTotal
4. Reviewed network connections associated with the process — identified destination IP/port
5. [Any other pivoting you did — parent process, related events, timeline reconstruction]

## 4. Findings
- **Process name:** [e.g., implant binary name]
- **File path:** [path]
- **Hash (SHA256):** [hash]
- **VirusTotal detections:** [x/70 engines]
- **C2 destination:** [IP:port]
- **MITRE ATT&CK mapping:** [e.g., T1071 Application Layer Protocol, T1055 Process Injection — whichever applies]

## 5. Response / Remediation
- Detection & Response (D&R) rule created in LimaCharlie: [rule name and what it does]
- Action taken: [killed process / isolated host / blocked IP]
- Verified the rule triggers correctly on re-test

## 6. Lessons Learned
What would you do differently, or what does this teach you about defending against similar activity in a real environment?

## Screenshots
See `/screenshots/incident-01/` for supporting evidence (process list, VirusTotal result, D&R rule).
