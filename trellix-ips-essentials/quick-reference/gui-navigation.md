# Trellix IPS Manager GUI Navigation Reference

Where things are in the 11.1.x Manager, what each page is for, and which role can use it. Every path was read from official documentation; screen labels can differ on your build, so check the label in front of you before following a step.

## How to read this reference

- **Verified** means the path was found in official documentation for a stated release.
- **Verify** means the area exists in the product but the exact label was not confirmed for this edition.
- Risk uses the same scale as the playbook: R1 read-only, R2 low impact, R3 changes one device's enforcement, R4 can interrupt traffic, R5 can interrupt service.

## Dashboard and faults

| Path | Purpose | Role | Risk | Verified |
| --- | --- | --- | --- | --- |
| Dashboard → System Faults | Manager UP and Sensor ACTIVE at a glance | Any | R1 | Verified |
| Manager → Troubleshooting → Logs → Faults | Read a fault and clear it | Any analysis role | R1 | Verified |
| Manager → Troubleshooting → Logs → Background Tasks | Deployment, import and upgrade progress | Any analysis role | R1 | Verified |

## Signatures and software

| Path | Purpose | Role | Risk | Verified |
| --- | --- | --- | --- | --- |
| Manager → Trellix IPS Protection Status → Signature Sets | Active Manager Version, Latest Available Version, download latest or other versions | Security Expert, System Administrator | R2 | Verified |
| Manager → Trellix IPS Protection Status → Manual Import | Import .ivu or .jar signature set, .jar device software, .zip callback detectors, .upd antimalware | Security Expert, System Administrator | R2 | Verified |
| Manager → Trellix IPS Protection Status → Device Software | Download Sensor images to the Manager | System Administrator | R2 | Verified |
| Manager → Trellix IPS Protection Status → Release Announcements | Vendor messages about releases | Any | R1 | Verified |

## Devices

| Path | Purpose | Role | Risk | Verified |
| --- | --- | --- | --- | --- |
| Devices → Global → Device Manager → Sensors | Bulk sync, status per Sensor, upgrade action | System Administrator | R3 | Verified |
| Devices → Global → Device Manager → HA Pairs | Create or delete an HA pair; template and peer Sensors | System Administrator | R4 | Verified |
| Devices → Devices → <device> → Deploy Pending Changes | Push policy, signature and port configuration to one device | Policy Administrator, Security Expert, System Administrator | R3 | Verified |
| Devices → Devices → <device> → Setup → Physical Ports | Port mode, operational status, speed, failover state | System Administrator | R3 | Verified |
| Devices → Devices → <device> → Maintenance → Deploy Device Software | Sensor software upgrade and reboot | System Administrator | R4 | Verified |
| Devices → Devices → <device> → Member Sensors → Maintenance → Deploy Device Software | Upgrade for stacked Sensors | System Administrator | R4 | Verified |
| Devices → Global → Common Device Settings → Remote Access | Administrative access to devices | System Administrator | R3 | Verify |

## Policy

| Path | Purpose | Role | Risk | Verified |
| --- | --- | --- | --- | --- |
| Policy → Intrusion Prevention → Policy Types → IPS | Create, edit and assign IPS policies; evaluate attack set profiles | Policy Administrator, Security Expert | R3 | Verified |
| Policy → Intrusion Prevention → Exceptions → Ignore Rules | Suppress alerts and responses for a defined source/destination pair | Policy Administrator, Security Expert | R3 | Verified |
| Policy → Intrusion Prevention → Exceptions → File Hashes | Allow and block lists for MD5/SHA256 hashes | Policy Administrator, Security Expert | R3 | Verified |
| Policy → Objects → Policy Groups / Rule Objects | Reusable objects for policy and exception scope | Policy Administrator | R2 | Verify |

## Analysis

| Path | Purpose | Role | Risk | Verified |
| --- | --- | --- | --- | --- |
| Analysis → Attack Log | Alert list, filters, acknowledgement, details, packet capture, CSV/PDF export | Any analysis role | R1 | Verified |
| Analysis → Threat Explorer | Top attacks, attackers, targets and malware by window and direction | Any analysis role | R1 | Verified |
| Analysis → Malware Files | Malware downloads; allow or block a hash | Any analysis role | R2 | Verified |
| Analysis → Callback Activity | Callback behaviour of endpoints | Any analysis role | R1 | Verified |
| Analysis → High-Risk Endpoints | Suspicious endpoints by name, user and operating system | Any analysis role | R1 | Verified |
| Analysis → Quarantine | Endpoints quarantined across Sensors | Any analysis role | R2 | Verified |
| Analysis → MITRE ATT&CK View | Attacks mapped to ATT&CK; not available in Central Manager | Any analysis role | R1 | Verified |
| Analysis → Event Reporting → Next Generation Reports | Custom and saved reports with charts and scheduling | Report roles | R1 | Verified |
| Analysis → Event Reporting → Traditional Reports | Executive Summary, Top N, Trend, Reconnaissance, Big Movers, User-Defined | Report roles | R1 | Verified |
| Manager → Reporting → Configuration Reports → IPS Sensor | Per-Sensor configuration report | Report roles | R1 | Verified |

## Manager settings

| Path | Purpose | Role | Risk | Verified |
| --- | --- | --- | --- | --- |
| Manager → Setup → GUI Access → Logon Control | Restrict which hosts may reach the GUI; audit attempts | Super User | R3 | Verified |
| Manager → Setup → GUI Access → Session Control | Concurrent session limit, inactivity timeout, warning interval | Super User | R3 | Verified |
| Manager → Setup → GUI Access → Password Control | Strength, history, expiration, lockout | Super User | R3 | Version-dependent label |
| Manager → Users and Roles → Users | Create and edit users | Super User | R3 | Verified |
| Manager → Users and Roles → Roles | Default and custom roles, privileges per domain | Super User | R3 | Verified |
| Manager → Setup → Notification → IPS Events → Syslog | Forward alerts to a syslog server | System Administrator | R2 | Verified |
| Manager → Setup → Notification → IPS Events → SNMP | SNMP notification and trap sinks | System Administrator | R2 | Verified |
| Manager → Setup → Notification → Faults → Syslog | Forward faults to syslog | System Administrator | R2 | Verified |
| Manager → Maintenance → Database Backup → Automated Backups | Schedule and run backups; choose table type | System Administrator | R2 | Verified |

## Default roles at a glance

| Role | Can do |
| --- | --- |
| Super User | Everything, including users and roles |
| System Administrator | Devices, deployment, Manager settings, reports |
| Security Expert | Policy edit, deployment, analysis, device view |
| Policy Administrator | Policy edit, deployment, reports, packet capture |
| NOC Operator | Monitor, run reports, view captures |
| Report Generator | Create and run reports |
| ePO Dashboard Data Retriever | Retrieve IPS data for ePO dashboards |

## A fifteen-minute sequence when something is wrong

1. Dashboard → System Faults: record Manager and Sensor status.
2. Faults log: filter Critical, copy the text.
3. Background Tasks: any failed task with a timestamp.
4. Signature Sets: Active Manager Version versus Latest Available.
5. Deploy Pending Changes: unexplained pending items.
6. Attack Log: does alert flow stop at a timestamp? That is the incident start.
7. Physical Ports: port and failover state.
8. Write it down in that order; the order is the evidence.

## Sources

- Trellix IPS documentation set (R01), Trellix IPS Protection Status (R19), Deploy pending changes to a device (R16), Manage Ignore Rules (R22), Add an IPS policy (R23), Analysis tab (R33), Report Generation (R34), Define Roles (R62), Configure session control settings (R59), Enable GUI Access (R60). Full URLs are in Appendix A of the playbook.

Independent educational resource by SecOps Template Lab. Not affiliated with, sponsored by or endorsed by Trellix.
