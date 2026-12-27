# 01: Phishing Email Triage

Investigations of real phishing emails: three emails from the [Phishing Pot](https://github.com/rf-peixoto/phishing_pot) honeypot collection, and one reported phishing link targeting the UAE. Each case uses [`templates/triage-ticket.md`](../templates/triage-ticket.md).

| Case | Lure | Technique focus | Status |
|---|---|---|---|
| A | [Fake Coinbase API alert](case-a-coinbase-callback/) | Callback phishing (phone number, no link), look-alike Unicode sender | Done |
| E | [Fake Emirates Post delivery link (UAE)](case-e-emirates-post-link/) | Phishing URL investigation from public scan data: redirect chain, hosting, phishing-kit behavior | Done |
| C | [Fake Ledger 2FA reminder](case-c-ledger-2fa/) | Abuse of a legitimate support platform, brand and link mismatch | Done |
| D | [Fake Kraken "tax document ready"](case-d-kraken-tax-document/) | Lure hidden in an image, abuse of a real estate marketing platform, redirect through click tracking | Done |

**What I record for every email:**

- Sender address, display name, Reply-To and Return-Path
- The Received chain (which servers the email passed through)
- SPF, DKIM and DMARC results, and what they really prove
- Every link (where it really goes) and every attachment (name, type, SHA256 hash)
- Threat intel results for the links, domains and hashes
- The verdict, and the one piece of evidence that decided it

All indicators are defanged. Email files are not stored in this repository.
