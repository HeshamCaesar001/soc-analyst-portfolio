# [Incident Report: short title]

<!-- For the BOTS v3 project. Replace every [bracket]. Delete these comments before publishing. -->

| Field | Value |
|---|---|
| **Dataset** | [Splunk Boss of the SOC v3](https://github.com/splunk/botsv3) |
| **Organization** | [Fictional company in the dataset] |
| **Incident type** | [...] |
| **Verdict** | [...] |
| **Severity** | [...] |

## 1. Executive summary

<!-- For a manager. No jargon. What happened, what was affected, what to do now. 5 lines max. -->

[...]

## 2. Scope and affected assets

| Asset | Type | Impact |
|---|---|---|
| [host / user / cloud account] | [...] | [...] |

## 3. Timeline

| Time (UTC) | Source (sourcetype) | Event | ATT&CK |
|---|---|---|---|
| [...] | [...] | [...] | [...] |

## 4. Findings

<!-- One section per finding. Always show the query and explain the result. -->

### Finding 1: [...]

**Question:** [...]

```spl
index=botsv3 sourcetype=[...]
| [...]
```

**Result:** [...]

**Meaning:** [...]

![screenshot](images/finding1.png)

### Finding 2: [...]

[...]

## 5. MITRE ATT&CK mapping

![ATT&CK Navigator layer](images/attack-layer.png)

| Tactic | Technique | ID | Evidence |
|---|---|---|---|
| [...] | [...] | [...] | [...] |

## 6. Indicators of compromise

| Type | Value | First seen | Note |
|---|---|---|---|
| [...] | [...] | [...] | [...] |

## 7. Recommendations

- **Contain:** [...]
- **Eradicate:** [...]
- **Recover:** [...]
- **Improve detection:** [...]
- **Improve prevention:** [...]

## 8. Lessons learned

[...]
