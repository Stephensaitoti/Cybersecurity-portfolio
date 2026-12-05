# Day 28 — Integrated SOC and GRC Security Assessment

## 1. Learning Objectives

By completing this assessment, I aim to demonstrate the ability to:

1. Integrate Security Operations Centre (SOC) investigation techniques with Governance, Risk and Compliance (GRC) practices.
2. Evaluate a simulated AWS cloud environment from a security architecture perspective.
3. Analyse simulated security logs and identify suspicious activities, potential threats and security incidents.
4. Apply incident response principles to investigate, contain and recommend remediation for identified threats.
5. Assess cloud security risks using likelihood, impact and risk scoring methodologies.
6. Evaluate AWS security controls against recognised security frameworks and best practices.
7. Identify relevant audit evidence and assess security governance and compliance readiness.
8. Communicate technical security findings, business risks and remediation priorities to management.
9. Demonstrate collaboration between SOC, cloud engineering, risk management and compliance functions.
10. Produce a structured integrated security assessment report using professional cybersecurity documentation practices.

### Assessment Scope and Limitations

This is a simulated educational assessment based on a fictional organisation, Triple S Technologies. No live AWS account, production infrastructure or real organisational security records were accessed. All evidence and findings will be treated as simulated unless explicitly identified otherwise. No formal compliance certification or independent audit is claimed.

## 2. Organisation and AWS Environment Overview

### 2.1 Organisation Background

Triple S Technologies is a fictional technology company that provides digital services and cloud-hosted business applications to customers.

The organisation relies on cloud infrastructure to support business operations, manage sensitive information and maintain service availability.

As its cloud environment grows, the organisation must maintain effective security monitoring, access management, risk governance and compliance oversight.

### 2.2 Simulated AWS Environment

The assessment considers a hypothetical AWS environment containing the following services and components:

| AWS Service or Component | Purpose |
|---|---|
| Amazon VPC | Provides logically isolated cloud networking |
| Public and private subnets | Separate internet-facing and internal workloads |
| Internet Gateway | Enables internet connectivity for appropriately routed resources |
| Security Groups | Control inbound and outbound instance traffic |
| AWS IAM | Manages identities, roles and permissions |
| AWS CloudTrail | Records supported account activity and API events |
| Amazon S3 | Provides cloud object storage |
| AWS Config | Records resource configurations and evaluates configuration compliance |
| Amazon GuardDuty | Detects potential threats using supported data sources |
| AWS Security Hub CSPM | Provides visibility into security posture and findings |

### 2.3 Key Business Assets

The assessment considers these hypothetical business assets:

1. Customer information stored in cloud storage.
2. Administrative IAM identities and privileged credentials.
3. Business applications hosted in the cloud.
4. Financial and operational records.
5. Security logs and audit evidence.
6. Cloud networking and infrastructure configurations.

### 2.4 Security Assessment Priorities

The integrated SOC and GRC assessment will focus on:

- Identity and access management.
- Privileged account protection and MFA.
- Network security and segmentation.
- Data protection and storage security.
- Security logging and threat detection.
- Incident response readiness.
- Risk management and compliance evidence.

### 2.5 Assessment Boundary

This assessment is limited to the simulated AWS environment and its hypothetical security controls. The services listed represent the intended environment for analysis, not verified deployed resources.

No live AWS resources were inspected or modified.

## 3. Integrated SOC Investigation Methodology

### 3.1 Investigation Objectives

The SOC investigation aims to identify suspicious activity, establish a timeline of relevant events, evaluate potential security impact and recommend appropriate response actions.

The investigation will focus on simulated authentication events, privileged IAM activity, network traffic and security monitoring alerts.

### 3.2 Evidence Sources

The following simulated evidence sources will support the investigation:

| Evidence Source | Investigation Purpose |
|---|---|
| AWS CloudTrail management events | Review IAM changes and supported AWS API activity |
| Authentication logs | Identify failed logins, successful logins and unusual access patterns |
| Firewall logs | Examine permitted and blocked network connections |
| GuardDuty findings | Review hypothetical threat detection alerts |
| IAM configuration records | Evaluate permissions, users, roles and privileged access |
| AWS Config records | Review hypothetical resource configuration and compliance status |

Note: S3 object-level API activity, such as GetObject, requires CloudTrail S3 data events to be configured. It must not be assumed to appear in management event records.

### 3.3 Investigation Process

The investigation follows these stages:

1. Alert identification: Receive and review a simulated security alert.
2. Initial triage: Determine the alert's relevance, severity and potential business impact.
3. Evidence collection: Gather relevant logs, identity records and configuration evidence.
4. Event correlation: Compare timestamps, usernames, source IP addresses and affected resources.
5. Threat assessment: Determine whether the evidence suggests suspicious or potentially malicious activity.
6. Incident classification: Assign an appropriate severity based on likelihood, impact and available evidence.
7. Response recommendations: Propose containment, investigation, eradication and recovery actions.
8. Documentation: Record findings, evidence limitations and recommendations.

### 3.4 SOC Investigation Principles

The investigation will apply the following principles:

- Preserve evidence integrity and document evidence sources.
- Use timestamps and event identifiers to correlate activity.
- Distinguish confirmed observations from assumptions.
- Avoid attributing activity to a person without sufficient evidence.
- Prioritise containment actions according to business impact.
- Escalate significant security findings through appropriate governance channels.

### 3.5 Integration with GRC

SOC findings will be shared with GRC stakeholders to support:

- Security risk identification and assessment.
- Control effectiveness reviews.
- Risk register updates.
- Audit evidence collection.
- Remediation tracking.
- Management reporting and governance oversight.

The SOC identifies and investigates operational security events, while GRC evaluates their broader risk, control and compliance implications.

## 4. Simulated Security Incident Scenario

### 4.1 Incident Overview

During a routine security monitoring exercise, the simulated SOC team identifies unusual activity involving a privileged IAM identity in the fictional Triple S Technologies AWS environment.

The activity includes repeated authentication failures followed by a successful login and unexpected changes to the identity's access permissions.

The SOC team initiates an investigation to determine whether the activity represents a potential account compromise.

### 4.2 Simulated Security Event Timeline

The following events are fictional and created exclusively for this educational assessment.

| Time (UTC) | Event | Observation |
|---|---|---|
| 08:10 | Failed authentication | An authentication attempt involving the privileged identity fails |
| 08:12 | Failed authentication | Another unsuccessful attempt is recorded |
| 08:15 | Successful authentication | A successful login is recorded from an unfamiliar source IP |
| 08:18 | IAM activity | A new access key is created for the privileged identity |
| 08:21 | IAM policy change | Administrator-level permissions are attached to the identity |
| 08:25 | Security alert | The monitoring team identifies unusual privileged account activity |

### 4.3 Initial Indicators of Concern

The SOC team identifies the following potential indicators:

1. Repeated authentication failures before a successful login.
2. Successful authentication from an unfamiliar source IP address.
3. Creation of a new access key following the successful login.
4. Assignment of administrator-level permissions.
5. A sequence of privileged actions within a short period.

### 4.4 Initial Security Assessment

The event sequence raises concerns about possible credential compromise and unauthorised privilege escalation.

However, the available simulated evidence does not independently establish who performed the activity, whether the account was compromised or whether business data was accessed.

Further investigation is therefore required before confirming the incident's root cause and full impact.

### 4.5 Initial Incident Classification

**Provisional severity: High**

The activity involves a privileged identity and potentially excessive permissions. The incident should receive urgent investigation and appropriate containment consideration.

The classification may be revised as additional evidence becomes available.

### 4.6 Investigation Priorities

The SOC team should:

- Verify whether the login was authorised.
- Review the identity's authentication and MFA status.
- Investigate the access key creation event.
- Examine the administrator policy attachment.
- Review subsequent API activity associated with the identity.
- Identify affected resources and assess potential data exposure.
- Preserve relevant logs and evidence.
- Escalate confirmed findings to GRC and cloud security stakeholders.

**Evidence limitation:** This is a simulated incident scenario. No real AWS account activity or production security incident is being reported.

## 5. Security Evidence Analysis and Findings

### 5.1 Evidence Summary

The simulated incident provides the following evidence:

| Evidence ID | Evidence Description | Security Significance |
|---|---|---|
| E-01 | Two failed authentication attempts | May indicate incorrect credentials or attempted unauthorised access |
| E-02 | Successful login from an unfamiliar source IP | Requires verification against approved access patterns |
| E-03 | Creation of a new IAM access key | May introduce an additional authentication mechanism |
| E-04 | Administrator-level policy attachment | Creates potentially excessive privileged access |
| E-05 | Security monitoring alert | Indicates that the activity requires investigation |

### 5.2 Authentication Analysis

The two failed authentication attempts preceding the successful login may indicate credential guessing, incorrect credentials or legitimate user error.

The subsequent successful login from an unfamiliar source IP increases the need for investigation.

The SOC team should verify the identity's expected login patterns, MFA configuration, source network and associated authentication records.

The available evidence does not establish that the successful login was performed by an attacker.

### 5.3 IAM Activity Analysis

The creation of a new access key followed by administrator-level policy attachment represents a significant security concern.

The investigation should establish:

- Whether the access key creation was authorised.
- Whether the new key was subsequently used.
- Whether the identity required administrator-level permissions.
- Whether the policy attachment followed an approved change process.
- Whether other IAM users, roles or policies were modified.

CloudTrail management events can provide evidence of supported IAM API operations, including CreateAccessKey and AttachUserPolicy.

### 5.4 Potential Security Impact

If the activity was unauthorised, excessive administrative permissions could enable an attacker to:

1. Access cloud resources beyond their legitimate requirements.
2. Modify security configurations.
3. Create or modify additional identities and credentials.
4. Potentially access sensitive information.
5. Disrupt business applications and cloud services.

These are potential consequences, not confirmed outcomes of the simulated evidence.

### 5.5 Evidence Reliability and Limitations

The evidence is simulated and intended to demonstrate an investigation process.

Before making a real-world incident determination, analysts would need to validate:

- Original log records and their integrity.
- Event timestamps and account identifiers.
- Source IP ownership and reputation.
- MFA and identity authentication records.
- Subsequent API activity and resource access.
- Relevant change approvals and business justifications.

### 5.6 Preliminary Investigation Conclusion

The evidence indicates a potentially serious privileged-account security incident requiring urgent investigation.

The combination of unusual authentication activity, access key creation and administrator-level permission assignment warrants escalation.

However, account compromise, data exfiltration and business disruption remain unconfirmed and must not be reported as established facts.

## 6. Incident Response and Remediation Plan

### 6.1 Incident Response Objectives

The response aims to reduce potential damage, secure affected identities, preserve investigation evidence and restore confidence in the simulated AWS environment.

The response follows four key operational phases: preparation, detection and analysis, containment and recovery, and post-incident improvement.

### 6.2 Immediate Containment Recommendations

The SOC and cloud security teams should recommend the following actions, subject to appropriate authorisation:

1. Validate the suspicious login with the identity owner and relevant administrators.
2. Preserve relevant CloudTrail, authentication and security monitoring records.
3. Review the newly created IAM access key and deactivate it if unauthorised.
4. Remove unauthorised administrator-level permissions after confirming the legitimate access requirements.
5. Review the affected IAM identity for additional credentials or policy changes.
6. Apply appropriate controls to prevent further unauthorised access.
7. Review active sessions and use suitable session-revocation or explicit-deny controls where necessary.

**Important:** Deactivating an access key prevents future authenticated requests using that key, but it does not automatically terminate every existing session or revoke credentials issued through other mechanisms.

### 6.3 Eradication Recommendations

After containment, the organisation should:

- Remove unauthorised IAM credentials.
- Remove unauthorised policy attachments.
- Review and correct excessive permissions.
- Investigate other potentially affected identities.
- Rotate credentials where compromise is suspected.
- Address any identified weaknesses in authentication and access management.

### 6.4 Recovery Recommendations

The organisation should:

1. Restore affected IAM configurations to approved states.
2. Verify that legitimate users retain required access.
3. Confirm that MFA protections are enforced for privileged identities.
4. Validate relevant security monitoring and logging configurations.
5. Review affected workloads and services for unauthorised changes.
6. Monitor the environment for recurring suspicious activity.

### 6.5 Preventive Security Improvements

| Security Area | Recommended Improvement |
|---|---|
| IAM | Apply least-privilege access and regular permission reviews |
| MFA | Enforce MFA for privileged identities |
| Credentials | Establish access key rotation and lifecycle procedures |
| Monitoring | Enable appropriate CloudTrail management event collection |
| Threat Detection | Review GuardDuty findings and escalation procedures |
| Configuration | Use AWS Config to monitor relevant security configurations |
| Governance | Require documented approval for privileged access changes |
| Incident Response | Maintain and periodically test incident response procedures |

### 6.6 Response Validation

Before closing the incident, the organisation should verify that:

- Unauthorised credentials have been addressed.
- Excessive permissions have been corrected.
- Relevant sessions and access paths have been reviewed.
- No additional suspicious activity remains unexplained.
- Logging and monitoring controls are functioning.
- Evidence has been preserved and response actions documented.

### 6.7 Incident Closure Criteria

The incident may be considered ready for closure when the investigation has sufficient evidence, containment and remediation actions have been validated, outstanding risks have been documented and appropriate stakeholders have approved closure.

The simulated evidence does not establish that these actions have actually been performed.

## 7. Integrated Cybersecurity Risk Assessment

### 7.1 Risk Assessment Methodology

The assessment uses a qualitative 5 × 5 risk matrix.

Risk Score = Likelihood × Impact

| Score | Risk Classification |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

Likelihood measures the possibility of a risk occurring, while impact measures its potential consequences for the organisation.

The scores below represent hypothetical inherent risk ratings before remediation.

### 7.2 Integrated Risk Register

| Risk ID | Identified Risk | Likelihood | Impact | Score | Classification |
|---|---|---:|---:|---:|---|
| R-01 | Compromise of privileged IAM identity | 4 | 5 | 20 | Critical |
| R-02 | Unauthorised access key creation | 4 | 4 | 16 | High |
| R-03 | Excessive IAM permissions | 4 | 5 | 20 | Critical |
| R-04 | Insufficient authentication protection | 4 | 4 | 16 | High |
| R-05 | Inadequate security monitoring | 3 | 4 | 12 | High |
| R-06 | Insufficient audit evidence and change documentation | 3 | 3 | 9 | Medium |

### 7.3 Risk Ownership

| Risk ID | Suggested Risk Owner |
|---|---|
| R-01 | Cloud Security Manager |
| R-02 | IAM Administrator |
| R-03 | Cloud Security Architect |
| R-04 | Identity and Access Management Team |
| R-05 | SOC Manager |
| R-06 | GRC and Compliance Manager |

### 7.4 Risk Treatment Plan

| Risk ID | Recommended Treatment | Priority |
|---|---|---|
| R-01 | Investigate possible account compromise and strengthen privileged identity protection | Critical |
| R-02 | Review access key creation, usage and lifecycle controls | High |
| R-03 | Apply least privilege and remove unnecessary administrator permissions | Critical |
| R-04 | Enforce MFA and review authentication policies | High |
| R-05 | Improve logging, alerting and security event correlation | High |
| R-06 | Improve change approval records and audit evidence retention | Medium |

### 7.5 SOC and GRC Risk Collaboration

The SOC team provides technical evidence about suspicious activity, security incidents and control weaknesses.

The GRC team evaluates the business implications, records risks, assigns risk ownership and monitors remediation progress.

Both teams should collaborate to ensure that security findings are translated into measurable risk treatment activities.

### 7.6 Residual Risk Considerations

Residual risk represents the risk remaining after security treatments have been implemented and their effectiveness validated.

Because this assessment is simulated and no remediation has actually been implemented or tested, residual risk scores are not assigned.

The organisation should reassess each risk after obtaining evidence that the recommended controls are operational and effective.

## 8. Security Controls and Compliance Mapping

### 8.1 Purpose of Control Mapping

Security control mapping connects technical security findings with recognised security frameworks and governance requirements.

It helps management understand whether the organisation's security practices support appropriate risk management, operational security and audit readiness.

This assessment uses the following reference frameworks:

- NIST Cybersecurity Framework (CSF) 2.0.
- ISO/IEC 27001:2022.
- CIS Amazon Web Services Foundations Benchmark.
- AWS Well-Architected Framework — Security Pillar.

Mapping indicates relevant control alignment areas. It does not establish certification or formal compliance.

### 8.2 Security Findings and Framework Mapping

| Security Finding | NIST CSF 2.0 | ISO/IEC 27001:2022 Control Area | Recommended Improvement |
|---|---|---|---|
| Excessive IAM permissions | PR.AA | Access control and identity management | Apply least privilege |
| Insufficient MFA protection | PR.AA | Authentication information and secure authentication | Enforce MFA for privileged accounts |
| Unauthorised credential creation risk | PR.AA | Identity lifecycle management | Restrict and monitor credential creation |
| Insufficient security monitoring | DE.CM | Logging and monitoring | Improve security event collection and review |
| Inadequate incident response readiness | RS.MA and RS.AN | Incident management | Maintain documented response procedures |
| Incomplete audit evidence | GV.OV | Documented information and compliance oversight | Improve evidence retention and governance reviews |

### 8.3 AWS Security Control Recommendations

The organisation should consider the following AWS-native capabilities:

| AWS Service | Recommended Security Use |
|---|---|
| AWS IAM | Manage identities, permissions and access policies |
| AWS CloudTrail | Record supported account activity and API events |
| AWS Config | Evaluate resource configuration against security requirements |
| Amazon GuardDuty | Detect potentially malicious or suspicious activity |
| AWS Security Hub CSPM | Review security posture and consolidated findings |
| AWS IAM Access Analyzer | Identify unintended access and review policy exposure |
| Amazon S3 | Apply appropriate encryption, access restrictions and data protection |

Service availability and configuration should be verified before any real-world control effectiveness conclusion is made.

### 8.4 Control Effectiveness Assessment

| Control Area | Preliminary Assessment | Required Evidence |
|---|---|---|
| IAM least privilege | Improvement required | IAM policies and permission review records |
| Privileged MFA | Verification required | MFA configuration and identity records |
| CloudTrail logging | Verification required | Trail configuration and sample event records |
| Threat detection | Verification required | GuardDuty configuration and findings |
| Security configuration monitoring | Verification required | AWS Config rules and compliance records |
| Incident response | Improvement required | Approved incident response plan and exercise records |
| Audit evidence management | Improvement required | Evidence register and review records |

### 8.5 Compliance and Audit Readiness

To improve audit readiness, Triple S Technologies should maintain:

1. Documented security policies and procedures.
2. IAM access reviews and approval records.
3. Authentication and MFA configuration evidence.
4. CloudTrail logging configuration and retained records.
5. Security monitoring and incident investigation records.
6. Risk registers and remediation tracking.
7. Incident response documentation and exercise results.
8. Management review and control ownership records.

### 8.6 Compliance Assessment Conclusion

The simulated findings identify several security governance and operational control areas requiring improvement.

The recommended controls support alignment with recognised cybersecurity frameworks and AWS security best practices.

However, the assessment does not establish that Triple S Technologies is compliant, certified or audit-ready. Formal conclusions would require verified evidence, defined assessment criteria and appropriate independent review.

## 9. Security Governance and Stakeholder Responsibilities

### 9.1 Governance Overview

Effective cloud security requires collaboration between technical teams, management and governance stakeholders.

Triple S Technologies should establish clear responsibilities to ensure that security incidents, control weaknesses and identified risks receive appropriate attention.

### 9.2 Key Stakeholders and Responsibilities

| Stakeholder | Key Responsibilities |
|---|---|
| SOC Analyst | Monitor security events, investigate alerts and document findings |
| SOC Manager | Oversee incident investigations and coordinate escalation |
| Cloud Security Engineer | Implement and maintain AWS security controls |
| IAM Administrator | Manage identities, credentials and access permissions |
| GRC Analyst | Assess risks, maintain compliance evidence and track remediation |
| GRC Manager | Oversee governance, risk reporting and compliance activities |
| IT Management | Approve security priorities and allocate resources |
| Executive Management | Provide strategic oversight and accept organisational risks where authorised |

### 9.3 Incident Escalation and Reporting

The following escalation process is recommended:

1. The SOC analyst identifies and investigates suspicious activity.
2. Significant findings are escalated to the SOC Manager.
3. Cloud security and IAM teams support technical investigation and containment.
4. The GRC team evaluates associated business risks and control weaknesses.
5. Management receives appropriate incident and risk reports.
6. Remediation owners provide updates and supporting evidence.
7. Outstanding risks are reviewed and escalated according to organisational risk appetite.

### 9.4 SOC and GRC Collaboration

SOC and GRC functions should exchange information throughout the security incident lifecycle.

**SOC contributions:**
- Security alerts and investigation records.
- Incident timelines and supporting evidence.
- Threat indicators and technical findings.
- Containment and remediation recommendations.

**GRC contributions:**
- Risk assessment and risk ownership.
- Control mapping and governance requirements.
- Compliance evidence tracking.
- Remediation oversight and management reporting.

### 9.5 Key Security Performance Indicators

The organisation should monitor measurable indicators such as:

| Metric | Purpose |
|---|---|
| Mean Time to Detect (MTTD) | Measures how quickly security incidents are detected |
| Mean Time to Respond (MTTR) | Measures the time required to respond to incidents |
| Privileged MFA Coverage | Measures MFA protection across privileged identities |
| IAM Access Review Completion | Tracks completion of periodic access reviews |
| Security Finding Remediation Rate | Measures progress in resolving security findings |
| Critical Risk Treatment Progress | Tracks treatment of critical organisational risks |
| Audit Evidence Completion | Measures availability of required audit evidence |

### 9.6 Management Oversight

Management should regularly review significant security incidents, critical risks, unresolved control weaknesses and remediation progress.

Risk acceptance must be formally authorised by the appropriate risk owner and documented with justification, accountability and review dates.

### 9.7 Governance Conclusion

A coordinated SOC and GRC operating model improves visibility of security threats, strengthens accountability and supports informed organisational risk decisions.

The proposed governance structure provides a foundation for continuous security improvement within the simulated organisation.

## 10. Executive Summary and Final Assessment

### 10.1 Executive Summary

This integrated SOC and GRC security assessment evaluated a simulated AWS environment belonging to the fictional organisation, Triple S Technologies.

The assessment combined cloud security architecture review, simulated security incident investigation, incident response planning, cybersecurity risk assessment, security control mapping and governance evaluation.

The simulated incident involved unusual authentication activity followed by IAM access key creation and administrator-level permission assignment.

These activities raised concerns about potential privileged account compromise and unauthorised privilege escalation.

The assessment identified two critical risks involving privileged identity compromise and excessive IAM permissions, alongside high and medium risks relating to credential management, authentication protection, monitoring and audit documentation.

### 10.2 Key Security Findings

The assessment identified the following priority findings:

1. Privileged IAM identities require stronger protection and continuous monitoring.
2. Access key creation and usage should be restricted, monitored and reviewed.
3. Least-privilege access should be enforced across the AWS environment.
4. Privileged accounts should have appropriate MFA protection.
5. Security logging and threat detection capabilities should be regularly reviewed.
6. Incident response procedures should be documented and tested.
7. Security governance and audit evidence management require continuous improvement.

### 10.3 Priority Recommendations

| Priority | Recommendation | Suggested Owner |
|---|---|---|
| Critical | Investigate and secure potentially compromised privileged identities | Cloud Security Team |
| Critical | Review and correct excessive IAM permissions | IAM Administrator |
| High | Enforce MFA for privileged accounts | IAM Administrator |
| High | Improve CloudTrail monitoring and threat detection | SOC Manager |
| High | Establish and test incident response procedures | SOC Manager |
| Medium | Improve audit evidence documentation and retention | GRC Manager |

### 10.4 Overall Security Assessment

The simulated environment demonstrates the importance of integrating operational security monitoring with enterprise governance and risk management.

The identified findings indicate that identity protection, privileged access management, security monitoring and incident response should receive priority attention.

The proposed remediation activities provide a structured approach to reducing exposure and improving security governance.

No overall compliance certification, production security assurance or verified control effectiveness conclusion is made because the environment and evidence are simulated.

### 10.5 Lessons Learned

This assessment demonstrates several important cybersecurity principles:

- Security incidents can create both technical and organisational risks.
- IAM misconfigurations can significantly increase cloud security exposure.
- Security logs provide essential evidence for incident investigation.
- SOC and GRC collaboration improves risk visibility and accountability.
- Compliance requires documented, implemented and verifiable controls.
- Remediation recommendations must be validated before risks can be considered effectively reduced.

### 10.6 Final Conclusion

The integrated SOC and GRC assessment demonstrates the application of practical cybersecurity investigation, incident response, risk assessment and governance documentation techniques.

It highlights the importance of protecting cloud identities, monitoring privileged activity, maintaining reliable security evidence and implementing effective risk treatment processes.

The assessment provides a simulated demonstration of the knowledge and analytical methods expected in entry-level SOC Analyst and GRC Analyst responsibilities.

**Assessment status:** Completed as a simulated educational portfolio exercise.

**Environment status:** No live AWS infrastructure accessed or modified.

**Compliance status:** No formal certification or independent audit claimed.