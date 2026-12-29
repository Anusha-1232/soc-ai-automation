# SOC Incident Response Report

**Alert description:** Integrity checksum changed.  
**Case ID:** 1798562645.10004  
**Report time:** 2026-12-29 22:14:02 IST  
**Timezone:** IST (UTC+05:30)

## 1. Executive summary

The file /etc/passwd was modified on host 'kalilinux'. This file lists all user accounts on the system.

| Metric | Value |
|---|---|
| Severity | 7 (Medium) |
| Status | Open |
| Affected asset | kalilinux (192.168.1.61) |
| Source indicator | Not available |
| Detection time | 2026-12-29 22:14:05 IST |
| Observed activity | Important file changed |
| Detection method | Wazuh rule 550 (ossec/syscheck) |

## 2. Event data: observed telemetry

| Time IST | Host | Source IP | User | Log message |
|---|---|---|---|---|
| 22:14:05 | kalilinux | Not available | Not available | Integrity checksum changed. |

## 3. Detection summary

| Metric | Observed | Interpretation |
|---|---|---|
| Rule ID | 550 | Important file changed |
| Fired times | 1 | Single event |
| MITRE ATT&CK | T1565.001 | Stored Data Manipulation |

Rule 550 fires when file integrity monitoring sees that the checksum of a watched file changed.

## 4. Timeline

| Time IST | Event | Analyst interpretation |
|---|---|---|
| 22:14:05 | File modified | Account file changed, reason not known yet |

## 5. Investigation: what is known and unknown

**Known from telemetry:** The file /etc/passwd was modified on host 'kalilinux'. This file lists all user accounts on the system.

**Unknown:** Who made the change, what was changed, and whether it was approved.

**Next checks:** Compare the file with the last backup, and look for new user or changed user alerts at the same time.

## 6. Threat-intelligence enrichment

| Source | Metric | Value |
|---|---|---|
| IPsum | Blocklist status | No source IP in this alert |

## 7. AI-assisted analyst summary

A change in /etc/passwd usually means that a user was added or edited. It is normal during admin work, and serious if nobody planned it.

## 8. Recommended response actions

| Priority | Action | Caution |
|---|---|---|
| High | Compare the file with a known good copy | Do not overwrite the file, it is evidence |
| Medium | Check for an approved change request | None |

## 9. Incident conclusion

Open. Close as normal admin work only if an approved change is found.

## 10. Raw log lines

```
File '/etc/passwd' modified. Mode: realtime. Changed attributes: size,mtime,md5,sha1,sha256
Rule description: Integrity checksum changed.
Rule ID: 550
Agent: 001 (kalilinux)
```

*Written by AI from a test run. An analyst must verify it before acting.*
