# Incident Report INC-001
## Multiple Failed Windows Network Logon Attempts

**Date:** December 26, 2026  
**Platform:** Splunk Enterprise  
**Data Source:** Windows Security Event Logs  
**Affected Host:** WS-104  
**Affected Account:** jsmith  
**Classification:** Suspicious Authentication Activity  
**Severity:** Medium (Provisional)

### 1. Executive Summary

Splunk identified five failed network authentication attempts against the account `jsmith` on workstation `WS-104`.

All five attempts originated from `203.0.113.25`. Windows Security Event ID 4625 recorded each failure, with SubStatus `0xC000006A`, indicating an incorrect password.

A subsequent search for successful authentication events (Event ID 4624) returned no matching events for the account in the available dataset.

No successful account compromise was established.

### 2. Technical Findings

| Field | Finding |
|---|---|
| Failed Event ID | 4625 |
| Failed attempts | 5 |
| Successful Event ID | 4624 |
| Successful events found | 0 |
| Account | jsmith |
| Computer | WS-104 |
| Source IP | 203.0.113.25 |
| Logon Type | 3 |
| Status | 0xC000006D |
| SubStatus | 0xC000006A |

### 3. Authentication Timeline

| Local Time | Result |
|---|---|
| 02:00 AM | Failed authentication |
| 02:01 AM | Failed authentication |
| 02:02 AM | Failed authentication |
| 02:04 AM | Failed authentication |
| 02:06 AM | Failed authentication |

### 4. Investigation Performed

1. Identified Windows Security Event ID 4625.
2. Filtered authentication failures by username and workstation.
3. Identified five failures from a consistent source IP.
4. Correlated Event IDs 4624 and 4625 for the affected account and workstation.
5. Searched for successful Event ID 4624 events associated with the account.

### 5. Assessment

The activity is consistent with repeated password failures and warrants further investigation.

The evidence does not independently establish malicious intent or a successful compromise.

The source IP `203.0.113.25` belongs to the TEST-NET-3 documentation range and represents synthetic lab data.

### 6. Recommended Actions

- Review account authentication history.
- Investigate other accounts associated with the source IP.
- Review additional Windows Security events.
- Verify whether the attempts were legitimate.
- Escalate if additional indicators of compromise are identified.

### 7. Final Conclusion

Five failed network authentication attempts were detected against one Windows workstation account.

No matching successful authentication events were identified in the available dataset.

The incident is classified as suspicious authentication activity, with no confirmed compromise.

**Investigation Status:** Initial investigation completed; further monitoring recommended.

**Analyst:** Christian Gabriel Soto Ramirez  
**Tools:** Splunk Enterprise, SPL, Windows Security Event Logs