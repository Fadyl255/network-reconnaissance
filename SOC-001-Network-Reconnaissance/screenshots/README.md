# Screenshots

Put the evidence captures here using these exact names (they are referenced from the report):

| File | Content |
|------|---------|
| `01-nmap-scan.png` | Kali terminal: `nmap -Pn -sT -p 445 192.168.99.130` and the `filtered` result |
| `02-sysmon-events-in-splunk.png` | Splunk search showing events received from the Windows 10 host |
| `03-confirmed-firewall-block-5157.png` | Splunk event 5157: 192.168.99.133:38444 → 192.168.99.130:445, Inbound, TCP |

Before committing, check that no screenshot shows passwords, tokens, personal email addresses or real public IPs.
