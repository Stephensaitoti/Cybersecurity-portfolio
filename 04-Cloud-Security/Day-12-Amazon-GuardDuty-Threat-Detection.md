# Day 12 – Amazon GuardDuty and AWS Threat Detection

## Organisation
Triple S Technologies

## Analyst Role
Junior SOC Analyst

## Investigation Type
Simulated AWS GuardDuty Finding Investigation

## 1. Learning Objectives

- Explain the purpose of Amazon GuardDuty.
- Understand how GuardDuty analyses supported AWS data sources.
- Identify common GuardDuty finding categories.
- Interpret GuardDuty severity levels.
- Investigate suspicious EC2 network activity.
- Correlate GuardDuty findings with CloudTrail events.
- Recommend appropriate investigation and response actions.

## 2. Introduction to Amazon GuardDuty

Amazon GuardDuty is an AWS managed threat detection service that analyses supported AWS data sources to identify potentially malicious activity and suspicious behaviour.

It can identify indicators associated with:
- Unusual API activity.
- Potentially compromised credentials.
- Suspicious network communication.
- Cryptocurrency mining activity.
- Other threats covered by supported GuardDuty protection features.

GuardDuty generates findings that security analysts investigate. A finding is an indication of potentially suspicious activity, not automatic proof of a successful security breach.

## 3. How Amazon GuardDuty Works

The general detection and investigation workflow is:

1. Analyse supported AWS data sources.
2. Apply threat intelligence and machine-learning-based detection.
3. Identify potentially suspicious activity.
4. Generate a security finding.
5. Allow SOC analysts to investigate and correlate evidence.
6. Recommend or initiate an appropriate response.

## 4. GuardDuty Data Sources and Protection Features

Relevant sources and capabilities include:

- CloudTrail management events: help identify suspicious AWS API and account activity.
- VPC-related network telemetry: supports detection of unusual network behaviour.
- DNS activity: helps identify potentially suspicious DNS communication.
- S3 Protection: provides detection coverage for supported S3 data events.
- EKS Protection: supports detection involving Kubernetes audit activity.
- Runtime Monitoring: provides visibility into supported runtime activity.

Some capabilities require enabling additional protection plans and may incur charges. This exercise does not deploy AWS resources or enable paid services.

## 5. Understanding GuardDuty Findings

Important finding fields include:

- Finding ID
- Finding type
- Severity
- AWS account
- Affected resource
- First seen and last seen timestamps
- Description
- Additional resource and evidence details

GuardDuty severity ranges:

| Severity | Score |
|---|---|
| Low | 1.0–3.9 |
| Medium | 4.0–6.9 |
| High | 7.0–10.0 |

A High finding requires prompt investigation, but the organisation's incident severity must also consider evidence, impact and business context.

## 6. Common GuardDuty Threat Categories

Examples include:

- Unauthorized access and potentially compromised credentials.
- Suspicious network activity.
- Cryptocurrency mining-related activity.
- Suspicious S3 access, where applicable protection is enabled.
- Malware and runtime threats on supported workloads.

## 7. Practical GuardDuty Finding Investigation

### Simulated Finding Details

| Field | Value |
|---|---|
| Finding Type | CryptoCurrency:EC2/BitcoinTool.B |
| Severity | High – 8.5 |
| Resource Type | EC2 instance |
| Resource ID | i-0abc123def456789 |
| Private IP | 10.0.2.25 |
| Destination IP | 198.51.100.88 |
| Destination Port | 4444 |
| Status | New |
| Description | Potential cryptocurrency-mining-related network activity |

### Supporting Simulated CloudTrail Records

**Event 1 – StartInstances**

- Time: 09:05:10 UTC
- User: ec2-operator
- Instance: i-0abc123def456789
- Source IP: 203.0.113.25

**Event 2 – AuthorizeSecurityGroupIngress**

- Time: 09:08:42 UTC
- User: ec2-operator
- Security Group: sg-0123456789abcdef0
- Protocol: TCP
- Port: 4444
- CIDR: 0.0.0.0/0

**Event 3 – DescribeInstances**

- Time: 09:12:05 UTC
- User: ec2-operator
- Instance: i-0abc123def456789
- Source IP: 203.0.113.25

### Investigation Steps

1. Identify the affected EC2 instance and its owner.
2. Review the GuardDuty finding type and severity.
3. Examine the destination IP and port.
4. Review CloudTrail records for related API activity.
5. Determine whether the security-group modification was authorised.
6. Inspect running processes and network connections on the EC2 instance.
7. Establish whether the activity is legitimate or potentially malicious.
8. Document findings and escalate according to incident-response procedures.

## 8. Investigation Findings

The investigation identified the following:

- A simulated High-severity GuardDuty finding with a score of 8.5.
- The potentially affected resource was EC2 instance i-0abc123def456789.
- The finding described potential cryptocurrency-mining-related network activity.
- The destination port was 4444.
- A simulated CloudTrail record showed a security-group ingress rule allowing TCP port 4444 from 0.0.0.0/0.
- The security-group modification was performed by the identity ec2-operator.
- The available records do not establish whether this activity was authorised.
- The ingress rule and the GuardDuty network activity require separate directional analysis; their matching port number does not establish causation.

### Evidence Limitations

All records in this exercise are synthetic training data.

The IP address 198.51.100.88 belongs to a documentation-only address range. The address 203.0.113.25 is also reserved for documentation.

The supplied records do not prove:
- That cryptocurrency-mining software was installed.
- That a successful malicious connection occurred.
- That ec2-operator credentials were compromised.
- That the security-group change caused the GuardDuty finding.
- That any data was accessed or exfiltrated.

Further evidence would be required to confirm these possibilities.

## 9. Risk Assessment and Recommendations

### Preliminary Risk Assessment

| Risk | Assessment |
|---|---|
| GuardDuty severity | High |
| Potential business impact | High, if malicious activity is confirmed |
| Security-group exposure | High concern |
| Credential compromise | Unconfirmed |
| Confirmed security breach | Not established |

### Recommended Actions

1. Verify whether the security-group modification was approved.
2. Review the IAM identity, permissions, MFA status and CloudTrail session details associated with ec2-operator.
3. Inspect the EC2 instance for unfamiliar processes and suspicious network connections.
4. Review inbound and outbound security-group rules separately.
5. Restrict unnecessary exposure of TCP port 4444 through an authorised change.
6. If malicious activity is confirmed or ongoing, follow the organisation's incident-response and containment procedures.
7. Preserve relevant logs and evidence before destructive remediation.
8. Continue monitoring the instance and review related GuardDuty findings.
### Additional Investigation and Evidence Collection

The next investigation phase should include:

1. Review CloudTrail identity details, including the IAM principal, session context, MFA status, source IP and event outcome.
2. Verify whether the security-group modification was approved through the organisation's change-management process.
3. Inspect the EC2 instance for unfamiliar processes, startup services and suspicious network connections.
4. Compare inbound and outbound network activity with the GuardDuty finding.
5. Preserve relevant CloudTrail records, GuardDuty findings and available system evidence.
6. Escalate confirmed or ongoing suspicious activity to the SOC incident-response team.

### Investigation Conclusion

The simulated evidence indicates a potentially serious AWS security concern involving a High-severity GuardDuty finding and an overly permissive inbound security-group rule for TCP port 4444.

The activity requires prompt investigation and verification. However, the available synthetic records do not establish a confirmed compromise, malicious process execution, successful malicious connection or data breach.

The recommended next step is to validate the IAM activity, inspect the EC2 instance, verify the security-group change and apply authorised containment measures if malicious activity is confirmed.

## 10. Lessons Learned

- GuardDuty helps identify suspicious activity in AWS environments.
- A finding requires investigation and evidence correlation.
- High severity findings deserve prompt attention.
- Security-group rules should follow least-privilege principles.
- Inbound and outbound traffic must be analysed separately.
- CloudTrail helps analysts investigate changes to AWS resources and permissions.
- An alert does not automatically prove a compromise.

## 11. Analyst Reflection

This practical exercise improved my understanding of Amazon GuardDuty and AWS threat detection.

I investigated a simulated cryptocurrency-mining-related finding, identified the affected EC2 instance, reviewed supporting CloudTrail events and recognised a potentially risky security-group modification.

I also learned the importance of distinguishing between suspicious indicators and confirmed incidents, correlating evidence carefully, and preserving evidence before recommending containment.

This exercise strengthened my foundational SOC investigation, cloud security monitoring and incident-response documentation skills.

---

**Portfolio Project:** AWS Cybersecurity Portfolio  
**Day:** 12 of 30  
**Status:** Practical investigation completed – documentation pending publication  
**Environment:** Synthetic training scenario; no paid AWS resources deployed.