# Day 25: AWS Security Posture Assessment and Continuous Improvement

## 1. Learning Objectives

By the end of this assessment, I will be able to:

1. Explain the purpose of an AWS security posture assessment.
2. Identify common AWS security misconfigurations and control weaknesses.
3. Evaluate IAM, network, logging, monitoring, and data protection controls.
4. Assess security risks using likelihood and impact.
5. Recommend appropriate security remediation measures.
6. Develop continuous security monitoring and improvement strategies.
7. Document security findings and communicate recommendations to technical and management teams.

## 2. Project Overview

This project presents a simulated AWS security posture assessment for Triple S Technologies.

The assessment evaluates the organisation's cloud security configuration, identifies potential weaknesses, determines associated risks, and recommends security improvements.

The simulated AWS environment includes:

- AWS Identity and Access Management (IAM)
- Amazon Virtual Private Cloud (VPC)
- Amazon Simple Storage Service (S3)
- Amazon EC2
- AWS CloudTrail
- Amazon GuardDuty
- Amazon CloudWatch

**Assessment approach:** Documentation-based simulation using fictional security findings. No live AWS environment is accessed or modified.

**Primary focus:** Preventive security controls, detective security controls, risk assessment, remediation, and continuous improvement.

## 3. Assessment Scope and Methodology

### 3.1 Assessment Scope

The assessment covers the following AWS security domains:

| Security Domain | Assessment Focus |
|---|---|
| IAM | User permissions, MFA, access keys, and least privilege |
| Network Security | VPC configuration, security groups, and network exposure |
| Data Protection | S3 bucket access, encryption, and data protection |
| Logging and Monitoring | CloudTrail, GuardDuty, and CloudWatch |
| Compute Security | EC2 security configuration and patch management |
| Incident Readiness | Detection, escalation, response, and recovery capabilities |

### 3.2 Assessment Methodology

The assessment follows these stages:

1. Identify critical AWS assets and security domains.
2. Review simulated security configurations and evidence.
3. Identify security weaknesses and control gaps.
4. Evaluate the likelihood and potential impact of each finding.
5. Assign risk ratings based on the assessment results.
6. Recommend appropriate corrective actions.
7. Establish continuous monitoring and improvement measures.

### 3.3 Assessment Limitations

This is a simulated security assessment. The findings represent hypothetical configuration weaknesses and are not verified vulnerabilities in a live AWS environment.

The assessment does not include live penetration testing, production configuration changes, or actual access to organisational data.

All recommendations should be validated against the organisation's actual AWS architecture and security requirements before implementation.

## 4. Simulated AWS Security Findings

The assessment identified the following hypothetical security weaknesses within the Triple S Technologies AWS environment.

### 4.1 IAM Security Weaknesses

**Finding IAM-001: Missing Multi-Factor Authentication**

- Observation: Some IAM users do not have MFA enabled.
- Security weakness: Accounts may be more vulnerable if passwords are compromised.
- Potential impact: Unauthorised access to AWS resources.
- Recommended action: Enforce MFA for human users, particularly privileged accounts.

**Finding IAM-002: Excessive IAM Permissions**

- Observation: A user account has permissions beyond its operational requirements.
- Security weakness: Violates the principle of least privilege.
- Potential impact: Unauthorised modification or access to sensitive resources.
- Recommended action: Review IAM policies and implement least-privilege permissions.

### 4.2 Network Security Weaknesses

**Finding NET-001: Overly Permissive Security Group**

- Observation: A simulated EC2 security group allows unnecessary inbound access from broad IP ranges.
- Security weakness: Increases exposure of cloud resources.
- Potential impact: Unauthorised network access and potential exploitation of exposed services.
- Recommended action: Restrict inbound traffic to approved IP ranges and required ports.

### 4.3 Data Protection Weaknesses

**Finding DATA-001: Inadequate S3 Bucket Access Restrictions**

- Observation: A simulated S3 bucket has an overly permissive access policy.
- Security weakness: Sensitive objects may be accessible to unauthorised principals.
- Potential impact: Confidentiality breaches and potential data exposure.
- Recommended action: Apply restrictive bucket policies, enable Block Public Access where appropriate, and review access permissions.

### 4.4 Logging and Monitoring Weaknesses

**Finding LOG-001: Incomplete CloudTrail Monitoring**

- Observation: The simulated environment does not consistently monitor all relevant AWS account activity.
- Security weakness: Important security events may go undetected.
- Potential impact: Delayed incident detection and incomplete investigation evidence.
- Recommended action: Enable appropriate CloudTrail management event logging, configure required S3 data event logging, and monitor critical activities.

### 4.5 Compute Security Weaknesses

**Finding EC2-001: Inadequate Patch Management**

- Observation: Some simulated EC2 instances are not covered by a consistent security patching process.
- Security weakness: Known vulnerabilities may remain unaddressed.
- Potential impact: Increased risk of system compromise and service disruption.
- Recommended action: Establish regular vulnerability assessment and security patch management procedures.

### 4.6 Summary of Identified Findings

| Finding ID | Security Domain | Identified Weakness |
|---|---|---|
| IAM-001 | IAM | Missing MFA |
| IAM-002 | IAM | Excessive permissions |
| NET-001 | Network | Overly permissive security group |
| DATA-001 | Data Protection | Inadequate S3 access restrictions |
| LOG-001 | Monitoring | Incomplete CloudTrail monitoring |
| EC2-001 | Compute | Inadequate patch management |

**Assessment note:** These findings are simulated observations, not confirmed vulnerabilities in a real AWS account. Their severity will be evaluated in the following sections.

## 5. Security Risk Assessment and Prioritisation

### 5.1 Risk Assessment Methodology

The assessment uses a qualitative risk matrix based on likelihood and impact.

Both likelihood and impact are rated on a scale of 1 to 5.

**Likelihood:**

| Score | Rating | Description |
|---|---|---|
| 1 | Rare | Very unlikely to occur |
| 2 | Unlikely | Could occur under unusual circumstances |
| 3 | Possible | May occur under certain conditions |
| 4 | Likely | Expected to occur in relevant circumstances |
| 5 | Almost Certain | Highly likely to occur |

**Impact:**

| Score | Rating | Description |
|---|---|---|
| 1 | Insignificant | Minimal operational effect |
| 2 | Minor | Limited disruption |
| 3 | Moderate | Noticeable operational or financial effect |
| 4 | Major | Significant business or security impact |
| 5 | Severe | Critical business, regulatory, or security consequences |

**Risk Score Formula:**

Risk Score = Likelihood × Impact

### 5.2 Risk Rating Classification

| Risk Score | Risk Level |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

### 5.3 Simulated Risk Register

| Finding ID | Likelihood | Impact | Risk Score | Risk Level |
|---|---:|---:|---:|---|
| IAM-001 | 4 | 4 | 16 | High |
| IAM-002 | 4 | 5 | 20 | Critical |
| NET-001 | 4 | 4 | 16 | High |
| DATA-001 | 3 | 5 | 15 | High |
| LOG-001 | 4 | 4 | 16 | High |
| EC2-001 | 3 | 4 | 12 | High |

### 5.4 Risk Prioritisation

**Priority 1 — IAM-002: Excessive IAM Permissions**

This finding receives the highest risk score because excessive permissions could allow an account to perform unauthorised actions beyond its operational responsibilities.

**Priority 2 — IAM-001: Missing MFA**

Missing MFA increases the likelihood of account compromise when credentials are stolen or exposed.

**Priority 3 — NET-001: Overly Permissive Security Group**

Unnecessary network exposure increases the attack surface of cloud resources.

**Priority 4 — LOG-001: Incomplete CloudTrail Monitoring**

Insufficient monitoring can delay detection and reduce the availability of investigation evidence.

**Priority 5 — DATA-001: Inadequate S3 Access Restrictions**

Weak access restrictions may expose confidential organisational information.

**Priority 6 — EC2-001: Inadequate Patch Management**

Unpatched systems may remain vulnerable to known security weaknesses.

### 5.5 Risk Assessment Conclusion

The simulated assessment identifies one Critical risk and five High risks.

IAM-002 is the highest-priority finding and should receive immediate remediation attention.

All risk ratings are preliminary estimates based on the hypothetical scenario. Actual ratings should be validated using organisational threat intelligence, configuration evidence, business context, and existing security controls.

## 6. Security Remediation and Corrective Action Plan

### 6.1 Remediation Strategy

The organisation should implement corrective actions based on risk severity, business impact, and the likelihood of exploitation.

The objective is to reduce identified risks, strengthen AWS security controls, and prevent recurring security weaknesses.

### 6.2 Corrective Action Register

| Finding ID | Recommended Corrective Action | Priority |
|---|---|---|
| IAM-001 | Enforce MFA for human IAM users and privileged accounts | High |
| IAM-002 | Remove excessive permissions and implement least privilege | Critical |
| NET-001 | Restrict security group inbound rules to approved sources and required ports | High |
| DATA-001 | Review S3 bucket policies and enable appropriate Block Public Access settings | High |
| LOG-001 | Configure CloudTrail management events and relevant S3 data event logging | High |
| EC2-001 | Establish regular vulnerability assessment and security patching | High |

### 6.3 Detailed Remediation Recommendations

**IAM Security Improvements**

- Enforce MFA for human users.
- Review IAM policies and remove unnecessary permissions.
- Introduce regular access reviews.
- Monitor access key creation and rotation.
- Apply least-privilege access principles.

**Network Security Improvements**

- Review EC2 security group rules.
- Remove unnecessary inbound and outbound access.
- Restrict administrative access to approved sources.
- Review network exposure regularly.

**Data Protection Improvements**

- Review S3 bucket policies and access permissions.
- Enable S3 Block Public Access where appropriate.
- Apply encryption at rest and in transit.
- Enable S3 versioning where appropriate for recovery requirements.
- Monitor sensitive data access.

**Logging and Monitoring Improvements**

- Enable appropriate CloudTrail management event logging.
- Configure S3 data events for relevant buckets.
- Integrate security monitoring with Amazon GuardDuty and CloudWatch.
- Create alerts for suspicious IAM and resource activities.
- Establish log retention and protection requirements.

**Compute Security Improvements**

- Establish a documented patch management schedule.
- Prioritise critical and actively exploited vulnerabilities.
- Monitor EC2 security configurations.
- Maintain an inventory of cloud workloads.
- Validate patching and remediation results.

### 6.4 Remediation Validation

The security team should verify that corrective actions have been implemented successfully.

Validation should include:

1. Reviewing updated IAM policies and MFA status.
2. Inspecting security group configurations.
3. Checking S3 bucket access restrictions.
4. Confirming CloudTrail logging and monitoring coverage.
5. Reviewing EC2 patch compliance evidence.
6. Recording residual risks and obtaining appropriate risk acceptance where necessary.

### 6.5 Remediation Governance

Each finding should have an assigned owner, target completion date, remediation status, and supporting evidence.

The GRC team should track corrective actions and escalate overdue high-risk findings to management.

**Assessment conclusion:** Effective remediation requires both technical implementation and governance oversight. Security improvements should be validated and monitored continuously.

## 7. AWS Continuous Security Monitoring Strategy

### 7.1 Purpose of Continuous Monitoring

Continuous security monitoring enables an organisation to identify suspicious activities, detect security weaknesses, and respond to potential threats before they cause significant damage.

Triple S Technologies should implement continuous monitoring across its AWS environment to improve visibility, incident detection, and security response.

### 7.2 Recommended AWS Security Monitoring Services

| AWS Service | Monitoring Purpose |
|---|---|
| AWS CloudTrail | Records AWS account activity and API events |
| Amazon GuardDuty | Detects suspicious activity and potential threats |
| Amazon CloudWatch | Collects metrics, logs, and generates monitoring alarms |
| AWS Config | Evaluates resource configurations against desired rules |
| AWS Security Hub CSPM | Provides centralised security findings and security posture visibility |

### 7.3 Critical Security Events to Monitor

The SOC team should monitor the following simulated security scenarios:

**IAM Events**
- Console logins from unusual locations or sources.
- Repeated failed authentication attempts.
- Creation of unexpected access keys.
- Changes to privileged IAM policies.
- Disabling or removal of MFA.

**Network Events**
- Unusual inbound network traffic.
- Unexpected exposure of administrative ports.
- Suspicious communication involving EC2 instances.

**S3 Events**
- Unusual object access patterns.
- Unexpected changes to bucket policies.
- Attempts to access sensitive objects without authorisation.

**Compute Events**
- Unusual EC2 activity.
- Unexpected changes to security configurations.
- Evidence of unpatched or vulnerable systems.

### 7.4 Security Alerting and Escalation

The organisation should establish alert severity levels:

| Severity | Example | Response |
|---|---|---|
| Critical | Confirmed privileged account compromise | Immediate escalation and containment |
| High | Suspicious IAM access key creation | Urgent investigation |
| Medium | Repeated failed login attempts | Investigate and monitor |
| Low | Minor configuration deviation | Record and review |

Alert severity should be determined using context, confidence, business impact, and supporting evidence rather than a single event alone.

### 7.5 SOC Monitoring Responsibilities

The SOC team should:

1. Review security alerts and investigate suspicious activities.
2. Correlate CloudTrail, GuardDuty, and CloudWatch evidence.
3. Identify affected identities and AWS resources.
4. Escalate confirmed or high-risk incidents.
5. Preserve relevant investigation evidence.
6. Document findings and response actions.

### 7.6 Monitoring Limitations and Considerations

- CloudTrail management events and S3 object-level data events provide different levels of visibility.
- S3 data events must be explicitly configured for the relevant resources.
- GuardDuty findings require investigation and contextual validation.
- CloudWatch alarms require appropriate metrics, log filters, or event integrations.
- AWS Config evaluates resource configuration against selected rules; it does not replace threat detection.

**Assessment conclusion:** A well-designed monitoring strategy improves detection capability, reduces response delays, and strengthens the organisation's overall AWS security posture.

## 8. Security Governance, Compliance and Control Mapping

### 8.1 Security Governance

Security governance ensures that cloud security activities are aligned with organisational objectives, policies, regulatory obligations, and acceptable risk levels.

Triple S Technologies should establish clear security responsibilities, documented policies, regular control reviews, and management oversight.

### 8.2 Security Control Mapping

The following table maps the identified security weaknesses to recognised security frameworks and control areas.

| Finding ID | Security Control Area | NIST CSF 2.0 Function | Recommended Control |
|---|---|---|---|
| IAM-001 | Identity and Access Management | Protect | Enforce MFA |
| IAM-002 | Access Control | Protect | Apply least privilege |
| NET-001 | Network Security | Protect | Restrict network access |
| DATA-001 | Data Protection | Protect | Enforce secure data access |
| LOG-001 | Security Monitoring | Detect | Improve event logging and monitoring |
| EC2-001 | Vulnerability Management | Protect | Implement patch management |

### 8.3 Governance and Compliance Responsibilities

**Security Management**

- Approve security policies and risk treatment plans.
- Allocate resources for remediation.
- Review significant security risks.
- Provide oversight of security improvement programmes.

**SOC Team**

- Monitor security events.
- Investigate suspicious activities.
- Escalate security incidents.
- Maintain technical investigation evidence.

**GRC Team**

- Maintain the risk register.
- Evaluate security controls.
- Track remediation activities.
- Coordinate compliance assessments.
- Prepare audit evidence.
- Report outstanding risks to management.

**Cloud Engineering Team**

- Implement approved technical security controls.
- Correct AWS configuration weaknesses.
- Maintain secure infrastructure.
- Provide evidence of completed remediation.

### 8.4 Audit Evidence Requirements

The organisation should retain appropriate evidence to demonstrate that security controls are operating effectively.

Examples include:

| Security Control | Expected Audit Evidence |
|---|---|
| MFA | IAM credential and MFA configuration records |
| Least Privilege | IAM policies and access review records |
| Network Security | VPC security group configurations |
| S3 Protection | Bucket policies and Block Public Access settings |
| Logging | CloudTrail configuration and relevant event records |
| Patch Management | EC2 patch compliance reports |

### 8.5 Compliance Considerations

The organisation may use recognised security frameworks and standards such as:

- NIST Cybersecurity Framework 2.0.
- ISO/IEC 27001:2022.
- CIS AWS Foundations Benchmark.

Framework mapping helps organise security controls and assessment activities. However, mapping a control to a framework does not automatically establish compliance or certification.

### 8.6 Governance Conclusion

Effective cloud security requires collaboration between technical teams, security operations, governance professionals, and management.

Security controls must be documented, implemented, tested, monitored, and periodically reviewed to support continuous compliance and risk reduction.

## 9. Security Improvement Roadmap and Performance Metrics

### 9.1 Security Improvement Roadmap

Triple S Technologies should implement a structured improvement programme to address identified security weaknesses.

| Phase | Timeline | Key Activities | Responsible Team |
|---|---|---|---|
| Phase 1 | Days 1–7 | Address excessive IAM permissions, enforce MFA, review exposed network access | Cloud Engineering and SOC |
| Phase 2 | Days 8–14 | Review S3 policies and improve CloudTrail monitoring coverage | Cloud Engineering and SOC |
| Phase 3 | Days 15–30 | Improve EC2 patch management and vulnerability assessment | Cloud Engineering |
| Phase 4 | Days 31–45 | Conduct security control reviews and validate remediation evidence | GRC and Security |
| Phase 5 | Ongoing | Monitor security posture, review risks, and improve controls | All Security Stakeholders |

These timelines are proposed planning targets for the simulated environment. Actual deadlines should reflect business priorities, operational constraints, and approved risk treatment plans.

### 9.2 Key Performance Indicators (KPIs)

The organisation should measure the effectiveness of its security improvement programme using defined performance indicators.

| KPI | Measurement | Proposed Target |
|---|---|---|
| MFA Coverage | Percentage of applicable human IAM users with MFA enabled | 100% |
| Access Review Completion | Percentage of scheduled IAM access reviews completed | 100% |
| Critical Risk Remediation | Percentage of critical findings remediated within approved deadlines | 100% |
| CloudTrail Coverage | Percentage of required AWS accounts and event categories monitored | 100% |
| Patch Compliance | Percentage of applicable systems meeting approved patching requirements | At least 95% |
| Security Alert Review | Percentage of high-priority alerts reviewed within the approved SLA | At least 95% |

### 9.3 Continuous Improvement Cycle

The organisation should adopt a continuous improvement process:

1. Assess the current AWS security posture.
2. Identify security weaknesses and control gaps.
3. Prioritise risks based on likelihood and impact.
4. Implement approved corrective actions.
5. Validate remediation effectiveness.
6. Monitor security controls continuously.
7. Review performance metrics and update improvement plans.

### 9.4 Management Reporting

The GRC and security teams should provide periodic reports to management covering:

- Current Critical and High security risks.
- Outstanding remediation activities.
- Security monitoring effectiveness.
- Compliance and audit readiness.
- Security incidents and lessons learned.
- Progress against approved security improvement targets.

### 9.5 Security Improvement Conclusion

A successful security programme requires measurable objectives, clear ownership, realistic deadlines, and regular validation.

Security posture assessments should be repeated periodically and whenever significant changes occur in the cloud environment.

## 10. Executive Summary and Final Assessment

### 10.1 Executive Summary

This simulated AWS Security Posture Assessment evaluated the security configuration and control effectiveness of the fictional Triple S Technologies AWS environment.

The assessment focused on six security domains:

- Identity and Access Management.
- Network Security.
- Data Protection.
- Logging and Monitoring.
- Compute Security.
- Security Governance and Compliance.

Six hypothetical security findings were identified. The findings included missing MFA, excessive IAM permissions, overly permissive network access, inadequate S3 access restrictions, incomplete CloudTrail monitoring, and inadequate EC2 patch management.

### 10.2 Overall Risk Assessment Results

The assessment produced the following preliminary risk distribution:

| Risk Level | Number of Findings |
|---|---:|
| Critical | 1 |
| High | 5 |
| Medium | 0 |
| Low | 0 |
| **Total** | **6** |

The highest-priority finding was IAM-002: Excessive IAM Permissions, with a risk score of 20/25.

This finding requires urgent attention because excessive permissions can increase the potential impact of compromised or misused identities.

### 10.3 Key Recommendations

The organisation should prioritise the following improvements:

1. Enforce MFA for applicable human IAM users.
2. Remove excessive permissions and implement least privilege.
3. Restrict unnecessary network access.
4. Strengthen S3 bucket access restrictions and data protection.
5. Improve CloudTrail logging and security monitoring.
6. Establish consistent EC2 vulnerability assessment and patch management.
7. Maintain a formal risk register and track corrective actions.
8. Review security controls periodically and report progress to management.

### 10.4 Overall Security Posture Assessment

Based on the simulated findings, the organisation's security posture requires significant improvement.

The presence of one Critical and five High preliminary risks indicates that important preventive and detective security controls need attention.

The assessment also highlights the importance of integrating technical security operations with governance, risk management, and compliance activities.

No actual AWS compromise, data exposure, or security breach was established because this exercise used fictional assessment evidence rather than a live AWS environment.

### 10.5 Final Assessment Conclusion

This assessment demonstrates the importance of conducting structured AWS security posture reviews.

Effective cloud security requires:

- Strong identity and access management.
- Secure network and data configurations.
- Reliable logging and continuous monitoring.
- Consistent vulnerability and patch management.
- Clear governance and accountability.
- Measurable security improvement programmes.

The SOC team should maintain operational visibility and investigate potential threats, while the GRC team should oversee risk treatment, compliance requirements, audit evidence, and remediation accountability.

**Final conclusion:** Continuous assessment, timely remediation, and effective security governance are essential to maintaining a resilient AWS cloud environment.

### 10.6 Practical Learning Outcome

Through this simulated assessment, I demonstrated my understanding of AWS security posture evaluation, security findings documentation, risk prioritisation, corrective action planning, continuous monitoring, and governance control mapping.

These competencies support entry-level career development in Security Operations Centre (SOC) analysis and Governance, Risk, and Compliance (GRC).