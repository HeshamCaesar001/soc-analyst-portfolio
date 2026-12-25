# 01: Phishing Email Triage

> Status: planned. Write-up will use [`templates/triage-ticket.md`](../templates/triage-ticket.md).

**Goal:** investigate a suspicious email and decide if it is phishing.

**What to capture in your notes while solving:**

- Sender address, display name, Reply-To and Return-Path
- The Received chain (which servers the email passed through)
- SPF, DKIM and DMARC results
- Every link (where it really goes) and every attachment (name, type, SHA256 hash)
- Threat intel results for the links, domains and hashes
- Your verdict, and the one piece of evidence that convinced you
- Screenshots of each important finding (save them in `images/`)
