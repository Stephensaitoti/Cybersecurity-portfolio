# Day 15 – Introduction to Governance, Risk and Compliance (GRC)

## Organisation
Triple S Technologies

## Department
Information Security and Risk Management

## Analyst Role
Junior GRC Analyst

## 1. Learning Objectives

By completing this exercise, I aim to:

1. Understand the meaning and importance of Governance, Risk and Compliance (GRC).
2. Explain the role of cybersecurity governance in an organisation.
3. Understand how organisations identify, assess, treat and monitor security risks.
4. Distinguish between inherent risk and residual risk.
5. Understand common cybersecurity risk treatment options.
6. Identify the purpose of security policies, standards, procedures and guidelines.
7. Understand the relationship between compliance requirements and security controls.
8. Become familiar with ISO 27001, NIST Cybersecurity Framework and PCI DSS.
9. Understand the AWS Shared Responsibility Model from a GRC perspective.
10. Develop practical skills in creating a cybersecurity risk register and recommending security controls.

## 2. Introduction to GRC

### What is GRC?

Governance, Risk and Compliance (GRC) is an integrated approach that helps organisations achieve their business objectives while managing risks and meeting applicable requirements.

GRC connects organisational leadership, risk management activities and compliance obligations to create a structured approach to security and accountability.

### The Three Pillars of GRC

**1. Governance**

Governance establishes the structure through which an organisation directs and oversees cybersecurity activities.

Key elements include:
- Information security policies.
- Clearly assigned roles and responsibilities.
- Management oversight and accountability.
- Security objectives and strategic direction.
- Approval and review of security decisions.

**2. Risk Management**

Risk management is the continuous process of identifying, assessing, treating and monitoring risks that could affect an organisation.

Key activities include:
- Identifying valuable assets.
- Identifying threats and vulnerabilities.
- Evaluating likelihood and potential impact.
- Selecting appropriate risk treatment options.
- Monitoring remaining risks.

**3. Compliance**

Compliance involves meeting applicable laws, regulations, industry standards, contractual obligations and internal security policies.

Key activities include:
- Identifying applicable compliance requirements.
- Implementing appropriate security controls.
- Maintaining evidence of compliance.
- Conducting audits and assessments.
- Correcting identified compliance gaps.

### Why GRC Matters in Cybersecurity

GRC helps organisations to:

1. Reduce cybersecurity and operational risks.
2. Protect confidential information and business assets.
3. Establish accountability across departments.
4. Support regulatory and contractual obligations.
5. Improve security decision-making.
6. Build customer and stakeholder confidence.
7. Demonstrate that security controls are appropriately designed and operating.

### Practical Example – Triple S Technologies

Triple S Technologies stores sensitive payroll information in AWS S3.

- **Governance:** Management establishes a policy requiring restricted access to payroll information.
- **Risk Management:** A GRC analyst identifies the risk of unauthorised access caused by excessive IAM permissions.
- **Compliance:** The organisation evaluates applicable privacy, contractual and internal requirements and checks whether access controls and audit evidence satisfy them.

**Key takeaway:** Governance establishes direction, risk management addresses uncertainty and potential harm, and compliance demonstrates that applicable requirements are being met.

## 3. Cybersecurity Risk Assessment Methodology

Triple S Technologies uses a structured risk assessment process to identify and evaluate cybersecurity risks affecting its AWS environment.

### Risk Assessment Process

1. **Asset identification:** Identify systems, applications, data and infrastructure requiring protection.
2. **Threat identification:** Identify potential events or actors that could cause harm.
3. **Vulnerability identification:** Identify weaknesses that could be exploited.
4. **Risk analysis:** Evaluate the likelihood and potential impact of each risk.
5. **Risk evaluation:** Prioritise risks based on their calculated scores and organisational risk criteria.
6. **Risk treatment:** Select appropriate controls or treatment strategies.
7. **Monitoring:** Review risk levels and control effectiveness regularly.

### Risk Scoring Methodology

For this training exercise, Triple S Technologies uses a 1–5 scoring scale.

**Likelihood scale**

| Score | Rating | Description |
|---|---|---|
| 1 | Rare | Very unlikely to occur |
| 2 | Unlikely | Could occur but is not expected |
| 3 | Possible | May occur under certain conditions |
| 4 | Likely | Expected to occur in many circumstances |
| 5 | Almost Certain | Expected to occur frequently |

**Impact scale**

| Score | Rating | Description |
|---|---|---|
| 1 | Insignificant | Minimal operational effect |
| 2 | Minor | Limited disruption or damage |
| 3 | Moderate | Noticeable operational or financial impact |
| 4 | Major | Significant disruption or data exposure |
| 5 | Severe | Critical business impact or serious data compromise |

### Risk Calculation

Risk Score = Likelihood × Impact

For this exercise, the organisation uses the following illustrative risk bands:

| Score | Risk Level |
|---|---|
| 1–4 | Low |
| 5–9 | Moderate |
| 10–16 | High |
| 17–25 | Critical |

These thresholds are training assumptions, not universal standards. A real organisation must formally approve its own risk assessment methodology and thresholds.

### Risk Treatment Options

1. **Risk Mitigation:** Implement controls to reduce likelihood or impact.
2. **Risk Avoidance:** Stop the activity that creates the risk.
3. **Risk Transfer:** Shift some financial or operational consequences to another party through an appropriate arrangement, such as insurance.
4. **Risk Acceptance:** Formally accept the risk within approved risk appetite, document the decision and monitor it.

### Inherent and Residual Risk

- Inherent risk is evaluated before considering the relevant controls.
- Residual risk is the remaining risk after implemented controls are considered.

A residual risk must be assessed using the same likelihood and impact methodology. It should not automatically be assumed to be low simply because controls exist.

## 4. Practical Risk Identification Scenario

### Scenario

Triple S Technologies uses AWS cloud services to store employee payroll information and operate business applications. A simulated security review identified four potential security risks requiring assessment and treatment.

### Identified Risks

**Risk 1: Publicly Accessible S3 Bucket**
- Asset: Employee payroll records stored in Amazon S3.
- Threat: Unauthorised individuals accessing confidential payroll information.
- Vulnerability: Insecure bucket permissions allowing public access.
- Potential impact: Data exposure, privacy violations, financial losses and reputational damage.

**Risk 2: Excessive IAM Permissions and Missing MFA**
- Asset: AWS user accounts and privileged identities.
- Threat: Account compromise or misuse of privileged access.
- Vulnerability: Excessive permissions and lack of enforced MFA for privileged accounts.
- Potential impact: Unauthorised changes to cloud resources, data exposure and privilege escalation.

**Risk 3: Incomplete CloudTrail Logging**
- Asset: AWS audit records and security monitoring capability.
- Threat: Malicious or unauthorised activity remaining undetected.
- Vulnerability: Incomplete CloudTrail coverage and insufficient monitoring.
- Potential impact: Delayed incident detection, incomplete investigations and reduced accountability.

**Risk 4: Unrestricted SSH Access**
- Asset: EC2 instances hosting business applications.
- Threat: Unauthorised remote access attempts against cloud servers.
- Vulnerability: A security group permits inbound SSH connections from `0.0.0.0/0`.
- Potential impact: Server compromise, unauthorised access and disruption of business services.

### Risk Identification Conclusion

The four risks affect confidentiality, integrity and availability. They require prioritisation according to their likelihood and potential business impact.

All findings in this exercise are simulated for cybersecurity and GRC training purposes. No actual AWS resources or company systems were inspected.

## 5. Practical Risk Register

The following risk register documents the four identified risks, their initial likelihood and impact ratings, and their priority levels.

| Risk ID | Identified Risk | Likelihood (1–5) | Impact (1–5) | Risk Score | Risk Level |
|---|---|---:|---:|---:|---|
| R-01 | Publicly accessible S3 bucket containing payroll records | 4 | 5 | 20 | Critical |
| R-02 | Excessive IAM permissions and missing MFA | 4 | 4 | 16 | High |
| R-03 | Incomplete CloudTrail logging coverage | 3 | 4 | 12 | High |
| R-04 | Unrestricted inbound SSH access to EC2 instances | 4 | 4 | 16 | High |

### Risk Prioritisation

**R-01 — Critical:** The potential exposure of sensitive payroll records requires urgent attention. Public access should be blocked and bucket permissions reviewed.

**R-02 — High:** Excessive permissions and missing MFA increase the risk of account compromise and unauthorised administrative activity.

**R-03 — High:** Incomplete audit logging can delay detection and investigation of security incidents.

**R-04 — High:** Allowing inbound SSH connections from any IPv4 address increases exposure to unauthorised access attempts.

### Risk Ownership

| Risk ID | Suggested Risk Owner |
|---|---|
| R-01 | Cloud Security Lead / Data Owner |
| R-02 | IAM Administrator / Identity Owner |
| R-03 | Security Operations Lead |
| R-04 | Cloud Infrastructure Lead |

Risk owners are responsible for coordinating risk treatment, monitoring progress and escalating risks when necessary. Formal risk acceptance must be approved by an authorised person.

**Assessment note:** These initial scores represent inherent risk estimates before considering the effectiveness of additional security controls. They are hypothetical values for this training exercise.

## 6. AWS Security Control Recommendations

The following controls are recommended to reduce the risks identified in the Triple S Technologies scenario.

### R-01: Publicly Accessible S3 Bucket

**Recommended controls:**
1. Enable Amazon S3 Block Public Access at the appropriate account and bucket levels.
2. Review bucket policies and access control lists (ACLs).
3. Apply least-privilege permissions to users and applications.
4. Enable server-side encryption for stored payroll records.
5. Enable appropriate S3 data event logging through CloudTrail for sensitive data access monitoring.

**Security objective:** Protect the confidentiality of employee payroll records and prevent unauthorised access.

### R-02: Excessive IAM Permissions and Missing MFA

**Recommended controls:**
1. Enforce MFA for privileged IAM users and appropriate workforce identities.
2. Apply the principle of least privilege.
3. Review and remove unnecessary IAM permissions.
4. Use IAM Access Analyzer to identify unintended external access and policy risks.
5. Conduct regular access reviews.

**Security objective:** Reduce the likelihood of compromised accounts being used to access or modify sensitive resources.

### R-03: Incomplete CloudTrail Logging

**Recommended controls:**
1. Configure an appropriate multi-Region CloudTrail trail.
2. Enable management event logging.
3. Configure S3 data events for sensitive buckets where required.
4. Protect log storage using restrictive permissions and appropriate retention controls.
5. Create monitoring alerts for suspicious activity.

**Security objective:** Improve visibility, accountability, incident detection and investigation capabilities.

### R-04: Unrestricted Inbound SSH Access

**Recommended controls:**
1. Restrict inbound SSH access to approved administrator IP ranges.
2. Consider AWS Systems Manager Session Manager to avoid exposing SSH directly to the internet.
3. Use secure authentication and manage SSH keys appropriately where SSH is necessary.
4. Apply security patches regularly.
5. Monitor administrative access and review security group rules.

**Security objective:** Reduce exposure of EC2 instances to unauthorised remote access.

### Control Recommendation Summary

| Risk ID | Main Recommended Control | Expected Benefit |
|---|---|---|
| R-01 | S3 Block Public Access | Reduces unauthorised data exposure |
| R-02 | Least privilege and MFA | Strengthens identity security |
| R-03 | CloudTrail monitoring | Improves audit visibility |
| R-04 | Restrict SSH / Session Manager | Reduces remote access exposure |

**Important:** These are recommendations, not evidence that the controls have already been implemented. Their effectiveness must be tested and monitored after deployment.

## 7. Risk Treatment and Residual Risk Assessment

### Risk Treatment Strategy

The recommended treatment strategy for all four identified risks is mitigation. Mitigation involves implementing security controls to reduce the likelihood and/or impact of a risk.

The four standard risk treatment options are:

- **Mitigation:** Reduce risk through security controls.
- **Avoidance:** Eliminate the activity or condition creating the risk.
- **Transfer:** Shift some financial or contractual consequences to another party, for example through appropriate insurance or contractual arrangements.
- **Acceptance:** Formally acknowledge and approve a risk within the organisation's risk appetite.

### Residual Risk Assessment

Residual risk represents the risk remaining after relevant security controls have been implemented and their effectiveness assessed.

| Risk ID | Inherent Score | Treatment | Residual Likelihood | Residual Impact | Residual Score | Residual Level |
|---|---:|---|---:|---:|---:|---|
| R-01 | 20 | Mitigate | 2 | 5 | 10 | High |
| R-02 | 16 | Mitigate | 2 | 4 | 8 | Moderate |
| R-03 | 12 | Mitigate | 2 | 3 | 6 | Moderate |
| R-04 | 16 | Mitigate | 2 | 3 | 6 | Moderate |

### Residual Risk Analysis

**R-01 — S3 Data Exposure:** Blocking public access and applying restrictive bucket policies can reduce the likelihood of unauthorised access. However, the potential impact remains severe because payroll information is sensitive. Residual risk is High.

**R-02 — IAM Security:** Enforcing MFA and least-privilege permissions reduces the likelihood of account compromise and privilege misuse. Residual risk is Moderate.

**R-03 — CloudTrail Logging:** Improving logging coverage and security monitoring reduces the likelihood that suspicious activity will remain undetected. Residual risk is Moderate.

**R-04 — SSH Exposure:** Restricting SSH access and considering Systems Manager Session Manager reduces exposure to unauthorised remote access attempts. Residual risk is Moderate.

### Risk Acceptance and Monitoring

Residual risks must be reviewed against the organisation's approved risk appetite.

Any residual risk above the organisation's acceptable threshold must be escalated to an authorised decision-maker. Risk acceptance should be documented, approved and periodically reviewed.

The organisation should also monitor control effectiveness through security assessments, access reviews, logging reviews and regular risk register updates.

**Assessment limitation:** Residual scores are illustrative estimates for this simulated exercise. They assume the proposed controls are implemented effectively. They must not be treated as verified outcomes without control testing and supporting evidence.

## 8. Security Control Mapping and Compliance Considerations

### 8.1 NIST Cybersecurity Framework (CSF) 2.0 Mapping

The NIST CSF 2.0 provides a structured approach to managing cybersecurity risks through six core functions.

| NIST CSF Function | Application to the Scenario |
|---|---|
| Govern | Establish security policies, risk ownership and accountability. |
| Identify | Identify sensitive payroll data, AWS assets and security risks. |
| Protect | Apply S3 security, IAM least privilege, MFA and network restrictions. |
| Detect | Use CloudTrail and security monitoring to identify suspicious activity. |
| Respond | Investigate security alerts and follow incident response procedures. |
| Recover | Restore affected services and improve security controls after incidents. |

### 8.2 ISO/IEC 27001:2022 Considerations

ISO/IEC 27001 supports the establishment and continual improvement of an Information Security Management System (ISMS).

Its application to this scenario includes:

- Establishing an information security risk assessment process.
- Maintaining a documented risk register.
- Assigning information security responsibilities.
- Selecting and implementing appropriate security controls.
- Monitoring control effectiveness.
- Reviewing and improving the ISMS.

The organisation should assess applicable Annex A controls through its risk treatment process and document control applicability in its Statement of Applicability (SoA).

### 8.3 CIS Critical Security Controls Considerations

The CIS Controls provide practical safeguards that can support the identified risk treatments.

Relevant examples include:

- **Account Management:** Maintain control over user and administrator accounts.
- **Access Control Management:** Restrict permissions according to business needs.
- **Audit Log Management:** Collect, protect and review security logs.
- **Secure Configuration of Enterprise Assets and Software:** Maintain secure configurations for cloud resources and infrastructure.
- **Data Protection:** Protect sensitive information against unauthorised access and exposure.

### 8.4 Compliance and Governance Considerations

Triple S Technologies should consider applicable legal, regulatory and contractual obligations relating to employee personal information.

If operating in South Africa, the Protection of Personal Information Act (POPIA) may be relevant to the processing and protection of employee payroll information.

The organisation should:

1. Identify applicable privacy and security obligations.
2. Establish accountability for protecting personal information.
3. Restrict access to payroll records.
4. Maintain appropriate technical and organisational safeguards.
5. Document security incidents and follow applicable notification obligations.
6. Review compliance regularly.

### 8.5 Control Mapping Conclusion

Frameworks such as NIST CSF 2.0, ISO/IEC 27001 and CIS Controls provide useful guidance for organising security governance and risk treatment.

They support a structured approach to identifying risks, selecting safeguards, monitoring security performance and improving organisational resilience.

**Important:** This exercise demonstrates framework alignment, not formal certification or proof of legal compliance. Actual compliance requires an organisation-specific assessment and supporting evidence.

## 9. GRC Assessment Findings and Executive Summary

### 9.1 Executive Summary

A simulated cybersecurity risk assessment was conducted for Triple S Technologies, an organisation using AWS cloud services to store employee payroll information and operate business applications.

The assessment identified four significant security risks involving Amazon S3 access permissions, IAM security, CloudTrail logging and EC2 network exposure.

The assessment used a likelihood-and-impact scoring methodology to prioritise risks and recommend appropriate treatment measures.

The results indicate one Critical inherent risk and three High inherent risks. Recommended security controls are expected to reduce the assessed likelihood of these risks, subject to successful implementation and verification.

### 9.2 Summary of Findings

| Risk ID | Finding | Inherent Level | Residual Level | Recommended Priority |
|---|---|---|---|---|
| R-01 | Publicly accessible S3 bucket | Critical | High | Urgent |
| R-02 | Excessive IAM permissions and missing MFA | High | Moderate | High |
| R-03 | Incomplete CloudTrail logging | High | Moderate | High |
| R-04 | Unrestricted inbound SSH access | High | Moderate | High |

### 9.3 Key Recommendations

**Priority 1 — Protect Sensitive Payroll Information**
- Enable S3 Block Public Access.
- Review bucket policies and permissions.
- Apply encryption and appropriate data access monitoring.

**Priority 2 — Strengthen Identity and Access Management**
- Enforce MFA for privileged accounts.
- Apply least-privilege access.
- Conduct regular IAM access reviews.

**Priority 3 — Improve Security Monitoring**
- Configure appropriate CloudTrail coverage.
- Protect audit logs.
- Establish alerts for suspicious activity.

**Priority 4 — Secure Cloud Network Access**
- Restrict inbound SSH access to approved sources.
- Consider Systems Manager Session Manager.
- Review security group configurations regularly.

### 9.4 Governance and Management Actions

Management should:

1. Assign accountable owners to all identified risks.
2. Approve risk treatment plans and implementation deadlines.
3. Allocate appropriate resources for security improvements.
4. Review residual risks against the approved risk appetite.
5. Require evidence that implemented controls operate effectively.
6. Maintain and periodically update the risk register.

### 9.5 Overall Assessment Conclusion

The simulated assessment demonstrates how governance, risk management and compliance activities can help an organisation identify weaknesses, prioritise security improvements and assign accountability.

The most urgent concern is the potential exposure of sensitive payroll records through publicly accessible S3 storage.

The organisation should prioritise this issue while strengthening IAM controls, audit logging and network security.

This report is a simulated training assessment. It does not represent an actual security audit, formal compliance certification or verified assessment of a live AWS environment.

## 10. Knowledge Assessment Results

### Assessment Summary

- Topic: Introduction to Governance, Risk and Compliance (GRC)
- Total Questions: 10
- Correct Answers: 10
- Incorrect Answers: 0
- Final Score: 10/10
- Percentage: 100%
- Result: Passed

### Topics Assessed

The knowledge assessment tested understanding of:

1. Cybersecurity vulnerabilities and risk identification.
2. Likelihood and impact scoring.
3. Risk mitigation and treatment options.
4. Inherent risk and residual risk.
5. Governance principles and accountability.
6. The AWS Shared Responsibility Model.
7. NIST Cybersecurity Framework 2.0.
8. ISO/IEC 27001.
9. AWS security controls and risk reduction.
10. Formal risk acceptance.

### Assessment Conclusion

The assessment demonstrated a strong understanding of fundamental GRC principles, cybersecurity risk assessment and security governance.

The learner achieved a perfect score of 100%, demonstrating readiness to apply these foundational concepts in practical risk assessment exercises.

## 11. GRC Analyst Reflection and Lessons Learned

### 11.1 Skills Practised

During this practical exercise, I developed and demonstrated the following skills:

- Identifying cybersecurity risks affecting cloud environments.
- Distinguishing between threats, vulnerabilities and risks.
- Assessing likelihood and business impact.
- Calculating inherent and residual risk scores.
- Building and maintaining a structured risk register.
- Recommending appropriate AWS security controls.
- Applying risk treatment strategies.
- Mapping security recommendations to recognised frameworks.
- Communicating assessment findings and recommendations.
- Understanding risk ownership, governance and accountability.

### 11.2 Key Lessons Learned

1. Cybersecurity risk management requires a structured and repeatable assessment process.
2. Technical vulnerabilities must be evaluated according to their potential business impact.
3. Security controls should be selected according to identified risks.
4. Implementing controls does not automatically eliminate risk.
5. Residual risks require monitoring and, where appropriate, formal management acceptance.
6. Frameworks such as NIST CSF and ISO/IEC 27001 help organisations structure their security programmes.
7. Effective GRC analysts must communicate technical findings in clear business language.

### 11.3 Areas for Further Development

To strengthen my GRC capabilities, I will continue developing skills in:

- AWS IAM policy analysis.
- Cloud security configuration reviews.
- Risk assessment and control testing.
- Audit evidence collection and documentation.
- Security compliance mapping.
- Security governance reporting.

### 11.4 Personal Reflection

This exercise improved my understanding of how organisations manage cybersecurity risks beyond technical detection and incident response.

I learned that a GRC analyst must identify risks, evaluate their business impact, recommend appropriate controls, document evidence and communicate findings to management.

The practical assessment also helped me understand how AWS security services and recognised cybersecurity frameworks can support organisational risk management.

My next learning objective is to deepen my practical understanding of cloud security controls, audit evidence and compliance assessments as I continue building my cybersecurity portfolio.

