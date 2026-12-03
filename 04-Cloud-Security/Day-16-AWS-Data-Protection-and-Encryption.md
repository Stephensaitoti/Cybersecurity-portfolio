# Day 16: AWS Data Protection and Encryption

## 1. Learning Objectives

By completing this exercise, I aim to:

1. Understand the principles of cloud data protection.
2. Differentiate between encryption at rest and encryption in transit.
3. Explain the purpose and functionality of AWS Key Management Service (KMS).
4. Understand envelope encryption and cryptographic key management.
5. Compare Amazon S3 encryption options, including SSE-S3 and SSE-KMS.
6. Understand encryption key policies and access control.
7. Identify common cloud data protection vulnerabilities.
8. Analyse simulated AWS encryption and access events.
9. Recommend appropriate AWS data protection controls.
10. Produce a practical cloud security assessment report.


## 2. Practical Scenario: AWS Data Protection Investigation

### Background

An organisation uses Amazon S3 to store sensitive payroll documents. The organisation has enabled server-side encryption using AWS Key Management Service (SSE-KMS).

During a security review, the analyst identifies potential weaknesses in the organisation's data protection configuration.

### Initial Findings

1. The S3 bucket contains sensitive payroll documents.
2. SSE-KMS encryption is enabled.
3. The KMS key policy grants decryption permissions to a broader group of IAM users than necessary.
4. An IAM user named `payroll-operator` has permission to decrypt payroll records despite not requiring access for their daily responsibilities.
5. The organisation needs to review KMS usage and access activity through CloudTrail.

### Investigation Objectives

- Review the S3 encryption configuration.
- Examine the KMS key policy and IAM permissions.
- Identify excessive decryption privileges.
- Analyse simulated CloudTrail activity.
- Assess the likelihood and impact of identified risks.
- Recommend security improvements based on least privilege and data protection principles.

**Note:** This is a simulated training scenario. No real AWS resources or customer records are involved.

## 3. Simulated CloudTrail Evidence

The following simulated CloudTrail events represent activity involving the organisation's S3 payroll bucket and AWS KMS key.

### Evidence Log

```text
2026-12-03T08:00:12Z eventName=GetObject user=payroll-admin sourceIP=192.0.2.10 bucket=company-payroll outcome=SUCCESS

2026-12-03T08:05:24Z eventName=Decrypt user=payroll-operator sourceIP=192.0.2.55 keyId=payroll-kms-key outcome=SUCCESS

2026-12-03T08:07:41Z eventName=Decrypt user=payroll-operator sourceIP=192.0.2.55 keyId=payroll-kms-key outcome=SUCCESS

2026-12-03T08:10:03Z eventName=GenerateDataKey user=payroll-admin sourceIP=192.0.2.10 keyId=payroll-kms-key outcome=SUCCESS

2026-12-03T08:15:19Z eventName=Decrypt user=external-contractor sourceIP=198.51.100.77 keyId=payroll-kms-key outcome=SUCCESS

2026-12-03T08:20:44Z eventName=Decrypt user=external-contractor sourceIP=198.51.100.77 keyId=payroll-kms-key outcome=SUCCESS
```

### Initial Investigation Notes

- The `payroll-operator` account successfully performed two KMS Decrypt operations.
- The `external-contractor` account successfully performed two KMS Decrypt operations.
- The external contractor's access requires immediate investigation.
- Successful Decrypt events do not automatically prove malicious activity.
- The analyst must verify business justification, IAM permissions, key policy conditions and the identities behind these accounts.

**Evidence classification:** Simulated security logs for training purposes.

## 4. Practical Investigation and Evidence Analysis

### 4.1 Evidence Summary

The simulated CloudTrail records contained six AWS API events involving the organisation's payroll S3 bucket and KMS encryption key.

Key observations:

- `payroll-admin` performed a successful S3 GetObject operation.
- `payroll-operator` performed two successful KMS Decrypt operations from `192.0.2.55`.
- `payroll-admin` performed a successful GenerateDataKey operation.
- `external-contractor` performed two successful KMS Decrypt operations from `198.51.100.77`.

### 4.2 Key Investigation Findings

| Finding | Observation |
|---|---|
| Excessive permissions | payroll-operator had unnecessary decryption access |
| External account access | external-contractor successfully decrypted data |
| Source IP | 198.51.100.77 |
| Decryption activity | Two successful operations by external-contractor |
| Logging source | AWS CloudTrail |
| Primary concern | Unauthorised access to sensitive payroll information |

### 4.3 Security Analysis

The investigation identified potentially excessive KMS decryption permissions.

The external contractor account requires urgent investigation because it successfully performed decryption operations without an established business justification.

The successful API events demonstrate that the requests were accepted by AWS. They do not independently prove that payroll records were viewed, downloaded or misused.

### 4.4 Recommended Containment

1. Preserve CloudTrail records and other relevant evidence.
2. Verify the contractor's identity and authorisation.
3. Revoke or restrict unnecessary KMS decryption permissions after confirming the lack of authorisation.
4. Review IAM policies and KMS key policies.
5. Investigate whether sensitive data was accessed or disclosed.
6. Document all containment and remediation actions.

## 5. Risk Assessment and Risk Register

### 5.1 Risk Scoring Methodology

Risk is evaluated using:

**Risk Score = Likelihood × Impact**

Both likelihood and impact are rated from 1 to 5.

| Score | Risk Level |
|---|---|
| 1–4 | Low |
| 5–9 | Moderate |
| 10–16 | High |
| 17–25 | Critical |

### 5.2 Risk Register

| ID | Identified Risk | Likelihood | Impact | Score | Risk Level |
|---|---|---:|---:|---:|---|
| R01 | Excessive KMS decryption permissions for payroll-operator | 4 | 4 | 16 | High |
| R02 | Unauthorised external contractor decryption access | 4 | 5 | 20 | Critical |
| R03 | Overly broad KMS key policy | 4 | 5 | 20 | Critical |
| R04 | Potential exposure of sensitive payroll information | 3 | 5 | 15 | High |
| R05 | Insufficient access review and monitoring | 3 | 4 | 12 | High |

**Note:** These are illustrative training scores, not measured probabilities or confirmed incidents.

### 5.3 Risk Analysis

**R01 – Excessive KMS Permissions**

The payroll-operator account has unnecessary decryption permissions. This increases the possibility of unauthorised access to sensitive information.

**R02 – External Contractor Access**

The external-contractor account successfully performed two Decrypt operations without an established business justification. This represents a critical access-control concern requiring urgent investigation.

**R03 – Overly Broad KMS Key Policy**

The key policy grants decryption access to a broader group of IAM users than necessary, increasing the organisation's exposure to data breaches.

**R04 – Potential Data Exposure**

Unauthorised decryption could enable disclosure of sensitive payroll information. Actual data exposure has not been established by the simulated evidence.

**R05 – Insufficient Access Governance**

Inadequate access reviews and monitoring may allow unnecessary permissions to remain active for extended periods.

## 6. Security Recommendations and Remediation Plan

Based on the investigation findings, the following security improvements are recommended.

### 6.1 KMS Key Policy Hardening

- Review the existing KMS key policy.
- Remove unnecessary and overly broad decryption permissions.
- Restrict key usage to authorised IAM roles and users.
- Apply least privilege to key administration and cryptographic operations.
- Review key policy changes regularly.

### 6.2 IAM Access Management

- Remove unnecessary KMS Decrypt permissions from `payroll-operator`.
- Verify the contractor's identity and business authorisation.
- Revoke unauthorised decryption permissions from `external-contractor`.
- Use IAM roles and temporary credentials where appropriate.
- Require MFA for privileged human access.

### 6.3 S3 Data Protection

- Maintain SSE-KMS encryption for sensitive payroll objects.
- Enable S3 Block Public Access.
- Review bucket policies and access control settings.
- Enforce secure transport using HTTPS.
- Review access to existing objects, not just new uploads.

### 6.4 Monitoring and Detection

- Enable and maintain AWS CloudTrail logging.
- Monitor KMS Decrypt and GenerateDataKey events.
- Create alerts for unusual or unauthorised key usage.
- Investigate unexpected source IP addresses and identities.
- Regularly review access activity.

### 6.5 Governance and Compliance

- Establish periodic IAM and KMS access reviews.
- Maintain documented access approval procedures.
- Assign data owners and define access responsibilities.
- Retain investigation evidence according to organisational policy.
- Map controls to relevant security frameworks such as NIST Cybersecurity Framework and ISO/IEC 27001.

### 6.6 Remediation Plan

| Priority | Recommended Action | Responsible Team |
|---|---|---|
| Critical | Verify and revoke unauthorised contractor permissions | IAM/Security Team |
| Critical | Restrict overly broad KMS key policy | Cloud Security Team |
| High | Remove unnecessary payroll-operator permissions | IAM Team |
| High | Review S3 bucket security configuration | Cloud Security Team |
| High | Implement KMS activity monitoring and alerts | SOC Team |
| Medium | Establish recurring access reviews | GRC Team |

**Expected Outcome:** Reduced unauthorised access risk, stronger encryption key governance, improved monitoring and better protection of sensitive payroll information.

## 7. Security Framework Mapping

The investigation findings and recommended controls can be mapped to recognised cybersecurity frameworks.

### 7.1 NIST Cybersecurity Framework 2.0

| NIST Function | Application to This Investigation |
|---|---|
| Govern | Establish ownership and accountability for KMS access |
| Identify | Identify sensitive payroll data, IAM users and KMS permissions |
| Protect | Apply least privilege, encryption and secure access controls |
| Detect | Monitor KMS Decrypt operations through CloudTrail |
| Respond | Investigate suspicious decryption activity and contain unauthorised access |
| Recover | Restore secure operations and review lessons learned |

### 7.2 ISO/IEC 27001 Alignment

| Security Area | Application |
|---|---|
| Access Control | Restrict KMS permissions to authorised identities |
| Identity Management | Verify user and contractor identities |
| Authentication Information | Protect credentials and require appropriate authentication controls |
| Information Security Incident Management | Investigate and document suspicious access |
| Logging and Monitoring | Maintain and review AWS CloudTrail records |
| Information Backup | Maintain appropriate backup and recovery protections |

### 7.3 Overall Framework Assessment

The investigation highlights weaknesses in access management, encryption key governance and monitoring.

Applying these framework principles helps the organisation strengthen confidentiality, accountability and detection capabilities.

**Note:** This is an illustrative control mapping for training. It does not represent a formal ISO/IEC 27001 compliance assessment or certification.

## 8. Executive Summary and Final Findings

### 8.1 Executive Summary

A simulated security investigation was conducted to assess data protection and encryption controls within an AWS environment storing sensitive payroll documents in Amazon S3.

The investigation focused on SSE-KMS encryption, AWS KMS key policies, IAM permissions and CloudTrail activity.

The analysis identified excessive KMS decryption permissions assigned to `payroll-operator` and successful decryption operations performed by `external-contractor` without an established business justification.

The investigation also identified an overly broad KMS key policy, increasing the possibility of unauthorised access to sensitive payroll information.

### 8.2 Key Findings

1. SSE-KMS encryption was enabled for sensitive payroll documents.
2. The KMS key policy granted broader access than necessary.
3. `payroll-operator` performed two successful decryption operations despite not requiring the permissions.
4. `external-contractor` performed two successful decryption operations from `198.51.100.77`.
5. CloudTrail provided evidence of the recorded API activity.
6. The simulated evidence did not establish whether payroll information was actually disclosed or misused.

### 8.3 Overall Risk Rating

<badge color="danger">Critical</badge>

The overall assessment is Critical because the simulated environment contains excessive decryption permissions and unexplained external access to a key protecting sensitive payroll information.

This rating represents the training scenario's risk assessment, not confirmation of a real-world breach.

### 8.4 Management Recommendations

Management should prioritise:

- Immediate verification and restriction of unauthorised external access.
- Hardening of KMS key policies.
- Removal of unnecessary IAM permissions.
- Continuous monitoring of KMS activity.
- Regular security and access-control reviews.
- Documented incident response and remediation procedures.

### 8.5 Final Conclusion

The investigation demonstrates that enabling encryption alone does not guarantee data security.

Effective AWS data protection requires strong identity management, least-privilege access, secure encryption key policies, continuous monitoring and effective incident response.

The organisation should treat encryption key governance as a critical component of its cloud security strategy.

## 9. Knowledge Assessment and Analyst Reflection

### 9.1 Knowledge Assessment Results

| Assessment | Score | Percentage |
|---|---:|---:|
| Day 16 Knowledge Quiz | 10/10 | 100% |
| Practical Investigation | 10/10 | 100% |
| Overall | 20/20 | 100% |

### 9.2 Key Skills Demonstrated

During this exercise, I demonstrated the ability to:

1. Explain AWS data protection and encryption concepts.
2. Differentiate between SSE-S3 and SSE-KMS.
3. Explain AWS KMS key policies and IAM permissions.
4. Understand envelope encryption.
5. Interpret simulated CloudTrail events.
6. Identify excessive decryption permissions.
7. Investigate suspicious account activity and source IP addresses.
8. Apply least privilege and access-control principles.
9. Assess security risks using likelihood and impact.
10. Recommend practical AWS security controls.

### 9.3 Analyst Reflection

This exercise improved my understanding of AWS data protection, encryption key management and cloud security monitoring.

I learned that encryption is only effective when encryption keys and decryption permissions are properly protected.

I also strengthened my ability to interpret CloudTrail evidence, identify suspicious access patterns, assess risks and recommend appropriate remediation measures.

As an aspiring SOC/GRC Analyst, I recognise the importance of combining technical investigation skills with governance, risk management and clear security reporting.

### 9.4 Areas for Further Improvement

- Gain more practical experience with AWS KMS.
- Practise analysing real CloudTrail event structures in a controlled lab.
- Improve knowledge of IAM policy evaluation.
- Explore automated KMS monitoring and alerting.
- Strengthen understanding of cloud compliance requirements.

**Day 16 Status: Completed — AWS Data Protection and Encryption.**