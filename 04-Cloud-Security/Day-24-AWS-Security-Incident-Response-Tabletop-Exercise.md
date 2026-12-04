# Day 24: AWS Cloud Security Incident Response Tabletop Exercise

## 1. Learning Objectives

By completing this exercise, I aim to:

- Understand the AWS cloud security incident response lifecycle.
- Investigate simulated suspicious IAM authentication activity.
- Analyse AWS CloudTrail security events.
- Develop an incident investigation timeline.
- Assess incident severity and potential business impact.
- Recommend appropriate containment and eradication measures.
- Develop recovery and post-incident improvement recommendations.
- Understand the responsibilities of SOC and GRC professionals during security incidents.

## 2. Project Overview

### 2.1 Organisation Background

Triple S Technologies is a fictional organisation operating a cloud-based business application hosted on Amazon Web Services.

The organisation stores business information and confidential customer data within its AWS environment.

Its security architecture includes:

- AWS Identity and Access Management (IAM).
- Amazon S3.
- Amazon EC2.
- AWS CloudTrail.
- Amazon GuardDuty.
- Amazon CloudWatch.

### 2.2 Incident Background

The organisation's security monitoring team receives an alert indicating potentially suspicious IAM account activity.

Initial simulated intelligence suggests:

- Multiple unsuccessful authentication attempts.
- An eventual successful authentication.
- Access from an unfamiliar source IP address.
- Unexpected AWS API activity.
- Potential access to sensitive cloud resources.

The organisation suspects that an employee's AWS identity may have been compromised.

### 2.3 Assessment Scope

This exercise focuses on:

- Incident identification and initial assessment.
- Investigation of simulated AWS security evidence.
- Incident timeline development.
- Threat and business impact assessment.
- Incident containment and eradication.
- Recovery planning.
- Lessons learned and security improvements.

### 2.4 Assessment Methodology

The investigation will use a documentation-based tabletop simulation.

Simulated security logs and incident scenarios will be analysed to demonstrate the practical application of AWS incident response principles.

No live AWS infrastructure will be accessed or modified.

### 2.5 Expected Deliverables

The final report will include:

- Incident investigation findings.
- Simulated CloudTrail evidence analysis.
- Incident timeline.
- Incident severity assessment.
- Business impact analysis.
- Containment and eradication recommendations.
- Recovery plan.
- Lessons learned.
- SOC and GRC responsibilities.

## 3. Simulated Incident Evidence

### 3.1 Evidence Collection Overview

The following simulated security events were provided for investigation.

The records represent hypothetical AWS authentication and API activity.

### 3.2 Simulated CloudTrail and Authentication Events

| Event ID | Timestamp (UTC) | Event Name | IAM Identity | Source IP | Outcome |
|---|---|---|---|---|---|
| EVT-001 | 08:10:12 | ConsoleLogin | finance.operator | 198.51.100.45 | FAILED |
| EVT-002 | 08:11:03 | ConsoleLogin | finance.operator | 198.51.100.45 | FAILED |
| EVT-003 | 08:12:18 | ConsoleLogin | finance.operator | 198.51.100.45 | FAILED |
| EVT-004 | 08:14:05 | ConsoleLogin | finance.operator | 198.51.100.45 | SUCCESS |
| EVT-005 | 08:16:20 | ListBuckets | finance.operator | 198.51.100.45 | SUCCESS |
| EVT-006 | 08:18:42 | GetBucketPolicy | finance.operator | 198.51.100.45 | SUCCESS |
| EVT-007 | 08:21:10 | GetObject | finance.operator | 198.51.100.45 | SUCCESS |
| EVT-008 | 08:24:33 | CreateAccessKey | finance.operator | 198.51.100.45 | SUCCESS |

### 3.3 Additional Incident Context

The security team has provided the following simulated context:

- The IAM identity belongs to the finance department.
- The source IP address is unfamiliar to the organisation.
- Three unsuccessful authentication attempts occurred before a successful login.
- The identity subsequently performed S3-related API operations.
- An IAM access key was created unexpectedly.
- The organisation has not yet confirmed whether confidential customer information was accessed or downloaded.

### 3.4 Initial Evidence Observations

The initial evidence suggests several suspicious activities:

1. Repeated unsuccessful authentication attempts.
2. Successful authentication following the failed attempts.
3. Enumeration of available S3 buckets.
4. Retrieval of an S3 bucket policy.
5. An attempted or successful object retrieval event.
6. Creation of a new IAM access key.

These observations require further investigation before confirming the extent of the incident.

## 4. Incident Timeline Reconstruction

### 4.1 Timeline Overview

The incident timeline helps investigators understand the sequence of suspicious activities and establish relationships between security events.

All timestamps below are simulated and recorded in UTC.

### 4.2 Reconstructed Incident Timeline

| Timestamp (UTC) | Event | Investigation Observation |
|---|---|---|
| 08:10:12 | Failed ConsoleLogin | First unsuccessful authentication attempt. |
| 08:11:03 | Failed ConsoleLogin | Second unsuccessful authentication attempt. |
| 08:12:18 | Failed ConsoleLogin | Third unsuccessful authentication attempt. |
| 08:14:05 | Successful ConsoleLogin | Authentication succeeded following three failures. |
| 08:16:20 | ListBuckets | IAM identity enumerated available S3 buckets. |
| 08:18:42 | GetBucketPolicy | IAM identity retrieved an S3 bucket policy. |
| 08:21:10 | GetObject | An S3 object retrieval event was recorded. |
| 08:24:33 | CreateAccessKey | A new IAM access key was created. |

### 4.3 Key Investigation Findings

The simulated evidence reveals the following sequence:

1. Repeated unsuccessful authentication attempts.
2. Successful authentication using the finance.operator identity.
3. Discovery of available S3 buckets.
4. Retrieval of an S3 bucket policy.
5. A successful GetObject API event.
6. Creation of a new IAM access key.

The sequence indicates potentially compromised credentials and suspicious post-authentication activity.

### 4.4 Preliminary Incident Assessment

The activity should be treated as a suspected IAM account compromise.

The successful GetObject event demonstrates that an object retrieval API operation was recorded. However, additional evidence is required to establish which object was accessed, whether its contents were successfully delivered, and whether confidential information was exposed.

Similarly, the newly created access key requires further investigation to establish whether it was subsequently used.

### 4.5 Investigation Limitations

The available evidence is simulated and does not establish the identity or intentions of the actor.

The source IP address is unfamiliar, but this alone does not prove malicious activity.

Further investigation should include:

- IAM access key metadata and usage.
- CloudTrail event details and request parameters.
- S3 object-level access evidence.
- MFA and authentication context.
- Confirmation from the legitimate account owner.
- Relevant network and endpoint evidence.

## 5. Incident Severity and Business Impact Assessment

### 5.1 Incident Classification

Based on the simulated evidence, the incident is provisionally classified as a suspected IAM credential compromise.

The observed activities include:

- Multiple unsuccessful authentication attempts.
- Successful authentication from an unfamiliar source IP.
- Unexpected S3 resource enumeration.
- S3 object retrieval activity.
- Unexpected IAM access key creation.

The combination of these events suggests possible unauthorised access to cloud resources.

### 5.2 Incident Severity Assessment

The preliminary incident severity is classified as HIGH.

This classification is based on:

- Potential compromise of an organisational IAM identity.
- Access to sensitive cloud storage resources.
- Evidence of suspicious API activity.
- Creation of an additional authentication credential.
- Uncertainty regarding the extent of possible data exposure.

The severity may be upgraded to CRITICAL if further investigation confirms extensive data exposure, privileged compromise, or significant business disruption.

### 5.3 Business Impact Analysis

| Impact Area | Potential Business Impact | Assessment |
|---|---|---|
| Confidentiality | Unauthorised access to confidential financial or customer information. | High |
| Integrity | Potential unauthorised modification of AWS resources or stored information. | Medium |
| Availability | Potential disruption if compromised credentials are used to modify or delete resources. | Medium |
| Financial | Potential investigation, recovery, legal, and operational costs. | High |
| Regulatory | Potential privacy and compliance obligations if personal information is exposed. | High |
| Reputation | Loss of customer and stakeholder confidence. | High |

These ratings are preliminary estimates based on the hypothetical scenario.

### 5.4 Incident Risk Assessment

| Risk ID | Identified Risk | Likelihood | Impact | Risk Score | Rating |
|---|---|---:|---:|---:|---|
| IR-001 | Compromised IAM credentials | 4 | 5 | 20 | Critical |
| IR-002 | Unauthorised S3 object access | 4 | 5 | 20 | Critical |
| IR-003 | Unauthorised credential persistence | 3 | 5 | 15 | High |
| IR-004 | Potential data exposure | 3 | 5 | 15 | High |

Risk Score = Likelihood × Impact.

### 5.5 Incident Escalation Requirements

The SOC analyst should escalate the incident to the appropriate security and management teams.

Recommended escalation recipients include:

- SOC Team Lead.
- Cloud Security Administrator.
- Incident Response Manager.
- Data Protection or Privacy Officer, where applicable.
- Relevant business management representatives.

### 5.6 Assessment Limitations

The severity and business impact assessments are preliminary.

Actual impact must be established through additional evidence, including S3 object access records, IAM activity, resource configuration changes, and confirmation of the data involved.

No actual data breach or financial loss is confirmed by this simulation.

## 6. Incident Containment Strategy

### 6.1 Containment Objectives

The primary objective of containment is to prevent further unauthorised access, limit potential damage, and protect affected AWS resources.

The organisation should act quickly while preserving relevant investigation evidence.

### 6.2 Immediate Containment Actions

| Priority | Containment Action | Responsible Team |
|---|---|---|
| Critical | Disable or deactivate the suspected compromised access key. | Cloud Security Administrator |
| Critical | Review and revoke active sessions where supported by the affected identity and access method. | Cloud Security Administrator |
| High | Temporarily disable or restrict the compromised IAM identity when operationally appropriate. | Cloud Security Administrator |
| High | Preserve relevant CloudTrail and authentication evidence. | SOC Analyst |
| High | Investigate and remove unauthorised access permissions. | Cloud Security Administrator |
| High | Review affected S3 bucket policies and access restrictions. | Cloud Security Administrator |
| Medium | Notify incident response leadership and relevant business owners. | SOC Team Lead |

### 6.3 Credential Containment

The newly created IAM access key should be investigated immediately.

Recommended actions:

- Identify the newly created access key.
- Determine whether it was authorised.
- Deactivate the key if unauthorised or suspected to be compromised.
- Investigate whether the key was subsequently used.
- Review other credentials associated with the affected identity.

Disabling a key prevents its future use for authenticated requests but does not automatically terminate every existing session associated with the identity.

### 6.4 Session and Identity Containment

The security team should review the affected IAM identity and its active access sessions.

Depending on the authentication mechanism, the team may need to revoke applicable sessions, apply an appropriate explicit deny, or temporarily disable the identity.

Containment actions should be coordinated to avoid unnecessary disruption to legitimate business operations.

### 6.5 Evidence Preservation

Before making changes where operationally safe, investigators should preserve relevant evidence.

Evidence may include:

- CloudTrail event records.
- IAM access key metadata.
- Relevant IAM policy versions.
- S3 bucket policies.
- S3 object-level access events.
- GuardDuty findings.
- CloudWatch logs and alerts.
- Incident investigation notes.

### 6.6 Communication and Escalation

The incident response team should communicate the incident status to relevant stakeholders.

Communications should include:

- Incident identification and classification.
- Known affected identities and resources.
- Actions already performed.
- Potential business impact.
- Outstanding investigation questions.
- Recommended next steps.

### 6.7 Containment Validation

After containment, the security team should verify that:

- The suspected compromised credentials are no longer usable.
- Unauthorised access permissions have been removed.
- Relevant security configurations are restored.
- Monitoring remains operational.
- No additional suspicious activity is observed.

Containment should be reviewed continuously as new investigation evidence becomes available.

## 7. Eradication and Recovery Plan

### 7.1 Eradication Objectives

The objective of eradication is to remove the root cause of the security incident and eliminate unauthorised access mechanisms.

The organisation should ensure that the compromised identity, credentials, and affected security configurations are addressed.

### 7.2 Eradication Activities

| Identified Issue | Eradication Action |
|---|---|
| Compromised IAM credentials | Replace compromised credentials and investigate their origin. |
| Unauthorised access key | Deactivate and remove the unauthorised key after preserving relevant evidence. |
| Excessive IAM permissions | Review and remove unnecessary permissions. |
| Unauthorised IAM policy changes | Restore approved IAM policies and investigate modifications. |
| Unauthorised S3 policy changes | Restore approved bucket policies and access restrictions. |
| Potential malicious access | Investigate related identities, resources, and API activity. |

### 7.3 Root Cause Investigation

The security team should investigate how the IAM identity was compromised.

Potential contributing factors include:

- Weak or reused passwords.
- Missing or ineffective MFA enforcement.
- Phishing or credential theft.
- Excessive IAM permissions.
- Poor credential management.
- Insufficient monitoring of privileged activity.

These are investigation hypotheses and must not be treated as confirmed causes without supporting evidence.

### 7.4 Recovery Planning

After eradication, the organisation should restore affected services to a secure operating condition.

Recommended recovery activities include:

1. Verify that unauthorised credentials and access paths have been removed.
2. Confirm that IAM policies follow least-privilege principles.
3. Validate S3 bucket policies and public access restrictions.
4. Check affected cloud resources for unauthorised modifications.
5. Restore affected data from verified backups or object versions if necessary.
6. Confirm that CloudTrail and security monitoring remain operational.
7. Validate application and business service functionality.
8. Obtain approval from the appropriate system owners before returning affected services to normal operations.

### 7.5 Recovery Validation

The organisation should verify that:

- No unauthorised credentials remain active.
- Security configurations have been reviewed.
- Sensitive S3 resources have appropriate access restrictions.
- Audit logging is functioning correctly.
- Security alerts are operating as expected.
- Business applications are functioning normally.
- Relevant stakeholders approve service restoration.

### 7.6 Recovery Monitoring

Following recovery, the SOC team should increase monitoring of affected identities and resources.

Monitoring should include:

- Unusual IAM authentication activity.
- New access key creation.
- Unexpected IAM policy modifications.
- Suspicious S3 object access.
- Changes to security configurations.
- Unexpected API activity.

### 7.7 Recovery Completion Criteria

The incident should only be considered recovered when the organisation has sufficient evidence that:

- The original threat has been removed or contained.
- Affected resources are operating securely.
- Required security controls have been validated.
- Business operations have been restored.
- Incident documentation is complete.

## 8. Lessons Learned and Security Improvements

### 8.1 Lessons Learned Overview

Following the simulated incident, Triple S Technologies should conduct a post-incident review to identify security weaknesses, evaluate response effectiveness, and establish improvement actions.

The objective is to reduce the likelihood and impact of similar incidents.

### 8.2 Identified Security Improvement Areas

| Improvement Area | Recommended Action | Expected Benefit |
|---|---|---|
| IAM security | Enforce MFA and least privilege. | Reduces credential abuse and excessive access. |
| Credential management | Regularly review IAM access keys and remove unused credentials. | Reduces unnecessary credential exposure. |
| Authentication monitoring | Alert on repeated failed logins and unusual successful logins. | Improves early detection. |
| CloudTrail monitoring | Monitor sensitive IAM and S3 management events. | Improves accountability and investigation. |
| S3 security | Enforce Block Public Access and restrictive bucket policies. | Reduces unintended data exposure. |
| Threat detection | Use GuardDuty and CloudWatch alerts. | Improves identification of suspicious activity. |
| Incident response | Conduct periodic incident response tabletop exercises. | Improves team readiness. |
| Security governance | Conduct regular access reviews and security assessments. | Strengthens accountability and compliance. |

### 8.3 Root Cause and Contributing Factors

The investigation should determine whether the incident was associated with:

- Weak authentication controls.
- Credential theft or phishing.
- Excessive IAM permissions.
- Inadequate access key governance.
- Insufficient security monitoring.
- Delayed incident escalation.

These factors remain hypothetical until validated through investigation evidence.

### 8.4 Preventive and Detective Improvements

Preventive improvements should reduce the possibility of recurrence.

Examples include:

- Enforcing MFA.
- Applying least privilege.
- Restricting privileged IAM actions.
- Reviewing S3 permissions.
- Improving credential lifecycle management.

Detective improvements should improve visibility of suspicious activity.

Examples include:

- CloudTrail monitoring.
- GuardDuty findings.
- CloudWatch alarms.
- Monitoring unexpected access key creation.
- Monitoring unusual S3 object access.

### 8.5 Lessons Learned Review

The organisation should evaluate:

1. Whether the incident was detected promptly.
2. Whether the available evidence was sufficient.
3. Whether containment actions were appropriate.
4. Whether escalation responsibilities were clear.
5. Whether recovery procedures were effective.
6. Whether additional security controls are required.

### 8.6 Continuous Improvement

Security improvements should be assigned to responsible teams, prioritised according to risk, and tracked until completion.

The organisation should review the effectiveness of implemented controls periodically and update its incident response procedures as necessary.

## 9. SOC and GRC Responsibilities

### 9.1 SOC Analyst Responsibilities

The Security Operations Centre (SOC) team is responsible for identifying, investigating, and responding to security incidents.

Key responsibilities include:

- Monitoring AWS security alerts.
- Investigating suspicious IAM authentication activity.
- Analysing CloudTrail events.
- Identifying potentially compromised credentials.
- Preserving security evidence.
- Supporting incident containment and eradication.
- Escalating incidents according to organisational procedures.
- Documenting investigation findings.

### 9.2 Cloud Security Administrator Responsibilities

The Cloud Security Administrator supports technical incident response activities.

Responsibilities include:

- Reviewing IAM identities and permissions.
- Deactivating compromised access keys.
- Reviewing S3 bucket policies.
- Restoring approved security configurations.
- Supporting credential and session containment.
- Validating AWS security controls after recovery.

### 9.3 GRC Analyst Responsibilities

The Governance, Risk, and Compliance (GRC) team evaluates the governance, risk, and compliance implications of the incident.

Responsibilities include:

- Assessing business and compliance risks.
- Reviewing relevant security policies.
- Evaluating control effectiveness.
- Maintaining incident risk documentation.
- Supporting audit evidence collection.
- Tracking remediation actions.
- Reviewing applicable regulatory and contractual obligations.
- Supporting post-incident governance improvements.

### 9.4 Management Responsibilities

Management provides oversight and ensures that the organisation has sufficient resources to respond effectively.

Responsibilities include:

- Approving major incident response decisions where required.
- Reviewing significant business risks.
- Supporting resource allocation.
- Coordinating business continuity activities.
- Reviewing incident outcomes and remediation progress.

### 9.5 SOC and GRC Collaboration

SOC and GRC teams should work together throughout the incident lifecycle.

The SOC team provides technical evidence and investigation findings.

The GRC team uses those findings to evaluate risk exposure, control effectiveness, compliance obligations, and remediation progress.

This collaboration helps ensure that technical security incidents are translated into appropriate organisational risk management actions.

## 10. Executive Summary and Final Incident Assessment

### 10.1 Executive Summary

Triple S Technologies conducted a simulated AWS cloud security incident response exercise involving suspected compromise of an IAM identity.

The simulated evidence included repeated unsuccessful authentication attempts, a subsequent successful login, S3 resource enumeration, an S3 object retrieval event, and unexpected IAM access key creation.

The investigation identified potential unauthorised access to AWS resources and possible credential persistence.

The incident was provisionally classified as HIGH severity based on the available evidence.

No actual data breach, customer information exposure, or financial loss was confirmed by the simulation.

### 10.2 Key Investigation Findings

The exercise identified the following findings:

1. Multiple unsuccessful authentication attempts occurred.
2. A successful authentication followed the failed attempts.
3. The IAM identity accessed S3-related resources.
4. An S3 object retrieval event was recorded.
5. A new IAM access key was created.
6. Additional evidence would be required to establish the full extent of possible compromise.

### 10.3 Incident Response Actions

The recommended response included:

- Investigating the compromised IAM identity.
- Deactivating unauthorised access keys.
- Reviewing and restricting IAM permissions.
- Preserving CloudTrail and other security evidence.
- Reviewing S3 access policies.
- Investigating affected AWS resources.
- Validating security controls before service recovery.
- Improving IAM monitoring and incident response readiness.

### 10.4 Final Risk Assessment

The simulated incident presented significant risks to confidentiality, integrity, and business operations.

The most significant risks involved compromised IAM credentials, potential unauthorised S3 access, and possible persistence through newly created credentials.

The organisation should prioritise IAM governance, credential monitoring, S3 access restrictions, and effective incident response procedures.

### 10.5 Final Recommendations

Triple S Technologies should:

- Enforce MFA for privileged identities.
- Apply least-privilege IAM permissions.
- Monitor IAM access key creation.
- Configure appropriate CloudTrail management and data events.
- Use GuardDuty for threat detection.
- Protect security logs.
- Review S3 access permissions.
- Conduct regular incident response exercises.
- Track security remediation through GRC processes.

### 10.6 Overall Conclusion

This tabletop exercise demonstrated how AWS security evidence can be used to investigate suspicious activity, reconstruct an incident timeline, assess business impact, and develop appropriate response actions.

It also demonstrated the importance of collaboration between SOC analysts, cloud security administrators, GRC analysts, and management.

A structured incident response process improves organisational readiness, reduces security risks, and supports the protection of cloud-hosted business information.

**Assessment Status:** Documentation-based AWS cloud security incident response tabletop exercise completed. No live security incident or AWS compromise was performed.