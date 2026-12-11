# Security Incident Investigation Report

## 1. Incident Overview

| Field | Details |
|---|---|
| Case ID | INC-YYYY-XXX |
| Incident Title | [Short descriptive title] |
| Date | [YYYY-MM-DD] |
| Analyst | [Analyst name] |
| Severity | [Informational / Low / Medium / High / Critical] |
| Status | [Open / In Progress / Closed] |
| Detection Source | [Wazuh / Suricata / Manual Analysis] |
| Related Endpoint | [Hostname] |

### 1.1 Executive Summary

Provide a brief summary of the detected activity, its potential security implications, and the investigation outcome.

### 1.2 Investigation Objective

Describe what the investigation aims to determine.

Examples:
- Determine whether an authentication event represents suspicious activity.
- Identify whether a process execution is potentially malicious.
- Investigate unexpected network connections.
- Determine whether an endpoint has been compromised.

## 2. Detection and Initial Triage

### 2.1 Alert Information

| Field | Details |
|---|---|
| Alert Timestamp | [Timestamp and timezone] |
| Alert Description | [Description] |
| Wazuh Rule ID | [Rule ID] |
| Alert Level | [Alert level] |
| Agent ID | [Agent ID] |
| Agent Name | [Hostname] |
| Source IP | [IP address, if applicable] |
| Destination IP | [IP address, if applicable] |

### 2.2 Initial Assessment

Describe the alert and explain why it requires investigation.

Consider:
- What triggered the alert?
- Which endpoint generated the event?
- Is the activity expected or unusual?
- Does the alert contain indicators of suspicious behavior?
- Are there related alerts or events?

### 2.3 Initial Severity Assessment

Document the initial severity assessment and its justification.

## 3. Investigation and Analysis

### 3.1 Evidence Collection

Document the relevant logs, events, and other evidence collected during the investigation.

| Evidence ID | Source | Description | Timestamp |
|---|---|---|---|
| E-01 | [Wazuh Alert] | [Description] | [Timestamp] |
| E-02 | [Endpoint Log] | [Description] | [Timestamp] |
| E-03 | [Network Log] | [Description] | [Timestamp] |

### 3.2 Analysis

Describe the investigation process and findings.

Include relevant information such as:
- Authentication activity.
- Process execution.
- File modifications.
- Network connections.
- User account activity.
- Related security events.

### 3.3 Timeline of Events

Construct a chronological timeline of relevant events.

| Timestamp | Event | Source | Observation |
|---|---|---|---|
| [Timestamp] | [Event] | [Source] | [Observation] |

### 3.4 Indicators of Compromise (IoCs)

Record any identified indicators associated with suspicious activity.

| Indicator Type | Value | Context |
|---|---|---|
| IP Address | [IP address] | [Description] |
| File Hash | [Hash] | [Description] |
| Domain | [Domain] | [Description] |
| Filename | [Filename] | [Description] |

If no indicators are identified, state that explicitly.

## 4. Findings and Assessment

### 4.1 Investigation Findings

Summarize the relevant findings based on the collected evidence.

### 4.2 Classification

Select the most appropriate classification:

- [ ] True Positive
- [ ] False Positive
- [ ] Benign Positive
- [ ] Inconclusive

### 4.3 Impact Assessment

Describe the potential or confirmed impact on the affected endpoint and the homelab environment.

Consider:
- Endpoint compromise.
- Unauthorized access.
- Data exposure.
- Service disruption.
- Lateral movement.
- Persistence mechanisms.

Distinguish confirmed impact from potential impact.

## 5. Response and Recommendations

### 5.1 Actions Taken

Document actions performed during the investigation.

| Action | Description | Status |
|---|---|---|
| [Action] | [Description] | [Completed / Pending / Not Required] |

### 5.2 Recommended Actions

Describe any additional actions recommended to address the detected activity.

Examples:
- Block suspicious network connections.
- Disable or investigate compromised accounts.
- Isolate affected endpoints.
- Remove unauthorized files or processes.
- Review related security events.
- Adjust detection rules if necessary.

### 5.3 Detection Improvements

Identify opportunities to improve monitoring and detection.

Examples:
- Create custom Wazuh detection rules.
- Improve endpoint log collection.
- Add additional monitoring policies.
- Integrate network-based detection using Suricata.

## 6. Conclusion

Summarize the investigation outcome, classification, and any remaining concerns.

State whether the detected activity was confirmed malicious, benign, or inconclusive.

## 7. References and Supporting Evidence

List the sources and supporting materials used during the investigation.

- [Wazuh Alert Reference]
- [Relevant Log Files]
- [Screenshots]
- [External Documentation]
- [Related Investigation]

## 8. Appendix

Include additional technical details that support the investigation.

Examples:
- Relevant Wazuh JSON alert records.
- Command outputs.
- Log excerpts.
- Detection rule definitions.
- Additional screenshots.