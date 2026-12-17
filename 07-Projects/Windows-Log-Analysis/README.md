# Windows Authentication Investigation

![Windows Security](https://img.shields.io/badge/Platform-Windows%2011-blue)
![Event ID](https://img.shields.io/badge/Event%20ID-4624%20%7C%204625-orange)
![Status](https://img.shields.io/badge/Project-Completed-success)

## 1. Project Overview

This project demonstrates a hands-on Windows security log investigation performed in a controlled home lab environment.

The objective was to configure Windows security auditing, generate authentication activity, examine failed and successful logon events, and interpret the event details from a SOC Analyst perspective.

The investigation focuses on identifying failed authentication attempts and understanding how Windows records authentication activity.

## 2. Lab Environment

| Component | Description |
|---|---|
| Operating System | Windows 11 |
| Shell | Windows PowerShell 5.1 |
| Account Used | LabTest |
| Log Analysis Tool | Windows Event Viewer |
| Endpoint Monitoring | Microsoft Sysmon |
| Log Source | Windows Security Logs |

## 3. Tools and Commands Used

**Windows PowerShell**

Used to configure auditing, create a test account, and install Sysmon.

Commands used:

```powershell
auditpol /set /subcategory:"Logon" /failure:enable

net user LabTest * /add

Get-Service sysmon*

sysmon -i
```

**Windows Event Viewer**

Used to examine Windows Security events and investigate authentication activity.

**Microsoft Sysmon**

Installed to provide additional endpoint telemetry for future investigations.

## 4. Investigation: Failed Authentication

### Event ID 4625 — An account failed to log on

A failed authentication event was identified in Windows Security logs.

**Observed findings:**

| Field | Value |
|---|---|
| Event ID | 4625 |
| Account Name | LabTest |
| Logon Type | 2 |
| Failure Reason | Unknown user name or bad password |
| Status | 0xC000006D |
| SubStatus | 0xC000006A |
| Event Classification | Audit Failure |

### Technical Analysis

Event ID 4625 indicates an unsuccessful authentication attempt.

The SubStatus value `0xC000006A` indicates that the password supplied was incorrect.

Logon Type 2 indicates an interactive logon attempt, typically involving a local interactive session.

The event was generated intentionally as part of a controlled laboratory exercise.

### SOC Analyst Interpretation

A single failed authentication attempt does not automatically indicate malicious activity.

In a production environment, an analyst should investigate repeated failures, affected accounts, timestamps, authentication patterns, and other related security events.

## 5. Investigation: Successful Authentication

### Event ID 4624 — An account was successfully logged on

A successful authentication event involving the LabTest account was also identified.

**Observed findings:**

| Field | Value |
|---|---|
| Event ID | 4624 |
| Account Name | LabTest |
| Account Domain | Local computer domain |
| Logon ID | 0x945116 |
| Event Classification | Audit Success |
| Timestamp | December 15, 2026 — 8:13:20 PM |

### Technical Analysis

Event ID 4624 indicates that Windows successfully recorded an authentication event.

This event demonstrates how Windows Security auditing records successful authentication activity.

Successful logons should be reviewed alongside failed logons to identify potentially suspicious authentication patterns.

## 6. Authentication Timeline

The following events were identified during the investigation:

| Time | Event ID | Activity |
|---|---|---|
| 8:13:20 PM | 4624 | Successful LabTest authentication |
| 8:23:05 PM | 4625 | Failed LabTest authentication |

**Important observation:**

The successful authentication occurred approximately 10 minutes before the failed authentication.

The events involved the same account, but their timestamps show that the failed attempt did not precede the identified successful authentication.

The failed attempt was intentionally generated during this laboratory exercise.

The events should not be interpreted as evidence of an account compromise.

## 7. Severity Assessment

**Assessment: Informational / Low**

The observed failed authentication was generated intentionally during a controlled lab exercise.

There is no evidence from these events alone that the account was compromised.

In a production SOC environment, repeated authentication failures, unusual account activity, and suspicious successful logons would require additional investigation.

## 8. Recommended Tier 1 SOC Response

If similar activity appeared in a production environment, a Tier 1 SOC Analyst should:

1. Identify the affected user account.
2. Review the number and frequency of failed authentication attempts.
3. Examine timestamps and logon types.
4. Identify the source workstation or IP address when available.
5. Correlate failed authentication events (4625) with successful logons (4624).
6. Determine whether the activity matches expected user behavior.
7. Document findings and escalate suspicious activity according to incident response procedures.

## 9. Evidence and Screenshots

### Sysmon Installation

![Sysmon Installation](./screenshots/01-sysmon-installation.png)

### Failed Authentication Events — Event ID 4625

![Failed Authentication Events](./screenshots/02-failed-login-events.png)

### Failed Authentication Details

![Event 4625 Failure](./screenshots/03-event-4625-failure.png)

### Authentication Failure SubStatus

![Event 4625 SubStatus](./screenshots/04-event-4625-substatus.png)

### Successful Authentication — Event ID 4624

![Event 4624 Success](./screenshots/05-event-4624-success.png)

## 10. Skills Demonstrated

- Windows Security Log Analysis
- Event ID Identification and Interpretation
- Authentication Failure Investigation
- Windows Audit Policy Configuration
- PowerShell Fundamentals
- Sysmon Installation and Verification
- Authentication Event Correlation
- SOC Investigation Documentation
- Basic Incident Triage

## 11. Key Takeaways

This exercise provided practical experience investigating Windows authentication events.

I learned how to identify failed and successful authentication events, interpret Windows status and substatus codes, examine logon types, and document findings from a SOC Analyst perspective.

This project represents part of my ongoing development toward becoming a Tier 1 Security Operations Center Analyst.

---

**Author:** B3to1214  
**Portfolio:** SOC Analyst Portfolio  
**Project:** Windows Authentication Investigation
