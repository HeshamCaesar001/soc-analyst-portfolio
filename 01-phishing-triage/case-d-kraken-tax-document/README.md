# Case D: Fake Kraken "Tax Document Ready" Lure Hidden in an Image, Sent Through a Real Estate Marketing Platform

| Field | Value |
|---|---|
| **Source** | [Phishing Pot](https://github.com/rf-peixoto/phishing_pot), `email/sample-13636.eml` |
| **Received** | 7 Dec 2026, 00:21 UTC |
| **Alert / trigger** | Email reported as suspicious (honeypot capture) |
| **Verdict** | True Positive: credential phishing |
| **Severity** | Medium (no evidence the recipient clicked) |
| **ATT&CK** | T1566.002 Spearphishing Link, T1684.001 Impersonation, T1586.003 or T1585.003 (platform account) |

## Summary

An email from "Kraken", the crypto exchange, used a subject written almost entirely in Cyrillic look-alike letters: "File available for your review". The visible text is a leftover Spanish real estate newsletter. The real lure is a single image showing a fake Kraken "Your Tax Document is Ready" message, and the image links to a phishing domain through the platform's own click-tracking redirect. The email was sent through eGO Real Estate, a legitimate marketing platform, so SPF, DKIM and DMARC all passed.

## Investigation

### Q1: Who really sent this email?

- **What I checked:** the `From`, `Reply-To` and `Return-Path` headers, and the characters in the display name and subject (CyberChef, "Escape Unicode Characters").
- **What I found:**
  - From: `Kraken <noreply@newsletter.egorealestate[.]com>`. The display name uses normal Latin letters.
  - Return-Path: the same address. No Reply-To header.
  - Subject: `Fіӏе аѵаіӏаЬӏе fог уоuг геѵіеԝ`. **23 of its 26 letters are Cyrillic** look-alikes. Only 3 are real Latin letters.
- **What it means:** the sender domain belongs to eGO Real Estate, a real estate software company, not Kraken (`kraken.com`). The subject reads "File available for your review" to a person but is an unreadable string to a keyword filter.

### Q2: Where did the email really come from?

- **What I checked:** the `Received` headers, read from bottom to top, plus `X-Sender-IP`, custom headers and WHOIS.
- **What I found:**
  1. `from EMA3 (unknown [192.168.1[.]180]) by Micaela2.imoguia.local (Proxmox)`. The email was created on a machine with a **private internal IP**.
  2. `Micaela2.imoguia.local` is an internal mail filter (Proxmox Mail Gateway).
  3. `from smtp8.mx.egorealestate[.]com (194.65.63[.]73)` is the **outgoing mail server** that delivered the email to Microsoft 365.
  - WHOIS: `194.65.63[.]73` is registered to **Janela Digital** (Portugal), the company that makes eGO Real Estate.
  - Header `X-EGO-TRACK: 777187`, an eGO platform tracking ID.
  - AbuseIPDB: one report for this IP, about a year old (SMTP scanning, relay denied).
- **What it means:** the email was not spoofed. It was **built and sent inside eGO's own e-mail marketing system**, using the newsletter feature real estate agencies use. The attacker most likely used a **hacked agency account** on the platform, or signed up for one. The single old AbuseIPDB report is weak evidence and does not prove anything by itself.

### Q3: Did it pass email authentication? What does that prove?

- **What I checked:** the `Authentication-Results` header.
- **What I found:** `spf=pass`, `dkim=pass`, `dkim=fail`, `dkim=pass` (all for `newsletter.egorealestate.com`), `dmarc=pass`.
- **What it means:**
  - **One failed DKIM signature does not matter** for DMARC. DMARC needs only **one** valid signature (or SPF) that matches the From domain, and two signatures passed.
  - The failure was likely caused by a signature that broke in transit. It is not evidence of spoofing.
  - All checks prove only that eGO's systems sent the email. They say nothing about Kraken.

### Q4: What does the email want the victim to do?

- **What I checked:** the HTML body, every link and its parameters, and the images.
- **What I found:**
  - **The visible text is a leftover template:** a Spanish real estate newsletter for an apartment in Valencia (€295,000), "Lorem ipsum" placeholder text, and an unfilled `[[PRIVACY_POLICY_URL]]` placeholder. It never mentions Kraken.
  - **92 invisible "zero-width non-joiner" characters** pad the top of the body. This hides the inbox preview text and adds noise for filters.
  - **The real lure is the top image** (`alt="Hero Image"`). Its link goes to eGO's click tracker, which redirects to the phishing site:

    `hxxps://api[.]egorealestate[.]com/egocore/LandingPage/MarkCommunicationClick?token=...&redirect=hxxps://doc-1099-int[.]online/PH98PB/doc`

  - **The image itself** (fetched safely from the platform's file server, not opened in a mail client) shows a fake Kraken email: *"Your Tax Document is Ready. You can download your mid 2026 Kraken Combined Form 1099-DA/MISC now."* It has a "Download Form" button and fake "Sign in / Get support" links. The whole image is one link.

    ![Lure image](images/lure-image.png)

  - The other links (online viewer, a property listing, unsubscribe, tracking pixel, logo and stylesheet) all point to eGO's own domains.
  - No attachments and no phone numbers.
- **What it means:**
  - **Putting the message inside an image hides it from text filters.** They see only an innocent real estate newsletter, while the human sees a Kraken tax notice.
  - **The tax theme is timely.** Form 1099-DA is the new US tax form for crypto sales. Kraken's own support page (updated 5 Nov 2026) says its forms were delayed and were still being delivered, so Kraken customers were expecting exactly this kind of email.
  - **The image contains mistakes a real Kraken email would not:** a "mid 2026" form, although these forms are yearly, and it mixes up the 2025 and 2026 tax years.
  - **Using the platform's own redirect** means the first link a scanner sees is a trusted `egorealestate.com` address. The phishing domain is hidden in a parameter.
  - **The leftover template and Lorem ipsum show the attacker reused an existing newsletter and only swapped the image and link.** This is fast, low-effort abuse of a marketing account.

### Q5: What does threat intelligence say?

- **What I checked:** VirusTotal for the final redirect domain. I did not visit it.
- **What I found:** **3 vendors** flagged `doc-1099-int[.]online` as phishing.
- **What it means:** independent detections confirm the destination is malicious. The domain name itself ("doc-1099") matches the tax-document lure.

## Timeline

| Time (UTC) | System | Event |
|---|---|---|
| 7 Dec 2026 00:21:37 | `EMA3` (192.168.1[.]180) → `Micaela2.imoguia.local` | Email generated inside the eGO platform and passed through its internal mail filter |
| 7 Dec 2026 00:21:38 | `smtp8.mx.egorealestate[.]com` (194.65.63[.]73) → Microsoft 365 | Email sent to the recipient's mail server |
| 7 Dec 2026 00:21:41 | Microsoft 365 | Delivered to the recipient's Outlook mailbox |

## Verdict and reasoning

**True Positive: credential phishing.** The strongest evidence is the hidden redirect: the only Kraken-related content (the image) links through eGO's click tracker to `doc-1099-int.online`, a domain unrelated to Kraken that 3 vendors flag as phishing. The rest supports it:

- the claimed sender (Kraken) does not match the sending platform (eGO Real Estate);
- the subject is written in Cyrillic look-alike letters;
- the lure is hidden in an image on top of an unrelated real estate template;
- the "tax form" text contains errors.

**What would change my mind:** evidence that Kraken uses eGO Real Estate or owns `doc-1099-int.online`. I found none.

## Indicators of compromise (IOCs)

| Type | Value | Note |
|---|---|---|
| URL | `hxxps://doc-1099-int[.]online/PH98PB/doc` | Final phishing destination |
| Domain | `doc-1099-int[.]online` | Phishing domain (3 VirusTotal detections) |
| Image URL | `hxxps://media[.]egorealestate[.]com/ORIGINAL/bb9be29c-0529-41c5-a3fb-e2216d07c6fb[.]png` | Lure image hosted on the platform |
| SHA256 (image) | `2077a49d69f86a62cef6907be831f2e4307c12e18b199a0ea7c796e65c481e06` | Lure image file |
| Header | `X-EGO-TRACK: 777187` | Platform tracking ID. Give to eGO when reporting. |
| Subject | `Fіӏе аѵаіӏаЬӏе fог уоuг геѵіеԝ` (Cyrillic) | Search for other recipients |
| Sender | `noreply@newsletter.egorealestate[.]com` | Legitimate platform address that was abused. Do not block the whole domain. |

## MITRE ATT&CK mapping

| Technique | ID | Evidence |
|---|---|---|
| Phishing: Spearphishing Link | T1566.002 | The image links to an external phishing domain through a redirect |
| Social Engineering: Impersonation | T1684.001 | Pretends to be Kraken with fake branding and a tax-form lure |
| Compromise Accounts: Cloud Accounts *or* Establish Accounts: Cloud Accounts | T1586.003 / T1585.003 | An eGO marketing account was hacked or created to send the email. The sample cannot show which. |

## Recommended response

- **Contain:** block `doc-1099-int.online` on the web proxy and email gateway. Search the mail logs for the Cyrillic subject, the sender and the `X-EGO-TRACK` value, and remove any other copies.
- **Investigate scope:** check proxy and DNS logs for visits to `doc-1099-int.online`. Anyone who entered Kraken credentials must change their password, reset 2FA, and review recent withdrawals and API keys.
- **Report:** send an abuse report to eGO Real Estate / Janela Digital with the full headers and `X-EGO-TRACK` ID so they can disable the account. Report the phishing domain to its registrar and to Kraken.
- **Detect next time:**
  - Alert when a brand name appears in the display name but the sending domain is not on that brand's allow list.
  - Alert on subjects written mostly in look-alike letters from other alphabets.
  - Alert on links whose `redirect=` parameter points to a newly registered domain.

## What I would do differently

Look at the images first. In this case the entire lure was inside one image, and reading only the HTML text made the email look like harmless real estate spam.
