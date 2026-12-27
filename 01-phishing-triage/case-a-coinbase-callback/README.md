# Case A: Fake Coinbase Alert Using Callback Phishing and a Likely Compromised Business Account

| Field | Value |
|---|---|
| **Source** | [Phishing Pot](https://github.com/rf-peixoto/phishing_pot), `email/sample-14146.eml` |
| **Received** | 19 Nov 2026, 20:35 UTC |
| **Alert / trigger** | Email reported as suspicious (honeypot capture) |
| **Verdict** | True Positive: callback phishing |
| **Severity** | Medium (no evidence the recipient called) |
| **ATT&CK** | T1566.004 Spearphishing Voice, T1684.001 Impersonation, T1586.002 Compromise Accounts: Email Accounts (likely) |

## Summary

An email pretending to be from Coinbase claimed that a "trading API" allowing withdrawals had been enabled on the recipient's account, and told them to call a phone number if they did not authorize it. There is no phishing link: the goal is to get the victim on the phone (callback phishing). The email passed SPF, DKIM and DMARC because it was sent from a real business's Google email account, which was most likely compromised. Look-alike Unicode letters and invisible characters hide the word "Coinbase" from filters.

## Investigation

### Q1: Who really sent this email?

- **What I checked:** the `From`, `Reply-To` and `Return-Path` headers, and the display name characters (CyberChef, "Escape Unicode Characters").
- **What I found:**
  - From: `Соіnbasе Email Services <kr@sauberparaguay[.]com[.]py>`
  - Return-Path: the same address. No Reply-To header.
  - The display name contains **4 Cyrillic letters** (`С`, `о`, `і`, `е`) that look like Latin letters, plus **10 invisible characters** (Unicode variation selectors, U+E0139) hidden between the letters.
- **What it means:** to a person the name reads "Coinbase", but to a computer it is a different string. A spam filter looking for the word "Coinbase" from a non-Coinbase domain will not match it. The real sender domain belongs to an unrelated business.

### Q2: How was the email really sent?

- **What I checked:** the `Received` headers, read from bottom to top, and WHOIS for the originating IP.
- **What I found:**
  - Bottom hop: `from WIN-ON03GI7BCNA (ip82-165-181-114.pbiaas.com [82.165.181[.]114]) by smtp.gmail.com with ESMTPSA`
  - `82.165.181[.]114` belongs to **IONOS SE**, a hosting provider.
  - `WIN-` followed by random characters is the default name of a newly installed Windows machine.
  - `ESMTPSA` means the sender **logged in** to Gmail's mail server with the account's username and password before sending.
  - Gmail then delivered the email to Microsoft 365 (`mail-wm1-f49.google.com`, 209.85.128.49).
- **What it means:** someone on a rented Windows server at a hosting provider logged in to the `sauberparaguay.com.py` Google account and sent this email. A real employee would not normally send email from a fresh server in a data center, so the account was **most likely compromised** (stolen password). The sample alone cannot rule out that the attacker controls the account in another way.

### Q3: Did it pass email authentication? What does that prove?

- **What I checked:** the `Authentication-Results` header.
- **What I found:** `spf=pass`, `dkim=pass` and `dmarc=pass`, all for `sauberparaguay.com.py`.
- **What it means:** the checks only prove the email was allowed to be sent for that domain. They say nothing about Coinbase. A compromised legitimate account is the reason all three pass.

### Q4: What does the email want the victim to do?

- **What I checked:** the HTML body, links, phone numbers and attachments.
- **What I found:**
  - **The lure:** "Your new trading API has been enabled on your account... This API now allows withdrawals... If you did not authorize this, please contact us immediately." The number is `+1 866 461 0104`, written in the email as `+ 1866 461 0104`.
  - **Look-alike letters in the body:** the main message uses 127 Cyrillic letters, 15 Armenian letters (for example `ո`, which looks like "n") and 1 Greek letter mixed with normal Latin ones.
  - **Unrelated filler text:** after "-coinbase Team", the email contains a harmless-looking business reply about a logo design from a sign shop, with that shop's links and phone numbers.
  - **Three attachments:** `Security_Notice_PhoneChange`, `Account_Activity_Report` and `Account_ChangeRequest_Summary`, all `application/octet-stream` and all **0 bytes** in this sample.
- **What it means:**
  - This is **callback phishing**: no malicious link to scan, just fear ("withdrawals enabled") and a phone number. On the call, the scammer can pose as Coinbase support and ask for login codes, or push the victim to move funds or install remote-access software.
  - The look-alike letters hide keywords such as "account" and "withdrawals" from text filters.
  - The filler text makes the email look like a normal business conversation to spam filters. Its phone numbers and links appear to belong to the real sign shop, so I do **not** treat them as IOCs.
  - It is unclear whether the attacker sent empty attachments (only to look official) or the honeypot removed them. Their SHA256 is the hash of an empty file, which is the same for every empty file, so it is not a useful IOC.

### Q5: What does threat intelligence say?

- **What I checked:** VirusTotal for the sender domain, and public reports for the phone number. I did not call the number.
- **What I found:**
  - **Domain:** no security vendors flagged `sauberparaguay.com.py` on VirusTotal.
  - **Phone number:** Zimity shows user reports linking `+1 866 461 0104` to Coinbase-themed scam emails and account-access attempts. These are user reports, not proof of who owns the number.
- **What it means:** a clean reputation is expected for a real business domain that was recently compromised. That is exactly why attackers use such accounts. The phone number is the most useful IOC.

## Timeline

| Time (UTC) | System | Event |
|---|---|---|
| 19 Nov 2026 20:35:42 | `WIN-ON03GI7BCNA` (82.165.181[.]114, IONOS) → `smtp.gmail.com` | Attacker logs in to the business Google account and submits the email |
| 19 Nov 2026 20:35:45 | Gmail (`mail-wm1-f49.google.com`) | Email sent to the recipient's mail server |
| 19 Nov 2026 20:35:47 | Microsoft 365 | Delivered to the recipient's Outlook mailbox |

## Verdict and reasoning

**True Positive: callback phishing.** The strongest evidence is the combination of three things:

1. The display name and body imitate Coinbase using look-alike letters and invisible characters, which no real company does.
2. The sender is an unrelated business account, used from a rented Windows server at a hosting provider.
3. There is no link, only an urgent "call us now" phone number. This is the classic callback-phishing pattern.

**What would change my mind:** evidence that Coinbase uses this domain or this phone number. I found none.

## Indicators of compromise (IOCs)

| Type | Value | Note |
|---|---|---|
| Phone | `+1 866 461 0104` | Callback number. Main IOC. |
| IP | `82.165.181[.]114` | Attacker's sending host (IONOS) |
| Hostname | `WIN-ON03GI7BCNA` | Attacker's Windows machine name |
| Sender | `kr@sauberparaguay[.]com[.]py` | Likely compromised legitimate account. Report it rather than blocking the whole domain long-term. |
| Display name | `Соіnbasе Email Services` (Cyrillic + U+E0139) | For display-name detection rules |
| Subject | `Your API access request has been processed successfully.` | Search for other recipients |

## MITRE ATT&CK mapping

| Technique | ID | Evidence |
|---|---|---|
| Phishing: Spearphishing Voice | T1566.004 | The email tells the victim to call a phone number (callback phishing) |
| Social Engineering: Impersonation | T1684.001 | Pretends to be Coinbase, with homoglyph sender name and body text |
| Compromise Accounts: Email Accounts | T1586.002 | Likely: a real business Google account used from a hosting-provider server |

## Recommended response

- **Contain:** search mail logs for the same sender, subject or phone number and remove any other copies. Temporarily quarantine mail from `kr@sauberparaguay.com.py`.
- **Investigate scope:** ask whether anyone called the number. Check for new remote-access tools on their devices, and for login or account changes in Coinbase and email accounts.
- **Eradicate / recover:** anyone who called should change their passwords, reset MFA, and remove any software the caller asked them to install.
- **Report:** notify the owner of `sauberparaguay.com.py` and Google that the account appears compromised. Report the phone number to Coinbase and the phone carrier.
- **Detect next time:**
  - Alert on display names that contain brand names using mixed scripts (Latin plus Cyrillic, Armenian or Greek) or invisible Unicode characters.
  - Alert on emails whose body is mostly look-alike letters and contains a phone number.

## What I would do differently

Record the Unicode findings during the first pass instead of at the end, and check the sending IP on AbuseIPDB to see whether it has sent other abuse.
