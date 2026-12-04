# Triple S Technologies — AWS Governance, Risk & Compliance Assessment

**Project:** Day 21 — AWS Cybersecurity Portfolio
**Assessment Type:** Simulated AWS GRC Assessment
**Organisation:** Triple S Technologies
**Environment:** Fictional AWS Cloud Environment
**Prepared By:** Stephen Sankau Junior GRC Analyst
**Quiz score:** 10/10 (100%).
**Assessment result:** PASSED — Perfect score.
**Passing target:** 8/10 (80%).

---

## 1. Learning Objectives

### 1.1 Purpose of the Assessment

The purpose of this assessment is to evaluate the simulated AWS cloud environment of Triple S Technologies from a Governance, Risk and Compliance (GRC) perspective.

The assessment focuses on identifying security weaknesses, evaluating associated risks, reviewing existing security controls, and recommending practical improvements aligned with recognised cloud security practices.

### 1.2 Learning Objectives

By completing this assessment, I aim to demonstrate the ability to:

1. Explain the importance of governance, risk management and compliance in cloud security.
2. Identify weaknesses in AWS Identity and Access Management (IAM).
3. Evaluate data protection, encryption and storage security controls.
4. Assess AWS logging, monitoring and incident response capabilities.
5. Identify gaps in backup, recovery and business continuity controls.
6. Develop a structured risk register using likelihood and impact.
7. Recommend appropriate risk treatment and remediation measures.
8. Map AWS security controls to recognised security frameworks.
9. Identify audit evidence required to demonstrate control effectiveness.
10. Prepare a professional GRC assessment report with actionable recommendations.

### 1.3 Expected Outcomes

At the end of this assessment, I should be able to:

- Identify and document cloud security control weaknesses.
- Distinguish between inherent risk and residual risk.
- Prioritise security findings according to business impact.
- Recommend appropriate preventive, detective and corrective controls.
- Communicate security and compliance findings to technical teams and management.

### 1.4 Assessment Approach

This is a simulated, documentation-based assessment using fictional organisational information and hypothetical AWS security evidence.

No real AWS infrastructure is accessed or modified. Findings will be classified as confirmed, potential or requiring further evidence to avoid presenting assumptions as verified facts.

## 2. Organisation and AWS Environment Overview

### 2.1 Organisation Background

Triple S Technologies is a fictional technology company that provides digital services and cloud-based business solutions to customers.

The organisation uses Amazon Web Services (AWS) to support its business applications, store operational information, manage user access and maintain critical business services.

As the organisation increasingly depends on cloud infrastructure, maintaining effective security governance, risk management and compliance controls is essential.

### 2.2 Business Assets

The assessment considers the following hypothetical business assets:

| Asset | Business Purpose | Security Importance |
|---|---|---|
| Customer database | Stores customer information | Confidentiality and integrity |
| Financial records | Supports financial operations | Confidentiality and integrity |
| Employee accounts | Provides access to business systems | Identity and access protection |
| AWS infrastructure | Hosts business applications and services | Availability and security |
| Application data | Supports customer-facing services | Confidentiality, integrity and availability |
| Backup files | Supports business recovery | Availability and data protection |
| Security logs | Records account and system activity | Monitoring and accountability |

### 2.3 Simulated AWS Environment

The fictional AWS environment is assumed to contain the following services:

| AWS Service | Intended Purpose | Security Responsibility |
|---|---|---|
| AWS IAM | User and permission management | Access control and least privilege |
| Amazon S3 | Object storage | Data protection and access restrictions |
| AWS CloudTrail | API activity recording | Audit logging and investigation |
| Amazon GuardDuty | Threat detection | Suspicious activity identification |
| AWS Config | Resource configuration tracking | Configuration compliance |
| Amazon EC2 | Virtual server hosting | Infrastructure security |
| AWS Backup | Backup management | Data recovery and resilience |

These services are included as assessment scope assumptions. Their actual configuration and operational status have not been independently verified.

### 2.4 Key Security and Compliance Responsibilities

The organisation is expected to maintain:

1. Restricted access to business-critical AWS resources.
2. Strong authentication and appropriate MFA enforcement.
3. Protection of sensitive information through encryption and access restrictions.
4. Centralised security logging and monitoring.
5. Regular backup and recovery testing.
6. Documented incident response procedures.
7. Periodic security reviews and risk assessments.
8. Evidence demonstrating the effectiveness of implemented controls.

### 2.5 Assessment Assumptions and Limitations

This assessment uses a fictional AWS environment and hypothetical control scenarios.

The presence of an AWS service in the assessment scope does not confirm that the service is enabled, correctly configured or operating effectively.

Any control weakness identified during the exercise will be treated as a simulated finding unless supported by specific assessment evidence.

No actual customer data, production systems or AWS account credentials are used.

## 3. Assessment Scope and Methodology

### 3.1 Assessment Scope

The assessment covers the following AWS security and governance areas:

| Assessment Area | Scope |
|---|---|
| Identity and Access Management | IAM users, roles, policies, MFA and least privilege |
| Data Protection | S3 access restrictions, encryption and data handling |
| Logging and Monitoring | CloudTrail, GuardDuty and security event visibility |
| Infrastructure Security | EC2 security configuration and network exposure |
| Backup and Recovery | Backup policies, recovery procedures and testing |
| Incident Response | Incident identification, escalation and response readiness |
| Governance and Compliance | Security policies, accountability and audit evidence |

### 3.2 Assessment Methodology

The assessment follows a structured GRC approach:

1. Identify critical business assets and security requirements.
2. Identify relevant security controls.
3. Review hypothetical evidence and simulated security scenarios.
4. Identify control weaknesses and compliance gaps.
5. Evaluate risks using likelihood and impact.
6. Recommend appropriate risk treatment measures.
7. Map relevant controls to recognised security frameworks.
8. Identify evidence required for future audit verification.
9. Prepare an overall assessment and executive summary.

### 3.3 Risk Assessment Method

Risks will be evaluated using a qualitative 5 × 5 risk matrix.

**Likelihood scale**

| Score | Rating | Description |
|---|---|---|
| 1 | Rare | Very unlikely to occur |
| 2 | Unlikely | Could occur but not expected |
| 3 | Possible | May occur under certain conditions |
| 4 | Likely | Expected to occur in some circumstances |
| 5 | Almost Certain | Expected to occur frequently or imminently |

**Impact scale**

| Score | Rating | Description |
|---|---|---|
| 1 | Insignificant | Minimal operational effect |
| 2 | Minor | Limited disruption or loss |
| 3 | Moderate | Noticeable business impact |
| 4 | Major | Significant financial or operational consequences |
| 5 | Severe | Critical business disruption or major data compromise |

### 3.4 Risk Scoring Formula

Risk Score = Likelihood × Impact

| Risk Score | Risk Level |
|---|---|
| 1–4 | Low |
| 5–9 | Moderate |
| 10–16 | High |
| 17–25 | Critical |

The risk ratings are qualitative assessment estimates, not measured probabilities.

### 3.5 Finding Classification

Assessment findings will use the following classifications:

- **Confirmed:** Supported by specific evidence demonstrating a control weakness.
- **Potential:** Indicates a plausible security weakness that requires further investigation.
- **Not Verified:** Insufficient evidence exists to determine whether the control is implemented or effective.
- **Compliant:** Available evidence demonstrates that the assessed control meets the stated requirement within the assessment scope.

### 3.6 Assessment Limitations

This is a simulated assessment and does not constitute a formal independent audit or certification.

No live AWS configuration, organisational policy, customer record or production security log has been inspected.

Recommendations will be based on recognised security practices and the fictional scenarios documented in this report.

## 4. Security and Compliance Findings

### 4.1 Introduction

This section evaluates hypothetical security and compliance scenarios within the Triple S Technologies AWS environment.

The findings are designed to demonstrate how a GRC analyst identifies control weaknesses, evaluates available evidence and determines whether additional investigation is required.

All scenarios are simulated. They do not represent verified weaknesses in an actual AWS account.

### 4.2 Finding 1: Inadequate Privileged Access Controls

**Finding ID:** GRC-001

**Control Area:** Identity and Access Management

**Scenario:**

A hypothetical review identifies an administrator account with broad AWS permissions. The organisation has not provided evidence demonstrating that access is regularly reviewed or restricted according to job responsibilities.

**Potential Risk:**

Excessive permissions may allow an unauthorised or compromised account to modify critical resources, access sensitive information or disrupt business services.

**Expected Control:**

- Enforce least-privilege permissions.
- Require MFA for privileged access.
- Review permissions periodically.
- Remove unnecessary access.
- Use roles and temporary credentials where appropriate.

**Evidence Required:**

- IAM policy documents.
- IAM credential report.
- MFA configuration evidence.
- Access review records.
- Privileged account inventory.

**Finding Classification:** Potential — requires configuration evidence.

**Preliminary Risk Rating:** High.

### 4.3 Finding 2: Inadequate Amazon S3 Data Protection

**Finding ID:** GRC-002

**Control Area:** Data Protection

**Scenario:**

The organisation has not provided evidence confirming that S3 buckets containing sensitive business information have appropriate access restrictions and encryption settings.

**Potential Risk:**

Incorrectly configured storage permissions could expose confidential business information to unauthorised users.

**Expected Control:**

- Enable S3 Block Public Access where appropriate.
- Apply restrictive bucket policies.
- Enable encryption at rest.
- Review access permissions.
- Monitor changes to storage configurations.

**Evidence Required:**

- S3 Block Public Access settings.
- Bucket policy configurations.
- Encryption configuration reports.
- AWS Config compliance results.
- Storage access logs where applicable.

**Finding Classification:** Not Verified — configuration evidence unavailable.

**Preliminary Risk Rating:** High.

### 4.4 Finding 3: Incomplete Security Logging and Monitoring Evidence

**Finding ID:** GRC-003

**Control Area:** Security Monitoring and Audit Logging

**Scenario:**

The organisation has not provided evidence confirming that CloudTrail records management events across all relevant AWS regions or that security alerts are regularly reviewed.

**Potential Risk:**

Insufficient logging and monitoring may delay the detection and investigation of suspicious account activity.

**Expected Control:**

- Configure appropriate CloudTrail coverage.
- Protect log integrity and restrict access to log storage.
- Monitor security findings.
- Establish alert escalation procedures.
- Retain logs according to documented requirements.

**Evidence Required:**

- CloudTrail trail configuration.
- Multi-region trail settings.
- Log delivery evidence.
- GuardDuty findings and alert records.
- Security monitoring procedures.

**Finding Classification:** Not Verified — logging effectiveness requires validation.

**Preliminary Risk Rating:** High.

### 4.5 Finding 4: Insufficient Backup and Recovery Evidence

**Finding ID:** GRC-004

**Control Area:** Business Continuity and Disaster Recovery

**Scenario:**

The organisation has not supplied documented evidence demonstrating that critical AWS workloads and business data are backed up regularly or that restoration procedures are tested.

**Potential Risk:**

A system failure, accidental deletion or security incident could cause prolonged service disruption or permanent data loss.

**Expected Control:**

- Define backup schedules.
- Protect backup access.
- Establish retention requirements.
- Document recovery objectives.
- Perform periodic restoration tests.

**Evidence Required:**

- AWS Backup plans.
- Backup job reports.
- Backup vault access policies.
- Recovery test records.
- Documented Recovery Time Objectives (RTO) and Recovery Point Objectives (RPO).

**Finding Classification:** Not Verified — operational evidence unavailable.

**Preliminary Risk Rating:** High.

### 4.6 Finding 5: Inadequate Incident Response Readiness Evidence

**Finding ID:** GRC-005

**Control Area:** Incident Response

**Scenario:**

The organisation has not supplied evidence confirming that its incident response plan is formally approved, regularly reviewed or tested through simulated security exercises.

**Potential Risk:**

A delayed or poorly coordinated response could increase the impact of a cybersecurity incident.

**Expected Control:**

- Maintain an approved incident response plan.
- Define incident escalation responsibilities.
- Establish communication procedures.
- Preserve investigation evidence.
- Conduct periodic incident response exercises.

**Evidence Required:**

- Approved incident response policy.
- Incident response playbooks.
- Incident registers.
- Exercise and simulation reports.
- Lessons-learned documentation.

**Finding Classification:** Not Verified — documentation and testing evidence required.

**Preliminary Risk Rating:** Moderate.

### 4.7 Consolidated Findings Summary

| Finding ID | Control Area | Classification | Preliminary Risk |
|---|---|---|---|
| GRC-001 | Privileged Access | Potential | High |
| GRC-002 | S3 Data Protection | Not Verified | High |
| GRC-003 | Logging and Monitoring | Not Verified | High |
| GRC-004 | Backup and Recovery | Not Verified | High |
| GRC-005 | Incident Response | Not Verified | Moderate |

### 4.8 Analyst Observation

The absence of supporting evidence does not automatically establish that a security control has failed.

The organisation should provide the requested configuration records, operational reports and approved policies before final audit conclusions are made.

The preliminary risk ratings represent assessment priorities based on potential business impact and must be validated through further evidence collection.

## 5. Risk Register

### 5.1 Purpose of the Risk Register

The risk register provides a structured record of identified cybersecurity risks affecting the simulated AWS environment of Triple S Technologies.

It helps management understand potential threats, evaluate their business impact, assign priorities and establish appropriate risk treatment actions.

The risk scores in this register are preliminary estimates based on the hypothetical scenarios described in this assessment.

### 5.2 Risk Register

| Risk ID | Identified Risk | Likelihood | Impact | Score | Risk Level |
|---|---|---:|---:|---:|---|
| R-001 | Excessive privileged AWS permissions | 4 | 5 | 20 | Critical |
| R-002 | Potential exposure of sensitive S3 data | 3 | 5 | 15 | High |
| R-003 | Inadequate security logging and monitoring | 4 | 4 | 16 | High |
| R-004 | Insufficient backup and recovery assurance | 3 | 5 | 15 | High |
| R-005 | Inadequate incident response readiness | 3 | 4 | 12 | High |

### 5.3 Risk Analysis

**R-001: Excessive Privileged AWS Permissions**

- Likelihood: 4 — Likely.
- Impact: 5 — Severe.
- Risk Score: 20 — Critical.
- Business Impact: Unauthorised administrative actions could compromise critical AWS resources.
- Priority: Immediate review of privileged access and permission assignments.

**R-002: Potential Exposure of Sensitive S3 Data**

- Likelihood: 3 — Possible.
- Impact: 5 — Severe.
- Risk Score: 15 — High.
- Business Impact: Unauthorised access to confidential customer or business information could result in financial and reputational damage.
- Priority: Validate bucket access restrictions and encryption settings.

**R-003: Inadequate Security Logging and Monitoring**

- Likelihood: 4 — Likely.
- Impact: 4 — Major.
- Risk Score: 16 — High.
- Business Impact: Suspicious activities may remain undetected, delaying investigation and response.
- Priority: Verify CloudTrail coverage and security monitoring procedures.

**R-004: Insufficient Backup and Recovery Assurance**

- Likelihood: 3 — Possible.
- Impact: 5 — Severe.
- Risk Score: 15 — High.
- Business Impact: Critical business data and services may not be recoverable within acceptable timeframes.
- Priority: Review backup policies and request restoration test evidence.

**R-005: Inadequate Incident Response Readiness**

- Likelihood: 3 — Possible.
- Impact: 4 — Major.
- Risk Score: 12 — High.
- Business Impact: Delayed incident response may increase operational disruption and financial losses.
- Priority: Review incident response documentation and testing records.

### 5.4 Risk Prioritisation

Based on the preliminary risk scores, the recommended priority order is:

1. R-001 — Excessive privileged AWS permissions.
2. R-003 — Inadequate security logging and monitoring.
3. R-002 — Potential exposure of sensitive S3 data.
4. R-004 — Insufficient backup and recovery assurance.
5. R-005 — Inadequate incident response readiness.

### 5.5 Risk Register Limitations

The likelihood and impact values are illustrative professional assessment estimates, not results derived from live AWS telemetry or independently verified incidents.

Risk owners, treatment deadlines and residual risk scores will be established during the risk treatment process.

Management should review and approve the final risk ratings before they are adopted as official organisational risk records.

## 6. Risk Treatment and Remediation Recommendations

### 6.1 Purpose of Risk Treatment

Risk treatment involves selecting appropriate actions to reduce, transfer, avoid or formally accept identified risks.

Triple S Technologies should prioritise risks according to their potential business impact, likelihood and importance to critical operations.

### 6.2 The Four Risk Treatment Strategies

**1. Risk Mitigation**

Risk mitigation involves implementing security controls to reduce the likelihood or impact of a risk.

Example:
- Remove unnecessary AWS administrator permissions.
- Enforce MFA for privileged users.
- Enable appropriate S3 encryption and access restrictions.
- Improve CloudTrail monitoring.

**2. Risk Avoidance**

Risk avoidance involves discontinuing an activity or removing a condition that creates an unacceptable risk.

Example:
- Disable an unnecessary publicly accessible service.
- Remove an unused AWS resource that exposes sensitive information.
- Stop using an insecure process until appropriate safeguards are implemented.

**3. Risk Transfer**

Risk transfer involves shifting some financial or contractual consequences of a risk to another party.

Example:
- Obtain appropriate cybersecurity insurance.
- Establish contractual security responsibilities with cloud service providers.
- Use third-party services with clearly defined security obligations.

Risk transfer does not eliminate the organisation's responsibility for protecting its data and systems.

**4. Risk Acceptance**

Risk acceptance involves formally acknowledging a risk and approving its retention within the organisation's defined risk tolerance.

Example:
- Management accepts a low-level risk where the cost of additional controls exceeds the expected benefit.
- The decision is documented, approved by an authorised risk owner and reviewed periodically.

Critical risks should not be accepted without appropriate management review and documented justification.

### 6.3 Risk Treatment Plan

| Risk ID | Recommended Treatment | Proposed Security Action | Priority |
|---|---|---|---|
| R-001 | Mitigate | Enforce least privilege, review administrator permissions and require MFA | Critical |
| R-002 | Mitigate | Validate S3 access restrictions, encryption and public access settings | High |
| R-003 | Mitigate | Verify CloudTrail coverage and establish security alert monitoring | High |
| R-004 | Mitigate | Implement backup schedules and conduct restoration tests | High |
| R-005 | Mitigate | Approve incident response procedures and conduct response exercises | High |

### 6.4 Detailed Remediation Recommendations

**R-001: Privileged Access Management**

Recommended actions:
1. Review all privileged IAM users and roles.
2. Remove unnecessary administrator permissions.
3. Apply least-privilege IAM policies.
4. Enforce MFA for privileged access.
5. Review privileged access periodically.
6. Document approval for administrative access.

**R-002: S3 Data Protection**

Recommended actions:
1. Review all S3 bucket permissions.
2. Enable Block Public Access where appropriate.
3. Configure encryption at rest.
4. Review bucket policies and access permissions.
5. Monitor changes to sensitive storage configurations.
6. Document data classification and handling requirements.

**R-003: Security Logging and Monitoring**

Recommended actions:
1. Verify CloudTrail management event coverage.
2. Review multi-region trail configuration where required.
3. Restrict access to security logs.
4. Enable and review GuardDuty findings.
5. Establish alert escalation procedures.
6. Document log retention requirements.

**R-004: Backup and Recovery**

Recommended actions:
1. Identify critical business data and workloads.
2. Define Recovery Time Objectives (RTO) and Recovery Point Objectives (RPO).
3. Establish appropriate backup schedules.
4. Restrict access to backup resources.
5. Conduct periodic restoration tests.
6. Document recovery test results.

**R-005: Incident Response Readiness**

Recommended actions:
1. Establish an approved incident response plan.
2. Define incident roles and responsibilities.
3. Document escalation and communication procedures.
4. Establish evidence preservation procedures.
5. Conduct incident response simulations.
6. Document lessons learned and corrective actions.

### 6.5 Risk Ownership and Accountability

Each identified risk should have an assigned owner responsible for coordinating treatment activities and reporting progress.

| Risk ID | Suggested Risk Owner | Responsibility |
|---|---|---|
| R-001 | IAM Administrator | Privileged access governance |
| R-002 | Cloud Security Engineer | Storage security |
| R-003 | SOC Analyst | Security monitoring |
| R-004 | Infrastructure Manager | Backup and recovery |
| R-005 | Incident Response Lead | Incident response readiness |

These are proposed roles for the fictional organisation, not confirmed appointments.

### 6.6 Residual Risk

Residual risk is the level of risk remaining after security controls and treatment measures have been implemented.

The organisation should reassess likelihood and impact after remediation to determine whether the remaining risk is acceptable.

No residual risk scores are assigned at this stage because the proposed controls have not been implemented or independently tested.

### 6.7 Management Approval

Risk treatment decisions should be reviewed and approved by authorised management or designated risk owners.

Evidence of approval, implementation, testing and periodic review should be retained to support governance and future audits.

## 7. AWS Security Control Mapping

### 7.1 Purpose of Security Control Mapping

Security control mapping connects organisational security requirements and AWS technical controls to recognised cybersecurity frameworks.

It helps organisations demonstrate how security practices support governance, risk management, compliance and continuous improvement.

This assessment uses the following reference frameworks:

1. NIST Cybersecurity Framework (CSF) 2.0.
2. CIS Amazon Web Services Foundations Benchmark.
3. ISO/IEC 27001:2022.

These frameworks provide reference guidance. Their inclusion does not establish that Triple S Technologies is certified or compliant.

### 7.2 NIST Cybersecurity Framework 2.0 Mapping

The NIST CSF 2.0 contains six core functions:

| NIST Function | Purpose | Example AWS Security Application |
|---|---|---|
| Govern | Establish cybersecurity strategy, responsibilities and oversight | AWS security policies, risk ownership and governance |
| Identify | Understand assets, risks and business context | AWS Config inventory and risk assessments |
| Protect | Implement safeguards against cybersecurity threats | IAM, MFA and S3 encryption |
| Detect | Identify cybersecurity events and suspicious activity | CloudTrail and GuardDuty |
| Respond | Take action when cybersecurity incidents occur | Incident response procedures and investigation |
| Recover | Restore services and operations after incidents | AWS Backup and recovery testing |

### 7.3 CIS AWS Foundations Benchmark Mapping

The CIS AWS Foundations Benchmark provides security configuration recommendations for AWS environments.

Relevant control areas include:

| Security Area | Example Control Objective | AWS Service |
|---|---|---|
| Identity and Access Management | Restrict privileged access and strengthen authentication | IAM |
| Logging | Record and retain account activity | CloudTrail |
| Monitoring | Detect suspicious account and resource activity | GuardDuty |
| Networking | Restrict unnecessary network exposure | Amazon VPC |
| Data Protection | Protect stored information | Amazon S3 |

The applicable benchmark version and individual recommendations should be checked before conducting a formal compliance assessment.

### 7.4 ISO/IEC 27001:2022 Mapping

ISO/IEC 27001:2022 provides requirements for establishing, implementing, maintaining and continually improving an Information Security Management System (ISMS).

Relevant Annex A control areas include:

| ISO Control | Control Area | Example Application |
|---|---|---|
| 5.15 | Access Control | Restrict access to AWS resources |
| 5.16 | Identity Management | Manage user identities and access lifecycle |
| 5.17 | Authentication Information | Protect authentication credentials |
| 5.23 | Information Security for Use of Cloud Services | Establish cloud security responsibilities |
| 8.15 | Logging | Maintain appropriate security logs |
| 8.16 | Monitoring Activities | Monitor systems for suspicious activity |
| 8.24 | Use of Cryptography | Protect sensitive information through encryption |
| 8.13 | Information Backup | Maintain and protect backups |

This mapping is illustrative. Formal ISO/IEC 27001 conformity requires assessment of the complete applicable ISMS requirements and relevant controls.

### 7.5 Consolidated Security Control Mapping

| Identified Risk | AWS Security Control | NIST CSF 2.0 Function | ISO/IEC 27001 Reference |
|---|---|---|---|
| R-001: Excessive permissions | IAM least privilege and MFA | Protect | 5.15, 5.16, 5.17 |
| R-002: S3 data exposure | S3 access restrictions and encryption | Protect | 8.24 |
| R-003: Inadequate monitoring | CloudTrail and GuardDuty | Detect | 8.15, 8.16 |
| R-004: Backup weaknesses | AWS Backup and restoration testing | Recover | 8.13 |
| R-005: Incident response readiness | Incident response procedures | Respond | 5.24, 5.26 |

### 7.6 Governance and Compliance Considerations

Triple S Technologies should:

1. Establish documented security policies.
2. Assign ownership for security controls.
3. Maintain an organisational risk register.
4. Review security controls periodically.
5. Retain evidence supporting control effectiveness.
6. Monitor changes in security and compliance requirements.
7. Conduct internal assessments and corrective actions.
8. Continually improve its security governance programme.

### 7.7 Control Mapping Limitations

Control mapping demonstrates relationships between security practices and framework requirements.

A mapped control is not automatically implemented, effective or compliant.

The organisation must obtain supporting evidence, evaluate control design and operating effectiveness, and document any identified gaps before making formal compliance claims.

## 8. Audit Evidence Requirements

### 8.1 Purpose of Audit Evidence

Audit evidence consists of records, configurations, reports and other information used to demonstrate whether security controls are appropriately designed and operating effectively.

For the Triple S Technologies AWS assessment, evidence collection is necessary to validate identified findings and support accurate compliance conclusions.

Evidence must be relevant, reliable, sufficiently detailed and traceable to the control being assessed.

### 8.2 Evidence Collection Requirements

| Control Area | Required Evidence | Purpose |
|---|---|---|
| IAM Security | IAM policies, credential reports and MFA configuration | Verify identity and access controls |
| S3 Data Protection | Bucket policies, Block Public Access and encryption settings | Verify storage protection |
| Logging | CloudTrail trail configuration and log delivery records | Verify audit logging |
| Threat Detection | GuardDuty findings and monitoring records | Verify threat detection |
| Infrastructure Security | Security group rules and network configuration | Evaluate network exposure |
| Backup and Recovery | AWS Backup plans and restoration test reports | Verify recovery readiness |
| Incident Response | Approved response plans and exercise reports | Verify incident preparedness |
| Governance | Security policies, risk registers and management approvals | Verify governance arrangements |

### 8.3 Evidence Quality Criteria

The assessor should evaluate evidence using the following criteria:

**1. Relevance**

Evidence must directly relate to the security control or requirement being assessed.

**2. Reliability**

Evidence should originate from trustworthy sources, such as AWS configuration records, system-generated reports or approved organisational documentation.

**3. Completeness**

Evidence should provide sufficient information to support the assessment conclusion.

**4. Accuracy**

Evidence should correctly represent the actual configuration or operational activity being reviewed.

**5. Timeliness**

Evidence should be current enough to demonstrate the control's status during the assessment period.

**6. Traceability**

Evidence should have identifiable references, collection dates, ownership and links to the relevant assessment finding.

### 8.4 Evidence Collection and Handling Procedure

The following procedure should be followed:

1. Identify the control requiring assessment.
2. Define the evidence needed to verify the control.
3. Request evidence from the responsible control owner.
4. Record the evidence source and collection date.
5. Review evidence for relevance, reliability and completeness.
6. Compare the evidence against the applicable security requirement.
7. Document observations and assessment conclusions.
8. Record evidence references in the audit working papers.
9. Escalate missing, incomplete or inconsistent evidence.
10. Store evidence securely with appropriate access restrictions.

### 8.5 Evidence Register

| Evidence ID | Control Area | Requested Evidence | Status |
|---|---|---|---|
| E-001 | IAM Security | IAM policies and MFA configuration | Requested — simulated |
| E-002 | S3 Protection | Bucket policies and encryption settings | Requested — simulated |
| E-003 | Logging | CloudTrail configuration and log records | Requested — simulated |
| E-004 | Threat Detection | GuardDuty findings and monitoring records | Requested — simulated |
| E-005 | Network Security | Security group and VPC configuration | Requested — simulated |
| E-006 | Backup and Recovery | Backup plans and restoration reports | Requested — simulated |
| E-007 | Incident Response | Approved response plan and exercise records | Requested — simulated |
| E-008 | Governance | Policies and risk management records | Requested — simulated |

### 8.6 Evidence Integrity and Confidentiality

Audit evidence may contain sensitive organisational information and must be handled securely.

Recommended safeguards include:

- Restrict access to authorised personnel.
- Avoid exposing credentials, access keys or confidential customer information.
- Maintain appropriate evidence retention procedures.
- Preserve original evidence where required.
- Document any changes or transformations made to evidence.
- Use secure storage and approved sharing methods.

### 8.7 Evidence Limitations

The evidence listed in this section represents documentation requested for a simulated assessment.

No actual AWS configuration exports, production logs or organisational records have been collected or independently validated.

Therefore, the evidence register must not be interpreted as proof that the listed controls are implemented or effective.

### 8.8 Analyst Conclusion

Reliable audit evidence is essential for making defensible security and compliance conclusions.

A GRC analyst should distinguish between management statements, requested evidence, reviewed evidence and independently verified control effectiveness.

## 9. Overall GRC Assessment and Executive Summary

### 9.1 Executive Summary

This assessment evaluates the governance, risk and compliance posture of the fictional Triple S Technologies AWS environment.

The assessment focuses on identity and access management, data protection, security monitoring, infrastructure security, backup and recovery, and incident response readiness.

Five hypothetical security findings were documented, with preliminary risk ratings ranging from High to Critical.

The most significant identified risk concerns excessive privileged AWS permissions, which received a preliminary risk score of 20 (Critical).

Other assessment priorities include S3 data protection, security logging and monitoring, backup assurance, and incident response readiness.

However, the assessment is based on simulated scenarios and does not include independent verification of a live AWS environment.

Consequently, the findings should be treated as preliminary assessment observations rather than confirmed production security failures.

### 9.2 Overall Assessment Results

| Assessment Area | Assessment Observation | Status |
|---|---|---|
| IAM Security | Privileged access controls require further evidence | Potential concern |
| S3 Data Protection | Encryption and access restrictions require verification | Not Verified |
| Logging and Monitoring | Logging coverage and monitoring effectiveness require verification | Not Verified |
| Backup and Recovery | Backup and restoration evidence is required | Not Verified |
| Incident Response | Approved plans and exercise records are required | Not Verified |
| Governance | Risk ownership and supporting governance records require review | Requires verification |

### 9.3 Key Risks Requiring Management Attention

The following priorities are recommended:

**Priority 1 — Privileged Access Security**

Review privileged AWS permissions, enforce appropriate MFA and establish periodic access reviews.

**Priority 2 — Data Protection**

Verify S3 access restrictions, encryption configurations and protection of sensitive business information.

**Priority 3 — Security Monitoring**

Validate CloudTrail coverage, GuardDuty monitoring and security alert escalation procedures.

**Priority 4 — Business Continuity**

Verify backup schedules, recovery objectives and restoration testing.

**Priority 5 — Incident Response**

Review incident response documentation, responsibilities and simulation exercises.

### 9.4 Management Recommendations

Management should:

1. Assign accountable owners to all identified risks.
2. Prioritise remediation according to risk severity.
3. Request supporting evidence for all unverified controls.
4. Establish realistic remediation deadlines.
5. Approve risk treatment decisions.
6. Track corrective actions until completion.
7. Conduct periodic security control reviews.
8. Require evidence demonstrating that implemented controls operate effectively.

### 9.5 Proposed Management Action Plan

| Action | Suggested Owner | Proposed Target |
|---|---|---|
| Review privileged AWS access | IAM Administrator | Within 7 days |
| Validate S3 security configurations | Cloud Security Engineer | Within 14 days |
| Verify logging and monitoring | SOC Analyst | Within 14 days |
| Review backup and recovery controls | Infrastructure Manager | Within 30 days |
| Review incident response readiness | Incident Response Lead | Within 30 days |

These are proposed planning targets for the fictional organisation, not actual remediation commitments.

### 9.6 Overall GRC Conclusion

The simulated assessment identifies several important areas requiring management attention and further evidence collection.

The organisation should prioritise privileged access governance, data protection, security monitoring and business continuity.

The assessment also demonstrates that effective GRC requires more than implementing technical security controls. Organisations must establish clear ownership, maintain documented policies, collect reliable audit evidence and continuously evaluate control effectiveness.

A final compliance conclusion cannot be reached without reviewing actual AWS configurations, operational records and approved organisational policies.

### 9.7 Professional Analyst Statement

As the assessing junior GRC analyst, I recommend that Triple S Technologies establish a structured security governance programme supported by regular risk assessments, documented control ownership, evidence-based audits and continuous improvement.

The organisation should treat this assessment as a starting point for improving its AWS security governance and compliance posture.

## 10. Analyst Reflection and Knowledge Assessment

### 10.1 Practical Skills Demonstrated

Through this simulated AWS GRC assessment, I demonstrated the ability to:

1. Identify potential cloud security control weaknesses.
2. Distinguish between confirmed findings and unverified control conditions.
3. Assess cybersecurity risks using likelihood and impact.
4. Develop a structured risk register.
5. Recommend appropriate risk treatment strategies.
6. Map AWS security controls to recognised frameworks.
7. Identify and evaluate audit evidence requirements.
8. Prepare management-level security recommendations.
9. Communicate assessment limitations and findings professionally.

### 10.2 Key Lessons Learned

The assessment reinforced several important GRC principles:

- Security governance requires clear responsibilities and management oversight.
- Risk assessments help organisations prioritise security investments.
- Least privilege reduces unnecessary access to critical resources.
- Audit evidence is essential for defensible compliance conclusions.
- Security frameworks provide structured guidance for control implementation.
- Risk treatment requires accountability and management approval.
- Continuous monitoring and periodic reviews support security improvement.

### 10.3 Professional Development Reflection

This exercise improved my understanding of how cloud security, governance, risk management and compliance work together.

It also strengthened my ability to approach security assessments from both technical and business perspectives.

As an aspiring cybersecurity professional pursuing SOC Analyst and GRC opportunities, I recognise the importance of combining technical knowledge with documentation, analytical thinking, risk communication and evidence-based decision-making.

### 10.4 Knowledge Assessment

The knowledge assessment contains 10 multiple-choice questions covering the major concepts addressed in this report.

**Passing target:** 8/10 (80%).

### 10.5 Assessment Results

**Quiz score:** Pending completion.

**Assessment result:** Pending completion.

### 10.6 Final Analyst Reflection

A successful GRC assessment should not rely on assumptions or unsupported management statements.

A professional analyst must collect reliable evidence, identify control weaknesses, assess risks objectively, recommend practical improvements and communicate findings clearly.

This assessment represents a simulated portfolio exercise and does not constitute a formal independent audit or compliance certification.