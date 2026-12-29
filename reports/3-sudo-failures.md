# SOC Incident Response Report

**Alert description:** Three failed attempts to run sudo  
**Case ID:** 1798562585.10003  
**Report time:** 2026-12-29 22:13:57 IST  
**Timezone:** IST (UTC+05:30)

## 1. Executive summary

User 'kali' typed a wrong sudo password three times on host 'kalilinux'. The command tried to read /etc/shadow, the file that holds password hashes.

| Metric | Value |
|---|---|
| Severity | 10 (Medium) |
| Status | Open |
| Affected asset | kalilinux (192.168.1.61) |
| Source indicator | Not available |
| Detection time | 2026-12-29 22:13:05 IST |
| Observed activity | Failed privilege escalation |
| Detection method | Wazuh rule 5404 (syslog/sudo) |

## 2. Event data: observed telemetry

| Time IST | Host | Source IP | User | Log message |
|---|---|---|---|---|
| 22:13:05 | kalilinux | Not available | kali | Three failed attempts to run sudo |

## 3. Detection summary

| Metric | Observed | Interpretation |
|---|---|---|
| Rule ID | 5404 | Failed privilege escalation |
| Fired times | 1 | Single event |
| MITRE ATT&CK | T1548.003 | Sudo and Sudo Caching |

Rule 5404 fires after three wrong sudo passwords in one attempt.

## 4. Timeline

| Time IST | Event | Analyst interpretation |
|---|---|---|
| 22:13:05 | sudo failure | User tried to read password hashes as root |

## 5. Investigation: what is known and unknown

**Known from telemetry:** User 'kali' typed a wrong sudo password three times on host 'kalilinux'. The command tried to read /etc/shadow, the file that holds password hashes.

**Unknown:** Whether the real user was at the keyboard, and how the session was opened.

**Next checks:** Ask the user about the command, review logins to this account, and check for other access to /etc/shadow.

## 6. Threat-intelligence enrichment

| Source | Metric | Value |
|---|---|---|
| IPsum | Blocklist status | No source IP in this alert |

## 7. AI-assisted analyst summary

A normal user rarely needs /etc/shadow. If the user did not run this command, somebody else is using the account and is trying to get more access.

## 8. Recommended response actions

| Priority | Action | Caution |
|---|---|---|
| High | Contact the user and confirm the command | Use a phone call, not mail from the same account |
| High | If it was not the user, lock the account and reset the password | Save the session evidence first |

## 9. Incident conclusion

Open. Escalated to L2 until the user confirms the command.

## 10. Raw log lines

```
Dec 29 16:43:05 kali sudo: kali : 3 incorrect password attempts ; TTY=pts/0 ; PWD=/home/kali ; USER=root ; COMMAND=/usr/bin/cat /etc/shadow
Rule description: Three failed attempts to run sudo
Rule ID: 5404
Agent: 001 (kalilinux)
```

*Written by AI from a test run. An analyst must verify it before acting.*
