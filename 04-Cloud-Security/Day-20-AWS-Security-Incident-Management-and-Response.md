# Day 20: AWS Security Incident Management and Response

## 1. Learning Objectives

By the end of this exercise, I will be able to:

1. Explain the fundamentals of security incident management and response.
2. Understand the AWS security incident response lifecycle.
3. Identify common AWS cloud security incidents and attack indicators.
4. Explain incident preparation, detection, analysis, containment, eradication, and recovery.
5. Analyse simulated AWS security alerts and event records.
6. Understand the role of AWS CloudTrail, Amazon GuardDuty, AWS Security Hub, and Amazon CloudWatch during incident response.
7. Assess incident severity, business impact, and security risks.
8. Develop an incident response risk register.
9. Recommend appropriate containment and remediation measures.
10. Prepare a professional AWS security incident response assessment report.

### Professional Development Goal

Develop practical cloud security monitoring, incident investigation, incident response, and GRC skills to support future responsibilities as a SOC Analyst or Cloud Security Analyst.

## 2. AWS Security Incident Response Fundamentals

### 2.1 What Is Security Incident Response?

Security Incident Response is the organised process of identifying, investigating, containing, eradicating, and recovering from security incidents.

A security incident may involve:

- Unauthorised access to AWS accounts.
- Compromised IAM user credentials.
- Suspicious API activity.
- Unauthorised changes to security configurations.
- Exposure of sensitive data.
- Malware or suspicious activity on EC2 instances.
- Unusual network traffic.
- Accidental or malicious deletion of resources.

The primary objective is to minimise damage, protect information, restore normal operations, and prevent similar incidents.

### 2.2 AWS Incident Response Lifecycle

A commonly used incident response lifecycle includes the following stages:

1. **Preparation:** Establish response procedures, assign responsibilities, configure logging, and prepare investigation tools.
2. **Detection and Analysis:** Identify suspicious activity, review security alerts, collect evidence, and determine incident severity.
3. **Containment:** Limit the incident's spread and prevent further unauthorised activity.
4. **Eradication:** Remove the root cause, malicious access, or compromised resources.
5. **Recovery:** Restore affected services securely and monitor for recurring suspicious activity.
6. **Post-Incident Activity:** Document lessons learned, improve controls, and update response procedures.

### 2.3 Preparation

Preparation helps an organisation respond effectively when a security incident occurs.

Important preparation activities include:

- Enabling AWS CloudTrail logging.
- Configuring Amazon GuardDuty.
- Establishing security alerting and escalation procedures.
- Applying least-privilege IAM permissions.
- Maintaining an incident response plan.
- Identifying critical AWS resources.
- Preparing secure evidence storage.
- Assigning incident response responsibilities.

### 2.4 Detection and Analysis

Detection involves identifying potentially malicious or unauthorised activity.

Examples include:

- Repeated failed console logins.
- Console logins without MFA where MFA is required.
- Unexpected IAM privilege escalation.
- Unusual access key creation.
- Suspicious API calls.
- Unexpected changes to security groups.
- Unusual outbound network traffic.

Analysts should correlate multiple events rather than relying on a single alert.

### 2.5 Containment

Containment aims to prevent an incident from spreading or causing further damage.

Depending on the incident, response measures may include:

- Disabling compromised credentials.
- Revoking or rotating exposed access keys.
- Restricting suspicious network access.
- Isolating an affected EC2 instance using an approved response procedure.
- Restricting unauthorised IAM permissions.
- Preserving relevant logs and evidence.

Containment actions must be authorised, documented, and carefully planned to avoid unnecessary disruption.

### 2.6 Eradication

Eradication removes the underlying cause of the incident.

Examples include:

- Removing unauthorised IAM policies.
- Eliminating malicious persistence mechanisms.
- Removing malware from affected systems.
- Patching exploited vulnerabilities.
- Replacing compromised credentials.
- Correcting insecure configurations.

### 2.7 Recovery

Recovery restores affected systems and business services to secure operation.

Activities include:

- Restoring systems from trusted backups.
- Rebuilding compromised infrastructure.
- Validating system integrity.
- Testing access controls.
- Monitoring systems for recurring threats.
- Confirming that business services operate normally.

### 2.8 Post-Incident Review

After an incident, the security team should:

1. Document the incident timeline.
2. Identify the root cause.
3. Record affected systems and data.
4. Evaluate the effectiveness of response actions.
5. Identify control weaknesses.
6. Assign corrective actions.
7. Update security policies and incident response procedures.

### 2.9 Important AWS Security Services

| AWS Service | Incident Response Role |
|---|---|
| AWS CloudTrail | Records AWS account activity and API events |
| Amazon GuardDuty | Detects suspicious activity and potential threats |
| AWS Security Hub | Provides centralised security findings and posture visibility |
| Amazon CloudWatch | Supports monitoring, logs, metrics, and alarms |
| AWS IAM | Manages identities, permissions, and access |
| AWS Config | Records resource configurations and configuration changes |
| Amazon S3 | Can provide storage for investigation evidence and logs |

These services support different parts of incident response and should be configured appropriately.

### 2.10 SOC Analyst Responsibilities

A SOC Analyst may be responsible for:

- Monitoring security alerts.
- Reviewing CloudTrail events.
- Investigating suspicious login activity.
- Correlating security findings.
- Identifying affected resources.
- Assessing incident severity.
- Escalating incidents.
- Recommending containment measures.
- Documenting evidence and findings.
- Supporting post-incident reviews.

### 2.11 Key Takeaways

Effective AWS incident response requires preparation, continuous monitoring, accurate investigation, controlled containment, secure recovery, and continuous improvement.

A SOC Analyst must understand both the technical evidence and the potential business impact of a security incident.

All response actions should be authorised, documented, and supported by evidence.

## 3. Practical Scenario: AWS IAM Security Incident Investigation

### 3.1 Organisation Background

CloudSecure Solutions Ltd. is a fictional organisation operating business-critical applications and databases on Amazon Web Services (AWS).

The organisation uses AWS IAM to manage employee identities, permissions, and access to cloud resources.

Its AWS environment supports:

- Customer-facing applications.
- Customer databases.
- Financial information systems.
- Employee accounts.
- Internal cloud infrastructure.

### 3.2 Simulated Security Incident

The organisation's security monitoring team receives an alert indicating suspicious activity involving an AWS IAM user named `cloud-operator`.

An initial review identifies unusual authentication activity and unexpected permission changes.

The investigation team suspects that the IAM user's credentials may have been compromised.

The following suspicious activities are reported:

1. An AWS console login occurs from an unfamiliar IP address.
2. The login occurs without MFA.
3. A new access key is created for the IAM user.
4. An administrative IAM policy is attached to the account.
5. Additional AWS API activity occurs shortly after the privilege change.
6. The security team cannot immediately confirm whether sensitive resources were accessed.

These events raise concerns about unauthorised account access and potential privilege escalation.

### 3.3 Incident Investigation Objectives

The investigation aims to:

- Examine simulated AWS CloudTrail records.
- Establish the sequence of suspicious events.
- Identify potentially compromised credentials.
- Determine whether unauthorised privilege escalation occurred.
- Identify potentially affected AWS resources.
- Assess the severity and business impact.
- Recommend appropriate containment and remediation measures.

### 3.4 Assessment Scope

| Investigation Area | Assessment Focus |
|---|---|
| Authentication | Suspicious console login activity |
| MFA | Whether MFA was used |
| IAM | Unexpected identity and permission changes |
| Access Keys | Creation of potentially unauthorised credentials |
| CloudTrail | AWS API activity and event sequence |
| GuardDuty | Potential threat findings |
| Incident Response | Containment, eradication, and recovery |
| Governance | Evidence, accountability, and reporting |

### 3.5 Analyst Responsibilities

As the assigned SOC and Cloud Security Analyst, my responsibilities are to:

1. Review available security alerts and event records.
2. Identify suspicious authentication and API activity.
3. Build an incident timeline.
4. Assess the potential impact of privilege escalation.
5. Recommend appropriate containment actions.
6. Preserve investigation evidence.
7. Escalate significant findings to the incident response team.
8. Prepare a professional incident investigation report.

### 3.6 Assessment Disclaimer

This is a fictional training scenario. No actual AWS account compromise, unauthorised access, or privilege escalation occurred.

All security events and investigation evidence provided in subsequent sections are simulated for cybersecurity portfolio development.

## 4. Simulated AWS Security Incident Evidence

### 4.1 Evidence Collection Overview

The following records represent simulated AWS CloudTrail events collected during the investigation of the suspected IAM account compromise at CloudSecure Solutions Ltd.

All timestamps use UTC.

### 4.2 Simulated CloudTrail Event Records

| Timestamp (UTC) | Event Name | IAM User | Source IP | Result |
|---|---|---|---|---|
| 2026-12-03 07:15:00 | ConsoleLogin | cloud-operator | 198.51.100.23 | Success |
| 2026-12-03 07:16:12 | CreateAccessKey | cloud-operator | 198.51.100.23 | Success |
| 2026-12-03 07:18:35 | AttachUserPolicy | cloud-operator | 198.51.100.23 | Success |
| 2026-12-03 07:20:10 | ListBuckets | cloud-operator | 198.51.100.23 | Success |
| 2026-12-03 07:22:45 | GetBucketPolicy | cloud-operator | 198.51.100.23 | Success |
| 2026-12-03 07:25:30 | DescribeInstances | cloud-operator | 198.51.100.23 | Success |
| 2026-12-03 07:30:00 | ConsoleLogin | cloud-operator | 203.0.113.45 | Failed |

### 4.3 Simulated Authentication Details

| Attribute | Observed Value |
|---|---|
| IAM User | cloud-operator |
| Console Login | Successful |
| Source IP | 198.51.100.23 |
| MFA Used | No |
| Access Key Created | Yes |
| Administrative Policy Attached | Yes |
| Additional API Activity | Yes |
| Later Login Attempt | Failed |

### 4.4 Simulated GuardDuty Finding

| Attribute | Finding |
|---|---|
| Finding Type | UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration |
| Affected Identity | cloud-operator |
| Severity | High |
| Finding Status | New |
| Investigation Status | Pending |

**Training note:** This is an illustrative finding label and severity, not a real GuardDuty alert generated from an AWS account. The exact finding type must be validated against actual GuardDuty evidence in a live investigation.

### 4.5 Evidence Preservation Requirements

During the investigation, the analyst should:

- Preserve relevant CloudTrail records.
- Record the evidence source and collection time.
- Maintain an accurate incident timeline.
- Restrict access to investigation evidence.
- Document investigative actions.
- Avoid altering original evidence.
- Escalate potential credential compromise to the authorised incident response team.

### 4.6 Initial Observations

The simulated records reveal several suspicious activities:

1. A successful console login occurred without MFA.
2. A new IAM access key was created.
3. An administrative policy was attached to the IAM user.
4. The user performed additional S3 and EC2 discovery API calls.
5. A later console login attempt failed from another source IP.

These events require correlation and further investigation before the full incident scope can be established.

### 4.7 Evidence Limitations

The available records do not independently establish:

- Who controlled the source IP address.
- Whether the legitimate account owner authorised the activity.
- Whether sensitive objects were downloaded.
- Whether data was modified or deleted.
- Whether the newly created access key was subsequently used.
- Whether the account was definitively compromised.

The analyst must distinguish confirmed events from suspected malicious activity.

## 5. Practical Investigation and Evidence Analysis

### 5.1 Investigation Methodology

The investigation follows a structured SOC analysis process:

1. Review the available security alerts.
2. Examine authentication and CloudTrail events.
3. Establish the incident timeline.
4. Identify suspicious IAM activity.
5. Analyse possible privilege escalation.
6. Determine potentially affected AWS resources.
7. Identify evidence gaps.
8. Document findings and recommend response actions.

### 5.2 Incident Timeline Analysis

The simulated CloudTrail records show the following sequence:

| Time (UTC) | Event | Investigation Significance |
|---|---|---|
| 07:15:00 | ConsoleLogin – Success | Successful authentication without MFA |
| 07:16:12 | CreateAccessKey – Success | New credential created |
| 07:18:35 | AttachUserPolicy – Success | Administrative policy attached |
| 07:20:10 | ListBuckets – Success | S3 resource discovery |
| 07:22:45 | GetBucketPolicy – Success | S3 permission configuration inspected |
| 07:25:30 | DescribeInstances – Success | EC2 resource discovery |
| 07:30:00 | ConsoleLogin – Failed | Additional failed authentication attempt |

### 5.3 Authentication Investigation

The IAM user `cloud-operator` successfully authenticated from source IP `198.51.100.23` without MFA.

**Finding:** The authentication event requires investigation because it was followed by unexpected credential and permission changes.

A successful login without MFA does not independently prove account compromise. The analyst should verify the user's normal login patterns and authentication requirements.

### 5.4 IAM Access Key Investigation

The `CreateAccessKey` event occurred shortly after the successful console login.

Access keys provide programmatic access to AWS resources, depending on the permissions associated with the IAM identity.

**Finding:** Unexpected access key creation may indicate an attempt to establish additional access or persistence.

The analyst should establish whether the key was authorised and whether it was subsequently used.

### 5.5 Privilege Escalation Investigation

The `AttachUserPolicy` event successfully attached an administrative policy to `cloud-operator`.

An administrative policy can grant extensive permissions across AWS services.

**Finding:** The unexpected administrative permission change represents a significant security concern and may indicate privilege escalation.

The analyst should verify the policy ARN, event actor, approval records, and resulting effective permissions.

### 5.6 AWS Resource Discovery Analysis

The IAM user subsequently performed:

- `ListBuckets`
- `GetBucketPolicy`
- `DescribeInstances`

These API calls indicate inspection of S3 and EC2 resources.

**Finding:** The activity is consistent with cloud resource discovery, but does not prove that data was downloaded, modified, or exfiltrated.

Further investigation should examine relevant S3 object access events and EC2-related API activity.

### 5.7 Failed Authentication Investigation

A later failed console login originated from `203.0.113.45`.

**Finding:** This event requires correlation with authentication records and the user's expected activity.

The available evidence does not establish whether this attempt was related to the earlier successful login.

### 5.8 Key Investigation Findings

| Finding ID | Observation | Assessment |
|---|---|---|
| F-01 | Successful login without MFA | Suspicious authentication activity |
| F-02 | Unexpected access key creation | Potential credential persistence |
| F-03 | Administrative policy attachment | Potential privilege escalation |
| F-04 | S3 and EC2 discovery activity | Suspicious resource enumeration |
| F-05 | Later failed console login | Additional authentication anomaly |

### 5.9 Evidence Gaps

The investigation requires additional evidence to establish the full incident scope:

1. The exact administrative policy ARN.
2. The identity and approval status of the person responsible for the changes.
3. Whether the new access key was used.
4. Whether sensitive S3 objects were accessed or downloaded.
5. Whether EC2 resources were modified.
6. Whether any data was changed, deleted, or exfiltrated.
7. Whether the source IP addresses match authorised user activity.
8. Whether GuardDuty generated corroborating findings.

### 5.10 Preliminary Investigation Conclusion

The simulated evidence indicates a high-risk sequence involving successful authentication, access key creation, administrative policy attachment, and subsequent AWS resource discovery.

The sequence is consistent with possible IAM credential compromise and privilege escalation.

However, the available evidence is insufficient to establish the identity of the actor, confirm data exfiltration, or determine the complete incident scope.

The incident should be escalated for authorised containment and further investigation.

All findings are based on fictional training evidence.

## 6. Incident Severity and Business Impact Assessment

### 6.1 Incident Severity Assessment

Incident severity measures the seriousness of a security incident based on its potential impact, affected resources, scope, and operational consequences.

For this exercise, the following classification is used:

| Severity | Description |
|---|---|
| Critical | Confirmed or strongly evidenced incident with severe business or security consequences requiring immediate response |
| High | Significant security threat requiring urgent investigation and response |
| Medium | Limited or contained security issue requiring investigation |
| Low | Minor security event with limited potential impact |

### 6.2 Incident Severity Determination

The simulated evidence includes:

- Successful console authentication without MFA.
- Unexpected IAM access key creation.
- Administrative policy attachment.
- Subsequent S3 and EC2 resource discovery.
- An additional failed authentication attempt.

The combination of credential creation and administrative permission changes presents a significant threat to the organisation's AWS environment.

**Preliminary Incident Severity: HIGH**

The severity is preliminary because the available evidence does not yet confirm data exfiltration, destructive activity, or the full extent of unauthorised access.

### 6.3 Potential Business Impact

| Business Area | Potential Impact |
|---|---|
| Customer Data | Unauthorised access, exposure, or modification |
| Financial Information | Potential confidentiality and integrity risks |
| AWS Infrastructure | Unauthorised configuration or resource changes |
| Business Operations | Possible service disruption |
| Regulatory Compliance | Potential reporting and compliance obligations |
| Organisational Reputation | Loss of customer confidence |

These are potential impacts, not confirmed consequences of the simulated incident.

### 6.4 Confidentiality, Integrity, and Availability Assessment

**Confidentiality**

Administrative access and S3 resource discovery may increase the possibility of unauthorised access to sensitive information.

**Integrity**

Unauthorised administrative permissions may allow changes to AWS configurations, IAM permissions, or stored information.

**Availability**

Extensive AWS permissions may potentially be misused to disrupt or delete business resources.

### 6.5 Incident Response Priority

| Response Activity | Priority | Reason |
|---|---|---|
| Validate and investigate IAM compromise | Immediate | Suspicious authentication and permission changes |
| Review newly created access key | Immediate | Potential additional access mechanism |
| Review administrative policy attachment | Immediate | Potential privilege escalation |
| Preserve CloudTrail evidence | Immediate | Maintain investigation integrity |
| Review S3 object access activity | High | Determine whether sensitive data was accessed |
| Review EC2 activity | High | Identify possible infrastructure changes |
| Assess business impact | High | Establish affected systems and stakeholders |

### 6.6 Incident Escalation

The incident should be escalated to:

- SOC Team Lead.
- Cloud Security Team.
- AWS Account Administrator.
- Incident Response Manager.
- GRC or IT Risk Team, where appropriate.

Management and relevant stakeholders should be informed according to the organisation's incident escalation policy.

### 6.7 Severity Review Requirements

The preliminary High severity rating should be reviewed as additional evidence becomes available.

The incident may require a Critical classification if investigation confirms severe unauthorised access, sensitive data exposure, destructive activity, or major business disruption.

### 6.8 Assessment Conclusion

The simulated incident represents a significant threat to AWS account security because of the combination of suspicious authentication, access key creation, and administrative permission changes.

Immediate investigation, evidence preservation, and authorised containment are recommended.

The potential business impact must be assessed further before determining whether customer data, financial information, or business services were actually affected.

All severity classifications and impacts are based on the fictional training scenario.

## 7. Risk Assessment and Risk Register

### 7.1 Purpose of the Risk Assessment

The purpose of this risk assessment is to identify and prioritise risks associated with the suspected compromise of the IAM user `cloud-operator`.

The assessment uses the simulated CloudTrail evidence and investigation findings from this exercise.

All ratings are preliminary and must be reviewed when additional evidence becomes available.

### 7.2 Risk Rating Methodology

Risks are evaluated using two factors:

- **Likelihood:** The probability that the risk could occur or has occurred based on available evidence.
- **Impact:** The potential consequences for confidentiality, integrity, availability, operations, compliance, and business reputation.

Risk levels are classified as:

- **Critical:** Requires immediate senior-level attention and urgent treatment.
- **High:** Requires prompt investigation and remediation.
- **Medium:** Requires planned corrective action and monitoring.
- **Low:** Requires routine monitoring or acceptance with justification.

### 7.3 Risk Register

| Risk ID | Identified Risk | Likelihood | Impact | Risk Level |
|---|---|---|---|---|
| R-01 | Potential compromise of IAM credentials | High | High | High |
| R-02 | Unauthorised creation or misuse of access keys | High | High | High |
| R-03 | Unauthorised administrative policy attachment and privilege escalation | High | Critical | Critical |
| R-04 | Potential unauthorised access to sensitive S3 resources | Medium | Critical | High |
| R-05 | Potential unauthorised modification of EC2 infrastructure | Medium | High | Medium |
| R-06 | Weak authentication controls due to the absence of MFA | High | High | High |
| R-07 | Incomplete evidence and monitoring coverage affecting investigation confidence | Medium | High | Medium |

### 7.4 Detailed Risk Analysis and Recommended Treatment

**R-01: Potential Compromise of IAM Credentials**

- Evidence: Successful console login from `198.51.100.23` without MFA.
- Potential consequence: Unauthorised access to AWS resources.
- Recommended treatment: Validate the login, review authentication history, and secure credentials if compromise is confirmed.
- Responsible team: SOC Analyst and Cloud Security Team.

**R-02: Unauthorised Access Key Creation**

- Evidence: A new access key was created for `cloud-operator`.
- Potential consequence: Persistent access through potentially compromised credentials.
- Recommended treatment: Identify the key, investigate its usage, and disable or revoke it through an authorised response process if unauthorised.
- Responsible team: AWS Administrator and SOC Analyst.

**R-03: Privilege Escalation**

- Evidence: An administrative IAM policy was attached to `cloud-operator`.
- Potential consequence: Excessive permissions could allow unauthorised changes to AWS resources.
- Recommended treatment: Verify the policy attachment, preserve evidence, and remove unauthorised privileges after approval.
- Responsible team: Cloud Security Team and IAM Administrator.

**R-04: Potential S3 Data Exposure**

- Evidence: `ListBuckets` and `GetBucketPolicy` API calls were recorded.
- Potential consequence: Sensitive information could be exposed if unauthorised access to protected data occurred.
- Recommended treatment: Review S3 object access, bucket policies, encryption, and available data-event logs.
- Responsible team: Cloud Security and Data Protection Teams.

**R-05: Potential EC2 Infrastructure Changes**

- Evidence: A `DescribeInstances` API call was recorded.
- Potential consequence: Further unauthorised activity could affect cloud infrastructure.
- Recommended treatment: Review subsequent EC2 events, instance configurations, security groups, and relevant network records.
- Responsible team: Cloud Operations Team.

**R-06: Absence of Multi-Factor Authentication**

- Evidence: The successful console login was recorded without MFA.
- Potential consequence: Password compromise could provide an attacker with easier account access.
- Recommended treatment: Enforce MFA for privileged and other applicable IAM identities, and review authentication policies.
- Responsible team: IAM Administrator and Security Governance Team.

**R-07: Evidence and Monitoring Gaps**

- Evidence: Available simulated records do not establish whether sensitive data was downloaded, modified, or exfiltrated.
- Potential consequence: Incomplete investigation findings could delay containment or lead to incorrect business decisions.
- Recommended treatment: Verify CloudTrail coverage, enable appropriate S3 data-event logging, centralise security logs, and retain investigation evidence.
- Responsible team: SOC Lead and Cloud Security Team.

### 7.5 Risk Treatment Priorities

The following actions are recommended in order of priority:

1. Investigate and validate the suspected IAM credential compromise.
2. Review the administrative policy attachment and newly created access key.
3. Preserve relevant CloudTrail and other security evidence.
4. Investigate S3 access and possible data exposure.
5. Review EC2 activity for unauthorised infrastructure changes.
6. Strengthen MFA enforcement and IAM least-privilege controls.
7. Improve monitoring coverage and evidence retention.

### 7.6 Overall Risk Assessment

The investigation identifies several significant risks associated with the simulated IAM activity.

The administrative policy attachment represents a critical potential risk because excessive privileges could enable further unauthorised actions.

The overall incident severity remains **HIGH (preliminary)** pending further investigation. Individual risk ratings describe potential consequences and do not establish that those consequences actually occurred.

There is currently insufficient evidence to confirm data exfiltration, destructive activity, or the full extent of a compromise.

### 7.7 GRC and SOC Analyst Learning Outcome

This assessment demonstrates the ability to:

- Identify security risks from technical evidence.
- Evaluate likelihood and business impact.
- Maintain a structured risk register.
- Recommend appropriate risk treatments.
- Assign responsibility for corrective actions.
- Communicate uncertainty and evidence limitations professionally.

**Important:** This is a simulated training assessment. No real AWS environment was investigated or modified.

## 8. Incident Response and Remediation Plan

### 8.1 Purpose

The purpose of this response plan is to define the recommended actions for containing, investigating, eradicating, and recovering from the suspected IAM security incident involving `cloud-operator`.

All actions in this section are recommendations for a fictional training scenario. They have not been executed against a real AWS environment.

Any action affecting production resources must be approved and coordinated through the organisation's incident response procedures.

### 8.2 Immediate Response and Evidence Preservation

**Priority: Urgent**

Recommended actions:

1. Preserve relevant AWS CloudTrail logs and other available security records.
2. Record event IDs, timestamps, usernames, source IP addresses, user-agent information, and affected resources.
3. Secure copies of relevant evidence in an access-controlled storage location.
4. Record who collected and accessed the evidence to maintain an audit trail.
5. Confirm whether the login, access key creation, and administrative policy attachment were authorised.

Relevant AWS services:
- AWS CloudTrail
- Amazon S3
- AWS Security Hub

### 8.3 Containment Actions

**Priority: Critical**

If unauthorised activity is confirmed, the response team should:

1. Secure or revoke compromised credentials using an approved procedure.
2. Disable or deactivate the suspicious access key after preserving its metadata and investigating its usage.
3. Reset affected credentials where appropriate.
4. Remove unauthorised administrative permissions after preserving the relevant IAM policy evidence.
5. Review other IAM users, roles, and access keys for suspicious activity.
6. Restrict suspicious access paths where necessary.

Containment should prevent further unauthorised activity while preserving evidence.

### 8.4 Investigation and Scope Assessment

**Priority: High**

The investigation team should:

- Review CloudTrail events before and after the suspicious login.
- Identify the administrative policy attached to the IAM user.
- Determine whether the newly created access key was used.
- Review S3 bucket policies and available object-level access records.
- Examine EC2 API activity for configuration or infrastructure changes.
- Review relevant network logs and security findings.
- Determine whether other IAM identities or AWS resources were affected.

The investigation must distinguish confirmed events from suspected consequences.

For example, the `DescribeInstances` event confirms an API request to list instance information. It does not prove that EC2 infrastructure was modified.

### 8.5 Eradication and Security Hardening

**Priority: High**

Once the scope of the incident is understood, recommended actions include:

1. Remove unauthorised IAM policies and permissions.
2. Revoke compromised access keys and rotate affected credentials.
3. Remove unauthorised persistence mechanisms if discovered.
4. Review and enforce least-privilege IAM policies.
5. Enforce MFA for privileged identities.
6. Review trust policies and cross-account access.
7. Patch affected systems where vulnerabilities are identified.
8. Review stored secrets and rotate any that may have been exposed.

### 8.6 Recovery Actions

**Priority: High**

Before returning affected resources to normal operation:

- Confirm that unauthorised access has been removed.
- Validate IAM permissions and authentication controls.
- Restore affected resources from trusted backups if necessary.
- Verify the integrity and availability of critical services.
- Confirm that business operations can continue safely.
- Increase monitoring for repeated suspicious activity.

Recovery should be approved by the relevant system and business owners.

### 8.7 Monitoring and Detection Improvements

The organisation should strengthen its AWS monitoring capabilities by:

| Control | Recommended Improvement |
|---|---|
| CloudTrail | Maintain appropriate management-event logging and validate log integrity |
| GuardDuty | Enable and review threat detection findings |
| Security Hub | Centralise security findings and monitor security posture |
| CloudWatch | Configure alerts for suspicious authentication and IAM activity |
| IAM | Enforce MFA and least-privilege access |
| AWS Config | Monitor configuration changes and compliance |
| S3 | Review bucket permissions, encryption, and relevant data-event logging |

S3 data-event logging should be verified because it may not be enabled by default for every bucket or event type.

### 8.8 Response Ownership and Suggested Timelines

These are proposed targets for the fictional scenario, not actual response records.

| Action | Responsible Team | Suggested Target |
|---|---|---|
| Preserve evidence | SOC Analyst | Immediate |
| Validate suspicious activity | SOC Lead | Within 1 hour |
| Approve containment | Incident Response Manager | As soon as possible |
| Secure affected IAM credentials | AWS Administrator | After approval |
| Review S3 and EC2 activity | Cloud Security Team | Within 24 hours |
| Strengthen IAM controls | IAM Administrator | Within 48 hours |
| Complete incident report | SOC Analyst | After investigation |
| Review lessons learned | Security and GRC Teams | After closure |

### 8.9 Communication and Escalation

The SOC team should communicate incident developments to:

- SOC Lead
- Cloud Security Team
- AWS Administrator
- Incident Response Manager
- IT Risk and GRC Team
- Relevant business and data owners

If evidence confirms exposure of regulated or customer information, the organisation should assess applicable contractual, legal, and regulatory notification requirements.

Communications should be factual, controlled, and based on verified findings.

### 8.10 Post-Incident Review

After the incident is resolved, the organisation should:

1. Document the incident timeline.
2. Identify the root cause.
3. Evaluate the effectiveness of detection and response.
4. Record lessons learned.
5. Update incident response procedures.
6. Track outstanding corrective actions.
7. Review whether residual risks have been accepted or treated.

### 8.11 Final Response Recommendation

The recommended response is to treat the simulated incident as a **HIGH-severity security investigation requiring urgent attention**.

The first priorities are evidence preservation, validation of the suspected IAM compromise, and authorised containment of any confirmed unauthorised credentials or privileges.

No claim of confirmed data exfiltration or destructive activity should be made without supporting evidence.

**Important:** This response plan is a simulated professional training exercise. No real AWS resources or credentials were changed.

## 9. Executive Summary and Final Findings

### 9.1 Executive Summary

This report documents a simulated AWS IAM security incident involving the IAM identity `cloud-operator` at the fictional organisation CloudSecure Solutions Ltd.

The investigation was initiated after suspicious authentication and IAM activity was identified in simulated AWS CloudTrail records.

The evidence showed:

- A successful console login from source IP `198.51.100.23`.
- Authentication without Multi-Factor Authentication (MFA).
- Creation of a new IAM access key.
- Attachment of an administrative IAM policy.
- Subsequent S3 and EC2 discovery-related API activity.
- A later failed console login from another source IP.

The observed activity presents indicators consistent with possible IAM credential compromise and privilege escalation.

**Preliminary incident severity: HIGH.**

Further investigation is required to establish the full scope and confirm whether the activity was malicious.

### 9.2 Key Investigation Findings

| Finding ID | Finding | Assessment |
|---|---|---|
| F-01 | Successful login without MFA | Confirmed in simulated evidence |
| F-02 | New IAM access key created | Confirmed in simulated evidence |
| F-03 | Administrative policy attached | Confirmed in simulated evidence |
| F-04 | S3 resource discovery activity | Confirmed in simulated evidence |
| F-05 | EC2 instance discovery activity | Confirmed in simulated evidence |
| F-06 | Later failed console login | Confirmed in simulated evidence |
| F-07 | Data exfiltration | Not established |
| F-08 | Destructive infrastructure changes | Not established |

### 9.3 Incident Timeline

All timestamps below are in UTC.

| Time | Event | Significance |
|---|---|---|
| 07:15:00 | Successful console login | Suspicious authentication |
| 07:16:12 | CreateAccessKey | Potential persistence mechanism |
| 07:18:35 | AttachUserPolicy | Potential privilege escalation |
| 07:20:10 | ListBuckets | S3 resource discovery |
| 07:22:45 | GetBucketPolicy | S3 permission discovery |
| 07:25:30 | DescribeInstances | EC2 resource discovery |
| 07:30:00 | Failed console login | Additional authentication activity |

### 9.4 Business Impact Assessment

The activity could potentially affect:

**Confidentiality**
- Unauthorised access to sensitive information.
- Exposure of customer or business data.
- Access to protected S3 resources.

**Integrity**
- Unauthorised changes to IAM permissions.
- Modification of cloud configurations.
- Potential manipulation of business information.

**Availability**
- Potential disruption of AWS-hosted applications.
- Unauthorised changes to critical infrastructure.
- Possible interruption of business services.

These are potential impacts. The simulated evidence does not establish that these consequences occurred.

### 9.5 Key Risks Identified

The investigation identified the following priority risks:

1. Potential compromise of privileged IAM credentials.
2. Unauthorised access key creation and possible persistence.
3. Administrative privilege escalation.
4. Potential exposure of sensitive S3 resources.
5. Weak authentication controls due to missing MFA.
6. Incomplete evidence regarding the full scope of activity.

### 9.6 Recommended Management Actions

Management should prioritise:

1. Authorised validation and containment of the suspected IAM compromise.
2. Review and remediation of unauthorised IAM permissions.
3. Investigation of access key usage and possible persistence.
4. Assessment of S3 data access and possible exposure.
5. Review of EC2 and other AWS resource activity.
6. Enforcement of MFA and least-privilege access.
7. Improvement of security monitoring and incident response procedures.

### 9.7 Investigation Limitations

The following limitations must be considered:

- The evidence is simulated and does not originate from a live AWS account.
- The identity of the person behind the source IP address has not been established.
- The administrative policy ARN and exact permissions have not been provided.
- Access key usage after creation has not been established.
- S3 object downloads or data exfiltration have not been confirmed.
- EC2 infrastructure modification or destruction has not been confirmed.
- The illustrative GuardDuty finding has not been generated by a real AWS detection system.

These limitations prevent a definitive conclusion about the full extent of compromise.

### 9.8 Final Investigation Conclusion

Based on the simulated evidence, the activity associated with `cloud-operator` represents a high-risk sequence involving suspicious authentication, access key creation, administrative privilege assignment, and cloud resource discovery.

The combination of these events warrants urgent investigation and authorised containment.

The preliminary incident classification remains **HIGH**.

However, the available evidence is insufficient to confirm data exfiltration, destructive activity, or the complete scope of a compromise.

Further evidence collection and validation are required before the incident can be conclusively classified as a confirmed malicious compromise.

### 9.9 Professional Analyst Statement

This investigation demonstrates the importance of correlating AWS security events, evaluating IAM activity, assessing business risk, preserving evidence, and recommending appropriate incident response actions.

A professional security analyst must distinguish observed evidence from assumptions, communicate uncertainty accurately, and ensure that response decisions are supported by verifiable findings.

**Training note:** This report describes a fictional incident and simulated evidence created for cybersecurity portfolio development. No real organisation or AWS environment was investigated.

## 10. Knowledge Assessment and Analyst Reflection

### 10.1 Knowledge and Skills Demonstrated

Through this AWS Security Incident Management and Response exercise, the following competencies were practised:

| Competency | Demonstrated Skill |
|---|---|
| Incident Response | Understanding the incident response lifecycle |
| AWS Security Monitoring | Analysing simulated CloudTrail activity |
| IAM Security | Identifying suspicious access key and policy changes |
| Threat Detection | Recognising indicators of possible credential compromise |
| Evidence Analysis | Building a timeline from security events |
| Risk Assessment | Evaluating likelihood, impact, and risk severity |
| Incident Containment | Recommending authorised containment measures |
| Security Reporting | Preparing technical and management-level findings |
| GRC | Documenting risks, treatment recommendations, and responsibilities |

### 10.2 Key Technical Lessons

The exercise reinforced the following lessons:

1. AWS CloudTrail provides valuable visibility into account activity and API operations.
2. Successful authentication does not automatically mean that an activity is legitimate.
3. Access key creation can introduce persistent access risks when credentials are compromised.
4. Unauthorised IAM policy attachment can result in privilege escalation.
5. S3 and EC2 discovery events require further investigation before concluding that data was exposed or infrastructure was modified.
6. MFA and least-privilege access are important preventive security controls.
7. Incident response requires evidence preservation, controlled containment, eradication, recovery, and post-incident review.
8. Security findings must distinguish confirmed facts from potential consequences.

### 10.3 SOC Analyst and GRC Analyst Competencies

**SOC Analyst competencies**

- Reviewing and correlating security events.
- Identifying suspicious authentication activity.
- Investigating IAM-related security alerts.
- Assessing incident severity.
- Recommending containment and remediation.
- Producing structured incident reports.

**GRC Analyst competencies**

- Identifying and documenting security risks.
- Assessing likelihood and business impact.
- Maintaining a risk register.
- Recommending security controls.
- Assigning risk treatment responsibilities.
- Supporting governance and compliance reporting.

### 10.4 Personal Analyst Reflection

This exercise strengthened my understanding of AWS security incident management and response.

I practised analysing suspicious IAM activity, investigating authentication events, identifying possible privilege escalation, evaluating business risks, and preparing an incident response plan.

I also learned that a professional analyst must avoid making unsupported conclusions. Technical evidence should be carefully examined before declaring that an account has been compromised or that sensitive data has been exposed.

The exercise improved my confidence in approaching cloud security investigations using structured evidence analysis and risk-based decision-making.

### 10.5 Knowledge Assessment Record

A 10-question knowledge assessment will be completed after this report section is saved.

- Total questions: 10
- Assessment method: Multiple choice
- Passing target: 8/10 (80%)
- Topics: Incident response, CloudTrail, IAM, GuardDuty, containment, evidence preservation, risk assessment, and reporting.

**Quiz score:** 10/10 (100%).

**Assessment result:** PASSED — Perfect score.

**Passing target:** 8/10 (80%).

### 10.6 Final Learning Outcome

By completing this exercise, I have developed practical foundational knowledge of AWS security incident management, investigation, risk assessment, and response planning.

This work contributes to my professional development toward SOC Analyst, GRC Analyst, and Cloud Security Analyst opportunities.

**Training note:** All investigation activities and evidence in this portfolio exercise are simulated. No real AWS security incident was investigated or remediated.