# Day 26: AWS Security Architecture Review and Hardening

## 1. Learning Objectives

By completing this exercise, I aim to:

1. Understand the fundamental principles of secure AWS architecture.
2. Identify common security weaknesses in AWS cloud environments.
3. Evaluate IAM configurations and access control mechanisms.
4. Assess network security using Amazon VPC, security groups, and network ACLs.
5. Review data protection controls, including S3 security and encryption.
6. Understand the importance of AWS CloudTrail, GuardDuty, and CloudWatch.
7. Recommend security hardening measures based on identified risks.
8. Apply security architecture review principles from both SOC and GRC perspectives.

### Expected Outcome

Develop practical skills in reviewing AWS security architecture, identifying misconfigurations, evaluating security risks, and recommending appropriate security improvements.

**Assessment Type:** Documentation-based practical simulation.

**Environment:** Hypothetical AWS cloud environment.

**Cost:** Free — no live AWS resources required.

## 2. AWS Security Architecture Fundamentals

### 2.1 Introduction

AWS security architecture refers to the design and implementation of security controls that protect cloud infrastructure, applications, identities, networks, and data.

A secure AWS environment should follow the AWS Well-Architected Framework's Security Pillar and the principle of security by design.

### 2.2 Core Security Principles

**1. Least Privilege**

Users, applications, and services should receive only the permissions necessary to perform their assigned responsibilities.

**2. Defence in Depth**

Multiple security controls should protect AWS resources so that failure of one control does not expose the entire environment.

**3. Strong Identity Management**

IAM policies, MFA, roles, and access reviews should be used to control access to AWS resources.

**4. Data Protection**

Sensitive information should be protected through encryption, access restrictions, secure storage, and appropriate data lifecycle controls.

**5. Continuous Monitoring**

Security activities should be monitored to identify suspicious behaviour, policy changes, and potential security incidents.

**6. Secure Network Design**

Public-facing and internal resources should be separated using VPC architecture, public and private subnets, security groups, and network ACLs.

### 2.3 Important AWS Security Services

| AWS Service | Security Purpose |
|---|---|
| AWS IAM | Identity and access management |
| AWS CloudTrail | Records AWS API activity |
| Amazon GuardDuty | Detects potential threats |
| Amazon CloudWatch | Monitoring and alerting |
| AWS Config | Tracks resource configurations and compliance |
| Amazon S3 | Secure object storage |
| AWS KMS | Manages encryption keys |
| Amazon VPC | Provides network isolation |

### 2.4 Shared Responsibility Model

AWS operates under a shared responsibility model.

- **AWS responsibility — Security OF the cloud:** Physical data centres, hardware, networking infrastructure, and underlying cloud infrastructure.
- **Customer responsibility — Security IN the cloud:** IAM permissions, data protection, operating system configuration, application security, and customer-managed network configurations.

The customer's responsibilities vary depending on the AWS service being used.

### 2.5 Security Architecture Review Perspective

A security architecture review evaluates whether the organisation's cloud environment has appropriate controls to protect its resources.

From a SOC perspective, the review helps identify weaknesses that could lead to security incidents.

From a GRC perspective, it helps evaluate security controls, compliance requirements, risk exposure, and remediation priorities.

## 3. Simulated AWS Environment Overview

### 3.1 Organisation Background

For this assessment, I will use a fictional organisation called **Triple S Technologies**.

The organisation operates a cloud-based business environment using AWS services to host applications, manage sensitive business information, and support internal operations.

### 3.2 Simulated AWS Architecture

The environment consists of the following components:

| Component | Purpose |
|---|---|
| Amazon VPC | Provides an isolated cloud network |
| Public Subnet | Hosts internet-facing resources |
| Private Subnet | Hosts internal application and database resources |
| Amazon EC2 | Runs application workloads |
| AWS IAM | Manages user and service permissions |
| Amazon S3 | Stores business documents and application data |
| AWS CloudTrail | Records account activity |
| Amazon GuardDuty | Detects suspicious activity |
| Amazon CloudWatch | Supports monitoring and alerting |
| AWS KMS | Supports encryption key management |

### 3.3 Security Architecture Assumptions

The assessment uses the following hypothetical conditions:

1. Some IAM permissions may be broader than necessary.
2. MFA enforcement may be inconsistent across user accounts.
3. Network security rules may permit unnecessary access.
4. S3 bucket configurations may require additional review.
5. Encryption settings may not be consistently applied.
6. Security monitoring may have gaps in coverage.

These conditions are assessment assumptions, not confirmed vulnerabilities.

### 3.4 Assessment Scope

The review will focus on five major security areas:

- Identity and access management.
- Network security and segmentation.
- Data protection and encryption.
- Logging, monitoring, and threat detection.
- Security configuration and compliance.

### 3.5 Assessment Methodology

The assessment will use a documentation-based review approach:

1. Identify important AWS resources and security boundaries.
2. Review simulated security configurations.
3. Identify potential weaknesses and misconfigurations.
4. Evaluate likelihood and business impact.
5. Assign risk ratings.
6. Recommend practical security hardening measures.

**Assessment limitation:** No live AWS resources are accessed or modified. All configurations and findings are hypothetical learning scenarios.

## 4. AWS Security Architecture Assessment

### 4.1 Identity and Access Management Assessment

**Area Reviewed:** AWS IAM

**Simulated Observation:**

Some IAM users and roles may have excessive permissions, while MFA enforcement is inconsistent.

**Security Risks:**
- Unauthorised access to AWS resources.
- Privilege escalation opportunities.
- Increased impact of compromised credentials.

**Recommended Hardening Measures:**
- Apply least-privilege IAM policies.
- Enforce MFA for human users.
- Prefer IAM roles and temporary credentials over long-term access keys.
- Review unused IAM identities and access keys.
- Enable appropriate monitoring of IAM changes.

**Risk Rating:** High

### 4.2 Network Security Assessment

**Area Reviewed:** Amazon VPC, Security Groups, and Network ACLs.

**Simulated Observation:**

Some security groups may permit unnecessary inbound access, while public and private workloads may not be adequately separated.

**Security Risks:**
- Unnecessary exposure of application services.
- Unauthorised network access.
- Increased attack surface.

**Recommended Hardening Measures:**
- Restrict inbound access to approved sources and required ports.
- Avoid unrestricted administrative access from the internet.
- Place internal databases in private subnets.
- Review network ACLs and security group rules.
- Use appropriate network segmentation.

**Risk Rating:** High

### 4.3 Data Protection Assessment

**Area Reviewed:** Amazon S3 and AWS KMS.

**Simulated Observation:**

Some storage configurations may not consistently enforce encryption or sufficiently restrict access to sensitive business information.

**Security Risks:**
- Unauthorised disclosure of confidential information.
- Exposure of sensitive business documents.
- Potential compliance violations.

**Recommended Hardening Measures:**
- Enable S3 Block Public Access where appropriate.
- Apply restrictive bucket policies.
- Enable encryption at rest using appropriate S3 encryption options.
- Use AWS KMS where customer-managed encryption keys are required.
- Review access permissions and object-sharing configurations.

**Risk Rating:** High

### 4.4 Logging and Monitoring Assessment

**Area Reviewed:** CloudTrail, GuardDuty, and CloudWatch.

**Simulated Observation:**

Security monitoring may not cover all relevant AWS activities, and alerting for suspicious behaviour may be insufficient.

**Security Risks:**
- Delayed detection of suspicious activity.
- Incomplete investigation evidence.
- Increased incident response time.

**Recommended Hardening Measures:**
- Enable and review CloudTrail management event logging.
- Configure S3 object-level data events where required.
- Enable GuardDuty in supported AWS environments.
- Configure CloudWatch alarms for important security events.
- Protect log storage against unauthorised modification or deletion.

**Risk Rating:** Medium

### 4.5 Security Configuration and Compliance Assessment

**Area Reviewed:** AWS Config and security configuration management.

**Simulated Observation:**

The organisation may lack consistent configuration reviews and documented security compliance checks.

**Security Risks:**
- Security misconfigurations remaining undetected.
- Failure to meet applicable security requirements.
- Weak audit evidence and accountability.

**Recommended Hardening Measures:**
- Use AWS Config rules to evaluate supported resource configurations.
- Establish regular security configuration reviews.
- Document control ownership and remediation activities.
- Maintain evidence of security control effectiveness.

**Risk Rating:** Medium

### 4.6 Overall Assessment Summary

The hypothetical assessment identifies five areas requiring attention:

1. IAM permissions and authentication controls.
2. Network segmentation and access restrictions.
3. Data protection and encryption.
4. Security logging and monitoring.
5. Configuration management and compliance.

These observations require validation before being treated as confirmed vulnerabilities.

## 5. AWS Security Risk Register

### 5.1 Risk Assessment Methodology

The assessment uses a simple 5 × 5 risk matrix.

- **Likelihood:** 1 (Rare) to 5 (Almost Certain).
- **Impact:** 1 (Insignificant) to 5 (Severe).
- **Risk Score:** Likelihood × Impact.

### 5.2 Risk Classification

| Risk Score | Classification |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

### 5.3 Identified Risks

| Risk ID | Identified Risk | Likelihood | Impact | Score | Rating |
|---|---|---:|---:|---:|---|
| AWS-001 | Excessive IAM permissions | 4 | 5 | 20 | Critical |
| AWS-002 | Inconsistent MFA enforcement | 4 | 4 | 16 | High |
| AWS-003 | Overly permissive network rules | 3 | 5 | 15 | High |
| AWS-004 | Weak S3 access and encryption controls | 3 | 5 | 15 | High |
| AWS-005 | Insufficient security monitoring | 3 | 4 | 12 | High |
| AWS-006 | Inconsistent configuration compliance checks | 3 | 3 | 9 | Medium |

### 5.4 Risk Prioritisation

**Priority 1 — Critical**

AWS-001: Excessive IAM permissions.

The organisation should immediately review privileged identities and remove unnecessary permissions.

**Priority 2 — High**

AWS-002 to AWS-005.

The organisation should strengthen authentication, network access restrictions, data protection, and security monitoring.

**Priority 3 — Medium**

AWS-006.

The organisation should establish consistent configuration monitoring and compliance reviews.

### 5.5 Risk Management Conclusion

The simulated assessment identifies excessive IAM permissions as the highest-priority risk.

The organisation should prioritise remediation according to potential business impact, exposure, and likelihood.

All risk scores are illustrative assessment estimates and require validation against actual organisational evidence.

## 6. AWS Security Hardening and Remediation Plan

### 6.1 IAM Security Hardening

**Objective:** Strengthen identity security and prevent unauthorised access.

Recommended actions:

1. Apply least-privilege permissions to IAM users and roles.
2. Enforce MFA for human users.
3. Replace unnecessary long-term access keys with temporary credentials.
4. Review privileged accounts and administrative permissions.
5. Remove unused users, roles, and access keys.
6. Monitor IAM policy changes and access key creation.

**Expected Outcome:** Reduced risk of credential compromise and privilege misuse.

### 6.2 Network Security Hardening

**Objective:** Reduce unnecessary network exposure.

Recommended actions:

1. Review inbound and outbound security group rules.
2. Restrict administrative access to approved sources.
3. Place databases and internal workloads in private subnets.
4. Review network ACL configurations.
5. Apply network segmentation based on workload requirements.
6. Regularly review internet-facing resources.

**Expected Outcome:** Reduced attack surface and improved network isolation.

### 6.3 Data Protection Hardening

**Objective:** Protect sensitive business information.

Recommended actions:

1. Enable S3 Block Public Access where appropriate.
2. Review bucket policies and access control lists.
3. Enforce suitable encryption at rest.
4. Use AWS KMS for customer-managed keys where required.
5. Apply least-privilege access to stored objects.
6. Enable S3 versioning where appropriate for recovery requirements.

**Expected Outcome:** Improved confidentiality, integrity, and recoverability of business data.

### 6.4 Logging and Monitoring Hardening

**Objective:** Improve visibility and detection of suspicious activities.

Recommended actions:

1. Enable CloudTrail management event logging.
2. Configure S3 data events for sensitive buckets where required.
3. Enable GuardDuty and review security findings.
4. Configure CloudWatch alarms for important security events.
5. Protect log storage and restrict access.
6. Establish procedures for investigating security alerts.

**Expected Outcome:** Faster detection, improved investigation capability, and stronger incident response readiness.

### 6.5 Configuration and Compliance Hardening

**Objective:** Maintain secure and consistent AWS configurations.

Recommended actions:

1. Configure AWS Config rules for relevant security requirements.
2. Review AWS security configurations regularly.
3. Document security control owners.
4. Track identified weaknesses until remediation is verified.
5. Retain evidence of security reviews and corrective actions.

**Expected Outcome:** Improved configuration governance, accountability, and audit readiness.

### 6.6 Remediation Priorities

| Priority | Remediation Activity | Target |
|---|---|---|
| Critical | Review and restrict excessive IAM permissions | Immediate |
| High | Enforce MFA and strengthen network access controls | Short term |
| High | Review S3 access and encryption settings | Short term |
| High | Improve logging and monitoring coverage | Short term |
| Medium | Establish configuration compliance reviews | Planned |

**Note:** Remediation targets are proposed planning priorities, not completed actions or guaranteed deadlines.

## 7. Security Monitoring and SOC Detection Strategy

### 7.1 Monitoring Objectives

The organisation should establish continuous security monitoring to detect suspicious activities, investigate potential threats, and support timely incident response.

The monitoring strategy should focus on:

- Unauthorised access attempts.
- Privilege escalation activities.
- Suspicious IAM changes.
- Unusual network traffic.
- Unauthorised S3 access.
- Changes to critical security configurations.

### 7.2 Important Security Events to Monitor

| Security Event | Monitoring Source | SOC Concern |
|---|---|---|
| Repeated failed console logins | CloudTrail | Possible brute-force activity |
| Successful login without expected MFA | CloudTrail | Possible account compromise |
| CreateAccessKey | CloudTrail | Potential unauthorised credential creation |
| AttachUserPolicy | CloudTrail | Possible privilege escalation |
| Unusual S3 GetObject activity | CloudTrail S3 data events | Potential unauthorised data access |
| Unusual network activity | VPC Flow Logs | Potential suspicious communication |
| GuardDuty threat finding | GuardDuty | Potential malicious activity |

### 7.3 SOC Alert Investigation Workflow

When a security alert is generated, the SOC analyst should:

1. Validate the alert and identify the affected AWS resource.
2. Examine relevant CloudTrail and monitoring records.
3. Identify the IAM identity, source IP, event time, and activity.
4. Compare the activity against expected user behaviour.
5. Determine whether the activity is suspicious or authorised.
6. Assess potential business impact.
7. Escalate confirmed or high-risk incidents.
8. Document investigation evidence and recommended actions.

### 7.4 Example Detection Scenario

**Scenario:** An IAM user normally accesses AWS during business hours but suddenly creates a new access key after several failed console login attempts.

**Potential Indicators:**
- Multiple failed authentication attempts.
- Unexpected successful login.
- Unusual access key creation.
- Additional privilege changes.

**SOC Response:**
- Review CloudTrail events and identity details.
- Verify the activity with the account owner or authorised administrator.
- Investigate whether the new access key was subsequently used.
- Assess whether unauthorised access occurred.
- Escalate and contain the incident when evidence supports compromise.

### 7.5 Detection Limitations

An individual security event does not automatically prove malicious activity.

For example, CreateAccessKey may be legitimate administrative activity. An S3 GetObject event indicates an object retrieval request, but does not alone establish that confidential information was successfully exposed.

The SOC analyst must correlate multiple events, examine context, and preserve evidence before drawing conclusions.

### 7.6 Expected SOC Outcomes

An effective monitoring strategy should improve:

- Early detection of security threats.
- Investigation accuracy.
- Incident escalation.
- Evidence preservation.
- Security visibility and response readiness.

## 8. GRC Assessment and Security Control Mapping

### 8.1 GRC Assessment Objectives

The GRC assessment evaluates whether the organisation's AWS security controls are appropriately designed, implemented, monitored, and supported by evidence.

The assessment focuses on:

- Security governance and accountability.
- Risk identification and treatment.
- Access control and identity management.
- Data protection and confidentiality.
- Security monitoring and incident response.
- Compliance evidence and audit readiness.

### 8.2 Security Control Mapping

| Security Area | Security Control | AWS Service or Feature | GRC Purpose |
|---|---|---|---|
| Identity Management | Least privilege | AWS IAM | Reduce unauthorised access risk |
| Authentication | MFA | IAM MFA | Strengthen authentication |
| Network Security | Network segmentation | Amazon VPC | Restrict unnecessary access |
| Data Protection | Encryption at rest | Amazon S3 and AWS KMS | Protect sensitive information |
| Logging | API activity recording | AWS CloudTrail | Support accountability and investigations |
| Threat Detection | Threat monitoring | Amazon GuardDuty | Improve threat detection |
| Configuration Management | Configuration evaluation | AWS Config | Support control monitoring |
| Monitoring | Alerts and metrics | Amazon CloudWatch | Improve operational oversight |

### 8.3 Governance Responsibilities

The organisation should establish clear ownership for security controls.

**Management:**
- Approves security policies and risk treatment plans.
- Provides resources for security improvements.
- Reviews significant security risks.

**SOC Team:**
- Monitors security events.
- Investigates suspicious activity.
- Escalates incidents and preserves evidence.

**GRC Team:**
- Maintains risk registers.
- Evaluates control effectiveness.
- Coordinates compliance assessments.
- Tracks remediation activities.
- Maintains audit evidence.

**Cloud Engineering Team:**
- Implements approved security configurations.
- Maintains AWS infrastructure.
- Remediates technical weaknesses.
- Supports security testing and validation.

### 8.4 Audit Evidence Requirements

Examples of evidence that may support an AWS security assessment include:

1. IAM policies and permission review records.
2. MFA enforcement evidence.
3. Security group and network ACL configurations.
4. S3 bucket policies and encryption settings.
5. CloudTrail configuration and sample logs.
6. GuardDuty findings and investigation records.
7. AWS Config compliance evaluation results.
8. Remediation tickets and management approvals.

Evidence should be dated, attributable, protected against unauthorised modification, and retained according to organisational requirements.

### 8.5 Compliance Considerations

The organisation should identify the regulatory and contractual requirements applicable to its operations.

Depending on the organisation and jurisdiction, relevant frameworks may include:

- ISO/IEC 27001.
- NIST Cybersecurity Framework.
- CIS AWS Foundations Benchmark.
- Applicable privacy and data protection legislation.

Using an AWS security service does not automatically establish compliance. The organisation must demonstrate that relevant controls are appropriately implemented and operating effectively.

### 8.6 GRC Assessment Conclusion

The simulated review highlights the importance of combining technical security controls with governance, accountability, risk management, and audit evidence.

Effective GRC practices help ensure that AWS security improvements are documented, monitored, and aligned with business requirements.

## 9. Security Validation and Effectiveness Assessment

### 9.1 Purpose of Security Validation

Security validation determines whether recommended security controls have been implemented correctly and whether they reduce the identified risks.

A recommendation should not be considered successfully implemented until appropriate evidence confirms its effectiveness.

### 9.2 Security Validation Checklist

| Security Control | Validation Activity | Expected Evidence |
|---|---|---|
| IAM least privilege | Review IAM policies and permissions | Approved policies and access review records |
| MFA enforcement | Verify MFA configuration for human users | MFA configuration evidence |
| Network restrictions | Review security group and network ACL rules | Approved network rules |
| S3 data protection | Review bucket policies and encryption settings | Bucket configuration evidence |
| CloudTrail logging | Confirm required management events are recorded | CloudTrail event evidence |
| S3 data events | Verify data event logging for selected sensitive buckets | Recorded S3 object-level events |
| GuardDuty | Review detector status and findings | GuardDuty configuration and findings |
| AWS Config | Review applicable configuration evaluations | Compliance evaluation records |

### 9.3 Security Control Effectiveness

Controls should be assessed using the following criteria:

**Design Effectiveness:** Is the security control appropriately designed to address the identified risk?

**Implementation Effectiveness:** Has the control been correctly configured and deployed?

**Operating Effectiveness:** Is the control functioning consistently over time?

### 9.4 Validation Scenario

**Scenario:** The organisation reports that excessive IAM permissions have been remediated.

A security reviewer should:

1. Obtain the updated IAM policy.
2. Compare permissions against the user's job responsibilities.
3. Check whether unnecessary administrative permissions were removed.
4. Review access approval records.
5. Verify that monitoring is configured for important IAM changes.
6. Record the validation outcome.

**Expected Result:** The reviewer can demonstrate that permissions are appropriately restricted and supported by evidence.

### 9.5 Remediation Tracking

Each identified risk should have:

- A unique risk identifier.
- A designated control owner.
- An agreed remediation action.
- A target completion date.
- Supporting implementation evidence.
- A validation result.
- A documented residual risk decision where applicable.

### 9.6 Overall Validation Conclusion

Security hardening is an ongoing process rather than a one-time activity.

Regular reviews, technical validation, monitoring, and documented evidence help maintain the security of AWS environments and support continuous improvement.

## 10. Executive Summary and Final Security Assessment

### 10.1 Executive Summary

This assessment reviewed the hypothetical AWS security architecture of Triple S Technologies.

The review examined identity and access management, network security, data protection, logging and monitoring, and security configuration management.

The simulated assessment identified several potential security weaknesses, including excessive IAM permissions, inconsistent MFA enforcement, overly permissive network rules, weaknesses in S3 security configurations, and insufficient security monitoring.

These findings indicate areas requiring security improvement and further validation.

### 10.2 Key Assessment Findings

The most significant identified risks include:

1. **Excessive IAM Permissions:** Unnecessary permissions could increase the impact of compromised credentials.
2. **Inconsistent MFA Enforcement:** Weak authentication controls could expose user accounts to unauthorised access.
3. **Network Security Weaknesses:** Unnecessary network exposure could increase the attack surface.
4. **Data Protection Weaknesses:** Inadequate storage access restrictions or encryption could expose sensitive information.
5. **Insufficient Monitoring:** Limited visibility could delay detection and investigation of security incidents.

### 10.3 Overall Risk Assessment

The assessment identified one Critical risk, four High risks, and one Medium risk.

Excessive IAM permissions received the highest illustrative risk score and should be prioritised for remediation.

The organisation should also strengthen authentication, network restrictions, data protection, and continuous monitoring.

### 10.4 Strategic Recommendations

Management should prioritise the following actions:

- Strengthen IAM governance and enforce least privilege.
- Enforce MFA for human identities.
- Review and restrict unnecessary network access.
- Improve S3 security and encryption controls.
- Strengthen CloudTrail, GuardDuty, and CloudWatch monitoring.
- Establish regular AWS configuration and compliance reviews.
- Track remediation activities and validate control effectiveness.

### 10.5 Final Assessment Conclusion

The simulated AWS security architecture review demonstrates how technical security assessments can support risk management, security operations, and governance.

A combination of preventive, detective, and corrective controls is essential for maintaining a secure cloud environment.

From a SOC perspective, effective monitoring and investigation improve threat detection and incident response.

From a GRC perspective, risk assessments, control mapping, remediation tracking, and audit evidence support accountability and compliance.

**Assessment Limitation:** This report is based entirely on a hypothetical AWS environment. No live AWS infrastructure was accessed, tested, or modified. All findings and risk scores are illustrative and require verification before being treated as actual organisational security findings.