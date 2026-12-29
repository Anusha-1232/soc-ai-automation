# SOC Incident Response Report

**Alert description:** Maximum authentication attempts exceeded.  
**Case ID:** 1796385431.169625  
**Report time:** 2026-12-29 22:13:47 IST  
**Timezone:** IST (UTC+05:30)

## 1. Executive summary

A password attack was detected against the user 'kali' on host 'kalilinux'. The SSH service closed the session because the maximum number of login attempts was reached.

| Metric | Value |
|---|---|
| Severity | 8 (Medium) |
| Status | Open |
| Affected asset | kalilinux (192.168.1.61) |
| Source indicator | 192.168.1.36 |
| Detection time | 2026-12-04 17:27:11 IST |
| Observed activity | SSH brute force |
| Detection method | Wazuh rule 5758 (syslog/sshd) |

## 2. Event data: observed telemetry

| Time IST | Host | Source IP | User | Log message |
|---|---|---|---|---|
| 17:27:04 | kalilinux | 192.168.1.36 | kali | Maximum authentication attempts exceeded. |

## 3. Detection summary

| Metric | Observed | Interpretation |
|---|---|---|
| Rule ID | 5758 | SSH brute force |
| Fired times | 6 | Repeated activity |
| MITRE ATT&CK | T1110 | Brute Force |

Rule 5758 fires when the SSH service reports that one session used all of its allowed login attempts.

## 4. Timeline

| Time IST | Event | Analyst interpretation |
|---|---|---|
| 17:27:04 | SSH failure | Session from 192.168.1.36 used all allowed attempts |
| 17:27:11 | Wazuh alert | Alert created and sent to n8n |

## 5. Investigation: what is known and unknown

**Known from telemetry:** A password attack was detected against the user 'kali' on host 'kalilinux'. The SSH service closed the session because the maximum number of login attempts was reached.

**Unknown:** Whether any login from this IP worked, who is behind it, and whether the source machine is compromised.

**Next checks:** Search for a successful login from 192.168.1.36 (rule 5715), find the owner of that machine, and ask user kali about the attempts.

## 6. Threat-intelligence enrichment

| Source | Metric | Value |
|---|---|---|
| IPsum | Blocklist status | Not on the blocklist |

## 7. AI-assisted analyst summary

The source is a private address, so the attempts came from inside the local network. That means an authorised test, a user who forgot the password, or a compromised internal machine. The rule fired 6 times, so it was not a single mistake.

## 8. Recommended response actions

| Priority | Action | Caution |
|---|---|---|
| High | Find the owner of 192.168.1.36 and block it if nobody can explain the activity | Check first that it is not an approved scanner or test machine |
| High | Change the password of user 'kali' | Tell the user before the change |
| Medium | Use SSH keys and turn off password login | Test key login first so nobody is locked out |

## 9. Incident conclusion

Open. Escalated to L2 to confirm the owner of the source machine and check for a successful login.

## 10. Raw log lines

```
Dec 04 11:57:04 kali sshd-session[323339]: error: maximum authentication attempts exceeded for kali from 192.168.1.36 port 57064 ssh2 [preauth]
Rule description: Maximum authentication attempts exceeded.
Rule ID: 5758
Agent: 001 (kalilinux)
```

*Written by AI from a test run. An analyst must verify it before acting.*
