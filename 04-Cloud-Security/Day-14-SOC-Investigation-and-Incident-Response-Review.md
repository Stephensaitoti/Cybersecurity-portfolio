# Day 14 – SOC Investigation and Incident Response Review

## Organisation
Triple S Technologies

## Analyst Role
Junior SOC Analyst

## 1. Learning Objectives

By the end of this exercise, I should be able to:

1. Explain the responsibilities of a Security Operations Centre (SOC).
2. Identify the roles of AWS CloudTrail, GuardDuty, Security Hub and CloudWatch.
3. Analyse authentication, firewall and IAM security events.
4. Identify indicators of possible credential compromise and privilege escalation.
5. Correlate multiple security events to establish an incident timeline.
6. Assess security risks and prioritise suspicious activities.
7. Recommend appropriate incident containment, eradication and recovery actions.
8. Prepare a professional SOC incident investigation report.
9. Distinguish suspicious indicators from confirmed security incidents.
10. Demonstrate practical Linux log analysis skills.

## 2. Review of SOC Fundamentals


### 2.1 What Is a Security Operations Centre (SOC)?

A Security Operations Centre (SOC) is a team or function responsible for monitoring, detecting, analysing and responding to cybersecurity threats affecting an organisation's systems, networks and data.

The main objective of a SOC is to reduce security risks by identifying suspicious activities early and coordinating an appropriate response.

### 2.2 Core Responsibilities of a SOC

The main responsibilities include:

1. **Security monitoring:** Monitoring systems, networks and security logs for suspicious activities.
2. **Alert triage:** Reviewing security alerts to determine their validity and priority.
3. **Incident investigation:** Analysing evidence to understand what happened, when it happened and which systems were affected.
4. **Incident response:** Coordinating containment, eradication and recovery activities.
5. **Threat detection:** Identifying indicators of compromise and unusual behaviour.
6. **Reporting:** Documenting investigations, findings, recommendations and lessons learned.

### 2.3 The SOC Alert Investigation Process

A typical SOC investigation follows these steps:

1. Receive a security alert.
2. Validate the alert and check available evidence.
3. Identify the affected user, system, resource and source.
4. Correlate related events and establish a timeline.
5. Assess the likelihood and potential impact of the threat.
6. Prioritise the alert and escalate when necessary.
7. Recommend or coordinate appropriate response actions.
8. Document the investigation and its outcome.

### 2.4 Common SOC Analyst Levels

SOC responsibilities often involve different analyst levels, although structures vary between organisations.

- **Level 1 (L1):** Monitors security alerts, performs initial triage and escalates suspicious incidents.
- **Level 2 (L2):** Conducts deeper investigations, correlates evidence and supports incident response.
- **Level 3 (L3):** Handles complex investigations, threat hunting and advanced detection improvements.

A Junior SOC Analyst commonly begins with alert monitoring
## 3. Review of AWS Security Monitoring Services

### 3.1 AWS CloudTrail

AWS CloudTrail records activity in an AWS account, including actions performed through the AWS Management Console, SDKs, command-line tools and AWS services.

**SOC value:**
- Identifies who performed an AWS action.
- Records the event time and source IP address.
- Shows the API action performed and the affected resource where available.
- Helps analysts investigate suspicious account activity.

**Example:** An unexpected `AttachUserPolicy` event involving `AdministratorAccess` may indicate unauthorised permission changes and should be investigated.

### 3.2 Amazon GuardDuty

Amazon GuardDuty is a threat detection service that analyses supported AWS data sources to identify potentially malicious or suspicious activity.

**SOC value:**
- Detects suspicious behaviour and potential threats.
- Generates findings with severity levels.
- Helps analysts prioritise investigations.

**Example:** A cryptocurrency-mining-related finding involving an EC2 instance may indicate that the instance is being misused.

### 3.3 AWS Security Hub

AWS Security Hub provides a central view of security findings and security posture across supported AWS services and integrations.

**SOC value:**
- Consolidates security findings from supported sources.
- Helps identify security misconfigurations.
- Supports security standards and control checks.
- Helps teams prioritise remediation.

**Example:** A finding about an overly permissive security group can prompt a review of network access controls.

### 3.4 Amazon CloudWatch

Amazon CloudWatch monitors AWS resources and applications using metrics, logs and alarms.

**SOC value:**
- Collects and monitors configured log data.
- Tracks operational and security-relevant metrics.
- Creates alarms when defined thresholds or conditions are met.
- Supports monitoring and investigation workflows.

**Example:** An alarm triggered by an unusual increase in failed authentication attempts can prompt further investigation.

### 3.5 Understanding How the Services Work Together

These services have different responsibilities and can complement one another:

1. CloudTrail records AWS account activity.
2. GuardDuty analyses supported data sources and produces threat findings.
3. Security Hub centralises findings and security posture information.
4. CloudWatch monitors configured metrics and logs and can trigger alarms.

Together, they can provide useful evidence and visibility for AWS security monitoring.

**Important distinction:** These services do not automatically guarantee that an AWS environment is secure. Their effectiveness depends on configuration, coverage, monitoring and timely investigation by security personnel.

### 3.6 Analyst Reflection

As a Junior SOC Analyst, I should understand the purpose and limitations of each service. I must correlate available evidence, investigate suspicious findings and avoid treating an alert as proof of a confirmed security incident.

## 4. Security Incident Investigation Methodology

### 4.1 Introduction

Security incident investigation is a structured process used by SOC Analysts to identify, analyse and understand suspicious activities affecting an organisation's information systems.

The investigation involves collecting evidence, correlating security events, identifying affected resources, assessing risks and recommending appropriate response actions.

### 4.2 Establishing the Investigation Scope

Before beginning an investigation, an analyst should establish:

- **Affected identity:** Which user, role or account is involved?
- **Affected resources:** Which servers, applications, databases or cloud resources may be affected?
- **Time period:** When did the suspicious activity begin and end?
- **Source information:** Which IP addresses, devices or locations are associated with the activity?
- **Potential impact:** What information or services may be at risk?

Establishing the scope prevents investigators from overlooking related activity.

### 4.3 Collecting and Preserving Evidence

Relevant evidence may include:

1. AWS CloudTrail events.
2. Authentication and access logs.
3. Amazon GuardDuty findings.
4. AWS Security Hub findings.
5. CloudWatch logs and alarms.
6. Firewall and network traffic logs.
7. IAM users, roles, policies and access key information.

Evidence should be preserved with appropriate timestamps and context. Analysts should follow organisational procedures to maintain evidence integrity and avoid unnecessary changes to affected systems.

### 4.4 Analysing and Correlating Events

Event correlation involves comparing multiple security records to identify relationships and establish a timeline.

For example:

- Multiple failed authentication attempts may indicate password guessing.
- A successful login following repeated failures may require investigation.
- Creating an unexpected access key may indicate possible persistence.
- Attaching an administrative policy may indicate a potentially serious privilege change.
- Unexpected access to sensitive resources may increase the potential impact.

No single indicator should automatically be treated as proof of compromise. Analysts must validate the evidence and consider legitimate explanations.

### 4.5 Assessing Incident Severity

An analyst should evaluate:

- Likelihood that the activity represents a genuine security threat.
- Potential impact on confidentiality, integrity and availability.
- Sensitivity of affected information.
- Privileges associated with the affected account.
- Number of affected systems and users.
- Whether suspicious activity is ongoing.

The organisation's approved incident classification criteria should guide severity and escalation decisions.

### 4.6 Incident Response Actions

Depending on the evidence and organisational procedures, appropriate actions may include:

**Containment**
- Restrict suspicious account access.
- Disable or deactivate compromised access keys.
- Revoke or limit unauthorised permissions.
- Isolate affected resources where appropriate.

**Eradication**
- Remove unauthorised IAM policies or resources.
- Eliminate malicious configurations or persistence mechanisms.
- Address the root cause of the incident.

**Recovery**
- Restore affected services safely.
- Rotate credentials and verify access controls.
- Monitor systems for recurring suspicious activity.

Actions involving production systems should be authorised and coordinated with the responsible security and cloud teams.

### 4.7 Documentation and Escalation

A professional investigation report should include:

- Incident summary.
- Detection time and investigation period.
- Affected identities and resources.
- Relevant evidence and event timeline.
- Investigation findings.
- Risk assessment and severity.
- Containment and remediation recommendations.
- Evidence limitations.
- Final conclusion and lessons learned.

Significant or unresolved incidents should be escalated according to organisational procedures.

### 4.8 Investigation Principles

A reliable security investigation must be evidence-based, properly documented and proportionate to the potential risk.

The analyst must clearly distinguish between:

- **Observed facts:** What the available evidence directly shows.
- **Indicators:** Activities that may suggest suspicious behaviour.
- **Hypotheses:** Possible explanations that require further verification.
- **Confirmed findings:** Conclusions supported by sufficient evidence.

This approach helps prevent inaccurate conclusions and supports effective incident response.

## 5. Integrated Security Incident Scenario

### 5.1 Organisation Background

**Organisation:** Triple S Technologies
**Department:** Security Operations Centre (SOC)
**Analyst Role:** Junior SOC Analyst
**Environment:** AWS Cloud Infrastructure

Triple S Technologies uses AWS cloud services to host business applications, store organisational information and manage employee access.

The organisation relies on security monitoring services and centralised logging to identify suspicious activities and protect its cloud infrastructure.

### 5.2 Incident Background

On 2 December 2026, the SOC team received an alert involving suspicious activity associated with an IAM user named `finance.operator`.

The initial alert indicated repeated failed authentication attempts followed by a successful console login without multi-factor authentication (MFA).

Subsequent monitoring records suggested that the same IAM identity performed additional activities involving access key creation, IAM policy modification and access to S3 resources.

The security team requested a detailed investigation to establish whether the activity was authorised, identify potentially affected resources and recommend appropriate response actions.

### 5.3 Initial Indicators

The initial information available to the SOC Analyst includes:

1. Repeated failed authentication attempts.
2. A successful console login without MFA.
3. Creation of a new IAM access key.
4. Attachment of an administrative IAM policy.
5. Access to S3 resources.
6. A subsequent authentication failure from a different source IP address.

These indicators require investigation and correlation before any final conclusion can be reached.

### 5.4 Investigation Objectives

The Junior SOC Analyst is expected to:

1. Analyse the supplied security event records.
2. Identify suspicious authentication activities.
3. Determine whether potentially unauthorised IAM changes occurred.
4. Establish a chronological incident timeline.
5. Identify affected AWS identities and resources.
6. Assess the potential confidentiality, integrity and availability impact.
7. Recommend containment, eradication and recovery actions.
8. Prepare a professional incident investigation report.

### 5.5 Evidence Limitations

The scenario is a simulated training exercise. All event records and identities are fictional.

The IP addresses used in the practical investigation will be documentation-only addresses reserved for examples and training.

The supplied records represent selected security events rather than a complete AWS audit trail. The investigation must therefore distinguish between observed activity and conclusions requiring additional evidence.

No actual AWS infrastructure or production resources are involved.

## 6. Practical Investigation and Evidence Analysis

### 6.1 Evidence Collection

The investigation used a simulated security event log containing nine records associated with the IAM identity `finance.operator`.

**Evidence file:**

`day14-integrated-incident-events.log`

The records covered authentication attempts, IAM changes, S3 access and security group modifications.

### 6.2 Log Analysis Commands

The following Linux commands were used to examine the evidence:

**Count the event records:**

```bash
wc -l 04-Cloud-Security/day14-integrated-incident-events.log
```

Expected result: 9 records.

**Identify authentication events:**

```bash
grep -E 'AUTH_FAILED|CONSOLE_LOGIN' 04-Cloud-Security/day14-integrated-incident-events.log
```

**Identify IAM changes:**

```bash
grep -E 'CREATE_ACCESS_KEY|ATTACH_USER_POLICY' 04-Cloud-Security/day14-integrated-incident-events.log
```

**Identify S3 activities:**

```bash
grep -E 'LIST_BUCKETS|GET_OBJECT' 04-Cloud-Security/day14-integrated-incident-events.log
```

**Identify network configuration changes:**

```bash
grep 'SECURITY_GROUP_CHANGE' 04-Cloud-Security/day14-integrated-incident-events.log
```

### 6.3 Event Timeline

| Time | Activity | Observation |
|---|---|---|
| 10:00:12 | Failed authentication | First failed attempt |
| 10:01:08 | Failed authentication | Second failed attempt |
| 10:02:02 | Console login | Successful login without MFA |
| 10:03:30 | Access key creation | New IAM access key created |
| 10:04:10 | Policy attachment | AdministratorAccess attached |
| 10:06:25 | ListBuckets | S3 bucket enumeration |
| 10:08:15 | GetObject | Successful request for payroll object |
| 10:09:42 | Security group change | TCP port 22 and CIDR 0.0.0.0/0 recorded |
| 10:12:01 | Failed authentication | Additional failed attempt from another IP |

### 6.4 Authentication Analysis

Two failed authentication attempts were recorded before a successful console login.

The successful login originated from `192.0.2.55` and was recorded with `mfa=false`.

A further failed authentication attempt occurred at 10:12

## 7. Investigation Findings

### 7.1 Summary of Investigation

The investigation analysed nine simulated security events associated with the AWS IAM identity `finance.operator` on 2 December 2026.

The records revealed suspicious authentication activity, access key creation, an administrative policy attachment, access to a sensitive S3 object and a security group modification.

### 7.2 Key Findings

**Finding 1: Suspicious Authentication Activity**

Two failed authentication attempts occurred before a successful console login without MFA from `192.0.2.55`.

**Finding 2: Potential Privilege Escalation**

The IAM identity successfully attached the `AdministratorAccess` policy to itself. This represents a potentially serious privilege change requiring authorisation verification.

**Finding 3: Potential Persistence Risk**

A new IAM access key was successfully created. Further investigation is required to establish its purpose, status and subsequent usage.

**Finding 4: Sensitive S3 Object Access**

A successful `GetObject` request was recorded for `payroll-2026.csv` in the `payroll-archive` bucket. This creates a potential confidentiality concern.

**Finding 5: Insecure Network Configuration**

A security group modification exposed inbound SSH access on TCP port 22 to all IPv4 addresses through `0.0.0.0/0`.

**Finding 6: Additional Authentication Attempt**

A subsequent failed authentication attempt involving the same IAM identity originated from a different documentation-only IP address, `198.51.100.77`.

### 7.3 Overall Investigation Conclusion

The combined evidence indicates a potentially serious AWS cloud security incident requiring immediate investigation and appropriate containment measures.

The preliminary assessment is HIGH due to the combination of suspicious authentication, administrative permission changes, sensitive object access and potentially insecure network configuration.

However, the available simulated records do not independently establish unauthorised access, confirmed account compromise or data exfiltration.

Additional investigation should verify the legitimacy of the IAM changes, access key usage, network connections and any further access to sensitive resources.

## 8. Risk Assessment

### 8.1 Risk Assessment Overview

The investigation identified several security risks associated with the `finance.operator` IAM identity and the AWS cloud environment.

The risks were assessed based on their potential likelihood and impact on organisational confidentiality, integrity and availability.

The following ratings are preliminary and based on the simulated evidence.

### 8.2 Identified Security Risks

| Risk | Likelihood | Impact | Priority |
|---|---|---|---|
| Login without MFA | High | High | High |
| Unauthorised AdministratorAccess attachment | High | Critical | Critical |
| Unauthorised access key creation | High | High | High |
| Sensitive payroll object access | Medium | Critical | High |
| SSH access exposed to all IPv4 addresses | High | High | High |
| Additional authentication attempt from another IP | Medium | Medium | Medium |

### 8.3 Potential Business Impact

**Confidentiality:** Unauthorised access to payroll information could expose sensitive employee and financial data.

**Integrity:** Excessive administrative permissions could allow unauthorised changes to AWS resources, policies and configurations.

**Availability:** Unauthorised network configuration changes or administrative actions could disrupt business applications and cloud services.

### 8.4 Overall Risk Rating

The overall incident receives a preliminary HIGH severity classification.

The combination of suspicious authentication, administrative permission changes, sensitive object access and potentially insecure network configuration creates significant organisational exposure.

The final risk classification should be reviewed against the organisation's approved risk assessment methodology and confirmed evidence.

### 8.5 Recommended Risk Treatment

1. **Mitigate:** Enforce MFA and strengthen authentication controls.
2. **Mitigate:** Apply least-privilege IAM permissions and review administrative access.
3. **Mitigate:** Disable unauthorised access keys and investigate their usage.
4. **Mitigate:** Restrict SSH access to approved networks and trusted IP addresses.
5. **Mitigate:** Review S3 access permissions and enable appropriate data access monitoring.
6. **Monitor:** Investigate subsequent authentication attempts and related AWS API activity.

### 8.6 Risk Assessment Limitations

The ratings are preliminary training assessments rather than confirmed organisational risk measurements.

The organisation should validate the likelihood and impact ratings using its approved risk criteria, business requirements and additional investigation evidence.

## 9. Incident Response Recommendations

### 9.1 Immediate Containment

The SOC team should coordinate immediate containment measures to prevent potential further unauthorised activity.

Recommended actions:

1. Temporarily restrict the `finance.operator` IAM identity while investigating the suspicious activity.
2. Deactivate the newly created access key if it is confirmed to be unauthorised.
3. Review and remove the `AdministratorAccess` policy attachment if it is unauthorised.
4. Review the affected security group and restrict inbound SSH access to approved IP addresses.
5. Preserve relevant CloudTrail and authentication records for further investigation.

### 9.2 Eradication

The security team should identify and eliminate the root cause of the suspicious activity.

Recommended actions:

1. Investigate the possible compromise of the IAM user's credentials.
2. Rotate affected credentials following organisational procedures.
3. Remove unauthorised IAM policies, access keys and security configurations.
4. Review other IAM identities for similar suspicious changes.
5. Investigate whether any additional AWS resources were modified.

### 9.3 Recovery

Following successful containment and eradication, the organisation should safely restore normal operations.

Recommended actions:

1. Restore the IAM user's permissions according to the principle of least privilege.
2. Confirm that only authorised access keys remain active.
3. Restore secure network configurations.
4. Verify that affected AWS services operate correctly.
5. Monitor authentication, IAM and network activity for recurring suspicious behaviour.

### 9.4 Preventive Security Controls

To reduce the likelihood of similar incidents, Triple S Technologies should:

- Enforce multi-factor authentication for privileged identities.
- Apply least-privilege access policies.
- Conduct regular IAM permission reviews.
- Monitor access key creation and usage.
- Enable appropriate CloudTrail logging and monitoring.
- Configure S3 access controls and monitor sensitive object access.
- Restrict administrative network access to approved sources.
- Establish security alert escalation procedures.
- Conduct periodic cloud security assessments.

### 9.5 Incident Escalation

The incident should be escalated to the SOC Team Leader and AWS security administrators for further investigation.

If unauthorised access or exposure of payroll information is confirmed, the organisation should involve its incident response, data protection and legal teams according to applicable policies and obligations.

### 9.6 Expected Security Outcome

Implementing these recommendations should reduce the risk of unauthorised account access, excessive IAM privileges, sensitive data exposure and insecure network configurations.

All containment and remediation actions must be properly authorised, documented and verified.

## 10. Final SOC Incident Report

# SOC INCIDENT INVESTIGATION REPORT

**Organisation:** Triple S Technologies
**Department:** Security Operations Centre
**Prepared by:** Junior SOC Analyst
**Incident Date:** 2 December 2026
**Affected Identity:** finance.operator
**Environment:** AWS Cloud Infrastructure
**Preliminary Severity:** HIGH
**Incident Status:** Under Investigation

### 10.1 Executive Summary

The SOC team investigated nine simulated security events involving the AWS IAM identity `finance.operator`.

The investigation identified suspicious authentication activity, creation of an IAM access key, attachment of the `AdministratorAccess` policy, access to a sensitive S3 object and a security group modification involving SSH port 22.

The combined indicators suggest a potentially serious cloud security incident requiring immediate investigation and appropriate containment measures.

### 10.2 Incident Timeline

| Time | Event |
|---|---|
| 10:00:12 | First failed authentication |
| 10:01:08 | Second failed authentication |
| 10:02:02 | Successful console login without MFA |
| 10:03:30 | IAM access key created |
| 10:04:10 | AdministratorAccess policy attached |
| 10:06:25 | S3 bucket enumeration |
| 10:08:15 | Payroll object access recorded |
| 10:09:42 | Security group modification involving SSH |
| 10:12:01 | Additional failed authentication from another IP |

### 10.3 Key Investigation Findings

1. Authentication activity included two failed attempts followed by a successful login without MFA.
2. A new IAM access key was successfully created.
3. The AdministratorAccess policy was attached to the affected IAM identity.
4. A successful S3 object access request involving payroll information was recorded.
5. A security group modification involving TCP port 22 and `0.0.0.0/0` was recorded.
6. A subsequent failed authentication attempt originated from a different documentation-only IP address.

### 10.4 Risk Assessment

The incident received a preliminary HIGH severity classification because the combined activities could affect:

- **Confidentiality:** Potential exposure of sensitive payroll information.
- **Integrity:** Potential unauthorised modification of AWS resources and permissions.
- **Availability:** Potential disruption through administrative or network configuration changes.

### 10.5 Recommended Response Actions

The SOC team recommends:

1. Verify whether the authentication and IAM changes were authorised.
2. Restrict the affected IAM identity if compromise is suspected, following approved procedures.
3. Investigate and deactivate unauthorised access keys.
4. Review and remove unauthorised administrative permissions.
5. Verify and correct the security group configuration.
6. Investigate S3 object access and any subsequent data movement.
7. Preserve relevant evidence and monitor for additional suspicious activity.

### 10.6 Evidence Limitations

The investigation is based on nine simulated security records rather than a complete AWS audit trail.

The records do not independently establish:

- Confirmed account compromise.
- Unauthorised use of the newly created access key.
- Successful SSH connections.
- Actual data exfiltration.
- Whether the administrative changes were authorised.

Additional evidence and verification are required before making definitive conclusions.

### 10.7 Final Conclusion

The investigation identified multiple indicators of potentially unauthorised AWS activity involving authentication, IAM permissions, S3 object access and network configuration.

The preliminary severity is HIGH, and the incident should be escalated for further investigation and appropriate containment.

The case remains under investigation because the available evidence does not conclusively establish a confirmed security breach.

**Prepared by:** Junior SOC Analyst
**Organisation:** Triple S Technologies

## 11. Knowledge Assessment

### 11.1 Assessment Overview

The knowledge assessment evaluated my understanding of SOC operations, AWS security monitoring, incident investigation, IAM security, evidence correlation and incident response.

The assessment included nine practical investigation questions based on the simulated AWS security incident involving `finance.operator`.

### 11.2 Assessment Results

| Assessment Area | Result |
|---|---|
| Authentication analysis | Correct |
| IAM privilege escalation | Correct |
| Access key investigation | Correct |
| S3 data access analysis | Correct |
| Network security investigation | Correct |
| Incident correlation | Correct |
| Authentication source analysis | Correct |
| Incident severity assessment | Correct |
| Evidence limitations | Correct |

**Final Practical Assessment Score: 9/9 (100%)**

### 11.3 Knowledge and Skills Demonstrated

Through this exercise, I demonstrated the ability to:

1. Analyse authentication events and identify suspicious login patterns.
2. Recognise potentially dangerous IAM permission changes.
3. Explain the security implications of access key creation.
4. Investigate potentially sensitive S3 object access.
5. Identify insecure network configurations.
6. Correlate multiple security events into an incident timeline.
7. Assess incident severity using available evidence.
8. Identify evidence limitations and avoid unsupported conclusions.
9. Recommend appropriate incident response actions.

### 11.4 Assessment Conclusion

The assessment demonstrated a strong understanding of the fundamental SOC investigation process.

I successfully analysed the supplied simulated security events and identified the major security risks.

Further practical experience with real security monitoring platforms and AWS environments will help strengthen these skills.

## 12. Analyst Reflection

### 12.1 What I Learned

During this exercise, I strengthened my understanding of Security Operations Centre responsibilities and AWS security monitoring.

I learned how to analyse authentication records, identify suspicious IAM activities, investigate potential privilege escalation and assess sensitive S3 resource access.

I also gained practical experience correlating multiple security events to establish an incident timeline.

### 12.2 Skills Developed

The exercise strengthened my ability to:

1. Analyse security logs using Linux command-line tools.
2. Identify suspicious authentication patterns.
3. Recognise potential IAM privilege escalation.
4. Investigate access key creation and usage risks.
5. Identify potentially insecure AWS network configurations.
6. Assess confidentiality, integrity and availability risks.
7. Prepare structured SOC incident investigation reports.
8. Recommend appropriate containment and remediation measures.

### 12.3 Areas for Improvement

To improve my cybersecurity skills, I intend to:

- Gain more practical experience with AWS security services.
- Develop stronger SIEM investigation skills.
- Improve my understanding of IAM policies and access controls.
- Practise analysing larger security log datasets.
- Learn more about incident response frameworks.
- Develop Python scripts for automated security log analysis.

### 12.4 Career Relevance

This exercise contributes to my preparation for entry-level cybersecurity positions, particularly Junior SOC Analyst and Security Analyst roles.

The investigation demonstrates my understanding of security monitoring, evidence analysis, incident prioritisation and security reporting.

### 12.5 Personal Reflection

Completing this exercise has strengthened my confidence in analysing security incidents and documenting investigation findings.

I understand that effective cybersecurity analysis requires technical knowledge, critical thinking, attention to detail and the ability to distinguish suspicious indicators from confirmed security incidents.

I will continue developing these skills through practical exercises, cloud security projects and professional cybersecurity learning.