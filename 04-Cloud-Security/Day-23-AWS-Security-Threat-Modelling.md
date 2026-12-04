# Day 23: AWS Security Threat Modelling

## 1. Learning Objectives

By completing this project, I aim to:

1. Understand the principles of cybersecurity threat modelling.
2. Apply the STRIDE threat-modelling framework.
3. Identify threats affecting AWS cloud infrastructure.
4. Analyse potential cloud attack paths.
5. Evaluate threat likelihood and business impact.
6. Recommend preventive, detective, and corrective controls.
7. Develop a structured AWS security threat register.
8. Understand how threat modelling supports SOC and GRC operations.

## 2. Project Overview

This project involves conducting a simulated AWS security
threat-modelling assessment for Triple S Technologies.

The assessment builds upon the proposed AWS security
architecture developed in Day 22.

The assessment will identify potential threats affecting
network infrastructure, IAM identities, data storage,
security monitoring, and backup systems.

The STRIDE framework will be used to categorise threats
and evaluate potential security weaknesses.

This is a documentation-based simulation. No live AWS
infrastructure will be deployed, accessed, or modified.

The identified threats and attack scenarios are hypothetical
and do not represent confirmed vulnerabilities.

## 3. Asset Identification and Trust Boundary Analysis

### 3.1 Critical Asset Identification

The following assets have been identified as important
to the security and operations of Triple S Technologies.

| Asset ID | Asset | Security Importance |
|---|---|---|
| A-001 | IAM identities and roles | Control access to AWS resources |
| A-002 | Customer database | Stores confidential customer information |
| A-003 | Amazon S3 buckets | Store business and customer data |
| A-004 | VPC and network infrastructure | Protect network connectivity and segmentation |
| A-005 | AWS CloudTrail logs | Provide audit and investigation evidence |
| A-006 | Backup data | Support business continuity and recovery |
| A-007 | AWS KMS encryption keys | Protect sensitive stored information |
| A-008 | Public-facing web application | Provides external access to business services |

### 3.2 Asset Security Requirements

The identified assets require protection through:

- Confidentiality: Prevent unauthorised information disclosure.
- Integrity: Prevent unauthorised modification.
- Availability: Ensure authorised users can access services.
- Accountability: Maintain evidence of security activities.

### 3.3 Trust Boundary Identification

The proposed architecture contains the following
important trust boundaries:

1. External Internet to AWS public subnet.
2. Public web application to private application resources.
3. Application resources to private database.
4. IAM identities to AWS management services.
5. AWS logging services to centralised log storage.
6. Production resources to backup storage.

### 3.4 Trust Boundary Security Risks

Potential risks at these boundaries include:

- Unauthorised external access.
- Compromised user credentials.
- Excessive permissions between services.
- Unauthorised database connections.
- Log deletion or modification.
- Unauthorised access to backup resources.

### 3.5 Asset and Trust Boundary Assessment

Asset identification and trust boundary analysis
provide the foundation for identifying potential
attack paths.

Each boundary should have appropriate authentication,
authorisation, network restrictions, monitoring,
and data protection controls.

The identified risks are hypothetical and require
further validation during security assessment.

## 4. STRIDE Threat Identification

### 4.1 STRIDE Framework Overview

The STRIDE framework categorises security threats
into six major categories:

| Category | Threat | Security Impact |
|---|---|---|
| S | Spoofing | Identity impersonation |
| T | Tampering | Unauthorised modification |
| R | Repudiation | Denial of performed actions |
| I | Information Disclosure | Exposure of confidential information |
| D | Denial of Service | Disruption of service availability |
| E | Elevation of Privilege | Gaining unauthorised permissions |

### 4.2 Spoofing Threats

Potential scenario:

An attacker obtains compromised IAM credentials
and impersonates a legitimate AWS user.

Potential impact:

- Unauthorised AWS account access.
- Exposure of sensitive resources.
- Unauthorised API activity.

Recommended controls:

- Enforce MFA.
- Apply least-privilege IAM permissions.
- Monitor authentication activity.
- Investigate unusual access patterns.

### 4.3 Tampering Threats

Potential scenario:

An attacker modifies an S3 bucket policy or
changes an AWS security configuration without
authorisation.

Potential impact:

- Data integrity compromise.
- Unauthorised configuration changes.
- Security control bypass.

Recommended controls:

- Restrict configuration modification permissions.
- Monitor AWS API activity using CloudTrail.
- Review configuration changes.
- Protect important data using versioning.

### 4.4 Repudiation Threats

Potential scenario:

An unauthorised user performs sensitive AWS
activities and later denies performing them.

Potential impact:

- Reduced accountability.
- Difficult incident investigation.
- Incomplete audit evidence.

Recommended controls:

- Enable CloudTrail logging.
- Protect log storage against unauthorised changes.
- Apply appropriate log retention policies.
- Restrict access to audit records.

### 4.5 Information Disclosure Threats

Potential scenario:

A misconfigured S3 bucket exposes confidential
customer information to unauthorised parties.

Potential impact:

- Customer data exposure.
- Privacy violations.
- Regulatory and reputational damage.

Recommended controls:

- Enable S3 Block Public Access.
- Enforce encryption.
- Apply restrictive bucket policies.
- Monitor bucket permissions and access.

### 4.6 Denial of Service Threats

Potential scenario:

An attacker floods a public-facing application
with excessive traffic, making it unavailable
to legitimate users.

Potential impact:

- Service disruption.
- Financial losses.
- Business interruption.

Recommended controls:

- Consider AWS Shield protections.
- Consider AWS WAF for supported web applications.
- Monitor traffic patterns.
- Establish incident response procedures.

### 4.7 Elevation of Privilege Threats

Potential scenario:

An attacker exploits excessive IAM permissions
to obtain administrative-level access.

Potential impact:

- Unauthorised resource administration.
- Modification of security configurations.
- Exposure or destruction of sensitive data.

Recommended controls:

- Enforce least privilege.
- Review IAM policies regularly.
- Restrict privileged permissions.
- Monitor unexpected policy changes.

### 4.8 STRIDE Assessment Summary

The STRIDE framework identifies potential threats
affecting identity management, infrastructure,
data protection, monitoring, and service availability.

The identified scenarios are hypothetical and
require further analysis through threat assessment,
control validation, and security testing.

## 5. AWS Attack Path Analysis

### 5.1 Attack Path Overview

Attack path analysis identifies how an attacker
could exploit weaknesses across multiple components
to reach valuable organisational assets.

This assessment considers hypothetical attack
scenarios affecting the proposed AWS architecture.

### 5.2 Attack Path 1: Compromised IAM Credentials

Initial access:

An attacker obtains compromised credentials
belonging to an authorised IAM identity.

Potential attack progression:

1. Attacker authenticates using stolen credentials.
2. Attacker performs unauthorised AWS API activities.
3. Excessive permissions allow access to additional resources.
4. Sensitive S3 objects or other resources are accessed.
5. Confidential information may be exposed or modified.

Potential impact:

- Identity compromise.
- Unauthorised resource access.
- Customer data exposure.
- Business and reputational damage.

Recommended security controls:

- Enforce MFA.
- Apply least-privilege IAM policies.
- Monitor CloudTrail events.
- Investigate GuardDuty findings.
- Review unusual authentication activity.

### 5.3 Attack Path 2: Publicly Exposed Storage

Initial access:

An attacker discovers an incorrectly configured
S3 bucket containing sensitive organisational data.

Potential attack progression:

1. Attacker identifies publicly accessible storage.
2. Unauthorised access to exposed objects occurs.
3. Confidential information is downloaded.
4. Sensitive organisational information is disclosed.

Potential impact:

- Customer data exposure.
- Privacy violations.
- Regulatory consequences.
- Reputational damage.

Recommended security controls:

- Enable S3 Block Public Access.
- Apply restrictive bucket policies.
- Encrypt stored information.
- Monitor bucket access.
- Conduct regular configuration reviews.

### 5.4 Attack Path 3: Compromised Public Application

Initial access:

An attacker exploits a hypothetical weakness
in the internet-facing web application.

Potential attack progression:

1. Attacker identifies an application weakness.
2. Unauthorised application access occurs.
3. The attacker attempts to access internal resources.
4. Inadequate network restrictions may expose
   sensitive application components.

Potential impact:

- Application compromise.
- Unauthorised internal access.
- Potential database exposure.
- Service disruption.

Recommended security controls:

- Apply secure application development practices.
- Use AWS WAF where appropriate.
- Restrict Security Group permissions.
- Isolate private workloads.
- Monitor application activity.
- Perform authorised security testing.

### 5.5 Attack Path 4: Security Logging Compromise

Initial access:

An attacker obtains permissions that allow
unauthorised modification of security logging
configurations or stored logs.

Potential attack progression:

1. Attacker gains access to privileged permissions.
2. Attacker attempts to alter logging configurations.
3. Security visibility may be reduced.
4. Investigation evidence may become incomplete.

Potential impact:

- Reduced detection capability.
- Incomplete audit evidence.
- Delayed incident investigation.

Recommended security controls:

- Restrict logging administration permissions.
- Protect centralised log storage.
- Monitor CloudTrail configuration changes.
- Apply appropriate retention controls.
- Consider S3 Object Lock for immutable retention.

### 5.6 Attack Path Assessment

The identified attack paths demonstrate how
a weakness in one component may affect other
parts of the cloud environment.

The organisation should prioritise identity
security, network segmentation, data protection,
and independent protection of audit logs.

All attack paths are hypothetical scenarios
and have not been executed or verified against
live AWS infrastructure.

## 6. Threat Likelihood, Impact and Risk Prioritisation

### 6.1 Risk Assessment Methodology

The identified AWS threats were assessed using a qualitative risk assessment approach.

Each threat receives two scores:

- Likelihood: The estimated possibility of the threat occurring.
- Impact: The potential damage to confidentiality, integrity, availability, operations, or regulatory compliance.

Both values use a scale from 1 to 5.

Risk Score = Likelihood × Impact

### 6.2 Risk Rating Criteria

| Risk Score | Risk Rating |
|---|---|
| 1–4 | Low |
| 5–9 | Moderate |
| 10–16 | High |
| 17–25 | Critical |

These scores represent simulated assessment judgements, not measured probabilities.

### 6.3 AWS Threat Risk Register

| Threat ID | Identified Threat | STRIDE Category | Likelihood | Impact | Risk Score | Rating |
|---|---|---|---:|---:|---:|---|
| T-001 | Compromised IAM credentials | Spoofing | 4 | 5 | 20 | Critical |
| T-002 | Unauthorised modification of S3 policies | Tampering | 3 | 4 | 12 | High |
| T-003 | Insufficient audit logging | Repudiation | 3 | 4 | 12 | High |
| T-004 | Public exposure of confidential S3 objects | Information Disclosure | 3 | 5 | 15 | High |
| T-005 | Denial-of-service attack against public application | Denial of Service | 3 | 4 | 12 | High |
| T-006 | IAM privilege escalation | Elevation of Privilege | 4 | 5 | 20 | Critical |

### 6.4 Critical Risk Analysis

**T-001: Compromised IAM Credentials**

A compromised IAM identity may allow an attacker to access sensitive AWS resources, depending on the identity's permissions.

Potential consequences:
- Unauthorised access to confidential information.
- Modification or deletion of cloud resources.
- Exposure of customer information.
- Business disruption.

Recommended controls:
- Enforce MFA.
- Apply least privilege.
- Monitor unusual authentication activity.
- Rotate or revoke compromised credentials.

**T-006: IAM Privilege Escalation**

An attacker may exploit excessive permissions or weaknesses in IAM policy design to gain greater access.

Potential consequences:
- Unauthorised administrative activity.
- Modification of security configurations.
- Access to sensitive data.
- Reduced effectiveness of security controls.

Recommended controls:
- Review IAM policies regularly.
- Restrict privileged permissions.
- Monitor policy and role changes.
- Separate administrative and ordinary user responsibilities.

### 6.5 Risk Prioritisation

The assessment identifies two Critical threats and four High threats.

Critical risks require urgent treatment because they could significantly affect confidentiality, integrity, or availability.

High risks should also receive timely remediation and continuous monitoring.

The organisation should prioritise IAM security, S3 access restrictions, and reliable audit logging.

### 6.6 Risk Assessment Limitations

This assessment is based on hypothetical AWS scenarios and documented assumptions.

No live AWS environment was tested. The likelihood and impact ratings are qualitative estimates and should be reviewed when actual architecture, business requirements, and security evidence become available.

## 7. Threat Mitigation and Security Control Mapping

### 7.1 Mitigation Strategy

The organisation should implement layered security controls to reduce the likelihood and impact of the identified AWS threats.

The mitigation strategy uses three control categories:

- Preventive controls: Reduce the likelihood of security incidents.
- Detective controls: Identify suspicious activities and security violations.
- Corrective controls: Help contain incidents, restore services, and recover affected resources.

### 7.2 Preventive Security Controls

| Identified Threat | Recommended Preventive Control |
|---|---|
| Compromised IAM credentials | Enforce MFA, least privilege, and secure credential management. |
| S3 policy tampering | Restrict bucket policy modification permissions. |
| Insufficient audit logging | Establish and protect a centralised logging architecture. |
| Public S3 exposure | Enable S3 Block Public Access and restrictive bucket policies. |
| Denial-of-service attacks | Use AWS Shield protections and consider AWS WAF where appropriate. |
| IAM privilege escalation | Apply permission boundaries, least privilege, and separation of duties. |

### 7.3 Detective Security Controls

| Security Objective | Recommended AWS Control |
|---|---|
| Detect suspicious authentication | Monitor AWS sign-in activity through CloudTrail. |
| Identify potential threats | Use Amazon GuardDuty findings. |
| Monitor system activity | Use Amazon CloudWatch metrics, logs, and alarms. |
| Identify configuration weaknesses | Use AWS Config rules and configuration monitoring. |
| Investigate S3 object access | Configure appropriate CloudTrail S3 data events where required. |
| Detect unauthorised policy changes | Monitor IAM and S3 management events. |

**Important logging consideration:** CloudTrail management events and S3 object-level data events are different. S3 object-level activity requires appropriate data-event configuration; it should not be assumed to be recorded automatically by a basic management-event trail.

### 7.4 Corrective Security Controls

| Security Incident | Recommended Corrective Action |
|---|---|
| Compromised IAM credentials | Revoke or deactivate affected credentials and investigate their activity. |
| Unauthorised S3 changes | Restore approved bucket policies and recover affected objects where possible. |
| Logging disruption | Restore logging configuration and investigate gaps in audit evidence. |
| Public S3 exposure | Remove unintended public access and assess possible data exposure. |
| Denial-of-service incident | Activate incident response procedures and apply appropriate traffic mitigation. |
| IAM privilege escalation | Remove excessive permissions and review affected identities and resources. |

### 7.5 Security Control Ownership

| Responsible Role | Security Responsibility |
|---|---|
| Cloud Security Administrator | IAM governance, security policies, and configuration management. |
| SOC Analyst | Monitoring, alert investigation, and incident escalation. |
| Cloud Engineer | Secure infrastructure configuration and remediation. |
| GRC Analyst | Risk assessment, compliance monitoring, and control evidence review. |
| Management | Risk acceptance, resource allocation, and security oversight. |

### 7.6 Mitigation Priorities

The organisation should prioritise the following activities:

1. Strengthen IAM authentication and permission management.
2. Review S3 bucket permissions and prevent unintended public exposure.
3. Protect CloudTrail logs and ensure appropriate event coverage.
4. Implement continuous threat detection and security monitoring.
5. Establish documented incident response and recovery procedures.

All recommended controls should be validated against business requirements, AWS service configurations, and operational costs before implementation.

## 8. Security Monitoring, Incident Response and Evidence

### 8.1 Security Monitoring Strategy

Triple S Technologies should establish continuous security monitoring to identify suspicious activity and detect potential security incidents within its AWS environment.

The monitoring strategy should focus on:

- IAM authentication and permission changes.
- Unusual access to S3 buckets and objects.
- Changes to security groups and network configurations.
- CloudTrail logging disruptions.
- Suspicious API activity.
- Availability and performance of public-facing applications.

### 8.2 Security Monitoring Sources

| Monitoring Source | Security Purpose |
|---|---|
| AWS CloudTrail | Records configured AWS API activity for investigation and accountability. |
| Amazon GuardDuty | Identifies potential threats using supported threat detection techniques. |
| Amazon CloudWatch | Monitors metrics, logs, and security-related alarms. |
| AWS Config | Tracks resource configurations and evaluates configuration compliance. |
| VPC Flow Logs | Provides network traffic metadata for investigation. |
| Amazon S3 access monitoring | Helps investigate access to sensitive storage resources. |

### 8.3 Incident Response Workflow

The organisation should follow a structured incident response process:

1. Preparation: Establish response procedures, responsibilities, and security monitoring.
2. Detection and Analysis: Investigate alerts and determine whether malicious activity occurred.
3. Containment: Limit the attacker's access and prevent further damage.
4. Eradication: Remove unauthorised access and address the underlying security weakness.
5. Recovery: Restore affected systems and verify that security controls operate correctly.
6. Lessons Learned: Document findings and improve security controls.

### 8.4 Evidence Collection Requirements

During a security investigation, the SOC team should preserve relevant evidence, including:

- CloudTrail event records.
- IAM policy and permission changes.
- S3 bucket policies and relevant object-access events.
- GuardDuty findings.
- CloudWatch logs and alarms.
- VPC Flow Logs.
- Incident timelines and analyst investigation notes.

Evidence should be protected against unauthorised modification or deletion.

### 8.5 Example Security Incident Investigation

**Scenario:** An IAM identity unexpectedly accesses confidential S3 objects.

| Investigation Area | Simulated Evidence or Action |
|---|---|
| Identity | Identify the IAM user or role involved. |
| Authentication | Review relevant sign-in and credential activity. |
| Source | Investigate the source IP address and access context. |
| Permissions | Examine IAM policies and effective permissions. |
| S3 activity | Review configured S3 object-level CloudTrail data events. |
| Impact | Determine which resources or objects may have been accessed or modified. |
| Response | Contain the identity, preserve evidence, and investigate further. |

This is a hypothetical investigation scenario. No actual AWS security incident or unauthorised access is being reported.

### 8.6 Evidence Integrity and Accountability

Security evidence should be collected and handled using documented procedures.

Recommended practices include:

- Restrict access to security logs.
- Enable appropriate log protection and retention.
- Use timestamps consistently when building incident timelines.
- Record investigation actions and analyst decisions.
- Preserve original evidence where possible.
- Document evidence sources and collection methods.

### 8.7 SOC and GRC Responsibilities

The SOC team is responsible for detecting, investigating, and escalating potential security incidents.

The GRC team is responsible for evaluating whether security controls are appropriately designed, implemented, documented, and monitored.

Both teams should collaborate to ensure that technical security findings lead to effective risk treatment and improved governance.

## 9. Assessment Limitations, Recommendations and Conclusion

### 9.1 Assessment Limitations

This threat-modelling exercise was conducted using a hypothetical AWS environment designed for Triple S Technologies.

The following limitations apply:

- No live AWS infrastructure was deployed or tested.
- No actual penetration testing or vulnerability scanning was performed.
- Threat likelihood and impact ratings are qualitative estimates.
- Security controls were assessed conceptually rather than through live configuration evidence.
- Actual business requirements and regulatory obligations would require further validation.

Therefore, the findings represent a simulated security assessment rather than confirmation of existing vulnerabilities.

### 9.2 Key Security Findings

The assessment identified six major threat categories:

1. Spoofing through compromised IAM credentials.
2. Tampering through unauthorised S3 policy modifications.
3. Repudiation resulting from insufficient audit logging.
4. Information disclosure through publicly exposed S3 objects.
5. Denial of service against public-facing applications.
6. Elevation of privilege through excessive IAM permissions.

The highest-priority risks were compromised IAM credentials and IAM privilege escalation, both assessed as Critical.

### 9.3 Strategic Security Recommendations

Triple S Technologies should:

- Strengthen IAM governance and enforce least privilege.
- Require MFA for privileged identities.
- Prevent unintended public access to S3 resources.
- Implement appropriate CloudTrail management and data-event logging.
- Use GuardDuty and CloudWatch for security monitoring.
- Protect audit logs against unauthorised modification and deletion.
- Review security configurations regularly.
- Maintain tested backup and incident response procedures.
- Conduct periodic threat-modelling and risk assessments.

### 9.4 Business and Security Benefits

Effective threat modelling can help the organisation:

- Identify security weaknesses before exploitation.
- Reduce the likelihood and impact of security incidents.
- Protect confidential customer and business information.
- Improve security governance and accountability.
- Support audit readiness and compliance activities.
- Improve collaboration between SOC, GRC, and cloud engineering teams.

### 9.5 Overall Conclusion

This exercise demonstrated how AWS threat modelling can support proactive cloud security management.

By identifying critical assets, analysing trust boundaries, applying the STRIDE framework, evaluating attack paths, prioritising risks, and recommending security controls, an organisation can develop a structured approach to managing cloud security threats.

The exercise also demonstrated the relationship between technical security operations and governance, risk, and compliance.

Threat modelling should be treated as an ongoing process that evolves alongside changes in cloud infrastructure, business requirements, and emerging threats.

**Assessment Status:** Documentation-based AWS security threat-modelling exercise completed. Practical validation in a live AWS environment remains outside the scope of this exercise.