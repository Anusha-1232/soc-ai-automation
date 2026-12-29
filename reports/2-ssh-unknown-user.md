# SOC Incident Response Report

**Alert description:** sshd: Attempt to login using a non-existent user  
**Case ID:** 1798562525.10002  
**Report time:** 2026-12-29 22:13:52 IST  
**Timezone:** IST (UTC+05:30)

## 1. Executive summary

Someone tried to log in to host 'kalilinux' over SSH as 'admin', a user that does not exist. The source IP is on public blocklists.

| Metric | Value |
|---|---|
| Severity | 5 (Low) |
| Status | Open |
| Affected asset | kalilinux (192.168.1.61) |
| Source indicator | 66.132.195.83 |
| Detection time | 2026-12-29 22:12:05 IST |
| Observed activity | SSH login with an unknown user |
| Detection method | Wazuh rule 5710 (syslog/sshd) |

## 2. Event data: observed telemetry

| Time IST | Host | Source IP | User | Log message |
|---|---|---|---|---|
| 22:12:05 | kalilinux | 66.132.195.83 | admin (does not exist) | sshd: Attempt to login using a non-existent user |

## 3. Detection summary

| Metric | Observed | Interpretation |
|---|---|---|
| Rule ID | 5710 | SSH login with an unknown user |
| Fired times | 1 | Single event |
| MITRE ATT&CK | T1110.001 | Password Guessing |

Rule 5710 fires when a login is tried with a user name that is not on the system.

## 4. Timeline

| Time IST | Event | Analyst interpretation |
|---|---|---|
| 22:12:05 | Invalid user | Attacker is guessing common user names |

## 5. Investigation: what is known and unknown

**Known from telemetry:** Someone tried to log in to host 'kalilinux' over SSH as 'admin', a user that does not exist. The source IP is on public blocklists.

**Unknown:** How many other names or hosts were tried, and whether the attack is still running.

**Next checks:** Search the last 24 hours for the same IP on all agents and check for any successful login.

## 6. Threat-intelligence enrichment

| Source | Metric | Value |
|---|---|---|
| IPsum | Blocklist status | KNOWN BAD: listed by 3 or more blocklists |

## 7. AI-assisted analyst summary

The rule level is low, but the source IP is on at least 3 blocklists, so this should be handled before other low alerts. It looks like automated scanning.

## 8. Recommended response actions

| Priority | Action | Caution |
|---|---|---|
| High | Block the source IP on the firewall | None, the IP is a known bad source |
| Medium | Limit SSH access to trusted addresses | Keep one admin path open |

## 9. Incident conclusion

Open. Block the source IP and close the case if no login succeeded.

## 10. Raw log lines

```
Dec 29 16:42:05 kali sshd-session[4188]: Invalid user admin from 66.132.195.83 port 40112
Rule description: sshd: Attempt to login using a non-existent user
Rule ID: 5710
Agent: 001 (kalilinux)
```

*Written by AI from a test run. An analyst must verify it before acting.*
