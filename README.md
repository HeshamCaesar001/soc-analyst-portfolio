# SOC Analyst Portfolio

Hands-on security investigations by **Hisham Sayed**, aiming for a SOC L1 Analyst / Junior Incident Responder role.

Each write-up shows how I work an alert: the questions I asked, the evidence I found, the queries I ran, and why I reached my verdict. All work uses public training labs and datasets. No real company data is used.

## Investigations

| # | Investigation | Type | Skills shown | Status |
|---|---|---|---|---|
| 01 | [Phishing email triage](01-phishing-triage/) | Triage tickets | Email headers, SPF/DKIM/DMARC, URL and attachment analysis | In progress (1 of 4 done) |
| 02 | [Malicious network traffic](02-pcap-triage/) | Triage ticket | Wireshark, DNS/HTTP analysis, IOC extraction | Planned |
| 03 | [Simulated SOC case](03-case-triage/) | Triage ticket | Log analysis, timeline building, escalation | Planned |
| 04 | [BOTS v3 incident report](04-bots-v3-incident-report/) | Full incident report | Splunk SPL, investigation, ATT&CK mapping, reporting | Planned |
| 05 | [Splunk detection pack](05-detection-pack/) | Detection engineering | SPL detections, false-positive tuning, ATT&CK | Planned |

## How I investigate

1. **Understand the alert:** what fired, on which host or user, and when.
2. **Collect evidence:** search the related logs before and after the alert.
3. **Enrich:** check indicators against threat intel sources.
4. **Decide:** true positive or false positive, with the reasoning written down.
5. **Map:** link the behavior to MITRE ATT&CK techniques.
6. **Act:** escalate, contain, or close, and write a clear ticket.

This follows the detect, analyze and respond flow in NIST SP 800-61 Rev. 3.

## Tools

Splunk (SPL), Wireshark, MITRE ATT&CK Navigator, CyberChef, VirusTotal, abuse.ch ThreatFox, CISA KEV.

## Contact

- LinkedIn: [Hisham Sayed](https://www.linkedin.com/in/hisham-sayed-887b32149/)
- GitHub: [HeshamCaesar001](https://github.com/HeshamCaesar001)
