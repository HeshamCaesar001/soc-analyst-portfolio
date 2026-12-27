# Case E: Fake Emirates Post Delivery Link (UAE), Investigated from Public Scan Data

| Field | Value |
|---|---|
| **Source** | urlscan.io public scan [01a26e5a-d90a-75ca-a41a-a65ecabb1614](https://urlscan.io/result/01a26e5a-d90a-75ca-a41a-a65ecabb1614/) |
| **Reported** | 13 Dec 2026, 07:42 UTC, submitted from the UAE |
| **Alert / trigger** | Scenario: a user in the UAE reports a link received by SMS about a held parcel |
| **Verdict** | True Positive: phishing |
| **Severity** | Medium |
| **ATT&CK** | T1566.002 Spearphishing Link, T1684.001 Impersonation |

## Summary

A short link (`tr.ee`) redirects through the website of a real US charity and ends on `klinikrcm.com`, a domain with no connection to Emirates Post, where the page title reads "Emirates Post - Delivering". The page loads device-fingerprinting and anti-fraud scripts (ThreatMetrix, Kount, MaxMind), which suggests a professional phishing kit. The same server hosted a second, Arabic-language Emirates Post page four days later. The investigation used only public scan data; the phishing links were never opened directly.

## Investigation

### Q1: What is the reported link?

- **What I checked:** the submitted URL and submission details on urlscan.
- **What I found:** `hxxps://tr[.]ee/uaem88`, submitted on 13 Dec 2026 from the UAE. `tr.ee` is a link-shortening service.
- **What it means:** a short link hides the real destination from the victim and from simple URL filters. The analyst must follow the redirect chain, safely, through a scanner.

### Q2: Where does the link really lead?

- **What I checked:** urlscan "Page URL History" (redirect chain).
- **What I found:**
  1. `hxxps://tr[.]ee/uaem88` → HTTP 302
  2. `hxxps://bcsocharity[.]org/mail` → HTTP 301
  3. `hxxps://bcsocharity[.]org/mail/` → HTTP 302
  4. `hxxps://klinikrcm[.]com/aep/indexx[.]php` (final page)
- **What it means:**
  - `bcsocharity.org` is the website of a real charity in Brevard County, Florida (8 years old). Possible reasons it is in the chain: the site is compromised and hosts a redirect, or it has an open redirect. The scan cannot show which.
  - Routing through a trusted domain helps the link pass reputation checks.

### Q3: What is the final page, and where is it hosted?

- **What I checked:** page title, domain, IP, hosting and certificate data on urlscan.
- **What I found:**
  - Page title: **"Emirates Post - Delivering"**.
  - Domain: `klinikrcm.com`, 2 years old. The name has no connection to Emirates Post (official site: `emiratespost.ae`).
  - IP: `95[.]214[.]54[.]51`, Mevspace (Poland), reverse DNS `business100.mypowerfulserver[.]com`.
  - Wildcard TLS certificate `*.klinikrcm.com`, issued 27 Nov 2026.
  - Path: `/aep/indexx.php`. "aep" likely stands for Emirates Post, and `indexx.php` (double "x") is a naming style common in phishing kits. This suggests, but does not prove, a kit.
- **What it means:** a page presenting itself as Emirates Post on an unrelated domain is the core sign of phishing.

### Q4: What else does the page load?

- **What I checked:** urlscan "Domains" and request list (87 requests to 16 domains).
- **What I found:**
  - **Device fingerprinting and anti-fraud services:** ThreatMetrix (`h.online-metrix.net`, 34 requests), Kount (`ssl.kaptcha.com`) and MaxMind (`device.maxmind.com`).
  - Analytics and monitoring: Google Analytics, New Relic.
  - Social media icons loaded from a GitHub repository, and assets from `s1.designmodo.com`.
  - **New Relic requests carried `ref=` values pointing to other pages**, including `localhost/Australia-Post/Payer.php`, `localhost/Chronopost/Payer.php` and `e-chrono7post[.]com/.../Payer.php`.
- **What it means:**
  - Legitimate banks use fingerprinting too, so it does not prove phishing. But on a fake delivery page it suggests the kit checks visitors and may hide the phishing page from scanners and researchers.
  - The `ref=` values suggest the kit code was copied or reused from other delivery-brand phishing pages (Australia Post, Chronopost). This is a lead for further investigation, not a conclusion.

### Q5: Is this a one-off, or part of a campaign?

- **What I checked:** urlscan search `domain:klinikrcm.com`.
- **What I found:**
  - **4 Dec 2026:** `spot-h526888.klinikrcm[.]com` showed an open directory listing ("Index of /"). The subdomain was 24 days old.
  - **17 Dec 2026:** a second page on the same server, `klinikrcm[.]com/composer_2026-12-14_04-32-29-697_ed6b04[.]html`, titled **"إشعار رسمي — تحديث عنوان التسليم"** ("Official notice — delivery address update"). It loaded the official Emirates Post logo from Wikimedia and linked to `bcsocharity.org/mail`. It was reached through click-tracking links of Zoho Bigin and Kit (`kit-mail3.com`), which suggests it was delivered by email.
- **What it means:** the server hosted at least two Emirates Post phishing pages in one week, in English and Arabic, delivered through different channels (SMS link and email). This is a small campaign, not a single link.

### Q6: What does threat intelligence say?

- **What I checked:** VirusTotal for the short link, the charity domain, the final domain and the IP.
- **What I found:** 2 vendors flagged the IP `95[.]214[.]54[.]51` and the short link; `bcsocharity.org` had no detections.
- **What it means:** low detection counts are common for fresh phishing links. The charity domain is clean because it is a real organization whose site is being abused.

## Timeline

| Time (UTC) | Event |
|---|---|
| 27 Nov 2026 | Wildcard certificate `*.klinikrcm.com` issued |
| 4 Dec 2026 | `spot-h526888.klinikrcm.com` scanned: open directory listing |
| 13 Dec 2026 07:42 | Reported link `tr.ee/uaem88` scanned from the UAE: redirects to the fake Emirates Post page |
| 14 Dec 2026 | Second page `composer_2026-12-14_...html` created (from its file name) |
| 17 Dec 2026 09:54 | Arabic Emirates Post page scanned, reached through email click-tracking links |

## Verdict and reasoning

**True Positive: phishing.** The strongest evidence is that a page titled "Emirates Post - Delivering" is hosted on `klinikrcm.com`, which has no connection to Emirates Post, and is reached through a short link and an unrelated charity website. Supporting evidence:

- fingerprinting and anti-fraud scripts on the page;
- a second, Arabic Emirates Post page on the same server;
- the kit's references to other delivery-brand phishing pages.

**What would change my mind:** evidence that Emirates Post officially uses `klinikrcm.com` or this redirect chain. I found none.

## Indicators of compromise (IOCs)

| Type | Value | Note |
|---|---|---|
| URL | `hxxps://tr[.]ee/uaem88` | Reported short link. Block the exact URL, not all of `tr.ee`. |
| URL | `hxxps://bcsocharity[.]org/mail` | Redirect hop on an abused charity website |
| URL | `hxxps://klinikrcm[.]com/aep/indexx[.]php` | Fake Emirates Post page (English) |
| URL | `hxxps://klinikrcm[.]com/composer_2026-12-14_04-32-29-697_ed6b04[.]html` | Fake Emirates Post page (Arabic) |
| Domain | `klinikrcm[.]com` | Phishing host, including subdomains |
| IP | `95[.]214[.]54[.]51` | Mevspace, Poland. Check for unrelated sites before blocking. |
| Related | `e-chrono7post[.]com` | Referenced by the kit. Lead for further investigation. |

## MITRE ATT&CK mapping

| Technique | ID | Evidence |
|---|---|---|
| Phishing: Spearphishing Link | T1566.002 | The victim receives a link that leads to the phishing page |
| Social Engineering: Impersonation | T1684.001 | The page presents itself as Emirates Post |

## Recommended response

- **Contain:** block `klinikrcm.com` (and subdomains) and the exact short link on the proxy and DNS filter. Search proxy and DNS logs for visits to these domains.
- **Investigate scope:** contact anyone who visited the page. If they entered card details, tell them to contact their bank; if they entered passwords, reset them.
- **Report:**
  - Mevspace (hosting provider) for `klinikrcm.com`;
  - the `tr.ee` shortener operator;
  - the owner of `bcsocharity.org`, whose site is being abused;
  - Emirates Post, so it can warn customers;
  - UAE authorities' reporting channels for cybercrime.
- **Detect next time:** because the link arrived by SMS, email security never saw it. User reporting is the main detection. Alert on first-time visits to newly seen domains that load ThreatMetrix or Kount scripts together with a delivery-brand page title.

## What I would do differently

Check the page in a sandbox that records form fields, to confirm exactly what data the kit asks for (card number, OTP), instead of relying on the page title and loaded scripts.
