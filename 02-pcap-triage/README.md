# 02: Malicious Network Traffic (pcap)

> Status: planned. Write-up will use [`templates/triage-ticket.md`](../templates/triage-ticket.md).

**Goal:** analyze a packet capture and find the infected host, how it got infected, and where it talks to.

**What to capture in your notes:** infected host IP, MAC and hostname; first suspicious DNS query or HTTP request; downloaded files and their hashes; command-and-control (C2) IPs and domains; timeline of events.

Never commit the pcap file itself. It may contain live malware (`.gitignore` blocks it).
