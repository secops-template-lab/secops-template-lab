# Daily firewall health check

Use one row per check in the workbook (`samples/daily-checklist.xlsx`). The check IDs match the command library below.

## The twenty-command core library

### CMD-01 — `show system info` [READ-ONLY]

**Purpose.** Establish the identity and baseline of the device: model, serial, software version, uptime, last configuration change, operational mode.

```
> show system info
hostname: edge-fw-01
ip-address: 192.0.2.10
public-ip-address: unknown
netmask: 255.255.255.0
default-gateway: 192.0.2.1
mac-address: 00:1b:17:00:00:00
time: Tue Dec 15 09:12:44 2026
uptime: 46 days, 3:18:02
family: 4000
model: PA-460
serial: 000000000000000
sw-version: 11.2.7-h21
global-protect-client-package-version: 0.0.0
app-version: 9159-10287
app-release-date: 2026/12/05 18:22:19
av-version: 0.0.0
wildfire-version: 0
threat-version: 9159-10287
url-db: paloaltonetworks
url-filtering-version: 20261215.20000
logdb-version: 11.2.3
platform-family: 4000
vpn-disable-mode: off
operational-mode: normal
multi-vsys: off
```

**Key fields.** `sw-version` and the hotfix level; `uptime` (an unexpected restart is a finding); `operational-mode` (`normal` vs a degraded mode); `app-version`/`threat-version` for content currency; `multi-vsys` to know whether your later commands need a vsys context.

**Normal / abnormal.** Normal: uptime consistent with the last reboot record, `operational-mode: normal`, content version within a few days of the published release. Abnormal: uptime shorter than the last change window; `operational-mode` other than `normal`; content versions that disagree with each other by a wide margin.

**Limits.** It does not tell you whether traffic is healthy, and it does not prove the device is licensed beyond what `request license info` shows.

**Next step.** If uptime is unexpected, go to CMD-12 (`show jobs all`) and the system log for the reboot reason before doing anything else.

**Impact.** Read-only, negligible.

### CMD-02 — `show clock` [READ-ONLY]

**Purpose.** Confirm the device time and timezone used in every log, certificate check and HA timer.

```
> show clock
Tue Dec 15 09:12:51 2026
Timezone: UTC
NTP sync: synced to 192.0.2.123
```

**Key fields.** Local time, configured timezone, NTP synchronization state.

**Normal / abnormal.** Normal: `synced`, and a time matching the SOC's clock within a second. Abnormal: unsynchronized, or a timezone that differs from the one used by the log platform, which makes a correct log look out of order.

**Limits.** A synced clock can still be wrong if the NTP source is wrong. Compare with a second independent source.

**Next step.** If unsynchronized, check service routes and reachability for NTP (CMD-16 area) before touching the clock manually.

**Impact.** Read-only.

### CMD-03 — `show system resources` [READ-ONLY]

**Purpose.** See CPU, memory and process load broken down by management plane and data plane.

```
> show system resources
top - 09:12:59 up 46 days,  3:20,  1 user,  load average: 0.62, 0.58, 0.61
Tasks:  35 total,   1 running,  34 sleeping,   0 stopped,   0 zombie
%Cpu(s):  6.2 us,  3.1 sy,  0.0 ni, 89.4 id,  1.0 wa
KiB Mem : 16384000 total,  6442450 free,  4102560 used,  5836990 buff/cache
KiB Swap:        0 total,        0 free,        0 used
```

**Key fields.** Load average trend, idle CPU, memory free, and the per-process table below the summary (management-plane processes are listed individually; data-plane utilization appears in the DP section).

**Normal / abnormal.** Normal: sustained idle above roughly 30% on a device sized for its traffic, with a flat load average. Abnormal: idle below 15% for more than a few minutes, a load average that climbs steadily, or swap usage.

**Limits.** This is a management-plane view. Do not conclude anything about forwarding capacity from it. Use CMD-14 and the resource monitor for the data plane.

**Next step.** If MP CPU is high, go to case TS-20 in Volume 04. If DP CPU is suspected, go to TS-21.

**Impact.** Read-only.

### CMD-04 — `show running resource-monitor` [READ-ONLY]

**Purpose.** Print the last hour of resource history without a browser session — the fastest way to answer "was it like this ten minutes ago?".

```
> show running resource-monitor
Resource utilization (last 60 minutes)
Time      MP-CPU  DP-CPU  Sessions  Throughput
09:12       12%      38%     42011     3.4 Gbps
09:07       11%      36%     41892     3.2 Gbps
09:02       13%      91%     41755     11.8 Gbps
08:57       12%      88%     41663     11.7 Gbps
```

**Key fields.** The trend, not the last line. Look for the minute the pattern changed and align it with change records and traffic reports.

**Normal / abnormal.** Normal: a stable band with daily peaks. Abnormal: a step change, a sawtooth, or DP saturation with a throughput figure far above the licensed or expected level.

**Limits.** History depth is limited and depends on release and platform; the interval is not the same as a monitoring poll.

**Next step.** Correlate the change minute with `show jobs all`, configuration log entries and any traffic anomaly in the traffic log.

**Impact.** Read-only.

### CMD-05 — `show system disk-space` [READ-ONLY]

**Purpose.** Confirm free space for logs, packet captures, tech support files and software images.

```
> show system disk-space
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        61G   38G   23G  63% /
/dev/sda2        61G   31G   30G  51% /opt/pancfg
/dev/sda3        61G   42G   19G  69% /opt/panlogs
```

**Key fields.** The log partition (`/opt/panlogs`) first, then the root and configuration partitions.

**Normal / abnormal.** Normal: log partition below about 80% with retention matching policy. Abnormal: any partition above 85%, or a log partition that dropped after a log-export failure accumulated locally.

**Limits.** Disk percentage alone does not tell you whether retention is being met; check the log database quota (CMD-18) and the forwarding status (CMD-11).

**Next step.** If the log partition is filling, confirm that log forwarding is working before deleting anything. Deleting logs during an investigation destroys evidence.

**Impact.** Read-only.

### CMD-06 — `show system environmentals` [READ-ONLY]

**Purpose.** Check temperature, fans and power supplies on hardware platforms.

```
> show system environmentals
Temperature: 41.0 C (threshold 70.0 C) - OK
Fan 1: 7800 RPM - OK
Fan 2: 7750 RPM - OK
Power Supply A: present, OK
Power Supply B: present, OK
```

**Normal / abnormal.** Normal: all sensors OK, both power supplies present when installed for redundancy, fan RPMs within a narrow band of each other. Abnormal: a fan at zero or at a wildly different RPM, one power supply missing or failed, temperature climbing across consecutive checks.

**Limits.** Not available in the same form on every VM-Series deployment; there, host-level telemetry is the source.

**Next step.** A failed power supply is a hardware replacement case. Raise a support case with the output and the device serial; do not wait for the second supply to fail.

**Impact.** Read-only.

### CMD-07 — `show session info` [READ-ONLY]

**Purpose.** See session table pressure and setup/teardown rates.

```
> show session info
Number of sessions: 42011
Number of sessions in full: 0
Maximum number of sessions: 2000000
Number of sessions allocated: 42110
Sessions setup rate: 812/s
Sessions teardown rate: 795/s
```

**Key fields.** Current versus maximum, "sessions in full" (a truthy value means the table is refusing new sessions), and the setup rate.

**Normal / abnormal.** Normal: current below roughly 70% of maximum with setup and teardown in balance. Abnormal: "in full" non-zero, a sustained setup rate at the platform's documented limit, or a large gap between setup and teardown that signals a session leak or a timeout mismatch.

**Limits.** A high session count is not automatically a problem; a device running at 80% of maximum with a stable flow may be perfectly healthy but has no headroom for a failover event.

**Next step.** If sessions are exhausted, go to TS-22. Do not clear sessions to make the number look better.

**Impact.** Read-only.

### CMD-08 — `show interface all` [READ-ONLY]

**Purpose.** Confirm link state, speed, duplex and configured mode for every interface.

```
> show interface all
total configured hardware interfaces: 12
name                id    speed/duplex/state       mac
ethernet1/1         16    1000/full/up             00:1b:17:00:00:11
ethernet1/2         17    1000/full/up             00:1b:17:00:00:12
ethernet1/8         23    [n/a]/[n/a]/down         00:1b:17:00:00:18
```

**Normal / abnormal.** Normal: every interface expected to carry traffic is `up` at the expected speed. Abnormal: a speed lower than negotiated design, half-duplex anywhere, or a `down` interface that is part of an HA or path-monitoring group.

**Limits.** `up` means the link is up, not that traffic flows. A link can be up with no policy, no route, or a zone mismatch.

**Next step.** For a down interface, check cabling and the peer, then interface error counters (CMD-09).

**Impact.** Read-only.

### CMD-09 — `show counter interface all` [READ-ONLY]

**Purpose.** Read per-interface packet and error counters.

```
> show counter interface all
ethernet1/1:
  MAC rx errors            0
  MAC tx errors            0
  CRC errors              14
  frame errors             0
  packets received   148832011
  packets transmitted 96221874
```

**Normal / abnormal.** Normal: error counters that do not increase between two samples a minute apart. Abnormal: any increase in CRC or frame errors during normal traffic; that is a physical-layer problem (cable, optic, port, duplex), not a policy problem.

**Limits.** Cumulative counters hide history; always sample twice and compare deltas. Some counters reset on interface flap.

**Next step.** If errors rise on one interface only, swap the optic or cable and re-sample. If errors rise on all interfaces of one line card, treat it as a hardware or environmental issue.

**Impact.** Read-only.

### CMD-10 — `show high-availability all` [READ-ONLY]

**Purpose.** Verify HA role, peer state, link health and synchronization at a glance.

```
> show high-availability all
Group 1:
  Mode: Active-Passive
  Local Role: active
  Peer Role: passive
  State: active
  Peer State: passive
  HA1: up
  HA2: up
  Config Sync: synchronized
  Running Config: synchronized
  Session Sync: synchronized
```

**Normal / abnormal.** Normal: local active or passive consistent with the design, peer state matching, both links up, everything synchronized. Abnormal: peer state `initial`, `tentative` or `non-functional`; `Config Sync` not synchronized; session sync lag after a large policy change.

**Limits.** `synchronized` describes state at the moment of the query. A peer that is one commit behind may still report synchronized until the next comparison.

**Next step.** For any non-synchronized state, go to TS-26 (configuration sync) or TS-27 (peer unavailable) and do not schedule a failover until it is resolved.

**Impact.** Read-only.

### CMD-11 — `show logging-status` [READ-ONLY]

**Purpose.** Confirm that each log type is being written and forwarded.

```
> show logging-status
Log Type        Status      Last Log      Forwarded
traffic         logging     09:12:58      yes
threat          logging     09:11:02      yes
system          logging     09:12:30      yes
config          logging     08:44:10      yes
```

**Normal / abnormal.** Normal: every required log type in `logging` state, recent timestamps, forwarding enabled. Abnormal: a type that stops updating, forwarding disabled after a change, or an old `Last Log` timestamp on a device that is carrying traffic.

**Limits.** The command does not prove the remote collector received the logs. Confirm on the collector.

**Next step.** Go to TS-36 (syslog forwarding failure) and check the service route, server profile and certificate.

**Impact.** Read-only.

### CMD-12 — `show jobs all` [READ-ONLY]

**Purpose.** Review the status of administrative jobs: commits, pushes, software installs, content updates.

```
> show jo

The schedule below maps each recurring activity to the check IDs in 2.1, the workbook that records it, and the typical effort. It is deliberately written as a cadence you can defend in an audit, not as an aspirational list.

| Frequency | Activity | Checks | Recorded in | Effort |
| --- | --- | --- | --- | --- |
| Daily | MP/DP CPU, memory, load trend | CMD-03, CMD-04 | Daily Health Check | 5 min |
| Daily | Disk and log quota | CMD-05, CMD-18 | Daily Health Check | 2 min |
| Daily | Environmental and power | CMD-06 | Daily Health Check | 1 min |
| Daily | Interface state and errors | CMD-08, CMD-09 | Daily Health Check | 3 min |
| Daily | Session utilization and rates | CMD-07 | Daily Health Check | 2 min |
| Daily | HA state and synchronization | CMD-10 | Daily Health Check | 2 min |
| Daily | Log forwarding status | CMD-11 | Daily Health Check | 1 min |
| Daily | Failed jobs and unattended updates | CMD-12, CMD-19 | Daily Health Check | 2 min |
| Weekly | Security advisory review | Volume 06 workflow | CVE Patch Tracker | 20 min |
| Weekly | Dynamic update currency | CMD-19 | Daily Health Check | 3 min |
| Weekly | Administrator activity review | `show config audit` | Audit Evidence Register | 15 min |
| Weekly | Configuration change review | Change Plan records | Audit Evidence Register | 15 min |
| Weekly | Policy hit-count review | SOP-008 | Policy Audit | 20 min |
| Weekly | Backup integrity check | Device > Setup > Operations | Audit Evidence Register | 10 min |
| Weekly | Failed authentication review | Authentication log | Incident Register | 10 min |
| Monthly | Unused, duplicate and shadowed rules | SOP-009 | Policy Audit | 45 min |
| Monthly | Overly permissive rule review | SOP-006, SOP-009 | Policy Audit | 30 min |
| Monthly | Temporary rule expiry sweep | SOP-007 | Temporary Rule Tracker | 10 min |
| Monthly | Licence and certificate expiry | CMD-20 | Licence / Certificate Tracker | 10 min |
| Monthly | EOS/EOL review | Vendor EOL summary | EOS/EOL Tracker | 15 min |
| Monthly | Capacity trend review | CMD-04, CMD-07 | Monthly Operations Report | 30 min |
| Monthly | Patch status and prioritisation | Volume 06 | CVE Patch Tracker | 30 min |
| Quarterly | Approved HA recovery exercise | SOP-018 in Volume 05 | HA Failover Checklist | 90 min |
| Quarterly | Backup restoration test | Device > Setup > Operations | Audit Evidence Register | 45 min |
| Quarterly | Administrator privilege review | CMD-10 in 2.1, RBAC review | Audit Evidence Register | 30 min |
| Quarterly | Hardening review | Volume 07 checklist | Audit Evidence Register | 45 min |
| Quarterly | Incident response exercise | Volume 04 case walkthrough | Incident Register | 120 min |
| Quarterly | Documentation update | This playbook, change records | Revision history | 60 min |

## 2.3 Threshold policy

Thresholds are decisions, not physics. The values below are illustrative starting points for a device with no established baseline. They are not vendor limits and must not be used as universal alert thresholds.

| Metric | Warning | Critical | Notes |
| --- | --- | --- | --- |
| MP CPU, 5-minute average | 70% | 85% | Rising trend matters more than the instantaneous value |
| DP CPU, 5-minute average | 70% | 85% | Compare with throughput before concluding a capacity problem |
| Session table utilization | 70% of maximum | 85% of maximum | Leave headroom for failover and session sync |
| Log partition usage | 75% | 85% | Below the level where the system starts deleting oldest logs |
| Interface CRC errors | any increase | sustained increase | Physical layer, not policy |
| HA session sync lag | > 5 s | > 30 s | After a large policy change, brief lag is expected |
| Failed jobs in 24 h | 1 | 3 | Each failure needs a recorded reason |
| Content version age | 7 days | 14 days | Depends on the update cadence you have chosen |

Rules for using thresholds:

1. Evaluate duration first. A one-minute spike is noise; a fifteen-minute plateau is a finding.
2. Evaluate against a historical baseline for the same hour and the same business cycle.
3. Evaluate capacity in context: 70% of a 2 million session table is not the same risk as 70% of a 50,000 session table.
4. Evaluate business impact. Do not act on a threshold breach alone; confirm that a business service is affected, or that a trend predicts it will be.
5. Never trigger a disruptive action automatically from a threshold. Send an alert, collect evidence, and let a human decide.

> warning: Automation that restarts services or clears sessions when a threshold is crossed converts a monitoring problem into an outage. Thresholds belong in alerting, not in remediation.
