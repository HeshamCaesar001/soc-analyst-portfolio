# Case C: Fake Ledger "Enable 2FA" Email Sent Through a Legitimate Support Platform

| Field | Value |
|---|---|
| **Source** | [Phishing Pot](https://github.com/rf-peixoto/phishing_pot), `email/sample-13916.eml` |
| **Received** | 17 Dec 2026, 09:02 UTC |
| **Alert / trigger** | Email reported as suspicious (honeypot capture) |
| **Verdict** | True Positive: credential/wallet phishing |
| **Severity** | Medium (no evidence the recipient clicked) |
| **ATT&CK** | T1566.002 Spearphishing Link, T1684.001 Impersonation |

## Summary

An email pretending to be from Ledger, the crypto hardware-wallet company, told the recipient to "enable 2FA" before a one-day deadline. It passed SPF, DKIM and DMARC because it was sent through Kayako, a real customer-support platform, not through Ledger. The display name uses a Cyrillic letter to imitate "Ledger", and the button leads to an unrelated Brazilian domain. Verdict: phishing.

## Investigation

### Q1: Who really sent this email?

- **What I checked:** the `From`, `Reply-To` and `Return-Path` headers, and the characters in the display name (CyberChef, "Escape Unicode Characters").
- **What I found:**
  - From: `Lеdger <noreply@kayako[.]com>`
  - The second letter of "Lеdger" is `\u0435`, the **Cyrillic small letter "е"**, not the Latin "e".
  - Return-Path: `bounces+3381640-ab93-...@email.kayako[.]com`
  - No Reply-To header.
- **What it means:** the display name is built to look like "Ledger" while being a different string. This is a homoglyph trick: it fools people, and it can also slip past filters that look for the exact word "Ledger". The real sending address belongs to Kayako, which has no relationship with Ledger.

### Q2: Where did the email really come from?

- **What I checked:** the `Received` headers, read from bottom to top.
- **What I found:**
  - Bottom hop: `from MzM4MTY0MA (unknown) by geopod-ismtpd-3 (SG) with HTTP`. The message was submitted to SendGrid ("SG") through its web API, so the original sender's IP address is not recorded.
  - The hop that handed it to Microsoft: `from o10.email.kayako[.]com (167.89.102[.]105)`.
  - WHOIS: `167.89.102[.]105` belongs to **SendGrid, Inc.**, the email delivery service that Kayako uses.
- **What it means:** the email was sent through Kayako's legitimate sending infrastructure (Kayako → SendGrid → Microsoft 365). The attacker's own IP address is hidden behind the platform.

### Q3: Did it pass email authentication? What does that prove?

- **What I checked:** the `Authentication-Results` header.
- **What I found:** `spf=pass`, `dkim=pass` (domain `kayako.com`), `dmarc=pass`.
- **What it means:** the checks prove only that **Kayako's systems were allowed to send this email**. They do not prove that Ledger sent or approved it. This is the main reason the email reached the inbox: attackers abuse trusted platforms so that authentication passes.

### Q4: What does the email want the victim to do?

- **What I checked:** the HTML body and every link (`href` and `src`).
- **What I found:** the email claims Ledger is "rolling out 2FA" and says to enable it **by 18 December 2026**, one day after it was sent, "so your wallet access stays active". The steps are:
  1. Click **Activate 2FA**.
  2. Connect the Ledger hardware wallet to a computer or phone.
  3. Choose Google Authenticator, email or SMS.
  4. Enter a code or scan a QR code.

  All three links point to the same unrelated domain:
  - `hxxps://app[.]galetus[.]com[.]br/Ledger` (the "Activate 2FA" button)
  - `hxxps://app[.]galetus[.]com[.]br/Logo[.]jpg` (the logo image)
  - `hxxps://app[.]galetus[.]com[.]br/unsubscribe?email=...` (the unsubscribe link)

  No attachments and no phone numbers.
- **What it means:** urgency ("by tomorrow") plus a threat ("access stays active") is classic social engineering. Asking the victim to connect their wallet on an unknown website suggests the goal is to steal wallet access or the recovery phrase. I did not visit the site, so the final page was not confirmed.

### Q5: What does threat intelligence say?

- **What I checked:** VirusTotal lookup of the link (December 2026). I did not open it.
- **What I found:** **7 security vendors** flagged it as phishing.
- **What it means:** independent sources agree with my analysis.

## Timeline

| Time (UTC) | System | Event |
|---|---|---|
| 17 Dec 2026 09:02:21 | SendGrid (`geopod-ismtpd-3`) | Email submitted through SendGrid's web API |
| 17 Dec 2026 09:02:23 | Microsoft 365 (`MAD0EPF000008B1`) | Received from `o10.email.kayako[.]com` (167.89.102[.]105) |
| 17 Dec 2026 09:02:28 | Microsoft 365 | Delivered to the recipient's Outlook mailbox |
| 18 Dec 2026 | — | "Deadline" stated in the email |

## Verdict and reasoning

**True Positive: phishing.** The strongest evidence is the mismatch between who the email claims to be and who sent it. The display name imitates "Ledger" using a Cyrillic letter, but the sender is `noreply@kayako.com`, and every link goes to `app.galetus.com.br` instead of a Ledger domain. The one-day deadline and the request to connect a wallet on an outside website support the verdict.

**What would change my mind:** proof that Ledger officially uses Kayako for customer emails and owns the linked domain. Neither is true here.

## Indicators of compromise (IOCs)

| Type | Value | Note |
|---|---|---|
| URL | `hxxps://app[.]galetus[.]com[.]br/Ledger` | Phishing landing page ("Activate 2FA" button) |
| Domain | `app[.]galetus[.]com[.]br` | Hosts all links and the logo image |
| Display name | `Lеdger` (with Cyrillic `е`, U+0435) | Useful for display-name detection rules |
| Sender | `noreply@kayako[.]com` | Legitimate platform address that was abused. Do not block the whole domain. |
| Subject | `Reminder: enable 2FA for your Ledger device` | Search for other recipients |

## MITRE ATT&CK mapping

| Technique | ID | Evidence |
|---|---|---|
| Phishing: Spearphishing Link | T1566.002 | The "Activate 2FA" button leads to an external phishing domain |
| Social Engineering: Impersonation | T1684.001 | Pretends to be Ledger, with a homoglyph display name and urgent language |

## Recommended response

- **Contain:** block `app.galetus.com.br` on the web proxy and email gateway. Search the mail logs for the same subject, sender or URL, and remove any other copies from mailboxes.
- **Investigate scope:** check proxy and DNS logs for anyone who visited the domain. Anyone who connected a wallet or entered codes should be treated as compromised.
- **Eradicate / recover:** affected users move their funds to a new wallet with a new recovery phrase. A recovery phrase that was typed into a website can never be trusted again.
- **Report:** send abuse reports to Kayako and SendGrid so they can shut down the sending account.
- **Detect next time:** alert when the display name contains a protected brand name, including homoglyph versions, but the sending domain is not on the brand's allow list.

## What I would do differently

Run the URL through a sandbox service such as urlscan.io to safely capture the landing page and confirm what it asks for, instead of relying only on the email text and vendor detections.
