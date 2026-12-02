# Day 13 – AWS Security Monitoring and Incident Response

## Organisation
Triple S Technologies

## Analyst Role
Junior SOC Analyst

## 1. Learning Objectives

By the end of this practical exercise, I should be able to:

1. Explain the purpose of AWS security monitoring.
2. Identify the roles of CloudTrail, GuardDuty, Security Hub and CloudWatch.
3. Recognise suspicious authentication and IAM activities.
4. Analyse AWS security events and correlate related activities.
5. Identify possible credential compromise and privilege escalation.
6. Explain the stages of the incident response lifecycle.
7. Assess security risks and recommend appropriate containment and recovery actions.
8. Document investigation findings in a professional SOC incident response report.

## 2. Introduction to AWS Security Monitoring

### 2.1 What Is Security Monitoring?

Security monitoring is the continuous collection, observation and analysis of system, network, application and user activity to identify suspicious behaviour, security weaknesses and potential incidents.

In an AWS environment, security monitoring helps organisations understand activities occurring within their cloud infrastructure, detect unusual behaviour and respond to potential threats before they cause significant damage.

### 2.2 Importance of AWS Security Monitoring

AWS security monitoring helps organisations:

- Detect suspicious account logins and authentication failures.
- Identify unauthorised IAM permission changes.
- Monitor access to cloud resources.
- Detect unusual API activity.
- Investigate possible credential compromise.
- Identify potential data exposure.
- Maintain visibility into cloud security events.
- Support incident response and compliance requirements.

### 2.3 Example of Suspicious AWS Activity

Consider the following simulated sequence:

1. An IAM user successfully logs in without MFA.
2. The user creates a new access key.
3. The user receives the `AdministratorAccess` policy.
4. The user performs unusual API operations.

Individually, some of these activities may be legitimate. However, when correlated, they form a suspicious sequence that deserves investigation.

A SOC analyst should examine the identity, timestamps, source addresses, API events and authorisation records before determining whether an incident has occurred.

### 2.4 Role of a SOC Analyst

A SOC analyst monitors security alerts, investigates suspicious activities, correlates evidence, assesses potential business impact and recommends appropriate incident response actions.

The analyst must distinguish between suspicious indicators and confirmed security incidents.

## 3. AWS Security Monitoring Services

### 3.1 AWS CloudTrail

AWS CloudTrail records account activity and API actions performed within an AWS environment.

It helps security analysts investigate:

- Who performed an action.
- What API action was performed.
- When the action occurred.
- The source IP address associated with the request.
- Whether an API request succeeded or failed, where the event records that information.

**SOC use case:** Investigating suspicious IAM changes, unusual console logins and unexpected API activity.

### 3.2 Amazon GuardDuty

Amazon GuardDuty is a threat detection service that analyses supported AWS data sources to identify potentially malicious activity and suspicious behaviour.

It generates security findings that help analysts investigate threats such as:

- Suspicious credential usage.
- Potential cryptocurrency mining activity.
- Unusual network communication.
- Possible reconnaissance activity.
- Potentially compromised AWS resources.

**SOC use case:** Investigating a GuardDuty finding that identifies potentially suspicious activity involving an EC2 instance.

### 3.3 AWS Security Hub

AWS Security Hub provides a centralised view of security findings from supported AWS services and integrations.

It helps organisations:

- Consolidate security findings.
- Prioritise security issues.
- Assess security posture.
- Monitor compliance against supported security standards.
- Track security improvements.

**SOC use case:** Reviewing and prioritising security findings across an AWS environment.

### 3.4 Amazon CloudWatch

Amazon CloudWatch collects and monitors metrics, logs and other operational data from AWS resources and applications.

It supports:

- Log collection and monitoring.
- Metrics monitoring.
- Alarm configuration.
- Notifications based on defined conditions.
- Operational and security-related monitoring workflows.

**SOC use case:** Monitoring authentication-related log patterns and triggering alerts when configured thresholds are exceeded.

### 3.5 Comparison of AWS Monitoring Services

| Service | Primary Purpose |
|---|---|
| CloudTrail | Records AWS account activity and API events |
| GuardDuty | Detects potential threats and suspicious activity |
| Security Hub | Centralises findings and assesses security posture |
| CloudWatch | Monitors metrics, logs and alarms |

### 3.6 How the Services Work Together

These services provide complementary security capabilities.

For example, GuardDuty may generate a suspicious activity finding. A SOC analyst can use CloudTrail to investigate related API activity, review findings in Security Hub and use CloudWatch for relevant log monitoring and alerting.

Together, these services improve visibility, investigation and incident response across an AWS environment.

## 4. Identifying Suspicious AWS Activities

### 4.1 Common Indicators of Suspicious AWS Activity

A SOC analyst should monitor AWS environments for unusual activities that may indicate compromised credentials, unauthorised access or security misconfiguration.

Common indicators include:

1. **Repeated failed login attempts:** Multiple authentication failures may indicate password guessing or brute-force attempts.
2. **Successful login without MFA:** Authentication without MFA increases exposure if a password is compromised.
3. **Unexpected access key creation:** New access keys may provide additional programmatic access to an AWS account.
4. **Unauthorised IAM policy changes:** Unexpected attachment of powerful policies may indicate privilege escalation.
5. **Unusual API activity:** Unexpected AWS API operations may indicate reconnaissance or unauthorised resource changes.
6. **Unusual S3 activity:** Unexpected bucket listing, object access or permission changes may indicate potential data exposure.
7. **Unusual source addresses:** Authentication or API activity from unfamiliar addresses may require further investigation.

### 4.2 Example of Suspicious Activity

Consider this simulated sequence:

| Time | Activity |
|---|---|
| 09:00 | Successful login without MFA |
| 09:03 | New access key created |
| 09:05 | AdministratorAccess attached |
| 09:07 | S3 buckets listed |
| 09:10 | Failed login from a different source address |

The combination of events is more concerning than any individual event.

### 4.3 Security Analyst Investigation Approach

When suspicious AWS activity is detected, an analyst should:

- Identify the affected IAM user or role.
- Establish an accurate event timeline.
- Review CloudTrail records.
- Examine source addresses and authentication details.
- Investigate IAM permissions and policy changes.
- Correlate related events.
- Verify whether the activity was authorised.
- Assess potential impact and recommend appropriate response actions.

### 4.4 Important Investigation Principle

An unusual login, unfamiliar IP address or powerful IAM policy does not independently prove malicious activity.

A professional SOC analyst must correlate available evidence, verify authorisation and distinguish confirmed facts from assumptions.

## 5. Understanding Incident Response

### 5.1 What Is Incident Response?

Incident response is the organised process of identifying, investigating, containing, eradicating and recovering from security incidents.

Its purpose is to reduce the impact of security threats, protect organisational resources, restore normal operations and prevent similar incidents from happening again.

### 5.2 Objectives of Incident Response

An effective incident response process aims to:

- Detect security incidents as early as possible.
- Determine the nature and scope of an incident.
- Limit damage to systems and sensitive information.
- Remove malicious activity and unauthorised access.
- Restore affected systems securely.
- Preserve evidence for investigation.
- Identify improvements to prevent recurrence.

### 5.3 Roles of a SOC Analyst During Incident Response

A SOC analyst contributes by:

1. Monitoring alerts and identifying suspicious activities.
2. Collecting and analysing relevant security evidence.
3. Correlating events to establish an incident timeline.
4. Assessing the severity and potential business impact.
5. Escalating confirmed or high-risk incidents.
6. Recommending containment and recovery actions.
7. Documenting findings and lessons learned.

### 5.4 Example: Suspected AWS IAM Compromise

If an AWS IAM identity logs in without MFA, creates an access key and receives unexpected administrator permissions, the SOC analyst should investigate the sequence.

The analyst should verify whether the changes were authorised, inspect the identity's permissions, examine access key activity and determine whether sensitive resources were accessed.

If unauthorised activity is confirmed or strongly suspected, appropriate containment measures should be coordinated according to the organisation's incident response procedures.

## 6. AWS Incident Response Lifecycle

### 6.1 Preparation

Preparation involves establishing the people, processes and tools needed to handle security incidents effectively.

Activities include:

- Establishing incident response procedures.
- Configuring security monitoring services.
- Enforcing MFA and least-privilege access.
- Maintaining secure backups.
- Defining incident escalation procedures.
- Training security personnel.

### 6.2 Detection and Analysis

This phase involves identifying suspicious activity and determining whether a security incident has occurred.

Activities include:

- Reviewing GuardDuty findings.
- Investigating CloudTrail events.
- Monitoring CloudWatch logs and alarms.
- Correlating authentication and IAM events.
- Identifying affected identities and resources.
- Assessing incident severity and potential impact.

### 6.3 Containment

Containment aims to prevent further damage while preserving evidence.

Possible actions include:

- Deactivating suspicious access keys.
- Restricting compromised IAM identities.
- Revoking relevant active sessions.
- Isolating affected EC2 instances where appropriate.
- Blocking confirmed malicious communication.
- Preserving investigation evidence.

### 6.4 Eradication

Eradication involves removing the root cause and eliminating unauthorised access.

Activities include:

- Removing unauthorised IAM policies.
- Deleting or deactivating compromised credentials.
- Removing malicious resources or software.
- Correcting security misconfigurations.
- Addressing the original vulnerability.

### 6.5 Recovery

Recovery involves restoring affected services and returning systems to secure operation.

Activities include:

- Restoring systems from trusted backups where necessary.
- Verifying IAM permissions.
- Confirming that affected resources are secure.
- Restoring authorised services.
- Monitoring for recurring suspicious activity.

### 6.6 Lessons Learned

After an incident, the organisation should review its response and identify opportunities for improvement.

Activities include:

- Documenting the incident timeline.
- Reviewing the effectiveness of containment.
- Identifying gaps in security controls.
- Improving monitoring and detection rules.
- Updating incident response procedures.
- Providing security awareness training.

### 6.7 Incident Response Lifecycle Summary

| Phase | Main Objective |
|---|---|
| Preparation | Establish readiness |
| Detection and Analysis | Identify and investigate threats |
| Containment | Limit further damage |
| Eradication | Remove the threat and root cause |
| Recovery | Restore secure operations |
| Lessons Learned | Improve future response |

**Note:** This is a practical six-stage learning model. Incident response frameworks may group or organise these activities differently.

## 7. Practical Security Incident Investigation

### 7.1 Investigation Scenario

Triple S Technologies' SOC team received an alert indicating that the AWS IAM identity `contractor.user` may have been compromised.

The simulated security logs contained a successful console login without MFA, access key creation, attachment of the `AdministratorAccess` policy, S3 bucket enumeration and a later failed login from a different source address.

The objective was to investigate the events, identify potential privilege escalation, assess the risk and recommend appropriate incident response actions.

### 7.2 Investigation Environment

- Organisation: Triple S Technologies
- Analyst Role: Junior SOC Analyst
- Investigation Type: Simulated AWS IAM Security Incident
- Evidence Source: Synthetic security event log
- Log File: `day13-iam-incident-events.log`
- Investigation Date: 2 December 2026

### 7.3 Evidence Collection and Log Analysis

The following Linux commands were used to inspect and analyse the simulated log file.

**1. Count the log records**

```bash
wc -l 04-Cloud-Security/day13-iam-incident-events.log
```

**2. Display the complete log**

```bash
cat -n 04-Cloud-Security/day13-iam-incident-events.log
```

**3. Identify authentication events**

```bash
grep 'CONSOLE_LOGIN' 04-Cloud-Security/day13-iam-incident-events.log
```

**4. Identify access key creation and privilege changes**

```bash
grep -E 'CREATE_ACCESS_KEY|ATTACH_USER_POLICY' 04-Cloud-Security/day13-iam-incident-events.log
```

**5. Identify S3 enumeration and identity verification**

```bash
grep -E 'LIST_BUCKETS|GET_CALLER_IDENTITY' 04-Cloud-Security/day13-iam-incident-events.log
```

**6. Count successful and failed events**

```bash
grep -c 'outcome=SUCCESS' 04-Cloud-Security/day13-iam-incident-events.log
grep -c 'outcome=FAILED' 04-Cloud-Security/day13-iam-incident-events.log
```

**7. Identify events involving MFA**

```bash
grep 'mfa=false' 04-Cloud-Security/day13-iam-incident-events.log
```

### 7.4 Investigation Methodology

The investigation followed these steps:

1. Confirmed the number of available log records.
2. Identified the affected IAM identity.
3. Reviewed authentication events and MFA status.
4. Investigated access key creation.
5. Identified the attachment of `AdministratorAccess`.
6. Examined subsequent AWS API activity.
7. Compared source addresses and timestamps.
8. Assessed potential security impact.
9. Developed appropriate containment and recovery recommendations.

### 7.5 Investigation Questions

The following questions guided the investigation:

- Which event provides the strongest indication of possible privilege escalation?
- Why is successful authentication without MFA concerning?
- What risks are associated with unexpected access key creation?
- What should be verified before confirming account compromise?
- Which containment actions would be appropriate if the activity were unauthorised?
- What additional evidence would help establish whether sensitive data was accessed?

### 7.6 Evidence Handling and Limitations

All records used in this exercise are synthetic training data rather than actual AWS CloudTrail records.

The source addresses `198.51.100.42` and `203.0.113.77` belong to reserved documentation IP ranges. They must not be treated as real attacker addresses.

The exercise demonstrates command-line log analysis and SOC investigation methodology. It does not represent a live AWS security incident or an actual SIEM deployment.

## 8. Investigation Findings

### 8.1 Summary of Evidence

The simulated investigation identified six events associated with the IAM identity `contractor.user` on 2 December 2026.

- Total events: 6
- Successful events: 5
- Failed events: 1
- Successful console login without MFA: 1
- Access key creation: 1
- AdministratorAccess policy attachment: 1
- S3 bucket listing: 1
- Caller identity verification: 1

### 8.2 Key Findings

**Finding 1: Successful console login without MFA**

At 09:00:12 UTC, `contractor.user` successfully authenticated to the AWS Management Console without MFA. This raises concern about the security of the account's authentication process.

**Finding 2: Access key creation**

At 09:03:20 UTC, an access key was successfully created for `contractor.user`. This could provide an additional method of programmatic access and may create a persistence risk if the activity was unauthorised.

**Finding 3: Privilege escalation**

At 09:05:44 UTC, the `AdministratorAccess` policy was successfully attached to `contractor.user`. This is the strongest indicator of possible privilege escalation because the policy grants extensive administrative permissions.

**Finding 4: S3 bucket enumeration**

At 09:07:10 UTC, the identity successfully performed a bucket-listing operation. This indicates resource discovery but does not prove that objects were read, downloaded or exfiltrated.

**Finding 5: AWS identity verification**

At 09:08:35 UTC, the identity successfully performed a caller identity verification operation.

**Finding 6: Failed console login**

At 09:10:18 UTC, another console login attempt failed from a different source IP address. This warrants investigation but does not independently prove account compromise.

### 8.3 Evidence Limitations

- The records are synthetic training data, not native AWS CloudTrail JSON.
- The source IP addresses are reserved documentation addresses and do not identify real attackers.
- The original permissions and authorisation status of `contractor.user` have not been established.
- The actual status and subsequent use of the created access key have not been verified.
- Bucket listing does not establish that S3 object data was accessed or exfiltrated.
- The investigation cannot conclusively establish account compromise from the available records alone.

### 8.4 Preliminary Conclusion

The sequence of a successful console login without MFA, access key creation, and attachment of `AdministratorAccess` presents a high-risk pattern consistent with possible credential compromise and privilege escalation.

Further validation through CloudTrail, IAM configuration, access key activity, and organisational change records is required before confirming an incident.

## 9. Risk Assessment and Recommendations

### 9.1 Risk Assessment

**Preliminary Risk Level: HIGH**

The incident is classified as high risk because the simulated evidence shows several potentially dangerous activities occurring within approximately ten minutes.

| Risk Indicator | Potential Impact |
|---|---|
| Successful login without MFA | Increased risk of unauthorised account access |
| Access key creation | Potential persistent programmatic access |
| AdministratorAccess attachment | Potential extensive administrative control |
| S3 bucket enumeration | Potential discovery of sensitive storage resources |
| Failed login from a different IP | Additional authentication activity requiring investigation |

**Potential Business Impact**

If the activities were unauthorised, potential consequences could include:

- Unauthorised access to cloud infrastructure.
- Exposure of sensitive business information.
- Modification of IAM permissions and security controls.
- Creation of additional credentials or unauthorised resources.
- Financial losses

## 10. Incident Response Report

### 10.1 Incident Report

**To:** SOC Team Leader, Triple S Technologies  
**From:** Junior SOC Analyst  
**Subject:** High-Risk IAM Activity – Suspected Contractor Account Compromise  
**Date:** 2 December 2026  
**Incident Status:** Under Investigation  
**Preliminary Severity:** High

### Executive Summary

A simulated AWS security monitoring alert prompted an investigation into suspicious activity associated with the IAM identity `contractor.user`.

The investigation identified a successful console login without MFA, followed by access key creation and attachment of the `AdministratorAccess` policy. Subsequent activity included S3 bucket enumeration and AWS caller identity verification.

A later console login attempt from a different documentation IP address failed.

This sequence presents indicators consistent with possible credential compromise and privilege escalation. However, the available synthetic evidence does not establish that the activity was malicious or unauthorised.

### Incident Timeline (UTC)

| Time | Event |
|---|---|
| 09:00:12 | Successful console login without

## 11. Lessons Learned

### 11.1 Key Lessons

1. **MFA is essential:** Requiring multi-factor authentication reduces the risk of unauthorised access through compromised passwords.
2. **Least privilege matters:** IAM identities should receive only the permissions necessary to perform their responsibilities.
3. **Access key monitoring is important:** Unexpected access key creation can indicate potential persistence and should trigger investigation.
4. **Privilege changes require monitoring:** Attaching powerful policies such as `AdministratorAccess` should be tightly controlled and monitored.
5. **Event correlation improves detection:** Analysing authentication, IAM and resource activity together provides better visibility than investigating isolated events.
6. **Evidence must be validated:** Suspicious activity should not automatically be treated as confirmed compromise.
7. **Incident response requires documentation:** Clear timelines, evidence limitations and containment recommendations support effective security investigations.

### 11.2 Improvements for Triple S Technologies

- Enforce MFA for human identities

## 12. Analyst Reflection

### 12.1 Personal Reflection

This investigation improved my understanding of AWS security monitoring, IAM security and incident response.

I learned how to identify suspicious authentication activity, recognise potential privilege escalation, investigate access key creation and correlate related events to establish an incident timeline.

I also learned the importance of distinguishing suspicious indicators from confirmed security incidents. A SOC analyst must validate evidence, understand its limitations and recommend proportionate response actions.

This practical exercise strengthened my ability to approach AWS security incidents systematically and communicate findings through a structured incident response report.

### 12.2 Skills Demonstrated

- AWS IAM security analysis.
- CloudTrail event investigation concepts.
- Authentication and MFA analysis.
- Privilege escalation detection.
- Access key security investigation.
- Incident risk assessment.
- Incident response recommendations.
- Security reporting and documentation.