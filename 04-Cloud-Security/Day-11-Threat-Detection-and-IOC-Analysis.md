# Day 11 – Threat Detection and IOC Analysis

## Organisation
Triple S Technologies

## Analyst Role
Junior SOC Analyst

## 1. Learning Objectives


By completing this exercise, I aimed to:

1. Understand the fundamentals of threat detection in cybersecurity environments.
2. Explain Indicators of Compromise (IoCs) and their importance in security investigations.
3. Identify common IoCs, including suspicious IP addresses, domains, file hashes, processes and unusual network traffic.
4. Understand the importance of validating indicators using reliable threat intelligence sources.
5. Use Linux command-line tools such as `grep`, `sort`, `uniq` and `wc` to analyse synthetic security logs.
6. Identify suspicious network communication patterns and investigate unidentified processes.
7. Assess potential security risks, document investigation findings and recommend appropriate security controls.

**Expected outcome:** Develop practical foundational skills in threat detection and IOC analysis relevant to a Junior SOC Analyst role.

## 2. Introduction to Threat Detection


Threat detection is the process of identifying suspicious activities, malicious behaviour and potential security threats within an organisation's IT environment.

Security Operations Centre (SOC) analysts monitor security logs, network traffic, endpoints and cloud environments to identify possible cyberattacks.

### 2.1 Common Security Threats

- Phishing attacks: Attempts to steal sensitive information through fraudulent emails or messages.
- Brute-force attacks: Repeated attempts to guess user passwords.
- Malware infections: Malicious software designed to damage systems, steal information or gain unauthorised access.
- Network intrusions: Unauthorised attempts to access an organisation's network or systems.
- Insider threats: Security risks caused by individuals with legitimate access who misuse it, intentionally or unintentionally.

### 2.2 Threat Detection Process

1. Collect security logs from relevant systems.
2. Monitor network, endpoint and cloud activities.
3. Identify unusual or suspicious behaviour.
4. Investigate detected security events.
5. Assess the potential risk and impact.
6. Escalate or respond according to organisational security procedures.

### 2.3 Importance of Threat Detection

Effective threat detection helps organisations identify potential attacks early, reduce security risks, protect sensitive information and improve their incident response capabilities.

## 3. Indicators of Compromise (IoCs)


An Indicator of Compromise (IoC) is a piece of digital evidence that may suggest a system, network or user account has been compromised or involved in malicious activity.

SOC analysts use IoCs to investigate suspicious events, identify potential threats and support incident response activities.

### 3.1 Importance of IoCs

- Help identify potentially malicious activities.
- Support security alert investigations.
- Assist in identifying compromised systems.
- Help correlate security events across multiple systems.
- Support threat intelligence and incident response.

### 3.2 IoC Investigation Principles

An IoC should not automatically be treated as proof of compromise.

SOC analysts should validate indicators using reliable threat intelligence sources, investigate surrounding activity and correlate additional evidence before making conclusions.

## 4. Common Types of IoCs


### 4.1 Suspicious IP Addresses

IP addresses associated with potentially malicious network activity, such as suspicious login attempts or communication with known malicious infrastructure.

### 4.2 Suspicious Domains

Domain names associated with phishing websites, malware distribution or command-and-control infrastructure.

### 4.3 File Hashes

Cryptographic fingerprints generated from files using algorithms such as SHA-256. Analysts can compare hashes against trusted threat intelligence databases to identify known malicious files.

### 4.4 Suspicious File Paths

Unexpected executable files stored in unusual directories may require investigation.

Example: `/tmp/suspicious.bin`

### 4.5 Suspicious Processes

Unexpected or unauthorised processes running on endpoints may indicate malicious execution.

### 4.6 Unusual Network Traffic

Unexpected outbound connections, unusual communication patterns or repeated connections to unfamiliar external systems may indicate suspicious activity.

### 4.7 False Positive Considerations

Not every unusual indicator represents malicious activity. Analysts must validate indicators, examine surrounding events and correlate additional evidence before confirming a security incident.

All indicators used in this training exercise are illustrative and must not be treated as verified malicious infrastructure.

## 5. Threat Detection Methodology


SOC analysts follow a structured investigation process to identify, validate and respond to potential security threats.

### 5.1 Evidence Collection

Collect relevant security logs from authentication systems, firewalls, endpoints and cloud environments.

### 5.2 Indicator Extraction

Identify potential Indicators of Compromise, including suspicious IP addresses, domains, file hashes and processes.

### 5.3 Indicator Validation

Compare extracted indicators against reliable threat intelligence sources to determine whether they have previously been associated with malicious activity.

### 5.4 Event Correlation

Correlate related security events across multiple systems to establish timelines and identify potentially connected activities.

### 5.5 Risk Assessment

Evaluate the likelihood of malicious activity, potential business impact and affected systems.

### 5.6 Documentation and Escalation

Document investigation evidence, findings and recommendations. Escalate confirmed or potentially serious incidents according to organisational incident response procedures.

### 5.7 Investigation Principles

- Preserve original evidence.
- Use reliable threat intelligence sources.
- Avoid making conclusions based on a single indicator.
- Distinguish suspicious activity from confirmed compromise.
- Follow organisational security policies.
- Maintain clear investigation records.

## 6. Practical Threat Detection

### Practical Investigation

**Objective:** Analyse synthetic network security logs to identify suspicious processes, unusual network communication and potential indicators of compromise.

**Evidence file:** `day11-threat-detection-events.log`

**Commands executed and results:**

1. Counted log records using `grep -c '2026-12-02'`: 8 events.
2. Identified source IP addresses: `10.0.2.25`.
3. Identified destination IP addresses:
   - `198.51.100.88`
   - `203.0.113.45`
   - `203.0.113.60`
4. Analysed destination ports:
   - Port 80: 1 event
   - Port 443: 2 events
   - Port 4444: 5 events
5. Investigated `unknown.exe`: 5 events involving the same destination and port.
6. Counted firewall actions:
   - ALLOW: 6
   - BLOCK: 2
7. Verified port 4444 frequency: 5 events.

**Key observation:** The unidentified process `unknown.exe` repeatedly communicated with destination `198.51.100.88` through port 4444. Three events were marked ALLOW and two BLOCK.

**Evidence limitations:** The log is synthetic. The external-looking IP addresses belong to reserved documentation ranges. The process name and port number alone do not establish malware or compromise. Firewall actions do not confirm successful application-level connections.

## 7. Investigation Findings


The analysis of eight synthetic network security events identified repeated communication involving an unidentified process named `unknown.exe`.

The following findings were established:

1. **Internal source:** All eight events originated from internal host `10.0.2.25`.
2. **Repeated communication:** Five events involved destination `198.51.100.88` over destination port `4444`.
3. **Unidentified process:** All five port 4444 events were associated with `unknown.exe`.
4. **Firewall activity:** Three events were marked ALLOW, while two were marked BLOCK.
5. **Other network activity:** The remaining events involved ports 80 and 443 and were associated with `chrome.exe`.

**Potential security concern:**

Repeated network activity from an unidentified process using port 4444 may indicate unauthorised software or suspicious remote communication. Further investigation is required before classifying the process as malicious.

**Evidence limitations:**

The destination IP addresses are reserved documentation addresses, not verified malicious infrastructure. The logs do not provide executable hashes, file paths, digital signatures, process parent information, command-line arguments or confirmed connection outcomes.

**Analyst conclusion:**

The activity is classified as suspicious and requires further investigation. There is insufficient evidence to confirm malware infection or system compromise.

## 8. Risk Assessment and Recommendations

### Risk Assessment

**Overall Risk Rating: Medium – Pending Further Investigation**

**Reasoning:**

The repeated network activity involving `unknown.exe` over port 4444 raises concern because the process is unidentified and generated five network events. Three events were allowed by the firewall.

However, there is no verified evidence of malware, unauthorised remote access or successful compromise. The available logs are synthetic and contain reserved documentation IP addresses.

### Recommended Security Actions

1. **Process investigation:** Identify the executable's full file path, SHA-256 hash, digital signature, parent process and command-line arguments.
2. **Endpoint investigation:** Review endpoint detection logs for unusual process execution, persistence mechanisms and suspicious system changes.
3. **Network investigation:** Examine DNS records, network flow data and firewall session logs to establish whether connections were successfully established.
4. **Threat intelligence validation:** Check relevant indicators against trusted threat intelligence sources where appropriate.
5. **Containment:** If independent evidence confirms malicious activity, follow organisational incident response procedures and isolate the affected endpoint where authorised.
6. **Access control:** Review the affected host's permissions and restrict unnecessary outbound network traffic.
7. **Documentation:** Preserve relevant logs and record investigation findings for escalation and audit purposes.

### Escalation Decision

Escalate the suspicious process and repeated port 4444 communication to the SOC team leader for further investigation.

Do not declare a confirmed security incident until sufficient supporting evidence is available.

## 9. Lessons Learned


1. Security logs provide valuable evidence for identifying unusual network activity.
2. Repeated communication over an unusual port may require further investigation.
3. An unidentified process should be investigated using its file path, hash, digital signature and execution behaviour.
4. Indicators of compromise must be validated before being classified as malicious.
5. Firewall ALLOW and BLOCK records describe policy decisions and do not independently confirm connection success or failure.
6. Threat detection requires correlating multiple sources of evidence rather than relying on a single indicator.
7. Accurate documentation and appropriate escalation are essential responsibilities of a SOC Analyst.

**Key takeaway:** Effective threat detection combines technical investigation, evidence validation, risk assessment and professional judgement.

## 10. Analyst Reflection


During this practical exercise, I analysed eight synthetic network security events using Linux command-line tools.

I developed practical experience in:

- Extracting source and destination IP addresses.
- Identifying unusual network ports.
- Investigating unidentified processes.
- Counting firewall ALLOW and BLOCK events.
- Recognising suspicious network communication patterns.
- Assessing potential security risks.
- Documenting findings and recommending appropriate security actions.

One important lesson was that suspicious activity does not automatically mean a system has been compromised. A SOC Analyst must validate evidence, investigate context and avoid unsupported conclusions.

**Personal development goal:**

Continue developing skills in SIEM analysis, endpoint monitoring, threat intelligence, incident response and AWS security monitoring to prepare for a professional SOC Analyst role.