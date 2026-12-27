# Splunk Windows Security Monitoring & Failed Login Detection

## Project Overview

This project demonstrates a Security Operations Center (SOC) investigation using Splunk Enterprise and synthetic Windows Security Event Logs.

The investigation focuses on identifying repeated failed network authentication attempts, analyzing Windows Security Event ID 4625, and searching for successful authentication events using Event ID 4624.

## Objectives

- Ingest and inspect Windows Security Event Logs.
- Identify repeated failed authentication attempts.
- Develop SPL searches for authentication monitoring.
- Investigate potential password-guessing activity.
- Correlate failed and successful authentication events.
- Document findings in a SOC-style incident report.

## Tools & Technologies

- Splunk Enterprise
- Search Processing Language (SPL)
- Windows Security Event Logs
- Windows Event ID 4625
- Windows Event ID 4624
- Visual Studio Code
- GitHub

## Investigation Scenario

Five failed network authentication attempts were identified against the account `jsmith` on workstation `WS-104`.

**Observed indicators:**

| Indicator | Value |
|---|---|
| Target Account | jsmith |
| Target Workstation | WS-104 |
| Source IP | 203.0.113.25 |
| Failed Attempts | 5 |
| Event ID | 4625 |
| Logon Type | 3 |
| Failure SubStatus | 0xC000006A |

All five attempts originated from the same source IP address.

A subsequent investigation searched for successful authentication events (Event ID 4624). No matching successful login events were identified in the available dataset.

## Detection & Investigation

### 1. Failed Login Detection

Used SPL to identify accounts with five or more failed authentication attempts.

### 2. Authentication Correlation

Investigated Event IDs 4624 and 4625 for the affected account and workstation.

### 3. Successful Login Investigation

Searched for successful authentication events associated with the affected account.

## Key Findings

- Five failed authentication attempts were identified.
- All attempts targeted the same account and workstation.
- All attempts originated from the same source IP.
- The failure SubStatus indicated an incorrect password.
- No matching successful authentication events were found in the available dataset.

## Incident Assessment

The activity is consistent with repeated failed authentication attempts and warrants further investigation.

The available evidence does not confirm malicious intent or successful account compromise.

The IP address `203.0.113.25` belongs to the TEST-NET-3 documentation range and represents synthetic lab data.

See `incident-reports/INC-001_Multiple_Failed_Logins.md` for the full investigation report.

## Repository Structure

```text
Splunk-Windows-Security-Monitoring/
├── evidence/
├── queries/
│   ├── 01_failed_login_detection.spl
│   ├── 02_authentication_correlation.spl
│   └── 03_successful_login_investigation.spl
├── incident-reports/
│   └── INC-001_Multiple_Failed_Logins.md
└── README.md
```

## Evidence

Screenshots documenting the Splunk investigation are stored in the `evidence/` directory.

## Disclaimer

This project uses synthetic security event data for educational and portfolio purposes. No real organizational systems or user accounts were investigated.

## Skills Demonstrated

- Security event analysis
- Splunk log investigation
- SPL query development
- Windows authentication monitoring
- Failed login detection
- Authentication event correlation
- Incident documentation
- SOC investigation methodology