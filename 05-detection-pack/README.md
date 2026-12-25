# 05: Splunk Detection Pack

> Status: planned. Each rule will use [`templates/detection-rule.md`](../templates/detection-rule.md).

**Goal:** five SPL detections, each tested on [splunk/attack_data](https://github.com/splunk/attack_data), mapped to ATT&CK, with false positives and tuning notes.

**Planned rules:**

1. Brute force followed by a successful logon
2. Encoded PowerShell command
3. LSASS memory access (credential dumping)
4. New service or scheduled task created
5. Rare process making network connections
