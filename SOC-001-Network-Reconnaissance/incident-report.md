# SOC Incident Report — SOC-001

## 1. General information

| Field | Value |
|-------|-------|
| Incident ID | SOC-001 |
| Title | Network Reconnaissance — SMB Port 445 |
| Date of activity | 2026-12-02, 23:03:58 (lab local time) |
| Analyst | Fadyl Eisse |
| Environment | SOC Home Lab (isolated) |
| SIEM | Splunk Enterprise |
| Status | Closed — Connection blocked |
| Severity | Low (controlled lab exercise) |

## 2. Executive summary

A controlled network reconnaissance test was performed from a Kali Linux virtual machine against a Windows 10 workstation. The activity targeted TCP port 445, which is used by the SMB service.

The Windows Filtering Platform blocked the inbound connection and generated Windows Security Event ID 5157. The event was collected by the Splunk Universal Forwarder and indexed in Splunk Enterprise, where it was correlated with the scan.

No successful SMB connection and no sign of compromise were identified.

## 3. Lab environment

| Machine | Role | IP address |
|---------|------|------------|
| Kali Linux | Source | 192.168.99.133 |
| Windows 10 (`DESKTOP-QA4NGFE.soc.lab`) | Target | 192.168.99.130 |
| Ubuntu Server | SIEM | 192.168.99.20 |

Technologies: VMware Workstation, Nmap, Sysmon, Splunk Universal Forwarder, Splunk Enterprise, Windows Defender Firewall / Windows Filtering Platform.

## 4. Activity description

A TCP connect scan was run against the Windows 10 workstation:

```bash
nmap -Pn -sT -p 445 192.168.99.130
```

| Option | Meaning |
|--------|---------|
| `-Pn` | Skip host discovery and treat the host as up |
| `-sT` | Full TCP connect scan |
| `-p 445` | Only test TCP port 445 (SMB) |

Result:

```
PORT    STATE    SERVICE
445/tcp filtered microsoft-ds
```

`filtered` means Nmap received no response, so it could not determine whether the port was open or closed. This suggests a firewall drop but does not prove it on its own.

## 5. Evidence

### Evidence A — Nmap scan (Kali)

| Field | Value |
|-------|-------|
| Source | 192.168.99.133 |
| Target | 192.168.99.130 |
| Port | TCP 445 |
| Result | filtered |

Screenshot: `screenshots/01-nmap-scan.png`

### Evidence B — Windows Security Event ID 5157 (Splunk)

| Field | Value |
|-------|-------|
| Time | 2026-12-02 23:03:58.210 |
| Log | Security |
| Event ID | 5157 |
| Keywords | Audit Failure |
| Task category | Filtering Platform Connection |
| Computer | DESKTOP-QA4NGFE.soc.lab |
| Process ID / Application | 4 / System (kernel — inbound traffic to SMB is handled by the System process) |
| Direction | Inbound |
| Source address : port | 192.168.99.133 : 38444 |
| Destination address : port | 192.168.99.130 : 445 |
| Protocol | 6 (TCP) |
| Filter Run-Time ID | 68115 |
| Layer | Receive/Accept (Layer Run-Time ID 44) |
| Splunk metadata | `host=DESKTOP-QA4NGFE`, `source=WinEventLog:Security`, `sourcetype=WinEventLog:Security` |

Message: *"The Windows Filtering Platform has blocked a connection."*

Screenshot: `screenshots/03-confirmed-firewall-block-5157.png`

### Evidence C — SIEM collection

The Universal Forwarder on Windows 10 sends events to Splunk Enterprise on `192.168.99.20:9997` (connectivity verified with `Test-NetConnection`, `TcpTestSucceeded : True`). Event B was retrieved in Splunk, which confirms end-to-end collection of the Security log.

Screenshot: `screenshots/02-sysmon-events-in-splunk.png`

## 6. Correlation

| Attribute | Nmap (A) | Event 5157 (B) | Match |
|-----------|----------|----------------|-------|
| Source IP | 192.168.99.133 | 192.168.99.133 | Yes |
| Destination IP | 192.168.99.130 | 192.168.99.130 | Yes |
| Destination port | 445 | 445 | Yes |
| Protocol | TCP (`-sT`) | 6 (TCP) | Yes |
| Outcome | filtered | blocked | Consistent |

The host-side event confirms that the `filtered` state seen by Nmap was caused by the Windows Filtering Platform dropping the connection.

## 7. MITRE ATT&CK mapping

| Field | Value |
|-------|-------|
| Tactic | Discovery (TA0007) |
| Technique | Network Service Discovery (T1046) |
| Tool | Nmap |
| Scope | One TCP port on one host |

Note: when the scan comes from outside the target network, it can also be mapped to Reconnaissance — Active Scanning (T1595). Here the source is inside the lab subnet, so T1046 is the better fit. The test was limited to one port and is not a full service discovery of the network.

## 8. Impact assessment

- An inbound connection attempt to SMB was observed.
- The Windows Filtering Platform blocked it.
- No SMB session was established.
- No indicator of compromise was found in the collected evidence.

**Assessment:** Low impact.

## 9. Recommendations

1. Keep Windows Defender Firewall enabled and SMB blocked for hosts that do not need it.
2. Keep *Audit Filtering Platform Connection* (Failure) enabled so that blocked connections are logged.
3. Continue forwarding Security and Sysmon logs to Splunk.
4. Build an alert for one source hitting many ports or hosts in a short window (SOC-002).
5. Investigate any unexpected SMB connection attempt, especially from non-administrative hosts.

## 10. Conclusion

The investigation detected and analysed a blocked inbound connection to TCP 445. The source (Kali, 192.168.99.133), the target (Windows 10, 192.168.99.130), the port, the protocol and Windows Security Event ID 5157 were correlated in Splunk Enterprise, which provided centralised visibility of the event.

**Final status: Investigation completed — Closed.**
