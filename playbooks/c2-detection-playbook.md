# Playbook: Suspected C2 / Unsigned Process Activity

## Trigger
An unsigned or unfamiliar process is observed running on an endpoint, or EDR flags anomalous network activity.

## Triage Steps
1. **Identify the process** — name, PID, parent process, file path, signed status
2. **Baseline check** — is this a known-good process for this system? (reference SANS "Hunt Evil" or org baseline)
3. **Hash lookup** — pull SHA256, check against VirusTotal / internal threat intel
4. **Network review** — check destination IP/port, frequency/beaconing pattern
5. **Scope the host** — check for related persistence mechanisms, child processes, lateral movement indicators

## Escalation Criteria
- Confirmed malicious hash → escalate to containment
- Active C2 beaconing → isolate host immediately
- Unknown/inconclusive → continue monitoring, document as suspicious

## Containment / Response
- Kill malicious process via EDR
- Isolate host from network if compromise is confirmed
- Write/deploy a Detection & Response rule to catch recurrence
- Document IOCs (hash, IP, filename) for future detection

## Post-Incident
- Complete incident write-up (see `/incidents/` template)
- Update this playbook if new detection logic or lessons were learned
