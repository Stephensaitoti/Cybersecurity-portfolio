# Day 27: AWS Security Governance, Risk and Compliance Assessment

## 1. Learning Objectives

By completing this exercise, I aim to:

1. Understand security governance principles in AWS cloud environments.
2. Identify and assess cloud security risks and control weaknesses.
3. Develop a structured AWS security risk register.
4. Understand how AWS security controls map to recognised frameworks.
5. Evaluate compliance requirements and audit evidence.
6. Develop risk treatment and remediation strategies.
7. Understand the relationship between SOC operations and GRC activities.
8. Demonstrate how security governance supports organisational objectives.

### Expected Outcome

Develop practical skills in conducting a cloud security governance assessment, evaluating security risks, mapping controls, and documenting compliance evidence.

**Assessment Type:** Documentation-based practical simulation.

**Organisation:** Fictional Triple S Technologies.

**Environment:** Hypothetical AWS cloud environment.

**Cost:** Free — no live AWS resources required.

## 2. Security Governance Fundamentals

### 2.1 Introduction to Security Governance

Security governance is the framework of leadership, policies, procedures, responsibilities, and oversight used to ensure that an organisation's information and technology resources are adequately protected.

In AWS environments, security governance ensures that cloud resources are managed according to organisational security objectives, risk tolerance, and applicable compliance requirements.

### 2.2 Key Principles of Security Governance

**1. Accountability**

Every security control should have an assigned owner responsible for its implementation, monitoring, and reporting.

**2. Risk Management**

Organisations should identify, assess, prioritise, and treat security risks according to their potential business impact.

**3. Security Policies**

Documented policies should establish acceptable security practices for identities, data, networks, applications, and cloud infrastructure.

**4. Compliance**

Security activities should align with applicable legal, regulatory, contractual, and industry requirements.

**5. Continuous Improvement**

Security governance should include regular reviews, audits, assessments, and remediation tracking.

### 2.3 Security Governance Roles

| Role | Primary Responsibility |
|---|---|
| Executive Management | Approves security strategy and risk appetite |
| CISO / Security Manager | Oversees organisational security governance |
| GRC Analyst | Evaluates risks, controls, and compliance |
| SOC Analyst | Monitors and investigates security events |
| Cloud Engineer | Implements and maintains cloud security controls |
| Internal Auditor | Independently evaluates control effectiveness |

### 2.4 Security Governance in AWS

AWS provides services and capabilities that support security governance.

| AWS Service | Governance Contribution |
|---|---|
| AWS IAM | Identity and permission governance |
| AWS Organizations | Centralised multi-account management |
| AWS CloudTrail | Activity records and accountability |
| AWS Config | Configuration compliance monitoring |
| AWS Security Hub CSPM | Centralised security posture visibility |
| Amazon GuardDuty | Threat detection |
| AWS Audit Manager | Supports audit evidence collection |

Service availability and capabilities may depend on the AWS environment and configuration.

### 2.5 Governance and the Shared Responsibility Model

AWS is responsible for security OF the cloud, including its underlying infrastructure.

Customers are responsible for security IN the cloud, including their data, identities, permissions, workloads, and customer-managed configurations.

Effective governance requires organisations to understand and document their responsibilities rather than assuming AWS manages every security requirement.

### 2.6 Governance Assessment Conclusion

Strong security governance establishes clear ownership, supports informed risk decisions, strengthens accountability, and helps ensure that AWS security controls remain aligned with organisational objectives.

## 3. AWS Security Risk Management Framework

### 3.1 Introduction

Security risk management is the systematic process of identifying, analysing, evaluating, treating, and monitoring risks that could affect an organisation's information systems and business operations.

In AWS environments, risk management helps organisations understand threats arising from misconfigured resources, compromised identities, insecure network configurations, and inadequate monitoring.

### 3.2 Risk Management Lifecycle

**1. Risk Identification**

Identify potential security weaknesses, threats, vulnerabilities, and exposed AWS resources.

**2. Risk Analysis**

Evaluate the likelihood of a security incident and its potential business impact.

**3. Risk Evaluation**

Compare assessed risks against organisational risk appetite and determine remediation priorities.

**4. Risk Treatment**

Select an appropriate response:

- Mitigate: Implement controls to reduce the risk.
- Avoid: Stop the activity creating the risk.
- Transfer: Shift some financial consequences through contractual or insurance arrangements.
- Accept: Formally acknowledge and monitor the remaining risk.

**5. Risk Monitoring**

Regularly review risks, security controls, emerging threats, and remediation progress.

### 3.3 Risk Assessment Methodology

This assessment uses a qualitative 5 × 5 risk matrix.

- Likelihood: 1 (Rare) to 5 (Almost Certain).
- Impact: 1 (Insignificant) to 5 (Severe).
- Risk Score = Likelihood × Impact.

### 3.4 Risk Classification

| Risk Score | Risk Level |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

### 3.5 AWS Risk Examples

| AWS Risk | Potential Business Impact |
|---|---|
| Excessive IAM permissions | Unauthorised access and privilege misuse |
| Public S3 bucket | Confidential information exposure |
| Unrestricted security group | Increased network attack surface |
| Missing MFA | Increased account compromise risk |
| Inadequate CloudTrail logging | Reduced investigation and audit visibility |
| Unencrypted sensitive data | Confidentiality and compliance risks |

### 3.6 Risk Ownership

Every significant risk should have an assigned owner responsible for coordinating its treatment.

For example:

- IAM security risks: Identity and Access Management owner.
- Network security risks: Cloud Infrastructure team.
- Data protection risks: Data Protection or Cloud Security team.
- Monitoring risks: SOC or Security Operations team.
- Compliance risks: GRC or Compliance team.

### 3.7 Risk Management Conclusion

Effective risk management helps organisations prioritise security investments, reduce exposure, assign accountability, and make informed decisions about AWS cloud security.

## 4. AWS Regulatory and Compliance Landscape

### 4.1 Understanding Regulatory Compliance

Regulatory compliance refers to an organisation's responsibility to follow applicable laws, regulations, industry standards, and contractual security requirements.

Cloud organisations must understand which requirements apply to their operations, the data they process, and the services they provide.

Using AWS services does not automatically make an organisation compliant. The organisation must configure its cloud environment correctly, implement appropriate controls, maintain evidence, and continuously assess compliance.

### 4.2 Important Security and Compliance Frameworks

**1. NIST Cybersecurity Framework (NIST CSF)**

The NIST CSF provides guidance for managing cybersecurity risks through six core functions:

- Govern: Establish cybersecurity strategy, responsibilities, and oversight.
- Identify: Understand assets, systems, and security risks.
- Protect: Implement safeguards to reduce cybersecurity risks.
- Detect: Identify potential security incidents.
- Respond: Take action when cybersecurity incidents occur.
- Recover: Restore operations and improve resilience.

**2. ISO/IEC 27001**

ISO/IEC 27001 provides requirements for establishing, implementing, maintaining, and continually improving an Information Security Management System (ISMS).

Relevant activities include:
- Maintaining information security policies.
- Conducting risk assessments.
- Assigning security responsibilities.
- Implementing security controls.
- Monitoring control effectiveness.
- Conducting internal audits and management reviews.

**3. CIS AWS Foundations Benchmark**

The CIS AWS Foundations Benchmark provides security configuration recommendations for AWS environments.

Examples include:
- Enabling and protecting CloudTrail logging.
- Applying strong IAM security practices.
- Enabling MFA for privileged accounts.
- Restricting unnecessary network access.
- Monitoring AWS account activity.
- Reviewing security configurations regularly.

**4. PCI DSS**

The Payment Card Industry Data Security Standard (PCI DSS) applies to organisations that store, process, or transmit payment card data.

Relevant security practices include:
- Restricting access to cardholder data.
- Maintaining secure network configurations.
- Protecting stored and transmitted data.
- Monitoring and testing security controls.
- Maintaining security policies.

PCI DSS applicability must be determined by the organisation's actual payment-card environment and responsibilities.

### 4.3 AWS Services Supporting Compliance Activities

| AWS service | Governance or compliance purpose |
|---|---|
| AWS Config | Records and evaluates resource configurations against defined rules |
| AWS CloudTrail | Provides records of account activity and API events |
| AWS Security Hub CSPM | Helps identify security posture issues and control deviations |
| AWS Audit Manager | Helps collect and organise evidence for audits |
| Amazon GuardDuty | Detects potential threats and suspicious activity |
| AWS IAM | Supports identity, authentication, and access control |

These services support security and compliance activities, but they do not independently guarantee that an organisation meets a particular framework or regulation.

### 4.4 AWS Shared Responsibility and Compliance

AWS and its customers have different security responsibilities.

AWS is responsible for security **of** the cloud, including the underlying infrastructure.

Customers are responsible for security **in** the cloud, including areas such as:
- User permissions and identity management.
- Data classification and protection.
- Application security.
- Network security configurations.
- Logging and monitoring configuration.
- Compliance with applicable organisational and legal requirements.

The exact division of responsibility depends on the AWS service being used.

### 4.5 Compliance Assessment Considerations

A GRC analyst should establish:

1. Which regulations and frameworks apply to the organisation.
2. Which security controls are required.
3. Who owns each control.
4. What evidence demonstrates that a control operates effectively.
5. How frequently controls are reviewed.
6. How identified compliance gaps are tracked and remediated.

**Section conclusion**

Regulatory compliance requires more than enabling security services. Organisations must understand applicable requirements, assign control ownership, maintain reliable evidence, and continuously evaluate their security posture. AWS services can support these activities, while the organisation remains accountable for its responsibilities under the shared responsibility model.

## 5. Simulated Organisation and Governance Scope

### 5.1 Organisation Overview

This assessment uses a fictional organisation called **Triple S Technologies**, which operates a cloud-based business environment hosted on Amazon Web Services (AWS).

The organisation uses cloud infrastructure to support:
- Business applications.
- Employee accounts and access management.
- Storage of organisational information.
- Internal communication and operational services.
- Security monitoring and incident response.

The assessment is hypothetical and is intended to demonstrate practical AWS security governance, risk management, and compliance analysis.

### 5.2 Assessment Scope

The assessment focuses on the following governance and security areas:

| Assessment area | Scope |
|---|---|
| Identity and access management | User accounts, permissions, MFA, and privileged access |
| Network security | VPCs, subnets, security groups, and network exposure |
| Data protection | Data classification, encryption, and storage permissions |
| Security monitoring | CloudTrail, GuardDuty, and security event monitoring |
| Configuration management | AWS Config and security configuration reviews |
| Incident response | Incident reporting, escalation, and remediation |
| Compliance management | Security policies, control mapping, and audit evidence |
| Risk management | Risk identification, analysis, ownership, and treatment |

### 5.3 Key Stakeholders and Responsibilities

| Stakeholder | Governance responsibility |
|---|---|
| Executive Management | Approves security strategy and provides oversight |
| CISO / Security Manager | Leads security governance and risk oversight |
| GRC Analyst | Maintains risk registers, evaluates controls, and tracks compliance |
| SOC Analyst | Monitors alerts, investigates suspicious activity, and escalates incidents |
| Cloud Engineer | Implements and maintains AWS security configurations |
| Internal Auditor | Independently reviews controls and supporting evidence |
| Data Owner | Defines data classification and access requirements |

### 5.4 Assessment Methodology

The assessment follows a structured, documentation-based approach:

1. Define the organisation's cloud security governance scope.
2. Identify relevant security and compliance requirements.
3. Review hypothetical security controls and configurations.
4. Identify potential governance and compliance gaps.
5. Evaluate risks using the 5×5 risk assessment matrix.
6. Assign risk ownership and recommend treatment actions.
7. Identify evidence required to support future audits.
8. Develop recommendations for continuous improvement.

### 5.5 Assessment Assumptions and Limitations

The following assumptions apply:

- Triple S Technologies is a fictional organisation.
- The AWS environment is simulated for educational and portfolio purposes.
- No real AWS account or production infrastructure was accessed.
- No live security controls were modified or tested.
- Findings represent hypothetical assessment scenarios, not verified security weaknesses.
- Compliance applicability must be confirmed against the organisation's actual business activities and legal obligations.
- The assessment does not constitute a formal certification or independent audit opinion.

**Section conclusion**

Defining the organisation, assessment scope, stakeholders, methodology, and limitations establishes a clear foundation for governance and compliance analysis. It also ensures that the assessment remains transparent about what was evaluated and what was assumed.

## 6. Governance Control Assessment

### 6.1 Purpose of Control Assessment

A security control assessment evaluates whether an organisation's policies, procedures, and technical safeguards adequately address identified risks.

For Triple S Technologies, the assessment considers whether governance controls support confidentiality, integrity, availability, accountability, and regulatory compliance.

All observations in this section are hypothetical examples for portfolio demonstration.

### 6.2 Governance Control Assessment Matrix

| Control area | Expected control | Simulated assessment status |
|---|---|---|
| Security policies | Approved and regularly reviewed information security policies | Partially effective |
| Identity and access management | Least privilege, MFA, and periodic access reviews | Needs improvement |
| Network security | Restricted inbound access and secure network segmentation | Partially effective |
| Data protection | Encryption and appropriate data access restrictions | Partially effective |
| Security logging | Centralised logging and regular log reviews | Partially effective |
| Threat detection | Monitoring and investigation of suspicious activity | Partially effective |
| Configuration management | Regular configuration assessments and remediation | Partially effective |
| Incident response | Documented response procedures and escalation responsibilities | Partially effective |
| Compliance management | Documented control mapping and evidence collection | Needs improvement |
| Security awareness | Regular employee security awareness training | Needs improvement |

### 6.3 Detailed Control Observations

**1. Security Governance and Policies**

The organisation should maintain formally approved security policies covering access management, data protection, incident response, and acceptable use.

Recommended improvement:
- Assign policy owners.
- Establish approval and review dates.
- Maintain version-controlled policy documentation.
- Communicate policy requirements to employees.

**2. Identity and Access Management**

Access should follow the principle of least privilege. Privileged accounts should have strong authentication and be reviewed regularly.

Recommended improvement:
- Enforce MFA for privileged users.
- Remove unnecessary permissions.
- Review access rights periodically.
- Monitor privileged account activity.

**3. Network Security**

Network access should be restricted to authorised services and business requirements.

Recommended improvement:
- Review security group rules.
- Avoid unrestricted administrative access.
- Separate public-facing and private resources where appropriate.
- Review network configurations regularly.

**4. Data Protection**

Sensitive organisational information should be protected against unauthorised access, disclosure, and modification.

Recommended improvement:
- Establish a data classification policy.
- Apply encryption where appropriate.
- Restrict access to sensitive storage.
- Review data retention and deletion procedures.

**5. Security Monitoring and Incident Response**

The organisation should maintain sufficient logging, monitoring, and incident escalation procedures.

Recommended improvement:
- Enable appropriate CloudTrail logging.
- Review GuardDuty findings.
- Define incident severity levels.
- Document investigation and escalation procedures.
- Conduct incident response exercises.

### 6.4 Control Effectiveness Evaluation

The following assessment categories are used:

| Status | Meaning |
|---|---|
| Effective | Control is implemented and supported by sufficient evidence |
| Partially effective | Control exists but has implementation or monitoring gaps |
| Needs improvement | Significant control gaps require corrective action |
| Not assessed | Insufficient information is available to evaluate the control |

Because this is a simulated assessment, the statuses represent illustrative scenarios rather than verified technical findings.

### 6.5 Governance Recommendations

Triple S Technologies should prioritise the following actions:

1. Establish formal security governance policies and accountability.
2. Strengthen IAM controls and privileged access management.
3. Improve network security and data protection.
4. Establish consistent logging and monitoring practices.
5. Document incident response responsibilities and procedures.
6. Introduce periodic compliance and control reviews.
7. Maintain evidence demonstrating control implementation and effectiveness.

**Section conclusion**

The simulated control assessment identifies governance areas requiring improvement, particularly identity management, compliance documentation, and security awareness. Addressing these gaps can strengthen accountability, reduce organisational risk, and improve audit readiness.

## 7. Risk Register and Risk Treatment Plan

### 7.1 Purpose of the Risk Register

A risk register is a structured document used to record identified risks, assess their potential impact, assign ownership, and track treatment activities.

For Triple S Technologies, the risk register provides management with visibility into potential cloud security and governance weaknesses.

All risks and scores below are hypothetical examples.

### 7.2 Risk Scoring Methodology

The assessment uses a 5×5 risk matrix.

**Likelihood scale**

| Score | Description |
|---|---|
| 1 | Rare |
| 2 | Unlikely |
| 3 | Possible |
| 4 | Likely |
| 5 | Almost certain |

**Impact scale**

| Score | Description |
|---|---|
| 1 | Negligible |
| 2 | Minor |
| 3 | Moderate |
| 4 | Major |
| 5 | Severe |

Risk score is calculated as:

**Risk Score = Likelihood × Impact**

| Risk score | Classification |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

### 7.3 Simulated AWS Governance Risk Register

| Risk ID | Identified risk | Likelihood | Impact | Score | Rating | Risk owner |
|---|---|---:|---:|---:|---|---|
| GOV-01 | Excessive IAM permissions | 4 | 5 | 20 | Critical | Cloud Engineer |
| GOV-02 | Inadequate privileged account MFA | 4 | 4 | 16 | High | Security Manager |
| GOV-03 | Insufficient security logging and monitoring | 3 | 4 | 12 | High | SOC Lead |
| GOV-04 | Inadequate data protection controls | 3 | 5 | 15 | High | Data Owner |
| GOV-05 | Incomplete compliance documentation | 4 | 3 | 12 | High | GRC Analyst |
| GOV-06 | Inadequate security awareness training | 3 | 3 | 9 | Medium | HR / Security Manager |

### 7.4 Risk Treatment Plan

**GOV-01: Excessive IAM Permissions**

- Rating: Critical
- Treatment: Mitigate.
- Recommended action: Apply least privilege, remove unnecessary permissions, and conduct regular access reviews.
- Risk owner: Cloud Engineer.
- Target outcome: Reduce the possibility of unauthorised access and privilege misuse.

**GOV-02: Inadequate Privileged Account MFA**

- Rating: High.
- Treatment: Mitigate.
- Recommended action: Enforce MFA for privileged accounts and monitor authentication activity.
- Risk owner: Security Manager.
- Target outcome: Strengthen privileged account protection.

**GOV-03: Insufficient Security Logging and Monitoring**

- Rating: High.
- Treatment: Mitigate.
- Recommended action: Configure appropriate CloudTrail logging, review GuardDuty findings, and establish alert escalation procedures.
- Risk owner: SOC Lead.
- Target outcome: Improve visibility into suspicious activities.

**GOV-04: Inadequate Data Protection Controls**

- Rating: High.
- Treatment: Mitigate.
- Recommended action: Classify sensitive information, apply encryption where appropriate, and review storage access permissions.
- Risk owner: Data Owner.
- Target outcome: Reduce the likelihood and impact of data exposure.

**GOV-05: Incomplete Compliance Documentation**

- Rating: High.
- Treatment: Mitigate.
- Recommended action: Maintain a compliance register, map applicable requirements to controls, and collect supporting evidence.
- Risk owner: GRC Analyst.
- Target outcome: Improve accountability and audit readiness.

**GOV-06: Inadequate Security Awareness Training**

- Rating: Medium.
- Treatment: Mitigate.
- Recommended action: Introduce regular security awareness training and phishing education.
- Risk owner: HR / Security Manager.
- Target outcome: Reduce human-related security risks.

### 7.5 Risk Prioritisation

The organisation should prioritise remediation based on risk severity:

1. **Critical:** GOV-01 — Excessive IAM permissions.
2. **High:** GOV-02 — Privileged account MFA.
3. **High:** GOV-03 — Security logging and monitoring.
4. **High:** GOV-04 — Data protection controls.
5. **High:** GOV-05 — Compliance documentation.
6. **Medium:** GOV-06 — Security awareness training.

Critical and high risks should receive management attention and documented remediation plans.

### 7.6 Residual Risk and Continuous Review

Residual risk is the level of risk remaining after treatment actions have been implemented.

Triple S Technologies should:
- Reassess likelihood and impact after remediation.
- Record residual risk scores.
- Obtain management approval for accepted residual risks.
- Assign target completion dates.
- Track overdue remediation actions.
- Review the risk register periodically and after significant security incidents.

No residual scores are assigned in this simulated assessment because the recommended treatments have not actually been implemented or validated.

**Section conclusion**

The risk register provides a structured approach to prioritising security and governance weaknesses. By assigning risk owners, defining treatment actions, and monitoring residual risk, an organisation can improve security accountability and make informed risk management decisions.

## 8. Compliance Evidence and Audit Readiness

### 8.1 Understanding Compliance Evidence

Compliance evidence consists of records, documents, configurations, and other information used to demonstrate whether an organisation's security controls are properly implemented and operating effectively.

For Triple S Technologies, evidence helps management, GRC analysts, and auditors evaluate whether security governance requirements are being met.

Evidence should be:
- Relevant to the control being assessed.
- Accurate and complete.
- Traceable to its source.
- Protected against unauthorised modification.
- Available to authorised reviewers.
- Retained according to organisational requirements.

### 8.2 Types of Security and Compliance Evidence

| Evidence category | Example evidence | Purpose |
|---|---|---|
| Identity and access | IAM policies and access review records | Demonstrate access governance |
| Authentication | MFA configuration and authentication records | Demonstrate authentication controls |
| Logging | CloudTrail event records | Support accountability and investigations |
| Network security | VPC and security group configurations | Demonstrate network access restrictions |
| Data protection | Encryption configurations and access policies | Support data security requirements |
| Threat detection | GuardDuty findings and investigation records | Demonstrate threat monitoring activities |
| Configuration management | AWS Config evaluations | Support configuration compliance reviews |
| Governance | Approved security policies and meeting records | Demonstrate management oversight |
| Incident response | Incident reports and remediation records | Demonstrate response and follow-up |
| Employee awareness | Training attendance and completion records | Demonstrate security awareness activities |

### 8.3 AWS Services Supporting Evidence Collection

**1. AWS CloudTrail**

CloudTrail records AWS account activity and API events. These records can support investigations, accountability, and audit reviews.

**2. AWS Config**

AWS Config records resource configurations and evaluates them against configured rules. Its results can support configuration compliance assessments.

**3. AWS Audit Manager**

AWS Audit Manager helps organisations collect, organise, and manage evidence for audits and assessments. Its output still requires appropriate review and validation.

**4. AWS Security Hub CSPM**

Security Hub CSPM helps identify security posture findings and control deviations that may require investigation and remediation.

**5. Amazon GuardDuty**

GuardDuty findings can provide evidence of detected potential threats and support security investigation records.

The availability and usefulness of these services depend on the organisation's AWS configuration, service coverage, and evidence requirements.

### 8.4 Audit Readiness Process

Triple S Technologies should establish a repeatable audit readiness process:

1. Identify applicable regulatory and framework requirements.
2. Map each requirement to relevant security controls.
3. Assign a control owner.
4. Define the evidence required for each control.
5. Collect evidence from approved sources.
6. Validate evidence accuracy and completeness.
7. Record identified control gaps.
8. Assign remediation responsibilities and target dates.
9. Retain evidence according to approved policies.
10. Review evidence periodically.

### 8.5 Evidence Management and Integrity

Evidence must be handled carefully to preserve its reliability.

Recommended practices include:
- Restricting evidence access to authorised personnel.
- Recording collection dates and evidence owners.
- Maintaining clear evidence descriptions.
- Preserving original records where appropriate.
- Using approved storage and retention procedures.
- Maintaining access logs and change history.
- Protecting sensitive information during collection and sharing.

Where appropriate, cryptographic hashes can help detect whether stored evidence has changed. A hash alone does not establish that the original evidence was authentic or complete.

### 8.6 Audit Findings and Remediation Tracking

When an audit identifies a control gap, the organisation should document:

| Field | Description |
|---|---|
| Finding ID | Unique finding reference |
| Control area | Security or compliance area affected |
| Finding description | Clear explanation of the identified gap |
| Risk rating | Assessed severity |
| Control owner | Person responsible for remediation |
| Corrective action | Agreed remediation activity |
| Target date | Planned completion date |
| Evidence of closure | Records demonstrating remediation |
| Validation status | Whether remediation has been independently checked |

A finding should only be marked closed after appropriate evidence demonstrates that the corrective action has been completed and validated.

**Section conclusion**

Reliable compliance evidence enables organisations to demonstrate accountability, support security investigations, and prepare for audits. Effective evidence management requires accurate records, controlled access, traceability, retention, and validation of remediation activities.

## 9. SOC and GRC Collaboration

### 9.1 Relationship Between SOC and GRC

The Security Operations Centre (SOC) and Governance, Risk, and Compliance (GRC) functions work together to protect an organisation's information systems and manage cybersecurity risks.

The SOC focuses on identifying, investigating, and responding to security threats, while GRC focuses on governance policies, risk management, regulatory requirements, and control effectiveness.

Effective collaboration ensures that technical security incidents inform organisational risk decisions and that governance requirements guide security operations.

### 9.2 Key Responsibilities

| Area | SOC responsibilities | GRC responsibilities |
|---|---|---|
| Threat monitoring | Monitor alerts and security events | Define monitoring governance requirements |
| Incident response | Investigate and respond to incidents | Maintain incident response policies and oversight |
| Risk management | Identify operational threats and vulnerabilities | Maintain the risk register and assess business impact |
| Compliance | Provide relevant security records | Map evidence to compliance requirements |
| Access management | Detect suspicious access activity | Establish access governance requirements |
| Reporting | Produce incident and detection reports | Prepare risk and compliance reports |
| Continuous improvement | Improve detection and response capabilities | Review control effectiveness and governance processes |

### 9.3 How SOC Findings Support GRC

SOC investigations can reveal weaknesses that require governance attention.

Examples include:

**1. Repeated Failed Login Attempts**

SOC observation:
- Multiple failed authentication attempts against an account.

GRC implication:
- Review authentication policies, account protection, and access management controls.

**2. Suspicious Privileged Account Activity**

SOC observation:
- Unexpected privileged account activity or unusual permission changes.

GRC implication:
- Review privileged access governance, approval procedures, and periodic access reviews.

**3. Unusual Network Activity**

SOC observation:
- Unexpected network connections or potentially suspicious traffic.

GRC implication:
- Review network security policies, segmentation, and firewall rule management.

**4. Security Logging Gaps**

SOC observation:
- Missing or insufficient security logs affecting investigation visibility.

GRC implication:
- Review logging policies, monitoring requirements, and evidence retention controls.

These observations should be investigated and validated before being recorded as confirmed organisational control failures.

### 9.4 Governance and Incident Escalation Workflow

The following workflow illustrates how SOC and GRC teams can collaborate:

1. SOC identifies a suspicious security event.
2. SOC investigates and validates the available evidence.
3. SOC determines incident severity and escalates significant findings.
4. Security management evaluates potential business impact.
5. GRC assesses whether the incident reveals a policy or control weakness.
6. GRC updates the risk register where appropriate.
7. Relevant control owners implement corrective actions.
8. SOC and GRC review remediation evidence.
9. Management receives appropriate incident and risk reports.
10. Lessons learned are incorporated into security improvements.

### 9.5 Security Governance Metrics

Triple S Technologies should monitor suitable performance and risk indicators.

| Metric | Purpose |
|---|---|
| Mean Time to Detect (MTTD) | Measures average time taken to detect security incidents |
| Mean Time to Respond (MTTR) | Measures response time using a consistently defined measurement method |
| Number of unresolved high-risk findings | Tracks outstanding serious security weaknesses |
| Access review completion rate | Measures completion of scheduled access reviews |
| MFA coverage | Measures the proportion of in-scope accounts protected by MFA |
| Security training completion rate | Measures employee training participation |
| Audit finding remediation rate | Tracks progress in closing audit findings |
| Overdue risk treatment actions | Identifies delayed remediation activities |

Metrics should have defined owners, reporting intervals, targets, and reliable data sources. They should be interpreted in context rather than treated as proof of security effectiveness on their own.

### 9.6 Continuous Improvement

SOC and GRC teams should collaborate through:
- Regular security and risk review meetings.
- Shared incident and risk reporting.
- Periodic control effectiveness assessments.
- Lessons-learned sessions after significant incidents.
- Tracking of corrective actions.
- Updates to security policies and procedures.
- Management reporting on emerging risks.

**Section conclusion**

SOC and GRC collaboration strengthens organisational cybersecurity by connecting technical threat detection with risk management, compliance oversight, and governance decisions. This partnership helps ensure that security incidents lead to meaningful organisational improvements.

## 10. Executive Summary and Final Assessment

### 10.1 Executive Summary

This assessment evaluated the hypothetical cybersecurity governance, risk management, and compliance environment of Triple S Technologies, a fictional organisation using Amazon Web Services (AWS).

The assessment examined security governance principles, risk management practices, regulatory and compliance frameworks, security controls, evidence management, audit readiness, and collaboration between SOC and GRC functions.

The assessment identified several areas requiring improvement, particularly identity and access management, privileged account protection, security monitoring, data protection, compliance documentation, and employee security awareness.

A structured risk register was developed to document six hypothetical risks, assign ownership, prioritise remediation, and recommend appropriate risk treatment actions.

### 10.2 Key Assessment Findings

| Assessment area | Key observation | Priority |
|---|---|---|
| Identity and access management | Excessive permissions require attention | Critical |
| Privileged access | Stronger MFA and access reviews are needed | High |
| Security monitoring | Logging and monitoring processes require improvement | High |
| Data protection | Data classification and protection controls need strengthening | High |
| Compliance management | Control mapping and evidence documentation need improvement | High |
| Security awareness | Employee training requires improvement | Medium |

These findings are illustrative scenarios and have not been verified against a real AWS environment.

### 10.3 Strategic Recommendations

The following recommendations are proposed for Triple S Technologies:

**1. Strengthen Security Governance**

- Establish formally approved security policies.
- Assign control owners and responsibilities.
- Conduct periodic governance reviews.

**2. Improve Identity and Access Management**

- Apply least privilege.
- Enforce MFA for privileged accounts.
- Conduct periodic access reviews.

**3. Improve Security Monitoring**

- Maintain appropriate CloudTrail logging.
- Review GuardDuty findings.
- Establish incident escalation and reporting procedures.

**4. Strengthen Data Protection**

- Introduce data classification.
- Apply appropriate encryption.
- Review storage access permissions and retention requirements.

**5. Improve Compliance and Audit Readiness**

- Identify applicable regulatory requirements.
- Map requirements to security controls.
- Maintain reliable evidence.
- Track audit findings and remediation activities.

**6. Establish Continuous Improvement**

- Review the risk register regularly.
- Monitor security performance indicators.
- Conduct security awareness training.
- Evaluate control effectiveness periodically.

### 10.4 Implementation Priorities

| Priority | Recommended action | Expected outcome |
|---|---|---|
| Immediate | Review excessive IAM permissions | Reduced privilege-related risk |
| Immediate | Strengthen privileged account MFA | Improved account protection |
| Short term | Improve logging and monitoring | Better security visibility |
| Short term | Strengthen data protection controls | Reduced data exposure risk |
| Medium term | Improve compliance documentation | Better audit readiness |
| Medium term | Establish regular security awareness training | Improved security awareness |

These are proposed priorities, not completed remediation activities.

### 10.5 Overall GRC Assessment

Based on the hypothetical assessment, Triple S Technologies requires improvements in several important governance and security control areas.

The most significant concern is excessive IAM permissions, which received a critical risk score of 20 out of 25.

High-priority concerns include privileged account protection, security monitoring, data protection, and compliance documentation.

The organisation should implement risk-based remediation, assign accountable control owners, maintain supporting evidence, and regularly evaluate control effectiveness.

### 10.6 Assessment Limitations

This report is an educational portfolio exercise based on a fictional AWS organisation.

- No production AWS environment was accessed.
- No live security controls were tested or modified.
- No formal regulatory audit was conducted.
- No compliance certification is claimed.
- Risk scores and control statuses are hypothetical.
- Recommendations require validation against an organisation's actual environment and applicable obligations.

### 10.7 Final Conclusion

Effective AWS security governance requires a coordinated approach involving management oversight, risk management, technical security controls, compliance monitoring, and continuous improvement.

This assessment demonstrates how a GRC analyst can identify security governance gaps, assess risks, recommend treatment actions, organise compliance evidence, and collaborate with SOC teams.

Completing this assessment strengthens the practical cybersecurity portfolio of the author by demonstrating foundational knowledge of AWS security governance, risk management, and compliance assessment.