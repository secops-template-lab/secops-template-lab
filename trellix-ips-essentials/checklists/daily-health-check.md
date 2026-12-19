# Daily health check (Markdown edition)

The workbook `Daily_Health_Check.xlsx` is the primary version. This file is the printable list.

| # | Check | Where | Healthy looks like |
| --- | --- | --- | --- |
| 1 | Manager reachable over HTTPS | Browser | Login page loads |
| 2 | Manager and Sensor status | Dashboard > System Faults | Manager UP, Sensor ACTIVE |
| 3 | Initialization and health | `status`, `show sensor health` | Initialized yes, health good |
| 4 | Trust and channels | `status` | Trust yes, alert/log/auth up |
| 5 | Port state | Devices > Physical Ports | Expected mode, operational |
| 6 | Throughput | Performance charts | Within the agreed band |
| 7 | CPU and memory | Performance charts | Below the site threshold |
| 8 | Drops and CRC errors | Interface statistics | No sustained increase |
| 9 | Signature version | `status` vs Active Manager Version | Same version |
| 10 | Sync state | Deploy Pending Changes | Synchronized |
| 11 | Pending changes | Deploy Pending Changes | None unexplained |
| 12 | New critical faults | Faults log | None |
| 13 | Alert flow current | Attack Log | Recent alerts |
| 14 | SIEM delivery | SIEM console | Events arriving |
| 15 | Backup | Manager > Maintenance > Database Backup | Last backup succeeded |

Record the result in words. "OK" is not a record; "signature 11.10.x on all four Sensors, one behind, deploy tonight" is.
