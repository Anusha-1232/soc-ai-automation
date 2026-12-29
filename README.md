# SOC AI Automation: Wazuh + Kali + n8n

When Wazuh finds an attack on my Kali machine, n8n picks up the alert, checks the source IP, asks AI to write an incident report, and emails it to the L2 team.

```mermaid
flowchart LR
    K[Kali Linux<br>Wazuh agent] -->|logs| W[Wazuh server<br>raises alert]
    W -->|webhook| N[n8n<br>reads alert, checks IP]
    N --> G[Gemini AI<br>writes report]
    G -->|works| E[Report mail to L2]
    G -->|fails| F[Basic alert mail to L2]
```

## Why I built it

An L1 analyst spends a lot of time copying alert details into a report. This workflow writes the first draft in seconds, always in the same format, so the analyst can spend time on checking the alert.

## Real alert from my lab

On 4 December 2026 my lab caught repeated SSH login failures on Kali (Wazuh rule 5758, source 192.168.1.36). n8n sent the AI report to my Gmail. Its 10-section layout is the format used in this project.

That first version used VirusTotal, and the lookup failed with an invalid URL error. This version uses the free IPsum list, which needs no API key.

## Lab setup

| Machine | Job | Why I used it |
|---|---|---|
| Wazuh 4.14.7 (VirtualBox) | SIEM server, 192.168.1.51 | Free, and it has ready rules for SSH, sudo and file changes |
| Kali Linux (VirtualBox) | Monitored machine, 192.168.1.61 | Runs the Wazuh agent and the SSH service I test against |
| n8n (Docker, on the Wazuh VM) | Automation, port 5678 | Joins the steps with nodes, so there is almost no code |
| Google Gemini | Writes the report | Has a free API key |
| IPsum | List of bad IPs | Free, no account needed |

## Steps

### 1. Connect Kali to Wazuh

In the Wazuh dashboard, open **Agents management > Summary > Deploy new agent**, pick Linux DEB, enter the Wazuh server IP, and run the command it gives on Kali. Then check it:

```bash
sudo systemctl enable --now wazuh-agent
sudo systemctl start ssh
systemctl is-active wazuh-agent ssh
```

Both lines should say `active`.

### 2. Build the n8n workflow

Import [soc-ai-automation.json](soc-ai-automation.json) in n8n, or build the 8 nodes by hand.

| Node | Setting | Why |
|---|---|---|
| Receive Alert | Webhook, POST, path `soc-alert` | Gives Wazuh an address to send alerts to |
| Read Alert | Picks title, severity, host and source IP | Raw alerts are long, and L2 needs these first |
| Get Bad IP List | HTTP GET of the IPsum level 3 list | IPs seen on 3 or more blocklists |
| Check IP | Looks for the source IP in the list | Shows L2 if the IP is already known as bad |
| Write Report with AI | Prompt with the 10 report sections | Same format every time, facts from the alert only |
| Gemini | Model `gemini-flash-latest`, temperature 0.2 | Low temperature keeps the text steady |
| Email AI Report | SMTP, subject is severity and title | Sends the report to L2 |
| Email Basic Report | Runs only when AI fails | No alert is lost |

Add your Gemini key and SMTP login in n8n, change the mail addresses, and publish the workflow.

### 3. Connect Wazuh to n8n

On the Wazuh server, copy [wazuh/custom-n8n](wazuh/custom-n8n) to `/var/ossec/integrations/`:

```bash
sudo cp custom-n8n /var/ossec/integrations/
sudo chmod 750 /var/ossec/integrations/custom-n8n
sudo chown root:wazuh /var/ossec/integrations/custom-n8n
```

Add the block from [wazuh/ossec-integration.xml](wazuh/ossec-integration.xml) inside `<ossec_config>` in `/var/ossec/etc/ossec.conf`, then run `sudo systemctl restart wazuh-manager`.

### 4. Test it

Type a wrong SSH password a few times on your own Kali machine, or send a saved alert:

```bash
sh wazuh/custom-n8n alerts/1-ssh-brute-force.json "" http://localhost:5678/webhook/soc-alert
```

## 5 alerts, 5 reports

| # | Alert | Wazuh rule | Severity | MITRE ATT&CK | Report |
|---|---|---|---|---|---|
| 1 | SSH brute force | 5758 | Medium | T1110 | [Open](reports/1-ssh-brute-force.md) |
| 2 | SSH login with an unknown user, known bad IP | 5710 | Low | T1110.001 | [Open](reports/2-ssh-unknown-user.md) |
| 3 | Three wrong sudo passwords | 5404 | Medium | T1548.003 | [Open](reports/3-sudo-failures.md) |
| 4 | /etc/passwd changed | 550 | Medium | T1565.001 | [Open](reports/4-file-changed.md) |
| 5 | New user created | 5902 | Medium | T1136 | [Open](reports/5-new-user.md) |

**How these 5 were tested:** alert 1 uses the log line from my real 4 December alert. Alerts 2 to 5 are samples in Wazuh format. They were sent with `custom-n8n` to a test copy of n8n, with a local mail server and prepared AI replies in place of Gemini. The IP check used the live IPsum list.

## What I learned

- A low severity alert can matter more than a medium one. Alert 2 is level 5, but its IP is on public blocklists.
- An alert shows what happened, not who did it. Each report lists what is still unknown.
- Automation needs a backup path. If AI is down, the alert must still reach L2.

## Limits

- AI can be wrong. An analyst must check every report before acting.
- Alert text goes to Google. Remove private data first, or use a local model.
- Add authentication to the webhook before using it outside a lab.
