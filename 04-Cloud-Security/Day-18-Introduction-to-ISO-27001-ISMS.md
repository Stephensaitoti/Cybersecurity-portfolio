# Day 18: Introduction to ISO/IEC 27001 Information Security Management System (ISMS)

## 1. Learning Objectives

By the end of this practical exercise, I should be able to:

1. Explain the purpose and importance of ISO/IEC 27001.
2. Understand the concept and structure of an Information Security Management System (ISMS).
3. Identify the major clauses of ISO/IEC 27001:2022.
4. Explain Confidentiality, Integrity, and Availability (CIA).
5. Understand information security risk assessment and treatment.
6. Explain the purpose of the Statement of Applicability (SoA).
7. Understand the ISO 27001 Annex A security control framework.
8. Map information security risks to appropriate security controls.
9. Develop practical recommendations for improving an organisation's information security management.
10. Document findings in a professional GRC assessment report.

### Training Environment

Simulated AWS cybersecurity and GRC environment.

### Assessment Focus

Information security governance, risk management, ISMS implementation, security controls, compliance, and continuous improvement.

## 2. Introduction to ISO/IEC 27001:2022

### 2.1 What is ISO/IEC 27001?

ISO/IEC 27001 is an internationally recognised information security management standard jointly developed by the International Organization for Standardization (ISO) and the International Electrotechnical Commission (IEC).

The 2022 edition provides requirements for establishing, implementing, maintaining, and continually improving an Information Security Management System (ISMS).

Its main purpose is to help organisations protect information assets, manage information security risks, and maintain the confidentiality, integrity, and availability of information.

### 2.2 What is an Information Security Management System (ISMS)?

An Information Security Management System (ISMS) is a structured management system that helps an organisation identify, assess, manage, and continuously improve information security risks.

An ISMS combines:

- Information security policies and procedures.
- Risk assessment and risk treatment.
- Security controls.
- Defined roles and responsibilities.
- Monitoring and performance evaluation.
- Internal audits and management reviews.
- Continual improvement activities.

An ISMS ensures that information security is managed as an organisational responsibility rather than relying only on technical security tools.

### 2.3 The Three Principles of Information Security (CIA Triad)

ISO 27001 supports the protection of information through three fundamental security principles.

**1. Confidentiality**

Ensures that information is accessible only to authorised individuals or systems.

Examples:
- MFA and access controls.
- Data encryption.
- Least-privilege permissions.

**2. Integrity**

Ensures that information remains accurate, complete, and protected against unauthorised modification or destruction.

Examples:
- File integrity monitoring.
- Cryptographic hashes.
- Audit logging and change controls.

**3. Availability**

Ensures that authorised users can access information and systems when required.

Examples:
- Backups and disaster recovery.
- Redundant infrastructure.
- Availability monitoring and business continuity planning.

### 2.4 Structure of ISO/IEC 27001:2022

ISO/IEC 27001:2022 contains ten main clauses.

| Clause | Title | Main Focus |
|---|---|---|
| 1 | Scope | Defines the scope of the standard |
| 2 | Normative References | References supporting documents |
| 3 | Terms and Definitions | Defines important terminology |
| 4 | Context of the Organisation | Understands organisational context and ISMS scope |
| 5 | Leadership | Management commitment and information security policy |
| 6 | Planning | Risk assessment, risk treatment, and objectives |
| 7 | Support | Resources, competence, awareness, and documented information |
| 8 | Operation | Implementing and operating security risk processes |
| 9 | Performance Evaluation | Monitoring, measurement, internal audits, and management reviews |
| 10 | Improvement | Corrective actions and continual improvement |

Clauses 4–10 contain the main ISMS requirements.

### 2.5 ISO 27001 and Cloud Security

ISO 27001 can be applied to organisations using AWS and other cloud platforms.

Examples include:

- Managing cloud access permissions through AWS IAM.
- Protecting stored information using Amazon S3 encryption.
- Monitoring activities through AWS CloudTrail.
- Managing security risks associated with cloud infrastructure.
- Establishing backup and disaster recovery procedures.
- Documenting security policies and responsibilities.

### 2.6 Importance of ISO 27001

ISO 27001 helps organisations:

1. Establish a structured information security management programme.
2. Identify and manage information security risks.
3. Protect sensitive business and customer information.
4. Demonstrate their commitment to information security.
5. Improve regulatory and contractual compliance.
6. Build customer and stakeholder confidence.
7. Support continual improvement of security practices.

### 2.7 Key Learning Point

ISO 27001 is not simply a technical security standard. It is a management system standard that integrates people, processes, technology, governance, and risk management to protect organisational information.

**Important distinction:** Implementing ISO 27001 requirements does not automatically mean an organisation is certified. Certification requires an independent certification audit.

## 3. Practical Scenario: ISO 27001 ISMS Readiness Assessment

### 3.1 Organisation Background

CloudSecure Solutions Ltd. is a fictional technology company that provides cloud-hosted business applications and stores sensitive customer and employee information.

The organisation uses Amazon Web Services (AWS) to host its applications, manage user identities, store business records, and process customer information.

Management wants to strengthen its information security governance and prepare the organisation for possible ISO/IEC 27001:2022 certification.

### 3.2 Assessment Objective

The objective of this assessment is to evaluate the organisation's hypothetical Information Security Management System (ISMS) readiness against ISO/IEC 27001:2022 requirements.

The assessment aims to:

- Identify weaknesses in information security governance and management.
- Evaluate information security risks affecting organisational assets.
- Assess selected Annex A security controls.
- Identify gaps in access management, monitoring, incident response, and data protection.
- Recommend corrective actions and security improvements.
- Develop an initial Statement of Applicability (SoA).

### 3.3 Scope of Assessment

The assessment covers the following hypothetical organisational areas:

| Area | Assessment Scope |
|---|---|
| Identity and Access Management | AWS IAM users, roles, MFA, and permissions |
| Data Protection | Sensitive information, encryption, and backups |
| Security Monitoring | CloudTrail logging and security monitoring |
| Incident Management | Incident reporting, investigation, and response |
| Governance | Security policies, responsibilities, and risk management |
| Business Continuity | Backup arrangements and recovery planning |

### 3.4 Assessment Methodology

The assessment uses a simulated GRC review methodology involving:

1. Reviewing hypothetical information security policies and procedures.
2. Identifying organisational information assets.
3. Evaluating selected ISO 27001 clauses and Annex A controls.
4. Identifying security gaps and weaknesses.
5. Assessing risks using a likelihood and impact matrix.
6. Recommending corrective actions and improvement measures.

### 3.5 Important Assessment Disclaimer

This is an educational simulation created for cybersecurity portfolio development. CloudSecure Solutions Ltd. is fictional. No actual organisation, AWS environment, security incident, or ISO certification audit was performed.

## 4. ISMS Gap Assessment

### 4.1 Assessment Findings

The following hypothetical findings were identified during the simulated ISO/IEC 27001:2022 readiness assessment.

| No. | Assessment Area | Simulated Finding | Gap Identified |
|---|---|---|---|
| 1 | Security Policies | Security policies exist but have not been reviewed for two years. | Policies may not reflect current security risks. |
| 2 | Access Management | Some employees have excessive AWS permissions. | Least-privilege access is not consistently enforced. |
| 3 | Multi-Factor Authentication | MFA is not enforced for all privileged accounts. | Privileged accounts may be vulnerable to credential compromise. |
| 4 | Asset Management | No complete inventory of information assets is maintained. | Critical assets may not be properly identified or protected. |
| 5 | Security Monitoring | CloudTrail logs are collected but are not regularly reviewed. | Suspicious activities may remain undetected. |
| 6 | Incident Response | No formally documented incident response procedure exists. | Security incidents may not be handled consistently. |
| 7 | Data Protection | Encryption is enabled for some sensitive data, but coverage has not been formally reviewed. | Sensitive information may not receive consistent protection. |
| 8 | Business Continuity | Backups exist, but recovery testing is not regularly performed. | The organisation may not recover reliably from disruptions. |

### 4.2 ISO 27001 Clause Alignment

| ISO 27001 Clause | Requirement Area | Simulated Gap |
|---|---|---|
| Clause 4 | Context of the Organisation | ISMS scope and interested-party requirements need clearer documentation. |
| Clause 5 | Leadership | Security responsibilities need formal assignment. |
| Clause 6 | Planning | Information security risks need a documented assessment and treatment process. |
| Clause 7 | Support | Employee security awareness and documented information need improvement. |
| Clause 8 | Operation | Operational security procedures need consistent implementation. |
| Clause 9 | Performance Evaluation | Internal audits and security performance reviews are insufficient. |
| Clause 10 | Improvement | Corrective actions and continual improvement need formal tracking. |

### 4.3 Gap Assessment Conclusion

The simulated assessment identifies weaknesses in governance, access management, monitoring, incident response, data protection, and business continuity.

These findings indicate that CloudSecure Solutions Ltd. requires further work before it can demonstrate conformity with ISO/IEC 27001:2022 requirements.

The organisation should prioritise privileged access protection, risk management, security monitoring, incident response, and formal ISMS governance.

**Assessment limitation:** These are hypothetical training findings, not verified nonconformities from an actual ISO 27001 audit.

## 5. Information Security Risk Assessment and Risk Register

### 5.1 Risk Assessment Methodology

A simulated risk assessment was conducted to identify threats affecting CloudSecure Solutions Ltd.'s information assets and cloud infrastructure.

Each risk was evaluated using:

- Likelihood: The probability that a security threat could occur.
- Impact: The potential damage to business operations, confidentiality, integrity, and availability.
- Risk Score: Calculated by multiplying likelihood by impact.

**Risk Score = Likelihood × Impact**

### 5.2 Risk Rating Criteria

| Score | Risk Level | Recommended Treatment |
|---|---|---|
| 1–4 | Low | Accept and monitor |
| 5–9 | Moderate | Apply reasonable risk reduction measures |
| 10–16 | High | Prioritise corrective actions |
| 17–25 | Critical | Urgent risk treatment and management attention |

### 5.3 Information Security Risk Register

| ID | Identified Risk | Likelihood | Impact | Score | Rating |
|---|---|---:|---:|---:|---|
| R01 | Unauthorised access due to excessive AWS permissions | 4 | 5 | 20 | Critical |
| R02 | Privileged account compromise due to missing MFA | 4 | 5 | 20 | Critical |
| R03 | Delayed detection of suspicious activities due to insufficient log reviews | 4 | 4 | 16 | High |
| R04 | Inconsistent protection of sensitive information through encryption | 3 | 5 | 15 | High |
| R05 | Ineffective incident response due to missing documented procedures | 4 | 4 | 16 | High |
| R06 | Loss of critical information due to untested backups | 3 | 5 | 15 | High |
| R07 | Security weaknesses caused by outdated information security policies | 3 | 4 | 12 | High |
| R08 | Incomplete asset inventory resulting in unmanaged information assets | 3 | 4 | 12 | High |

### 5.4 Risk Treatment Recommendations

| Risk ID | Recommended Treatment |
|---|---|
| R01 | Review AWS IAM permissions and enforce least privilege. |
| R02 | Enforce MFA for privileged accounts and review authentication settings. |
| R03 | Establish regular CloudTrail log reviews and security monitoring alerts. |
| R04 | Review encryption coverage and implement appropriate encryption controls. |
| R05 | Develop and test a formal incident response procedure. |
| R06 | Establish backup schedules and conduct regular recovery tests. |
| R07 | Review and approve information security policies periodically. |
| R08 | Establish and maintain a complete information asset inventory. |

### 5.5 Risk Assessment Conclusion

The assessment identified eight hypothetical information security risks:

- 2 Critical risks.
- 6 High risks.
- 0 Moderate risks.
- 0 Low risks.

The most significant risks relate to excessive access privileges and inadequate MFA protection for privileged accounts.

Management should prioritise these risks and establish accountable owners, treatment deadlines, and monitoring procedures.

All risk scores are simulated training values and have not been measured in an actual organisation.

## 6. ISO/IEC 27001:2022 Annex A Control Mapping

### 6.1 Purpose of Control Mapping

Control mapping connects identified information security risks to relevant ISO/IEC 27001:2022 Annex A controls.

This process helps an organisation determine which security controls are appropriate for treating identified risks and supporting the organisation's ISMS objectives.

### 6.2 Risk-to-Control Mapping

| Risk ID | Identified Risk | Relevant Annex A Control | Control Description |
|---|---|---|---|
| R01 | Excessive AWS permissions | 5.15 – Access Control | Establish rules for controlling access to information and associated assets. |
| R01 | Excessive AWS permissions | 5.18 – Access Rights | Provision, review, modify, and remove access rights. |
| R02 | Privileged accounts without enforced MFA | 8.5 – Secure Authentication | Implement secure authentication technologies and procedures. |
| R02 | Privileged accounts without enforced MFA | 8.2 – Privileged Access Rights | Restrict and manage privileged access rights. |
| R03 | Insufficient security log reviews | 8.15 – Logging | Generate, store, protect, and analyse relevant logs. |
| R03 | Insufficient security log reviews | 8.16 – Monitoring Activities | Monitor networks, systems, and applications for anomalous behaviour. |
| R04 | Inconsistent encryption coverage | 8.24 – Use of Cryptography | Define and implement appropriate rules for effective cryptography. |
| R05 | Missing incident response procedures | 5.24 – Information Security Incident Management Planning and Preparation | Prepare the organisation to manage information security incidents. |
| R05 | Missing incident response procedures | 5.26 – Response to Information Security Incidents | Respond to information security incidents according to documented procedures. |
| R06 | Untested backups | 8.13 – Information Backup | Maintain and test backup copies of information, software, and systems. |
| R07 | Outdated security policies | 5.1 – Policies for Information Security | Define, approve, communicate, and review information security policies. |
| R08 | Incomplete information asset inventory | 5.9 – Inventory of Information and Other Associated Assets | Develop and maintain an inventory of information and associated assets. |

### 6.3 AWS Security Implementation Examples

The organisation could implement the selected controls through the following AWS security practices:

| Security Area | Example AWS Implementation |
|---|---|
| Access Control | AWS IAM policies and roles |
| Privileged Access | IAM permission reviews and MFA |
| Logging | AWS CloudTrail |
| Monitoring | Amazon CloudWatch and AWS GuardDuty |
| Encryption | AWS Key Management Service (AWS KMS) |
| Backup | AWS Backup and tested recovery procedures |
| Asset Inventory | AWS Config and AWS Resource Groups |

These are implementation examples, not evidence that the fictional organisation has deployed these services.

### 6.4 Control Mapping Conclusion

The control mapping demonstrates how ISO/IEC 27001:2022 Annex A controls can support the treatment of identified information security risks.

The organisation should assess the applicability of each control based on its risk assessment, business requirements, legal obligations, and ISMS scope.

The selected controls should be documented and justified in the Statement of Applicability (SoA).

**Important:** Annex A provides a reference set of controls. An organisation does not automatically have to implement all 93 controls. Applicability and justification must be determined through the ISMS risk treatment process.

## 7. Statement of Applicability (SoA)

### 7.1 Purpose of the Statement of Applicability

The Statement of Applicability (SoA) is a key document within an ISO/IEC 27001:2022 Information Security Management System.

It identifies the necessary information security controls selected through the organisation's risk treatment process.

The SoA documents:

- Applicable Annex A controls.
- Whether each control is implemented.
- Justification for including or excluding controls.
- The implementation status of selected controls.

The SoA helps management demonstrate how identified information security risks are being addressed.

### 7.2 Simulated Statement of Applicability

The following is a simplified training SoA for CloudSecure Solutions Ltd.

| Annex A Control | Control Name | Applicable? | Implementation Status | Justification |
|---|---|---|---|---|
| 5.1 | Policies for Information Security | Yes | Partially Implemented | Existing policies require review and approval. |
| 5.9 | Inventory of Information and Other Associated Assets | Yes | Not Implemented | A complete information asset inventory is required. |
| 5.15 | Access Control | Yes | Partially Implemented | Access controls exist, but excessive permissions remain. |
| 5.18 | Access Rights | Yes | Partially Implemented | Regular access reviews are not consistently performed. |
| 8.2 | Privileged Access Rights | Yes | Partially Implemented | Privileged access requires stronger restrictions and monitoring. |
| 8.5 | Secure Authentication | Yes | Partially Implemented | MFA is not enforced for all privileged accounts. |
| 8.13 | Information Backup | Yes | Partially Implemented | Backups exist, but recovery testing is insufficient. |
| 8.15 | Logging | Yes | Partially Implemented | Logs are collected but not regularly reviewed. |
| 8.16 | Monitoring Activities | Yes | Not Implemented | Continuous security monitoring needs improvement. |
| 8.24 | Use of Cryptography | Yes | Partially Implemented | Encryption coverage requires formal review. |
| 5.24 | Information Security Incident Management Planning and Preparation | Yes | Not Implemented | Formal incident management preparation is missing. |
| 5.26 | Response to Information Security Incidents | Yes | Not Implemented | Documented incident response procedures are required. |

### 7.3 SoA Analysis

The simulated SoA identifies 12 selected controls:

- 12 applicable controls.
- 0 excluded controls.
- 0 fully implemented controls.
- 8 partially implemented controls.
- 4 not implemented controls.

These figures apply only to the 12 controls selected for this training exercise, not all 93 Annex A controls.

The organisation should assign responsible owners, establish implementation deadlines, and retain evidence of control operation.

### 7.4 Importance of the SoA in GRC

The SoA supports governance, risk management, and compliance by providing traceability between:

1. Identified information security risks.
2. Risk treatment decisions.
3. Selected Annex A controls.
4. Control implementation status.
5. Justifications for inclusion or exclusion.

### 7.5 Statement of Applicability Conclusion

The simulated SoA indicates that CloudSecure Solutions Ltd. has significant work remaining before it can demonstrate effective implementation of its selected security controls.

Management should prioritise the controls addressing critical risks, particularly access management and privileged authentication.

The SoA should be reviewed and updated whenever significant changes occur in the organisation's risks, requirements, or control environment.

**Assessment disclaimer:** This is a simplified educational SoA, not a complete certification-ready document or evidence of actual control implementation.

## 8. ISMS Improvement Plan

### 8.1 Purpose

The purpose of this improvement plan is to address the gaps identified during the simulated ISO/IEC 27001:2022 readiness assessment.

The plan establishes corrective actions, responsible roles, implementation priorities, and proposed timelines to strengthen CloudSecure Solutions Ltd.'s ISMS.

### 8.2 Corrective Action Plan

| Priority | Identified Gap | Recommended Corrective Action | Responsible Role | Proposed Timeline |
|---|---|---|---|---|
| Critical | Excessive AWS permissions | Review IAM policies, remove unnecessary privileges, and enforce least privilege. | Cloud Security Engineer | 7 days |
| Critical | Missing MFA enforcement for privileged accounts | Enforce MFA and review privileged account authentication. | IAM Administrator | 7 days |
| High | Insufficient security monitoring | Establish regular CloudTrail reviews and configure monitoring alerts. | SOC Analyst | 14 days |
| High | Missing incident response procedures | Develop, approve, and test an incident response plan. | GRC Analyst / Security Manager | 21 days |
| High | Inconsistent encryption coverage | Review sensitive data stores and implement appropriate encryption. | Cloud Security Engineer | 21 days |
| High | Untested backups | Establish backup recovery testing and document results. | IT Operations Manager | 30 days |
| High | Outdated information security policies | Review, update, and obtain management approval for policies. | GRC Analyst | 30 days |
| High | Incomplete asset inventory | Create and maintain an information asset register. | IT Asset Manager | 30 days |

### 8.3 ISMS Governance Improvements

Management should establish the following governance activities:

1. Assign clear information security roles and responsibilities.
2. Approve and communicate information security policies.
3. Conduct periodic information security risk assessments.
4. Establish a formal internal audit programme.
5. Conduct management reviews of ISMS performance.
6. Track corrective actions and outstanding security gaps.
7. Provide regular employee security awareness training.

### 8.4 ISMS Performance Monitoring

The organisation should monitor measurable indicators to evaluate improvement.

| Key Performance Indicator (KPI) | Proposed Target |
|---|---|
| Privileged accounts protected by MFA | 100% |
| Privileged access reviews completed | 100% quarterly |
| Critical security logs reviewed | Daily |
| Critical corrective actions completed | Within approved deadlines |
| Backup recovery tests | At least quarterly |
| Information security policy review | At least annually |
| Employee security awareness completion | 100% annually |

These are proposed training targets, not existing organisational performance results.

### 8.5 Continual Improvement Approach

The organisation should apply the Plan-Do-Check-Act (PDCA) approach:

- **Plan:** Identify security risks, define objectives, and establish controls.
- **Do:** Implement security policies, procedures, and controls.
- **Check:** Monitor performance, conduct internal audits, and review results.
- **Act:** Correct weaknesses and improve the ISMS.

### 8.6 Improvement Plan Conclusion

The proposed improvement plan provides a structured approach to addressing the organisation's hypothetical security and governance gaps.

Critical risks involving excessive permissions and missing MFA should receive immediate attention.

Management should regularly monitor corrective actions, review ISMS performance, and maintain evidence of improvement.

The ultimate objective is to establish a sustainable ISMS that protects organisational information assets and supports conformity with ISO/IEC 27001:2022 requirements.

## 9. Executive Summary and Final Findings

### 9.1 Executive Summary

A simulated ISO/IEC 27001:2022 ISMS readiness assessment was conducted for CloudSecure Solutions Ltd., a fictional organisation using AWS cloud infrastructure.

The assessment evaluated information security governance, access management, data protection, security monitoring, incident response, and business continuity.

The assessment identified eight hypothetical information security risks, consisting of two Critical risks and six High risks.

The most significant weaknesses involved excessive AWS permissions, insufficient MFA enforcement for privileged accounts, inadequate security monitoring, and the absence of formal incident response procedures.

### 9.2 Key Assessment Findings

The assessment identified the following major findings:

1. **Access Management:** Excessive permissions create opportunities for unauthorised access to sensitive information.
2. **Authentication Security:** Failure to enforce MFA consistently increases the risk of privileged account compromise.
3. **Security Monitoring:** Insufficient review of CloudTrail logs may delay the identification of suspicious activities.
4. **Incident Response:** Missing formal procedures may result in inconsistent incident handling.
5. **Data Protection:** Encryption coverage requires formal assessment to ensure sensitive information receives appropriate protection.
6. **Business Continuity:** Untested backups may affect the organisation's ability to recover from disruptions.
7. **Security Governance:** Outdated policies and incomplete asset inventories weaken ISMS governance.

### 9.3 Overall Risk Assessment

The simulated risk assessment produced the following results:

| Risk Classification | Number of Risks |
|---|---:|
| Critical | 2 |
| High | 6 |
| Moderate | 0 |
| Low | 0 |
| **Total** | **8** |

The results indicate that the organisation requires significant improvements in its information security management practices.

### 9.4 Key Recommendations

The following actions are recommended:

- Enforce least-privilege access across AWS resources.
- Enforce MFA for privileged accounts.
- Improve security logging and monitoring.
- Establish documented incident response procedures.
- Review encryption coverage and data protection practices.
- Implement regular backup recovery testing.
- Review and approve information security policies.
- Establish a complete information asset inventory.
- Introduce regular internal audits and management reviews.
- Maintain a formal corrective action tracking process.

### 9.5 Overall Readiness Assessment

Based on the simulated findings, CloudSecure Solutions Ltd. is assessed as **requiring significant improvement before it can demonstrate readiness for an ISO/IEC 27001:2022 certification audit**.

This is a qualitative training conclusion, not a formal certification-readiness determination.

The organisation should address critical risks first, implement selected controls, collect evidence of their operation, and evaluate ISMS effectiveness through internal audits and management reviews.

### 9.6 Final Conclusion

This assessment demonstrates how ISO/IEC 27001:2022 can be applied to strengthen information security governance, risk management, and compliance within a cloud-based organisation.

It also demonstrates the responsibilities of a GRC Analyst in identifying security gaps, evaluating risks, mapping controls, preparing a Statement of Applicability, and recommending corrective actions.

The assessment reinforces the importance of continual improvement in maintaining an effective Information Security Management System.

**Assessment disclaimer:** All organisational information, findings, risk scores, and implementation statuses in this report are hypothetical. No actual organisation or AWS environment was assessed, and no certification audit was performed.

## 10. Knowledge Assessment and GRC Analyst Reflection

### 10.1 Knowledge Assessment

The following questions evaluate understanding of ISO/IEC 27001:2022, ISMS governance, risk assessment, and compliance.

1. What is the primary purpose of an Information Security Management System (ISMS)?
2. Which ISO 27001 clause addresses information security risk assessment and risk treatment planning?
3. What is the purpose of the Statement of Applicability (SoA)?
4. How is an information security risk score calculated using the risk matrix in this assessment?
5. What is the purpose of ISO 27001 Annex A controls?
6. Why is least-privilege access important in AWS environments?
7. What is the difference between an internal audit and a certification audit?
8. Why should organisations regularly review and test their backup procedures?
9. What does the Plan-Do-Check-Act (PDCA) approach achieve?
10. Why is continual improvement important in an ISMS?

### 10.2 GRC Analyst Reflection

Through this practical assessment, I developed a better understanding of how ISO/IEC 27001:2022 supports information security governance, risk management, and compliance.

The exercise strengthened my ability to:

- Evaluate an organisation's ISMS readiness.
- Identify information security governance gaps.
- Assess risks using likelihood and impact.
- Develop an information security risk register.
- Map identified risks to relevant Annex A controls.
- Prepare a simplified Statement of Applicability.
- Recommend corrective actions and improvement plans.
- Communicate security findings to management.

### 10.3 Practical Skills Demonstrated

| GRC Competency | Demonstrated Activity |
|---|---|
| Governance | Evaluated security policies and responsibilities. |
| Risk Management | Identified and prioritised eight simulated risks. |
| Compliance | Mapped risks to ISO 27001 requirements and Annex A controls. |
| Control Assessment | Developed a simplified Statement of Applicability. |
| Remediation Planning | Prepared corrective actions with owners and timelines. |
| Reporting | Produced an executive summary and final findings. |

### 10.4 Final Reflection

This exercise has strengthened my foundation in GRC and demonstrated how a cybersecurity professional can use ISO/IEC 27001:2022 to improve organisational security.

I understand that effective security governance requires more than implementing technical controls. It also requires management commitment, documented policies, risk-based decisions, accountability, monitoring, internal audits, and continual improvement.

**Portfolio evidence:** This report documents a simulated ISO 27001 ISMS readiness assessment completed as part of my AWS cybersecurity and GRC portfolio.