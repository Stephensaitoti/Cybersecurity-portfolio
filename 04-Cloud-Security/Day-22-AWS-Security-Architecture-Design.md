# Day 22: AWS Security Architecture Design

## 1. Learning Objectives

By completing this project, I aim to:

1. Understand the principles of secure AWS architecture.
2. Design a secure AWS VPC with public and private subnets.
3. Apply IAM least-privilege access controls.
4. Design data protection and encryption controls.
5. Integrate AWS logging, monitoring, and threat detection.
6. Incorporate backup, disaster recovery, and incident response.
7. Evaluate the architecture using SOC and GRC principles.

## 2. Project Overview

This project involves designing a simulated secure AWS
environment for Triple S Technologies.

The architecture will demonstrate how cloud infrastructure
can be protected through network segmentation, identity
and access management, encryption, security monitoring,
and recovery controls.

This is a documentation-based simulation. No live AWS
resources will be deployed or modified.

## 3. Organisation and AWS Environment Overview

### 3.1 Organisation Background

Triple S Technologies is a fictional technology company
that uses cloud infrastructure to support its business
applications, internal operations, and customer data.

The organisation requires a secure, reliable, and
well-monitored AWS environment.

### 3.2 Business and Security Requirements

The organisation requires:

1. Secure access to business applications.
2. Protection of confidential customer and business data.
3. Separation of public-facing and internal resources.
4. Controlled access for administrators and employees.
5. Continuous security logging and monitoring.
6. Reliable backup and recovery capabilities.
7. Evidence of security controls for governance and audits.

### 3.3 Proposed AWS Services

| AWS Service | Security Purpose |
|---|---|
| Amazon VPC | Network isolation |
| Public and private subnets | Network segmentation |
| Internet Gateway | Controlled internet connectivity |
| Security Groups | Instance-level traffic filtering |
| AWS IAM | Identity and access management |
| AWS KMS | Encryption key management |
| Amazon S3 | Secure object storage |
| AWS CloudTrail | API activity logging |
| Amazon GuardDuty | Threat detection |
| AWS Backup | Backup and recovery |

### 3.4 Security Design Principles

The proposed environment will follow these principles:

- Least privilege: grant only necessary permissions.
- Defence in depth: use multiple layers of security.
- Network segmentation: isolate sensitive workloads.
- Encryption: protect data at rest and in transit.
- Continuous monitoring: collect and investigate security events.
- Resilience: maintain recoverable backups.
- Accountability: retain reliable audit evidence.

### 3.5 Assessment Assumptions

This architecture is a proposed design for a fictional
organisation.

No live AWS infrastructure, production configurations,
or customer records have been accessed.

All security controls will be evaluated as proposed
design recommendations rather than verified production
implementations.

## 4. AWS Network Architecture Design

### 4.1 Virtual Private Cloud (VPC)

The proposed environment will use an Amazon VPC with
the following configuration:

- VPC CIDR block: 10.0.0.0/16
- Public subnet: 10.0.1.0/24
- Private subnet: 10.0.2.0/24
- Internet Gateway: Attached to the VPC.
- Route tables: Separate routing configurations for
  public and private subnets.

### 4.2 Public Subnet

The public subnet will host approved internet-facing
services such as a web server.

Security requirements:

1. Permit only necessary inbound traffic.
2. Allow HTTPS traffic from approved sources.
3. Restrict administrative access.
4. Apply appropriate Security Group rules.
5. Avoid exposing internal databases.

### 4.3 Private Subnet

The private subnet will host sensitive application
components and database workloads.

Security requirements:

1. No direct inbound internet access.
2. Restrict application access to approved sources.
3. Apply least-privilege network permissions.
4. Encrypt sensitive data.
5. Monitor access and network activity.

### 4.4 Internet Gateway and Routing

The Internet Gateway provides connectivity between
the VPC and the internet.

The public subnet route table will contain a default
route to the Internet Gateway.

The private subnet will not have a direct route to
the Internet Gateway.

If private workloads require outbound internet access,
a NAT Gateway may be considered. Its cost must be
evaluated before deployment.

### 4.5 Network Security Controls

The proposed network will use:

- Security Groups to control traffic at the resource
  level.
- Network ACLs to provide subnet-level traffic filtering.
- Route tables to control network traffic paths.
- Network segmentation to isolate sensitive workloads.
- Monitoring and logging to support investigation.

### 4.6 Network Architecture Security Assessment

The design reduces unnecessary exposure of internal
resources by separating internet-facing services
from sensitive workloads.

The architecture is a proposed design and requires
configuration validation and security testing before
production deployment.

## 5. Identity and Access Management (IAM) Design

### 5.1 IAM Security Objectives

The organisation will implement AWS IAM controls to
ensure that users and services access resources only
when authorised.

The primary objectives are:

1. Enforce least-privilege access.
2. Prevent unauthorised administrative activities.
3. Require multi-factor authentication (MFA).
4. Separate administrative and operational duties.
5. Monitor identity-related security events.

### 5.2 Proposed IAM Roles

| IAM Role | Responsibilities | Access Level |
|---|---|---|
| Security Administrator | Manage security configurations | Restricted administrative |
| SOC Analyst | Review security alerts and logs | Read-only security access |
| Cloud Engineer | Maintain approved infrastructure | Limited operational |
| Application Role | Access required application resources | Service-specific |

### 5.3 IAM Security Policies

The following controls are recommended:

- Use IAM roles instead of long-term access keys
  wherever possible.
- Require MFA for privileged human access.
- Apply least-privilege permissions.
- Avoid using the AWS root account for daily activities.
- Rotate and securely manage credentials where applicable.
- Review permissions regularly.
- Remove unused identities and access keys.
- Enable monitoring of sensitive IAM activities.

### 5.4 Separation of Duties

Administrative responsibilities should be separated
from security monitoring responsibilities.

For example, a SOC Analyst should investigate security
events without automatically receiving permission
to modify production infrastructure.

This reduces the risk of unauthorised changes and
supports accountability.

### 5.5 IAM Monitoring and Audit Requirements

AWS CloudTrail should record relevant IAM activities,
including:

- ConsoleLogin
- CreateAccessKey
- AttachUserPolicy
- PutUserPolicy
- CreateRole
- AssumeRole

Security teams should investigate unexpected
privilege changes, suspicious authentication activity,
and unauthorised access attempts.

### 5.6 IAM Security Assessment

The proposed IAM design applies least privilege,
MFA, role separation, and activity monitoring.

Actual effectiveness must be confirmed through
configuration reviews, access testing, and audit
evidence before production deployment.

## 6. Data Protection and Encryption Design

### 6.1 Data Protection Objectives

Triple S Technologies must protect sensitive business
and customer information against unauthorised access,
disclosure, modification, and loss.

### 6.2 Data Classification

| Data Category | Classification | Protection Requirement |
|---|---|---|
| Customer records | Confidential | Encryption and restricted access |
| Financial records | Highly Confidential | Strong access controls and encryption |
| Application logs | Internal | Controlled access and retention |
| Public website content | Public | Integrity and availability controls |
| Backup files | Confidential | Encryption and restricted access |

### 6.3 Encryption at Rest

The organisation should use AWS encryption capabilities
to protect stored information.

Recommended controls:

1. Enable encryption for Amazon S3 objects.
2. Use AWS Key Management Service (KMS) where
   customer-managed encryption keys are required.
3. Restrict access to encryption keys.
4. Monitor key usage and administrative activities.
5. Review key rotation and lifecycle requirements.

### 6.4 Encryption in Transit

Sensitive information transmitted across networks
should be protected using TLS.

Recommended controls:

- Enforce HTTPS for public-facing applications.
- Use secure TLS configurations.
- Avoid transmitting sensitive information through
  unencrypted connections.
- Validate certificates and secure endpoints.

### 6.5 Amazon S3 Security Controls

The organisation should implement:

- S3 Block Public Access.
- Bucket policies based on least privilege.
- Server-side encryption.
- Versioning for important data.
- Logging and monitoring of bucket access.
- Access reviews for authorised users and services.

### 6.6 Data Protection Monitoring

CloudTrail and relevant AWS logging capabilities
should support investigations into suspicious access,
policy modifications, and encryption configuration
changes.

### 6.7 Data Protection Assessment

The proposed controls provide multiple layers of
protection for sensitive information.

Implementation effectiveness must be validated
through configuration reviews, encryption evidence,
access testing, and audit logs.

## 7. Security Logging, Monitoring and Threat Detection

### 7.1 Monitoring Objectives

The organisation requires continuous visibility into
AWS account activity, infrastructure events, and
potential security threats.

The monitoring strategy aims to:

1. Detect suspicious authentication activity.
2. Identify unauthorised API calls.
3. Detect potentially compromised resources.
4. Monitor security configuration changes.
5. Preserve evidence for incident investigations.
6. Support security incident response.

### 7.2 AWS CloudTrail

AWS CloudTrail will provide a record of AWS account
API activity and relevant management events.

Recommended controls:

- Enable a multi-Region trail.
- Record management events.
- Protect log storage against unauthorised changes.
- Restrict access to CloudTrail logs.
- Apply appropriate log retention policies.
- Monitor changes to CloudTrail configuration.

### 7.3 Amazon GuardDuty

Amazon GuardDuty will provide threat detection by
analysing supported AWS data sources and identifying
potentially malicious or suspicious activity.

Examples of activities requiring investigation include:

- Unusual API activity.
- Suspicious access patterns.
- Potential credential compromise.
- Unexpected communication with malicious infrastructure.

GuardDuty findings should be reviewed and prioritised
by the security team.

### 7.4 Amazon CloudWatch

Amazon CloudWatch will support monitoring through
metrics, logs, dashboards, and alarms.

Recommended uses:

- Monitor application and infrastructure metrics.
- Create alarms for selected security-related events.
- Review application logs.
- Support operational visibility.

CloudWatch alarms should complement, not replace,
dedicated security threat detection.

### 7.5 Security Alert Investigation Workflow

The proposed SOC workflow is:

1. Receive a security alert.
2. Validate the alert and collect supporting evidence.
3. Identify affected identities and resources.
4. Assess severity and potential business impact.
5. Escalate confirmed or high-risk incidents.
6. Document investigation findings.
7. Recommend containment and remediation.
8. Record lessons learned.

### 7.6 Centralised Logging and Protection

Security logs should be stored in a dedicated,
restricted Amazon S3 logging location.

Recommended protections include:

- Encryption at rest.
- Restricted IAM access.
- S3 versioning where appropriate.
- S3 Object Lock where retention requirements justify it.
- Monitoring of log access and configuration changes.
- Defined retention and deletion policies.

### 7.7 Monitoring and Detection Assessment

CloudTrail, GuardDuty, and CloudWatch provide
complementary security visibility.

Their configurations, coverage, alert quality,
and log protection must be validated before
production use.

## 8. Backup, Disaster Recovery and Business Continuity

### 8.1 Recovery Objectives

The organisation requires a recovery strategy that
protects critical business information and supports
the restoration of essential services.

The strategy should address:

1. Data loss prevention.
2. Recovery from accidental deletion.
3. Recovery from infrastructure failure.
4. Protection against unauthorised backup deletion.
5. Business continuity during service disruptions.

### 8.2 AWS Backup

AWS Backup will be considered as a centralised service
for managing backups of supported AWS resources.

Recommended controls:

- Define backup policies and schedules.
- Identify critical resources requiring protection.
- Encrypt backup data.
- Restrict backup administration permissions.
- Monitor backup jobs and failures.
- Regularly test restoration procedures.

### 8.3 Amazon S3 Data Recovery

For important S3 data, the organisation should consider:

- S3 Versioning to preserve previous object versions.
- S3 Object Lock where immutable retention is required.
- Lifecycle policies for managing stored versions.
- Restricted deletion permissions.
- Monitoring of bucket configuration changes.

### 8.4 Recovery Time Objective (RTO)

RTO represents the maximum acceptable time required
to restore a service after disruption.

Proposed example:

Critical business applications: 4 hours.

This is a proposed target and requires business
approval and feasibility assessment.

### 8.5 Recovery Point Objective (RPO)

RPO represents the maximum acceptable amount of
data loss measured in time.

Proposed example:

Critical business data: 1 hour.

This is a proposed target and requires validation
against business requirements and backup capabilities.

### 8.6 Disaster Recovery Testing

The organisation should conduct periodic recovery
exercises to validate:

- Backup availability.
- Backup integrity.
- Restoration procedures.
- Recovery timelines.
- Access permissions.
- Business application functionality.

### 8.7 Backup Security Assessment

Backups must be protected against unauthorised access,
modification, and deletion.

Recovery capabilities should not be considered
effective until restoration testing provides
supporting evidence.

## 9. Incident Response and Security Governance

### 9.1 Incident Response Objectives

Triple S Technologies should maintain a documented
incident response process to identify, manage,
contain, and recover from security incidents.

The process should minimise business disruption,
protect sensitive information, and preserve
investigation evidence.

### 9.2 Incident Response Lifecycle

The proposed incident response lifecycle includes:

1. Preparation: Define responsibilities, tools,
   escalation procedures, and response policies.
2. Detection and Analysis: Identify suspicious
   activity and assess incident severity.
3. Containment: Limit the spread and impact of
   confirmed security incidents.
4. Eradication: Remove malicious activity and
   address the root cause.
5. Recovery: Restore affected services securely.
6. Lessons Learned: Document findings and improve
   security controls.

### 9.3 Example Security Incident

Scenario:

An attacker obtains compromised credentials
belonging to an AWS IAM user.

The attacker attempts to access sensitive resources
and modify IAM permissions.

Potential detection sources:

- AWS CloudTrail.
- Amazon GuardDuty.
- Amazon CloudWatch alarms.

Recommended response:

1. Validate the suspicious activity.
2. Identify the affected IAM identity.
3. Review related CloudTrail events.
4. Assess the scope of unauthorised access.
5. Revoke or disable compromised credentials
   through an authorised response process.
6. Review IAM policies and privilege changes.
7. Preserve relevant investigation evidence.
8. Restore secure access and monitor for recurrence.

### 9.4 Security Governance Responsibilities

| Role | Responsibility |
|---|---|
| Management | Approve security policies and risk appetite |
| Security Administrator | Manage approved security configurations |
| SOC Analyst | Monitor alerts and investigate incidents |
| Cloud Engineer | Maintain cloud infrastructure |
| GRC Analyst | Assess risks, controls, and audit evidence |

### 9.5 Security Risk Management

The organisation should maintain a risk register
covering:

- Excessive IAM permissions.
- Unauthorised network exposure.
- Inadequate encryption.
- Insufficient logging and monitoring.
- Backup and recovery failures.
- Inadequate incident response readiness.

Each risk should have an assigned owner,
likelihood, impact, treatment strategy, and
target remediation date.

### 9.6 Compliance and Security Framework Alignment

The proposed architecture should be assessed
against relevant security frameworks, including:

- NIST Cybersecurity Framework 2.0.
- CIS AWS Foundations Benchmark.
- ISO/IEC 27001:2022.

Framework alignment must be supported by
appropriate evidence and control validation.

### 9.7 Incident Response and Governance Assessment

The proposed approach integrates technical
incident response with governance, risk management,
and accountability.

The organisation should test its incident response
procedures periodically and retain evidence
of exercises, investigations, and remediation.

## 10. Security Risk Assessment and Control Recommendations

### 10.1 Risk Assessment Methodology

The proposed AWS architecture will be evaluated
using a qualitative risk assessment approach.

Risk Score = Likelihood × Impact

Risk ratings:

| Score | Risk Rating |
|---|---|
| 1–4 | Low |
| 5–9 | Moderate |
| 10–16 | High |
| 17–25 | Critical |

### 10.2 Identified Security Risks

| Risk ID | Security Risk | Likelihood | Impact | Score | Rating |
|---|---|---:|---:|---:|---|
| R-001 | Excessive IAM permissions | 4 | 5 | 20 | Critical |
| R-002 | Public exposure of sensitive resources | 3 | 5 | 15 | High |
| R-003 | Inadequate data encryption | 3 | 5 | 15 | High |
| R-004 | Insufficient security monitoring | 4 | 4 | 16 | High |
| R-005 | Backup and recovery failure | 3 | 4 | 12 | High |
| R-006 | Inadequate incident response readiness | 3 | 4 | 12 | High |

### 10.3 Risk Treatment Recommendations

| Risk ID | Recommended Treatment |
|---|---|
| R-001 | Enforce least privilege and MFA |
| R-002 | Review routing and Security Group rules |
| R-003 | Enforce encryption at rest and in transit |
| R-004 | Integrate CloudTrail, GuardDuty, and CloudWatch |
| R-005 | Implement protected backups and restoration testing |
| R-006 | Establish and test incident response procedures |

### 10.4 Risk Ownership

Each identified risk should have an assigned
business or technical owner.

Risk owners should monitor remediation progress,
review residual risk, and escalate unresolved
security issues to management.

### 10.5 Residual Risk

Residual risk is the risk that remains after
security controls have been implemented.

The organisation should periodically review
residual risks to determine whether additional
controls or management decisions are required.

### 10.6 Risk Assessment Limitations

This assessment is based on a proposed architecture
and simulated organisational requirements.

The risk scores are preliminary estimates and
must be validated against actual AWS configurations,
business impact assessments, and operational evidence.

## 11. Overall Architecture Assessment and Conclusion

### 11.1 Architecture Security Strengths

The proposed AWS architecture incorporates multiple
security layers, including:

1. Network segmentation using public and private subnets.
2. IAM least-privilege access controls.
3. Encryption at rest and in transit.
4. Centralised security logging and monitoring.
5. Threat detection using Amazon GuardDuty.
6. Backup and disaster recovery planning.
7. Documented incident response procedures.
8. Security governance and risk management.

### 11.2 Architecture Limitations

The proposed design has several limitations:

- No live AWS infrastructure has been deployed.
- Security configurations have not been independently tested.
- Monitoring and alerting effectiveness remains unverified.
- Backup restoration has not been performed.
- Compliance has not been formally certified.

These limitations must be addressed before production
implementation.

### 11.3 Recommended Implementation Priorities

The recommended implementation order is:

1. Establish the VPC and network segmentation.
2. Implement IAM roles, MFA, and least privilege.
3. Configure encryption and data protection.
4. Enable CloudTrail and GuardDuty.
5. Establish centralised logging and alerting.
6. Implement backup and recovery controls.
7. Test incident response procedures.
8. Conduct a security assessment and document evidence.

### 11.4 Final Conclusion

This project demonstrates how security principles
can be integrated into AWS architecture design.

It combines cloud infrastructure security, identity
management, data protection, threat detection,
incident response, and governance.

The proposed architecture provides a foundation
for a secure and resilient AWS environment for
Triple S Technologies.

All recommendations require implementation,
configuration validation, and appropriate testing
before being considered operational security controls.

### 11.5 Analyst Reflection

Through this project, I strengthened my understanding
of secure AWS architecture and the relationship
between technical security controls and organisational
risk management.

I also developed practical skills in evaluating
security risks, designing preventive controls,
and explaining architecture decisions from both
SOC and GRC perspectives.

### 11.6 Knowledge Assessment Results

**Quiz score:** 10/10 (100%).

**Assessment result:** PASSED — Perfect score.

**Passing target:** 8/10 (80%).

**Topics assessed:**
- AWS network security.
- IAM least privilege.
- Encryption and AWS KMS.
- CloudTrail and GuardDuty.
- Incident response.
- Backup and disaster recovery.
- Security governance and audit evidence.