# SOC Home Lab

A hands-on Security Operations Center (SOC) lab built to practice log collection, detection and incident investigation with a SIEM. Each scenario reproduces a controlled attack technique, collects the resulting telemetry in Splunk, and documents the investigation as a professional incident report.

## Lab architecture

```
 ┌──────────────────────┐        attack traffic        ┌──────────────────────────┐
 │  Kali Linux          │ ───────────────────────────▶ │  Windows 10 (target)     │
 │  192.168.99.133      │                              │  192.168.99.130          │
 │  Nmap                │                              │  Sysmon, Security audit  │
 └──────────────────────┘                              │  Splunk Universal Fwd    │
                                                       └────────────┬─────────────┘
                                                                    │ TCP 9997
                                                                    ▼
                                                       ┌──────────────────────────┐
                                                       │  Ubuntu Server (SIEM)    │
                                                       │  192.168.99.20           │
                                                       │  Splunk Enterprise       │
                                                       └──────────────────────────┘
```

| Machine       | Role                   | IP address     |
|---------------|------------------------|----------------|
| Kali Linux    | Attacker / test source | 192.168.99.133 |
| Windows 10    | Monitored endpoint     | 192.168.99.130 |
| Ubuntu Server | SIEM (Splunk)          | 192.168.99.20  |

**Stack:** VMware Workstation · Splunk Enterprise · Splunk Universal Forwarder · Sysmon · Windows Security auditing · Windows Defender Firewall / Windows Filtering Platform · Nmap

## Scenarios

| ID | Scenario | Technique | Status |
|----|----------|-----------|--------|
| [SOC-001](SOC-001-Network-Reconnaissance/) | Network reconnaissance against SMB (TCP 445) | MITRE ATT&CK T1046 | Completed |
| SOC-002 | Multi-port scan detection and Splunk alert | MITRE ATT&CK T1046 | Planned |

## Skills demonstrated

- Deploying and troubleshooting a Splunk Universal Forwarder (inputs, outputs, connectivity on TCP 9997)
- Collecting Windows Security and Sysmon logs into a SIEM
- Generating controlled adversary activity and correlating it with host telemetry
- Writing SPL searches for investigation
- Mapping activity to MITRE ATT&CK
- Writing incident reports with evidence, impact assessment and recommendations

## Disclaimer

All activity was performed in an isolated lab network on machines I own. No production systems were targeted.
