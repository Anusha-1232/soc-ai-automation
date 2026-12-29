# SOC AI Automation

Any security alert comes in, and an incident report goes to the L2 team by email. Built with n8n, with no Python and no Code nodes. A few fields use short n8n expressions.

```mermaid
flowchart LR
    A[Alert from SIEM] --> B[Read alert]
    B --> C[Check IP on blocklist]
    C --> D[AI writes report]
    D -->|works| E[Email report to L2]
    D -->|fails| F[Email alert details to L2]
```

## What it does

1. Receives an alert on a webhook. It understands Wazuh, Splunk and simple JSON alerts.
2. Picks out the title, severity, host and source IP.
3. Checks the IP against the [IPsum](https://github.com/stamparm/ipsum) list of known bad IPs.
4. Asks Google Gemini to write a short report: summary, facts, possible MITRE ATT&CK technique and next steps.
5. Emails the report. If the AI step fails, the alert details are still sent, so no alert is lost.

## Setup

1. Install [n8n](https://docs.n8n.io/hosting/) and import `soc-ai-automation.json`.
2. Open the **Gemini** node and add your API key from [Google AI Studio](https://aistudio.google.com/).
3. Open both email nodes, add your SMTP login, and change the from and to addresses.
4. Activate the workflow.

## Try it

Linux, Mac or Git Bash:

```bash
curl -X POST http://localhost:5678/webhook/soc-alert -H "Content-Type: application/json" -d @sample-1-ssh-brute-force-wazuh.json
```

## Test results

| Test | Result |
|---|---|
| Wazuh SSH brute force alert | Report mailed, severity MEDIUM |
| Malware alert in simple JSON | Report mailed, severity HIGH |
| Splunk phishing alert | Report mailed, severity MEDIUM |
| IP taken from the blocklist | Marked KNOWN BAD |
| AI step turned off | Alert details still mailed |

These tests used n8n 1.123, a local test mail server and a simulated AI reply. The sample alerts are made up.

## Limits

- AI can be wrong. An analyst must check every report before acting.
- The alert text is sent to Google. Remove private data first, or use a local model.
- Add authentication to the webhook before using it outside a lab.
