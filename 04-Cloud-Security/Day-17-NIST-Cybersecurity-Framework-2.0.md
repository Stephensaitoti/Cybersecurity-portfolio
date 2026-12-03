# Day 17: NIST Cybersecurity Framework (CSF) 2.0

## 1. Learning Objectives

The objectives of this practical exercise are to:

1. Understand the purpose and importance of the NIST Cybersecurity Framework.
2. Explain the six core functions of NIST CSF 2.0.
3. Understand how organisations use NIST to manage cybersecurity risks.
4. Identify cybersecurity weaknesses in an AWS environment.
5. Map identified risks to relevant NIST CSF functions.
6. Recommend security improvements based on NIST principles.
7. Develop a cybersecurity improvement plan.
8. Document findings in a professional GRC assessment report.

**Training Environment:** Simulated AWS cybersecurity environment.

**Assessment Focus:** Governance, risk management, security controls and compliance.

## 2. Introduction to NIST Cybersecurity Framework 2.0

The NIST Cybersecurity Framework (CSF) is a voluntary cybersecurity risk-management framework developed by the National Institute of Standards and Technology.

It provides organisations with guidance for understanding, assessing, prioritising and managing cybersecurity risks.

NIST CSF 2.0 contains six core functions:

### 2.1 Govern (GV)

Establishes cybersecurity strategy, policies, responsibilities and oversight.

Examples:
- Establish cybersecurity policies.
- Define security responsibilities.
- Monitor cybersecurity risk.
- Establish third-party risk management procedures.

### 2.2 Identify (ID)

Helps organisations understand their assets, vulnerabilities, threats and cybersecurity risks.

Examples:
- Maintain an asset inventory.
- Identify sensitive information.
- Conduct risk assessments.
- Identify vulnerabilities.

### 2.3 Protect (PR)

Introduces safeguards that reduce cybersecurity risks.

Examples:
- Enforce least privilege.
- Enable multi-factor authentication.
- Encrypt sensitive information.
- Implement security awareness training.

### 2.4 Detect (DE)

Focuses on identifying suspicious activities and potential cybersecurity incidents.

Examples:
- Monitor AWS CloudTrail logs.
- Detect unusual login activities.
- Monitor network traffic.
- Investigate security alerts.

### 2.5 Respond (RS)

Provides guidance for taking action when cybersecurity incidents occur.

Examples:
- Investigate security incidents.
- Contain compromised accounts.
- Communicate incidents to relevant stakeholders.
- Coordinate incident response activities.

### 2.6 Recover (RC)

Focuses on restoring affected systems and services after cybersecurity incidents.

Examples:
- Restore systems from backups.
- Recover affected cloud resources.
- Test disaster recovery procedures.
- Document lessons learned.

### 2.7 Importance of NIST CSF 2.0

NIST CSF 2.0 helps organisations establish a structured cybersecurity programme, improve risk management, strengthen security controls and communicate cybersecurity priorities to management.

It can be applied to cloud environments, including AWS infrastructure.

**Key Principle:** Effective cybersecurity requires governance, prevention, monitoring, incident response and recovery working together.

## 3. Practical Scenario: AWS Organisation Cybersecurity Assessment

### 3.1 Organisation Background

For this practical assessment, I am acting as a Governance, Risk, and Compliance (GRC) Analyst for a fictional organisation called **CloudSecure Solutions Ltd.**

The organisation uses Amazon Web Services (AWS) to host business applications, store customer information, and manage internal operations.

Management has requested a cybersecurity assessment using the NIST Cybersecurity Framework (CSF) 2.0 to identify security weaknesses, evaluate risks, and recommend improvements.

### 3.2 Current Security Environment

The initial assessment identifies the following conditions:

1. **Security Governance:** The organisation has no formally approved cybersecurity policy or clearly documented security responsibilities.
2. **Asset Management:** There is no complete inventory of AWS resources, applications, and sensitive data.
3. **Identity and Access Management:** Some IAM users do not have Multi-Factor Authentication (MFA) enabled, and certain users have excessive permissions.
4. **Data Protection:** Some S3 buckets containing sensitive customer information do not have adequate encryption and access restrictions.
5. **Security Monitoring:** AWS CloudTrail logging is not consistently enabled across all environments, and security alerts are limited.
6. **Incident Response:** The organisation has no formally documented cybersecurity incident response plan.
7. **Business Recovery:** Backups exist, but recovery procedures have not been regularly tested.

### 3.3 Assessment Objectives

The assessment aims to:

- Evaluate the organisation's cybersecurity governance and security controls.
- Identify weaknesses across the six NIST CSF 2.0 functions.
- Assess the likelihood and potential impact of identified risks.
- Recommend appropriate security controls and corrective actions.
- Develop a prioritised cybersecurity improvement plan.

### 3.4 Assessment Scope and Limitations

The assessment covers simulated AWS governance, IAM, data protection, security monitoring, incident response, and business recovery practices.

**Important:** This is a hypothetical training scenario. No actual AWS environment was accessed, no real customer information was examined, and no actual security breach was confirmed.

### 3.5 Assessment Methodology

The assessment uses the six NIST CSF 2.0 functions:

- Govern (GV)
- Identify (ID)
- Protect (PR)
- Detect (DE)
- Respond (RS)
- Recover (RC)

The identified weaknesses will be documented, mapped to relevant functions, evaluated using a likelihood-and-impact risk matrix, and addressed through recommended security improvements.

## 4. NIST CSF 2.0 Function Analysis

The organisation's cybersecurity weaknesses were analysed and mapped against the six NIST CSF 2.0 functions.

### 4.1 Govern (GV)

**Identified Weakness:**
- No formally approved cybersecurity policy.
- Security responsibilities are not clearly defined.

**Analysis:**

The absence of formal governance creates uncertainty about cybersecurity accountability, decision-making, and risk ownership.

**Recommended Action:**
- Develop and approve cybersecurity policies.
- Assign cybersecurity responsibilities and risk owners.
- Establish management oversight and periodic policy reviews.

### 4.2 Identify (ID)

**Identified Weakness:**
- No complete inventory of AWS resources, applications, and sensitive data.

**Analysis:**

Without an accurate asset inventory, the organisation may fail to identify critical resources and prioritise risks effectively.

**Recommended Action:**
- Maintain an inventory of AWS resources.
- Classify sensitive business and customer information.
- Conduct regular cybersecurity risk assessments.

### 4.3 Protect (PR)

**Identified Weaknesses:**
- MFA is not enabled for some IAM users.
- Some users have excessive permissions.
- Sensitive S3 data lacks adequate encryption and access restrictions.

**Analysis:**

Weak identity controls and inadequate data protection increase the likelihood of unauthorised access, data exposure, and misuse of privileges.

**Recommended Action:**
- Enforce MFA for human users.
- Apply least-privilege IAM policies.
- Enable appropriate S3 encryption and restrictive bucket policies.
- Review permissions periodically.

### 4.4 Detect (DE)

**Identified Weakness:**
- CloudTrail logging is not consistently enabled across all environments.
- Security alerts are limited.

**Analysis:**

Insufficient monitoring reduces the organisation's ability to identify suspicious activities and investigate potential security incidents promptly.

**Recommended Action:**
- Enable and centrally manage CloudTrail logging.
- Configure appropriate security alerts.
- Monitor authentication events and unusual API activity.
- Review security logs regularly.

### 4.5 Respond (RS)

**Identified Weakness:**
- No formally documented cybersecurity incident response plan.

**Analysis:**

Without an established response procedure, employees may not know how to report, investigate, contain, and communicate security incidents.

**Recommended Action:**
- Develop an incident response plan.
- Define incident escalation and communication procedures.
- Assign incident response responsibilities.
- Conduct incident response exercises.

### 4.6 Recover (RC)

**Identified Weakness:**
- Backups exist, but recovery procedures have not been regularly tested.

**Analysis:**

Untested backups and recovery procedures create uncertainty about the organisation's ability to restore critical services after a disruptive incident.

**Recommended Action:**
- Establish documented recovery procedures.
- Conduct regular backup restoration tests.
- Define recovery objectives, including RTO and RPO.
- Review and improve recovery plans after testing.

### 4.7 Overall Analysis

The assessment identifies weaknesses across all six NIST CSF 2.0 functions. The most significant concerns involve identity and access management, sensitive data protection, security monitoring, and incident response readiness.

Addressing these weaknesses will improve the organisation's cybersecurity governance, risk management, detection capabilities, and operational resilience.

## 5. Security Gap Assessment

The following table summarises the security gaps identified during the assessment of CloudSecure Solutions Ltd.

| No. | NIST CSF Function | Identified Security Gap | Potential Business Impact | Priority |
|---|---|---|---|---|
| 1 | Govern (GV) | No approved cybersecurity policy or clearly assigned security responsibilities | Poor accountability and inconsistent security decisions | High |
| 2 | Identify (ID) | Incomplete AWS asset and data inventory | Critical assets and security risks may remain unidentified | High |
| 3 | Protect (PR) | MFA is not enabled for some IAM users | Increased risk of unauthorised account access | Critical |
| 4 | Protect (PR) | Excessive IAM permissions | Privilege misuse and unauthorised access to resources | High |
| 5 | Protect (PR) | Inadequate S3 encryption and access restrictions | Exposure or unauthorised disclosure of sensitive customer information | Critical |
| 6 | Detect (DE) | Inconsistent CloudTrail logging and limited security alerts | Delayed detection and investigation of suspicious activities | High |
| 7 | Respond (RS) | No documented incident response plan | Delayed containment and ineffective incident handling | High |
| 8 | Recover (RC) | Backup restoration and recovery procedures are not regularly tested | Prolonged service disruption and potential data loss | High |

### 5.1 Key Assessment Findings

The assessment identified eight security gaps across all six NIST CSF 2.0 functions.

**Critical Priority Findings:**
1. Inadequate MFA coverage for IAM users.
2. Insufficient S3 encryption and access restrictions.

These findings require urgent attention because they could expose sensitive information and increase the likelihood of unauthorised access.

**High Priority Findings:**
1. Weak cybersecurity governance.
2. Incomplete asset inventory.
3. Excessive IAM permissions.
4. Inconsistent security monitoring.
5. Lack of an incident response plan.
6. Untested recovery procedures.

### 5.2 Overall Gap Assessment Conclusion

CloudSecure Solutions Ltd. requires improvements across governance, asset management, identity and access management, data protection, security monitoring, incident response, and business recovery.

The organisation should prioritise critical findings while establishing a structured remediation programme to address the remaining high-priority weaknesses.

The identified gaps will form the basis of the formal risk register in the next section.

**Assessment limitation:** Priorities in this table are preliminary qualitative judgements. Formal risk ratings will be calculated in Section 6 using the likelihood-and-impact methodology.

## 6. Risk Assessment and Risk Register

### 6.1 Risk Assessment Methodology

A risk assessment evaluates the likelihood of a security incident occurring and the potential impact it could have on an organisation.

This assessment uses a numerical risk scoring methodology:

**Risk Score = Likelihood × Impact**

Both likelihood and impact are rated on a scale of 1 to 5.

#### Likelihood Scale

| Score | Rating | Description |
|---|---|---|
| 1 | Rare | Very unlikely to occur |
| 2 | Unlikely | Could occur but is not expected |
| 3 | Possible | May occur under certain conditions |
| 4 | Likely | Expected to occur in many circumstances |
| 5 | Almost Certain | Expected to occur frequently or imminently |

#### Impact Scale

| Score | Rating | Description |
|---|---|---|
| 1 | Insignificant | Minimal operational or business impact |
| 2 | Minor | Limited disruption or damage |
| 3 | Moderate | Noticeable business disruption |
| 4 | Major | Significant financial, operational, or reputational damage |
| 5 | Severe | Critical business disruption or major data exposure |

#### Risk Rating Matrix

| Risk Score | Risk Level |
|---|---|
| 1–4 | Low |
| 5–9 | Moderate |
| 10–16 | High |
| 17–25 | Critical |

### 6.2 Risk Register

The following risk register evaluates the eight identified security gaps.

| ID | Identified Risk | Likelihood | Impact | Score | Risk Level |
|---|---|---:|---:|---:|---|
| R01 | Unauthorised access due to missing MFA | 4 | 5 | 20 | Critical |
| R02 | Privilege misuse due to excessive IAM permissions | 4 | 4 | 16 | High |
| R03 | Sensitive customer data exposure through inadequate S3 protection | 4 | 5 | 20 | Critical |
| R04 | Inability to identify critical AWS assets due to incomplete inventory | 3 | 4 | 12 | High |
| R05 | Delayed detection due to inconsistent CloudTrail logging | 4 | 4 | 16 | High |
| R06 | Ineffective incident handling due to missing response procedures | 3 | 5 | 15 | High |
| R07 | Prolonged service disruption due to untested backups | 3 | 5 | 15 | High |
| R08 | Inconsistent security decisions due to weak governance | 3 | 4 | 12 | High |

### 6.3 Risk Treatment Strategy

The organisation should primarily use the **mitigate** treatment approach by implementing additional security controls to reduce identified risks.

Recommended treatments include:

- R01: Enforce MFA for human IAM users and review authentication controls.
- R02: Apply least-privilege permissions and conduct periodic IAM access reviews.
- R03: Enable appropriate S3 encryption, block public access, and review bucket policies.
- R04: Establish and maintain a complete AWS asset inventory.
- R05: Enable and centrally manage CloudTrail logging and configure security alerts.
- R06: Develop and test a documented incident response plan.
- R07: Conduct regular backup restoration and disaster recovery tests.
- R08: Establish approved cybersecurity policies, responsibilities, and management oversight.

### 6.4 Risk Assessment Conclusion

The assessment identified two critical risks and six high risks.

The organisation should address critical risks first, particularly unauthorised access and sensitive customer data exposure.

Risk owners should be assigned to each finding, remediation deadlines should be established, and residual risks should be reassessed after controls are implemented.

**Assessment limitation:** All risk ratings are hypothetical training estimates based on the simulated scenario. They are not based on an actual AWS security audit.

## 7. NIST CSF 2.0 Mapping and Security Recommendations

### 7.1 Risk-to-Framework Mapping

The following table maps the identified risks to relevant NIST CSF 2.0 functions and recommended security improvements.

| Risk ID | NIST CSF Function | Recommended Security Control | Expected Outcome |
|---|---|---|---|
| R01 | Protect (PR) | Enforce MFA for human IAM users and strengthen authentication policies | Reduced risk of unauthorised account access |
| R02 | Protect (PR) | Apply least privilege, review IAM policies, and remove unnecessary permissions | Reduced privilege misuse |
| R03 | Protect (PR) | Enable S3 encryption, Block Public Access, and restrictive bucket policies | Improved confidentiality and protection of customer data |
| R04 | Identify (ID) | Maintain an inventory of AWS resources and classify sensitive data | Better visibility of assets and associated risks |
| R05 | Detect (DE) | Enable organisation-wide CloudTrail logging and configure security monitoring | Improved visibility and faster detection of suspicious activity |
| R06 | Respond (RS) | Establish a documented incident response plan and conduct exercises | Improved incident coordination and containment |
| R07 | Recover (RC) | Test backup restoration and document disaster recovery procedures | Improved service restoration and operational resilience |
| R08 | Govern (GV) | Establish cybersecurity policies, assign risk owners, and conduct management reviews | Stronger accountability and cybersecurity oversight |

### 7.2 Recommended AWS Security Controls

The following AWS services and controls can support the proposed improvements:

**Identity and Access Management**
- AWS IAM: Apply least-privilege access policies.
- IAM MFA: Strengthen authentication.
- IAM Access Analyzer: Identify unintended resource access and policy risks.

**Data Protection**
- Amazon S3 Block Public Access: Reduce accidental public exposure.
- Amazon S3 encryption: Protect stored data.
- AWS KMS: Manage encryption keys and permissions.

**Security Monitoring**
- AWS CloudTrail: Record account activity and API events.
- Amazon CloudWatch: Monitor logs and configure alarms.
- Amazon GuardDuty: Detect potentially malicious activity and suspicious behaviour.

**Incident Response**
- AWS Security Hub: Centralise security findings from supported services.
- Documented incident response procedures: Define responsibilities, escalation, investigation, and containment.

**Business Recovery**
- AWS Backup: Manage and protect supported backup workloads.
- Recovery testing: Verify that backups can restore critical services and data.

### 7.3 Governance and Continuous Improvement

Management should establish a continuous cybersecurity improvement process that includes:

1. Regular cybersecurity risk assessments.
2. Periodic IAM and access permission reviews.
3. Continuous monitoring of AWS security events.
4. Regular testing of incident response procedures.
5. Periodic backup restoration exercises.
6. Management reviews of cybersecurity policies and risk treatment progress.

### 7.4 Mapping Conclusion

The NIST CSF 2.0 mapping demonstrates how the organisation can translate cybersecurity risks into measurable security improvements.

The recommended AWS controls support the six framework functions and provide a structured approach to strengthening governance, protecting sensitive data, detecting threats, responding to incidents, and recovering business operations.

**Implementation note:** The listed AWS services are recommendations for a potential implementation. Their inclusion does not mean they have been deployed or configured in an actual AWS environment.

## 8. Cybersecurity Improvement Plan

### 8.1 Purpose

The purpose of this improvement plan is to address the cybersecurity weaknesses identified during the assessment of CloudSecure Solutions Ltd.

The plan prioritises critical and high risks, assigns responsible teams, establishes implementation timelines, and defines measurable outcomes.

### 8.2 Improvement Roadmap

| Priority | Recommended Action | Responsible Team | Target Timeline | Expected Outcome |
|---|---|---|---|---|
| Critical | Enforce MFA for all human IAM users | Cloud Security / IAM Team | 0–7 days | Stronger authentication and reduced account compromise risk |
| Critical | Secure S3 buckets using encryption and restrictive access policies | Cloud Security Team | 0–7 days | Improved protection of sensitive customer information |
| High | Review IAM permissions and implement least privilege | IAM Team | 1–2 weeks | Reduced excessive permissions |
| High | Enable and centralise CloudTrail logging and security alerts | SOC / Cloud Security Team | 1–2 weeks | Improved security monitoring and detection |
| High | Establish a complete AWS asset inventory | IT Asset Management Team | 2–3 weeks | Improved visibility of cloud resources |
| High | Develop and test an incident response plan | SOC / GRC Team | 2–4 weeks | Improved incident preparedness |
| High | Test backup restoration and document recovery procedures | IT Operations Team | 3–4 weeks | Improved recovery readiness |
| High | Approve cybersecurity policies and assign risk owners | Management / GRC Team | 3–4 weeks | Stronger governance and accountability |

### 8.3 Implementation Phases

**Phase 1: Immediate Risk Reduction (0–7 Days)**

- Enforce MFA for human IAM users.
- Review sensitive S3 bucket permissions.
- Enable appropriate encryption and block public access.
- Escalate critical risks to management.

**Phase 2: Security Control Improvements (1–2 Weeks)**

- Review excessive IAM permissions.
- Strengthen CloudTrail logging coverage.
- Configure security monitoring and alerting.
- Establish regular access reviews.

**Phase 3: Governance and Operational Readiness (2–4 Weeks)**

- Complete the AWS asset inventory.
- Develop an incident response plan.
- Test backup restoration procedures.
- Approve cybersecurity policies.
- Assign risk owners and remediation accountability.

### 8.4 Key Performance Indicators (KPIs)

The organisation should measure improvement using the following indicators:

| KPI | Target |
|---|---|
| Human IAM users with MFA enabled | 100% |
| Identified sensitive S3 buckets with approved encryption and access controls | 100% |
| Critical IAM permissions reviewed | 100% |
| In-scope AWS environments covered by required CloudTrail logging | 100% |
| Critical and high risks with assigned owners | 100% |
| Incident response plan documented and approved | 100% |
| Scheduled backup restoration tests completed | 100% |
| Cybersecurity policy review | At least annually |

### 8.5 Monitoring and Review

The GRC team should monitor implementation progress through periodic reviews and report outstanding risks to management.

Risk owners should provide evidence that corrective actions have been completed. The organisation should reassess residual risk after controls are implemented and tested.

Any overdue critical risk should be escalated to management for immediate attention.

### 8.6 Improvement Plan Conclusion

The proposed four-week improvement roadmap provides a structured approach to reducing cybersecurity risks and strengthening the organisation's security posture.

Successful implementation will improve governance, identity management, data protection, security monitoring, incident response, and business recovery capabilities.

**Implementation limitation:** The timelines and KPI targets are proposed planning objectives for the simulated organisation. They are not evidence of completed remediation or verified security compliance.

## 9. Executive Summary and Final Findings

### 9.1 Executive Summary

A cybersecurity assessment was conducted on the fictional organisation CloudSecure Solutions Ltd. using the NIST Cybersecurity Framework (CSF) 2.0.

The assessment evaluated the organisation's cybersecurity governance, asset management, identity and access management, data protection, security monitoring, incident response, and business recovery practices.

Eight cybersecurity risks were identified across the six NIST CSF 2.0 functions.

The risk assessment produced the following results:

- 2 Critical risks.
- 6 High risks.
- 0 Moderate risks.
- 0 Low risks.

The most significant concerns involve inadequate MFA coverage, excessive IAM permissions, insufficient S3 data protection, and inconsistent security monitoring.

The assessment recommends immediate improvements to identity management and sensitive data protection, followed by improvements to governance, monitoring, incident response, and recovery capabilities.

### 9.2 Key Findings

**Finding 1: Weak Identity and Access Management**

Some IAM users lack MFA, while certain users have excessive permissions.

This increases the risk of unauthorised access and privilege misuse.

**Finding 2: Inadequate Data Protection**

Sensitive customer information stored in S3 lacks adequate encryption and access restrictions.

This creates a risk of unauthorised disclosure or exposure of confidential information.

**Finding 3: Insufficient Security Monitoring**

Inconsistent CloudTrail logging and limited alerts reduce visibility into suspicious AWS activities.

This could delay security detection and investigation.

**Finding 4: Weak Incident Response Readiness**

The organisation lacks a documented incident response plan.

This could lead to confusion, delayed containment, and ineffective incident communication during a security event.

**Finding 5: Governance and Recovery Weaknesses**

The absence of formal cybersecurity policies and untested backup restoration procedures creates accountability and business continuity concerns.

### 9.3 Overall Risk Position

The organisation's simulated cybersecurity risk position is assessed as requiring significant improvement.

Critical risks should receive immediate management attention, particularly those involving identity security and sensitive customer information.

High risks should be addressed through the proposed four-week improvement roadmap.

### 9.4 Final Recommendations to Management

Management should:

1. Approve and support the cybersecurity improvement roadmap.
2. Prioritise remediation of critical risks.
3. Assign accountable owners to all identified risks.
4. Provide appropriate resources for AWS security improvements.
5. Establish regular cybersecurity monitoring and reporting.
6. Review the effectiveness of implemented controls.
7. Conduct periodic risk assessments using NIST CSF 2.0.

### 9.5 Final Assessment Conclusion

The assessment demonstrates how NIST CSF 2.0 can provide a structured approach to identifying, evaluating, prioritising, and managing cybersecurity risks.

Implementing the recommended improvements would strengthen the organisation's security governance, protect sensitive information, improve threat detection, support incident response, and increase operational resilience.

The organisation should treat cybersecurity as an ongoing risk management responsibility rather than a one-time technical exercise.

**Assessment limitation:** These findings are based entirely on a fictional training scenario. They represent an analytical exercise, not an independent audit, verified compliance assessment, or confirmation of an actual security incident.

## 10. Knowledge Assessment and GRC Analyst Reflection

### 10.1 Knowledge Assessment Results

The Day 17 knowledge assessment evaluated my understanding of NIST Cybersecurity Framework (CSF) 2.0 and its application in cybersecurity risk management.

**Final Assessment Score: 10/10 (100%)**

All ten questions were answered correctly.

The assessment covered:

1. Purpose of the NIST Cybersecurity Framework.
2. The six NIST CSF 2.0 functions.
3. Governance and cybersecurity accountability.
4. Asset identification and risk assessment.
5. Security safeguards and protection controls.
6. Security monitoring and threat detection.
7. Cybersecurity incident response.
8. Business recovery and resilience.
9. Organizational Profiles.
10. Cybersecurity improvement planning.

### 10.2 Practical Assessment Skills Demonstrated

During this practical exercise, I demonstrated the ability to:

- Identify cybersecurity weaknesses in a simulated AWS environment.
- Analyse security gaps using the six NIST CSF 2.0 functions.
- Develop a structured security gap assessment.
- Calculate cybersecurity risk scores using likelihood and impact.
- Classify risks according to their severity.
- Recommend appropriate AWS security controls.
- Develop a prioritised cybersecurity improvement roadmap.
- Communicate cybersecurity findings to management.

### 10.3 GRC Analyst Reflection

This exercise improved my understanding of how Governance, Risk, and Compliance professionals assess and manage cybersecurity risks within cloud environments.

I learned that effective cybersecurity requires more than implementing technical security controls. Organisations also need clear governance structures, documented policies, accountability, continuous monitoring, incident response procedures, and tested recovery plans.

I also gained practical experience mapping security weaknesses to NIST CSF 2.0, developing risk registers, prioritising remediation activities, and communicating recommendations in a structured assessment report.

These skills are relevant to entry-level GRC Analyst, IT Risk Analyst, and Cybersecurity Analyst responsibilities.

### 10.4 Professional Development Goals

To strengthen my GRC and cloud cybersecurity capabilities, I will continue developing skills in:

1. NIST CSF 2.0 implementation and assessment.
2. AWS security governance and compliance.
3. IAM risk assessment and access control reviews.
4. Security risk registers and treatment plans.
5. Cloud security monitoring and incident response.
6. Professional cybersecurity reporting and evidence documentation.

### 10.5 Final Reflection

Day 17 strengthened my ability to approach cybersecurity from a governance and risk management perspective.

I can now explain how an organisation can use NIST CSF 2.0 to understand its cybersecurity posture, identify weaknesses, prioritise risks, and establish a structured improvement programme.

This practical exercise contributes to my ongoing preparation for professional opportunities in SOC operations and Governance, Risk, and Compliance (GRC).

**Training limitation:** The assessment and practical scenario were simulated. The results demonstrate learning and analytical practice, not professional certification or verified experience conducting an independent organisational audit.