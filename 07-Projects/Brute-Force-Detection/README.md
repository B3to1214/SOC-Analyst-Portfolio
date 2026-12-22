# Brute-Force Detection & Investigation

## 1. Project Overview

**Objective:** Investigate repeated failed Windows authentication attempts and determine whether the activity indicates a potential brute-force attack or account compromise.

**Environment:**
- Operating System: Windows 11
- Tools: Windows Event Viewer, Local Security Policy, PowerShell
- Log Source: Windows Security Event Log

## 2. Audit Policy Configuration

Configured Windows Audit Logon Events to record both successful and failed authentication attempts.

Verified the configuration using:

```powershell
auditpol /get /subcategory:"Logon"
```

**Result:** Success and Failure auditing enabled.

![Audit Policy](screenshots/01-audit-policy.png)

## 3. Failed Authentication Analysis

Filtered the Windows Security log for Event ID **4625 — An account failed to log on**.

The filtered results contained 15 events. Four recent events occurred close together:

| Time | Event ID |
|---|---|
| 8:01:34 PM | 4625 |
| 8:01:36 PM | 4625 |
| 8:01:40 PM | 4625 |
| 8:01:42 PM | 4625 |

![Failed Logons](screenshots/03-failed-logons.png)

### Event Details

The inspected event contained the following information:

| Field | Finding |
|---|---|
| Target Account | LabTest |
| Event ID | 4625 |
| Logon Type | 2 — Interactive |
| Failure Reason | Unknown user name or bad password |
| Status | `0xC000006D` |
| Sub Status | `0xC000006A` — Incorrect password |
| Source Network Address | `127.0.0.1` |
| Caller Process | `svchost.exe` |

![Failed Logon Details](screenshots/04-failed-logon-details.png)

The close timing of the failures could indicate repeated password guessing. However, the events alone do not establish that different passwords were attempted or confirm an automated attack.

The loopback address indicates a local authentication context rather than an identified external source.

## 4. Successful Authentication Correlation

Filtered the Security log for Event ID **4624 — An account was successfully logged on**.

A successful event at 8:01:47 PM was inspected.

The event belonged to the account `Beto`, not `LabTest`.

| Field | Finding |
|---|---|
| Event ID | 4624 |
| Account | Beto |
| Logon Type | 2 — Interactive |
| Time | 8:01:47 PM |
| Source Address | `127.0.0.1` |

![Successful Logons](screenshots/02-successful-logons.png)

![Successful Logon Details](screenshots/05-successful-logon-details.png)

A search of the reviewed successful logon records did not identify a successful authentication for `LabTest`.

Therefore, the successful `Beto` login should not be interpreted as evidence that the failed `LabTest` attempts resulted in access.

## 5. Investigation Findings

- Four closely spaced failed authentication events were identified.
- The events targeted the `LabTest` account.
- The inspected failure contained an incorrect-password status code.
- The source network address was the local loopback address.
- A nearby successful login belonged to a different account.
- No successful `LabTest` login was found in the records reviewed.
- No confirmed account compromise was established.

## 6. Severity and Recommended Response

**Assessment:** Suspicious repeated failed authentication activity.

**Compromise status:** Not confirmed.

Recommended Tier 1 actions:

1. Document the affected account, timestamps, event IDs, and authentication details.
2. Continue monitoring for additional failed authentication attempts.
3. Review related events and account activity for additional indicators.
4. Follow organizational escalation procedures if activity meets escalation criteria.
5. Consider legitimate explanations, including repeated user error or outdated credentials.

## 7. Learning Outcomes

This investigation provided hands-on practice with:

- Windows Event ID 4625 analysis.
- Windows Event ID 4624 analysis.
- Authentication failure status codes.
- Logon Type interpretation.
- Authentication event correlation.
- Identifying suspicious login patterns.
- Evidence-based incident triage.
- Tier 1 SOC documentation and escalation decisions.

## 8. Final Conclusion

The investigation identified repeated failed local authentication attempts against the `LabTest` account. Although the timing of the failures could be consistent with password guessing, the available evidence does not confirm an automated brute-force attack or account compromise.

A successful login observed shortly afterward belonged to a different account. No successful `LabTest` authentication was found in the records reviewed.

The appropriate response is to document the findings, continue monitoring, and escalate according to organizational procedures if additional evidence or severity criteria warrant it.
