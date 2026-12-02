# SOC-001 — Network Reconnaissance (SMB / TCP 445)

## Objective

Simulate a network service discovery attempt from Kali Linux against a Windows 10 workstation, then detect and investigate it in Splunk using Windows Security logs.

## Summary

| Item | Result |
|------|--------|
| Activity | `nmap -Pn -sT -p 445 192.168.99.130` from Kali (192.168.99.133) |
| Nmap result | `445/tcp filtered microsoft-ds` |
| Host evidence | Windows Security Event ID **5157** — *The Windows Filtering Platform has blocked a connection* |
| SIEM | Event forwarded by the Universal Forwarder and indexed in Splunk (`index=main`, `sourcetype=WinEventLog:Security`) |
| MITRE ATT&CK | T1046 — Network Service Discovery |
| Outcome | Connection blocked, no SMB access demonstrated |

## Investigation flow

1. **Generate** — TCP connect scan of port 445 from Kali.
2. **Observe** — Nmap reports the port as `filtered` (no response).
3. **Collect** — Windows logs Event 5157 for the inbound connection; the Universal Forwarder ships it to Splunk.
4. **Correlate** — the 5157 event matches the scan on source IP, destination IP, destination port, protocol (TCP) and time.
5. **Conclude** — the reconnaissance attempt was blocked by the host firewall.

## Contents

| Path | Description |
|------|-------------|
| [incident-report.md](incident-report.md) | Full incident report |
| [splunk/investigation-queries.spl](splunk/investigation-queries.spl) | SPL searches used during the investigation |
| [screenshots/](screenshots/) | Evidence captures |

## Evidence

| # | File | Shows |
|---|------|-------|
| 1 | `screenshots/01-nmap-scan.png` | Nmap command and `filtered` result on Kali |
| 2 | `screenshots/02-sysmon-events-in-splunk.png` | Endpoint telemetry received in Splunk |
| 3 | `screenshots/03-confirmed-firewall-block-5157.png` | Event 5157: 192.168.99.133:38444 → 192.168.99.130:445 blocked |

## Lessons learned

- A `filtered` Nmap result is only a hypothesis; Event 5157 is the host-side proof that the connection was dropped.
- Event 5157 is only logged when *Audit Filtering Platform Connection* (Failure) is enabled — without it, this scan would leave no trace on the endpoint.
- A single 5157 event does not distinguish a scan from a legitimate failed connection. Detecting reconnaissance reliably requires looking at volume and port diversity per source over time (planned for SOC-002).
