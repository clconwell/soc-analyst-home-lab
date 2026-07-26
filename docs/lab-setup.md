# Lab Setup

## 1. Virtualization
- Hypervisor: VMware Workstation Pro (free for personal use)
- VM 1 — Windows 11: target/victim endpoint
- VM 2 — Ubuntu Server: attacker machine
- Networking: [note whether VMs are on host-only, NAT, or bridged network and why]

## 2. Endpoint Monitoring
- Installed Sysmon on the Windows VM using the [SwiftOnSecurity config / your config choice]
- Signed up for a free LimaCharlie account, obtained API key
- Installed the LimaCharlie sensor on the Windows VM
- Confirmed telemetry (process creation, network connections, file events) was flowing into the LimaCharlie console

## 3. Attacker Tooling
- Installed Sliver C2 framework on the Ubuntu VM
- Generated an implant/payload
- Delivered and executed the payload on the Windows VM to establish a C2 session

## 4. Baseline Familiarization
- Reviewed normal running processes on the Windows VM (SANS "Hunt Evil" poster as reference)
- Noted which processes are typically signed vs. unsigned, to establish a baseline before hunting for anomalies

## Notes / Gotchas
[Document anything that didn't go as expected — networking issues, VM resource constraints, sensor install errors. This section is genuinely useful: it shows you troubleshoot, not just follow steps.]
