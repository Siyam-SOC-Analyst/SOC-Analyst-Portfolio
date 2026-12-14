# Windows Authentication Investigation Using Wazuh SIEM

## 1. Project Overview

This project demonstrates Windows authentication monitoring, failed login detection, alert triage, and event correlation using Wazuh SIEM in a personal SOC home lab.

- **Analyst:** Md Shadman Siyam
- **Case ID:** SOC-001
- **Investigation Date:** December 14, 2026
- **Category:** Security Monitoring and Incident Investigation
- **Learning Reference:** HTB Academy SOC Analyst Path

## 2. Objectives

- Monitor Windows security events.
- Detect failed and successful authentication attempts.
- Investigate security alerts.
- Identify the root cause of authentication failures.
- Correlate failed and successful login events.
- Practice SOC incident classification and reporting.

## 3. Tools and Technologies

- Wazuh SIEM
- Wazuh Windows Agent
- Windows Event Viewer
- Wazuh Threat Hunting
- MITRE ATT&CK Framework

## 4. Lab Architecture

```mermaid
flowchart TD
    A[Windows Endpoint] --> B[Wazuh Agent]
    B --> C[Wazuh Server]
    C --> D[Wazuh Dashboard]
    D --> E[Alert Detection]
    E --> F[SOC Investigation]
    F --> G[Investigation Report]
```

## 5. SIEM Dashboard

The Wazuh dashboard was used to monitor endpoint connectivity and security alerts.

![Wazuh Dashboard](screenshots/01-wazuh-dashboard.png)

## 6. Windows Event Log Analysis

Windows Event Viewer was used to identify authentication failures through Event ID 4625.

![Windows Event Viewer](screenshots/02-windows-event-viewer.png)

## 7. Failed Login Detection

Detection query:

```text
data.win.system.eventID:4625
```

The query returned two failed login alerts.

![Failed Login Detection](screenshots/03-failed-login-detection.png)

## 8. Detailed Alert Investigation

| Field | Observed Value |
|---|---|
| Event ID | 4625 |
| Wazuh Rule ID | 60122 |
| Rule Level | 5 |
| Severity | Low |
| Source IP | 127.0.0.1 |
| Logon Type | 2 |
| Status | 0xC000006D |
| Sub Status | 0xC000006A |
| Caller Process | svchost.exe |
| Decoder | windows_eventchannel |
| Failure Reason | Incorrect password |

The examined event indicated an incorrect password during a local interactive authentication attempt.

![Event Data Analysis](screenshots/04-event-data-analysis.png)

## 9. Wazuh Rule and MITRE ATT&CK Analysis

- **Rule ID:** 60122
- **Description:** Logon Failure - Unknown user or bad password
- **MITRE Technique ID:** T1531
- **Technique:** Account Access Removal
- **Tactic:** Impact

The MITRE mapping was provided by the Wazuh rule. However, the observed evidence does not confirm that account access removal occurred.

![Rule and MITRE Analysis](screenshots/05-rule-and-mitre-analysis.png)

## 10. Raw Event Log Analysis

The original Windows event message was reviewed to understand the authentication failure, account information, source address, and failure codes.

![Raw Event Log](screenshots/06-raw-event-log.png)

## 11. Successful Login Detection

Detection query:

```text
data.win.system.eventID:4624 AND data.win.eventdata.targetUserName:"User"
```

The query returned eight successful authentication alerts.

- **Event ID:** 4624
- **Rule ID:** 60118
- **Rule Level:** 3
- **Description:** Windows Workstation Logon Success

![Successful Login Detection](screenshots/07-successful-login.png)

## 12. Event Correlation

Correlation query:

```text
(data.win.system.eventID:4624 OR data.win.system.eventID:4625) AND data.win.eventdata.targetUserName:"User"
```

| Event Category | Alert Count |
|---|---:|
| Failed Login | 2 |
| Successful Login | 8 |
| Total | 10 |

A successful authentication alert was observed approximately six seconds after the latest failed authentication alert.

![Event Correlation](screenshots/08-event-correlation.png)

## 13. Investigation Timeline

| Time (UTC+6) | Observed Event |
|---|---|
| 23:07:11 | Failed login alert |
| 23:07:21 | Successful login alerts |
| 23:11:15 | Failed login alert |
| 23:11:21 | Successful login alerts |

## 14. Root Cause Analysis

The examined failed authentication event contained sub-status code 0xC000006A, indicating an incorrect password.

The loopback source address (127.0.0.1) and interactive logon type were consistent with a local authentication failure.

## 15. Incident Classification

| Category | Finding |
|---|---|
| Classification | Likely Benign Activity |
| Severity | Low |
| Brute Force Attack | Not confirmed |
| Unauthorized Remote Access | No evidence observed |
| Business Impact | None observed |
| Remediation | No immediate action indicated |
| Case Status | Pending final validation |

## 16. Recommendations

- Monitor repeated authentication failures.
- Correlate failed and successful authentication events.
- Investigate unusual remote login attempts.
- Implement appropriate account lockout policies.
- Verify successful login details before closing suspicious authentication cases.

## 17. Skills Demonstrated

- SIEM Monitoring
- Windows Event Log Analysis
- Threat Hunting
- Alert Triage
- Event Correlation
- Root Cause Analysis
- MITRE ATT&CK Interpretation
- Security Investigation Documentation

## 18. Conclusion

This project demonstrates foundational SOC Analyst skills through practical Windows authentication monitoring and security alert investigation using Wazuh SIEM.

The reviewed evidence is consistent with a local incorrect-password event followed by successful authentication. Further verification is required for definitive case closure.

## Disclaimer

All activities were conducted in an authorized personal cybersecurity lab for educational purposes.
