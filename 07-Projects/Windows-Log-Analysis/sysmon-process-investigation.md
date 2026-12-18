# Sysmon Process Monitoring — Investigation Notes

## 1. Process Correlation

**Concept:** Identifying relationships between parent and child processes.

**Lab observation:**

- Parent process: `powershell.exe`
- Child process: `notepad.exe`
- Event ID: 1

**Analysis:**

Sysmon Event ID 1 records process creation activity. Parent-child relationships help analysts understand which applications launched other processes.

PowerShell launching Notepad is not inherently malicious. Analysts should examine the executable path, command-line arguments, user context, and surrounding activity before making a security determination.

## 2. Encoded PowerShell

**Concept:** Recognizing potentially concealed PowerShell commands.

**Security relevance:**

Attackers may use encoded PowerShell commands to make their activity less immediately readable during an investigation.

Encoded commands are not automatically malicious, but they warrant additional scrutiny when combined with suspicious process relationships.

**Investigation steps:**

- Examine the PowerShell command line.
- Determine whether encoded arguments were used.
- Review the associated user account.
- Correlate related process creation events.
- Examine network and file activity.

## 3. Alert Escalation

**Concept:** Escalating suspicious activity without requiring confirmed compromise.

**Tier 1 responsibilities:**

- Identify suspicious indicators.
- Collect relevant event information.
- Establish the affected user and endpoint.
- Review related security events.
- Document findings.
- Escalate according to organizational procedures.

**Important distinction:**

Suspicious activity does not automatically mean a confirmed security incident.

A Tier 1 analyst should preserve evidence and communicate uncertainty rather than make unsupported conclusions.

## 4. Skills Practiced

- Sysmon Event ID 1 analysis
- Parent-child process correlation
- PowerShell security awareness
- Suspicious command-line identification
- Basic incident triage
- SOC escalation procedures

## 5. Learning Reflection

This exercise helped me understand how process relationships can reveal potentially suspicious activity.

I learned that encoded PowerShell commands and unusual parent-child relationships deserve investigation, but additional evidence is required before classifying activity as malicious.

I also learned that a Tier 1 analyst should know when to escalate suspicious activity to Tier 2.
