# SOC Home Lab: Detection Engineering with Wazuh and Sysmon

> Status: in progress

A small SOC lab that collects endpoint logs, simulates attacks and detects them with custom rules mapped to MITRE ATT&CK.

## Architecture

```mermaid
flowchart LR
    A[Parrot OS host<br/>attacker + hypervisor] -->|attacks| W[Windows VM<br/>Sysmon + Wazuh agent]
    W -->|logs| S[Ubuntu 24.04 VM<br/>Wazuh server]
    A -->|dashboard| S
```

## Roadmap
- [ ] Build the VMs and install Wazuh
- [ ] Enrol the Windows agent with Sysmon
- [ ] Simulate attacks
- [ ] Write and test custom rules
- [ ] Add Suricata network detection
- [ ] Publish results

## Detection coverage

| Technique | ATT&CK ID | Rule | Tested | Evidence |
|---|---|---|---|---|
| Encoded PowerShell | T1059.001 | 100100 | No | |
| Local account creation | T1136.001 | 100101 | No | |
| Scheduled task creation | T1053.005 | 100102 | No | |

## Repository layout
- `docs/` setup and attack guides
- `rules/` custom Wazuh rules
- `configs/` agent configuration
- `reports/` one report per detection
- `screenshots/` evidence

## Disclaimer
All attacks are run only against virtual machines I own, in an isolated lab.
