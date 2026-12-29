# SOC Incident Response Report

**Alert description:** New user added to the system.  
**Case ID:** 1798562705.10005  
**Report time:** 2026-12-29 22:14:07 IST  
**Timezone:** IST (UTC+05:30)

## 1. Executive summary

A new user, 'support2', was created on host 'kalilinux' with a login shell.

| Metric | Value |
|---|---|
| Severity | 8 (Medium) |
| Status | Open |
| Affected asset | kalilinux (192.168.1.61) |
| Source indicator | Not available |
| Detection time | 2026-12-29 22:15:05 IST |
| Observed activity | New account created |
| Detection method | Wazuh rule 5902 (syslog/adduser) |

## 2. Event data: observed telemetry

| Time IST | Host | Source IP | User | Log message |
|---|---|---|---|---|
| 22:15:05 | kalilinux | Not available | support2 | New user added to the system. |

## 3. Detection summary

| Metric | Observed | Interpretation |
|---|---|---|
| Rule ID | 5902 | New account created |
| Fired times | 1 | Single event |
| MITRE ATT&CK | T1136 | Create Account |

Rule 5902 fires when a new user is added to the system.

## 4. Timeline

| Time IST | Event | Analyst interpretation |
|---|---|---|
| 22:15:05 | User created | New account that can log in |

## 5. Investigation: what is known and unknown

**Known from telemetry:** A new user, 'support2', was created on host 'kalilinux' with a login shell.

**Unknown:** Who created the account, whether it was approved, and whether it has sudo rights.

**Next checks:** Ask the system owner, check the groups of the user, and search for logins by this account.

## 6. Threat-intelligence enrichment

| Source | Metric | Value |
|---|---|---|
| IPsum | Blocklist status | No source IP in this alert |

## 7. AI-assisted analyst summary

Attackers often create an account with a normal looking name, such as support, to keep their access. It can also be normal admin work, so the owner must confirm it.

## 8. Recommended response actions

| Priority | Action | Caution |
|---|---|---|
| High | Confirm the account with the system owner | None |
| High | If it was not approved, disable the account | Do not delete it, keep it as evidence |

## 9. Incident conclusion

Open. Waiting for the system owner to confirm the account.

## 10. Raw log lines

```
Dec 29 16:45:05 kali useradd[4402]: new user: name=support2, UID=1002, GID=1002, home=/home/support2, shell=/bin/bash
Rule description: New user added to the system.
Rule ID: 5902
Agent: 001 (kalilinux)
```

*Written by AI from a test run. An analyst must verify it before acting.*
