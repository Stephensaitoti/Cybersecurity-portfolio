# Day 19: Business Continuity and Disaster Recovery (BCDR) in AWS

## 1. Learning Objectives

By the end of this exercise, I will be able to:

1. Explain Business Continuity Planning (BCP) and Disaster Recovery (DR).
2. Differentiate between business continuity and disaster recovery.
3. Explain Recovery Time Objective (RTO) and Recovery Point Objective (RPO).
4. Identify AWS services used for backup, recovery, and business continuity.
5. Understand common AWS disaster recovery strategies.
6. Investigate simulated backup and recovery failures.
7. Assess business continuity and disaster recovery risks.
8. Recommend security controls and recovery improvements.
9. Develop a disaster recovery assessment report.
10. Demonstrate practical GRC and cloud security analysis skills.

### Professional Development Goal

Develop practical skills in business continuity, disaster recovery, risk assessment, and cloud resilience to support future responsibilities as a SOC Analyst or GRC Analyst.

## 2. Business Continuity and Disaster Recovery Fundamentals

### 2.1 Business Continuity Planning (BCP)

Business Continuity Planning is the process of preparing an organisation to continue delivering essential services during and after a disruption.

A BCP considers:

- Employees and assigned responsibilities.
- Business processes and critical operations.
- Communication and escalation procedures.
- Facilities and alternative working arrangements.
- Technology and supporting infrastructure.

### 2.2 Disaster Recovery (DR)

Disaster Recovery focuses on restoring IT systems, applications, networks, and data following a disruptive event.

In an AWS environment, disaster recovery may involve:

- Restoring data from backups.
- Recovering databases.
- Rebuilding cloud infrastructure.
- Activating secondary environments.
- Redirecting users to recovered services.

### 2.3 BCP vs Disaster Recovery

| Business Continuity Planning | Disaster Recovery |
|---|---|
| Covers the wider organisation | Focuses mainly on IT recovery |
| Addresses people, processes, facilities, and technology | Addresses systems, applications, networks, and data |
| Supports continued business operations | Restores affected technology services |
| Includes disaster recovery as one component | Supports the wider continuity plan |

### 2.4 Recovery Time Objective (RTO)

Recovery Time Objective is the maximum targeted period within which a system or service should be restored following a disruption.

**Example:** If a critical application has an RTO of 2 hours, the recovery plan aims to restore that application within 2 hours.

### 2.5 Recovery Point Objective (RPO)

Recovery Point Objective defines the maximum acceptable amount of data loss, measured in time.

**Example:** If a database has an RPO of 15 minutes, the organisation aims to ensure that no more than 15 minutes of data is lost.

### 2.6 RTO vs RPO

| RTO | RPO |
|---|---|
| Measures targeted recovery time | Measures acceptable data-loss period |
| Focuses on service downtime | Focuses on data recovery point |
| Example: 2 hours | Example: 15 minutes |
| Answers: How quickly must the service recover? | Answers: How much data loss can the business tolerate? |

### 2.7 Business Impact Analysis (BIA)

A Business Impact Analysis identifies critical business functions and evaluates the consequences of disruption.

A BIA helps an organisation:

1. Identify essential business services.
2. Understand operational and financial impacts.
3. Identify dependencies between systems and processes.
4. Prioritise recovery activities.
5. Establish appropriate RTO and RPO targets.

### 2.8 AWS Services Supporting Backup and Disaster Recovery

| AWS Service | Purpose |
|---|---|
| AWS Backup | Centrally manages backups across supported AWS services |
| Amazon S3 | Provides durable object storage for backup data |
| Amazon EBS Snapshots | Supports point-in-time backup of EBS volumes |
| Amazon RDS Automated Backups | Supports database backup and point-in-time recovery |
| AWS Elastic Disaster Recovery | Supports recovery of supported source servers |
| Amazon Route 53 | Supports DNS health checks and failover routing |
| AWS CloudFormation | Helps recreate infrastructure using templates |

### 2.9 Common AWS Disaster Recovery Strategies

1. **Backup and Restore:** Restore data and rebuild infrastructure from backups when required.
2. **Pilot Light:** Maintain essential core components in a recovery environment and scale them when needed.
3. **Warm Standby:** Maintain a smaller but functional version of the production environment.
4. **Multi-Site Active/Active:** Operate workloads across multiple sites or environments to support continued service delivery.

These strategies differ in cost, complexity, and achievable recovery objectives.

### 2.10 Important Security and GRC Considerations

- Backups should be protected against unauthorised access and deletion.
- Backup retention policies should meet business and regulatory requirements.
- Recovery procedures should be documented and assigned to responsible personnel.
- Restoration tests should be performed regularly.
- Recovery performance should be measured against approved RTO and RPO targets.
- Disaster recovery plans should be reviewed after significant infrastructure or business changes.

### 2.11 Key Takeaways

Business continuity helps an organisation maintain essential operations during disruptions, while disaster recovery focuses on restoring technology services.

RTO measures targeted recovery time, and RPO measures acceptable data loss.

A reliable AWS disaster recovery programme requires secure backups, documented recovery procedures, tested restoration processes, and continuous improvement.

## 3. Practical Scenario: AWS Disaster Recovery Assessment

### 3.1 Organisation Background

CloudSecure Solutions Ltd. is a fictional technology organisation that provides cloud-hosted business applications to customers.

The organisation operates its production infrastructure using Amazon Web Services (AWS).

Its infrastructure supports:

- Customer-facing applications.
- Customer databases.
- Employee information systems.
- Financial and transaction records.
- Internal business operations.

### 3.2 Simulated Disaster Scenario

The organisation experiences a major disruption affecting its primary AWS production environment.

Following the disruption, employees discover that the customer-facing application is unavailable.

The IT operations team attempts to restore the application using available backups.

However, several problems emerge:

1. The most recent successful database backup is older than expected.
2. The organisation has not recently tested database restoration.
3. Recovery procedures are incomplete.
4. The secondary AWS environment is not fully prepared.
5. Management is uncertain whether the organisation can meet its RTO and RPO targets.

The disruption raises concerns about the organisation's business continuity and disaster recovery preparedness.

### 3.3 Assessment Objectives

The purpose of this investigation is to:

- Examine simulated backup and recovery evidence.
- Evaluate disaster recovery preparedness.
- Determine whether recovery objectives are achievable.
- Identify weaknesses in backup management.
- Assess potential business impacts.
- Identify information security and operational risks.
- Recommend AWS disaster recovery improvements.

### 3.4 Assessment Scope

| Area | Assessment Focus |
|---|---|
| AWS Backup | Backup schedules and job completion |
| Database Recovery | Backup availability and restoration readiness |
| Business Continuity | Critical business service availability |
| RTO | Target recovery time |
| RPO | Maximum acceptable data loss |
| Disaster Recovery | Secondary environment readiness |
| Governance | Recovery procedures, responsibilities, and testing |

### 3.5 Analyst Responsibilities

As the assigned GRC and Cloud Security Analyst, my responsibilities are to:

1. Collect and examine available recovery evidence.
2. Identify backup and disaster recovery weaknesses.
3. Evaluate business continuity risks.
4. Compare simulated recovery performance against RTO and RPO targets.
5. Recommend corrective actions.
6. Prepare a professional disaster recovery assessment report.

### 3.6 Assessment Disclaimer

This is a fictional training scenario. No actual AWS outage, customer impact, backup failure, or disaster recovery incident occurred. All evidence and findings used in subsequent sections are simulated for portfolio development.

## 4. Simulated AWS Backup and Recovery Evidence

### 4.1 Evidence Collection Overview

The following evidence represents simulated AWS backup and disaster recovery records collected during the assessment of CloudSecure Solutions Ltd.

The records are fictional and intended for practical training.

### 4.2 AWS Backup Job Records

| Backup Job ID | Resource | Backup Date | Status |
|---|---|---|---|
| BKP-001 | Customer Database | 2026-12-01 02:00 | COMPLETED |
| BKP-002 | Customer Database | 2026-12-02 02:00 | FAILED |
| BKP-003 | Application Server | 2026-12-02 03:00 | COMPLETED |
| BKP-004 | Financial Database | 2026-12-02 04:00 | COMPLETED |
| BKP-005 | Customer Database | 2026-12-03 02:00 | FAILED |

### 4.3 Recovery Configuration Records

| Recovery Component | Configured Target | Current Status |
|---|---|---|
| Customer Application RTO | 4 hours | Not tested |
| Customer Database RPO | 30 minutes | Not verified |
| Financial Database RPO | 15 minutes | Not verified |
| Secondary AWS Environment | Available within 2 hours | Partially configured |
| Database Restoration Procedure | Documented recovery process | Incomplete |
| Backup Restoration Testing | Monthly | Last test: 5 months ago |

### 4.4 Simulated Recovery Test Results

A previous recovery exercise produced the following results:

| Recovery Test | Target | Actual Result | Outcome |
|---|---|---|---|
| Customer Application | 4-hour RTO | 6 hours | FAILED |
| Customer Database | 30-minute RPO | 2 hours of data loss | FAILED |
| Financial Database | 15-minute RPO | Not measured | NOT VERIFIED |

### 4.5 Evidence Handling and Limitations

The assessment uses fictional backup records, recovery configurations, and test results.

The evidence is used to demonstrate how an analyst can identify backup failures, evaluate recovery performance, and assess disaster recovery risks.

No live AWS account, production environment, or actual customer information was accessed.

### 4.6 Initial Observations

The evidence indicates several potential weaknesses:

1. Two customer database backup jobs failed.
2. The customer application exceeded its RTO during the previous recovery exercise.
3. Customer database data loss exceeded the approved RPO.
4. Financial database recovery performance has not been verified.
5. The secondary AWS environment is only partially configured.
6. Backup restoration testing is overdue.
7. Recovery procedures are incomplete.

## 5. Practical Investigation and Evidence Analysis

### 5.1 Investigation Methodology

The assessment follows a structured evidence-review process:

1. Review backup job records.
2. Identify failed and successful backup operations.
3. Examine configured RTO and RPO targets.
4. Compare recovery test results against approved targets.
5. Evaluate restoration testing frequency.
6. Examine secondary environment readiness.
7. Document findings and their potential business impact.

### 5.2 Backup Job Analysis

The customer database has two failed backup jobs:

- BKP-002: Failed on 2 December 2026.
- BKP-005: Failed on 3 December 2026.

The most recent successful customer database backup was recorded on 1 December 2026.

**Finding:** The customer database backup process is unreliable, creating a risk that recent data may not be recoverable.

### 5.3 RTO Compliance Analysis

The customer application has a configured RTO of 4 hours.

The previous recovery exercise took 6 hours.

Calculation:

Actual recovery time − Target RTO = RTO breach

6 hours − 4 hours = 2 hours.

**Finding:** The recovery exercise exceeded the approved RTO by 2 hours, indicating that the recovery process did not meet its availability objective.

### 5.4 RPO Compliance Analysis

The customer database has an RPO of 30 minutes.

The previous recovery exercise resulted in 2 hours of data loss.

Calculation:

Actual data loss − Target RPO = RPO breach

120 minutes − 30 minutes = 90 minutes.

**Finding:** The recovery exercise exceeded the approved RPO by 90 minutes, indicating unacceptable data-loss exposure against the configured target.

### 5.5 Financial Database Assessment

The financial database has an RPO of 15 minutes.

However, its recovery performance has not been measured.

**Finding:** Compliance with the financial database RPO cannot be confirmed because sufficient recovery-test evidence is unavailable.

### 5.6 Backup Testing Assessment

The organisation's recovery policy requires monthly backup restoration testing.

The last recorded test occurred 5 months ago.

**Finding:** The organisation has not followed its stated monthly testing schedule. This increases uncertainty about backup integrity and restoration readiness.

### 5.7 Secondary Environment Assessment

The secondary AWS environment is partially configured.

This means the organisation may not be able to activate a fully functional recovery environment within its intended timeframe.

**Finding:** Disaster recovery readiness is insufficiently demonstrated.

### 5.8 Investigation Findings Summary

| ID | Finding | Severity |
|---|---|---|
| F-01 | Repeated customer database backup failures | High |
| F-02 | Customer application exceeded RTO by 2 hours | High |
| F-03 | Customer database exceeded RPO by 90 minutes | Critical |
| F-04 | Financial database RPO compliance unverified | High |
| F-05 | Backup restoration testing overdue | High |
| F-06 | Secondary AWS environment partially configured | High |
| F-07 | Recovery procedures incomplete | High |

### 5.9 Overall Assessment

The simulated evidence demonstrates weaknesses in backup reliability, recovery performance, disaster recovery preparedness, and governance.

The most significant concern is the customer database recovery result, which exceeded its RPO by 90 minutes.

The organisation should prioritise restoring reliable backups, conducting recovery tests, improving secondary environment readiness, and documenting recovery procedures.

These findings are based exclusively on the fictional evidence supplied in this exercise.

## 6. Business Impact Analysis and RTO/RPO Compliance

### 6.1 Business Impact Analysis Overview

A Business Impact Analysis (BIA) evaluates how disruptions affect essential business operations.

For CloudSecure Solutions Ltd., the assessment considers customer services, financial operations, data availability, and employee productivity.

### 6.2 Critical Business Functions

| Business Function | Supporting System | Business Importance | Potential Impact of Disruption |
|---|---|---|---|
| Customer Application Services | Application Servers | Critical | Customers cannot access services |
| Customer Data Management | Customer Database | Critical | Data loss and service disruption |
| Financial Operations | Financial Database | Critical | Delayed or inaccurate financial processing |
| Employee Operations | Internal Information Systems | High | Reduced employee productivity |

### 6.3 Business Impact Assessment

The simulated evidence suggests the following potential consequences:

1. **Customer impact:** Extended application downtime may prevent customers from accessing essential services.
2. **Data integrity impact:** Excessive database data loss may result in missing or inconsistent customer records.
3. **Financial impact:** Disruption of financial systems may delay transactions and business reporting.
4. **Operational impact:** Employees may be unable to complete essential tasks.
5. **Reputational impact:** Prolonged disruption may reduce customer confidence.
6. **Compliance impact:** Inadequate backup and recovery controls may create regulatory or contractual concerns, depending on applicable obligations.

### 6.4 RTO Compliance Assessment

| System | Approved RTO | Actual Recovery Time | Assessment |
|---|---|---|---|
| Customer Application | 4 hours | 6 hours | Failed – exceeded by 2 hours |

The recovery exercise demonstrates that the customer application did not meet its approved recovery time objective.

### 6.5 RPO Compliance Assessment

| System | Approved RPO | Actual Data Loss | Assessment |
|---|---|---|---|
| Customer Database | 30 minutes | 120 minutes | Failed – exceeded by 90 minutes |
| Financial Database | 15 minutes | Not measured | Not verified |

The customer database exceeded its acceptable data-loss target. The financial database requires a properly documented recovery test before compliance can be assessed.

### 6.6 Business Impact and Priority Assessment

| Business Risk | Potential Consequence | Priority |
|---|---|---|
| Customer database backup failures | Loss of recoverable customer data | Critical |
| Excessive customer database data loss | Data integrity and customer service disruption | Critical |
| Application recovery delay | Extended customer service downtime | High |
| Financial database recovery uncertainty | Unverified financial data recovery | High |
| Incomplete recovery procedures | Delayed or inconsistent response | High |
| Partially configured secondary environment | Recovery delays | High |

### 6.7 BIA Recommendations

The organisation should:

1. Confirm the criticality of each business service with business owners.
2. Review and formally approve RTO and RPO targets.
3. Identify dependencies between applications, databases, and infrastructure.
4. Prioritise recovery of customer-facing and financial systems.
5. Conduct regular recovery exercises.
6. Document business and technical recovery responsibilities.
7. Review the BIA whenever significant business or technology changes occur.

### 6.8 Section Conclusion

The Business Impact Analysis indicates that customer-facing services, customer databases, and financial systems require strong recovery controls.

The simulated recovery evidence shows that the customer application and customer database failed their respective recovery objectives.

Management should prioritise remediation of these weaknesses to improve business resilience and reduce the impact of future disruptions.

All findings and impact assessments in this section are based on the fictional training scenario.

## 7. Risk Assessment and Risk Register

### 7.1 Risk Assessment Methodology

The assessment uses a qualitative risk-rating approach based on:

- **Likelihood:** How likely the risk is to occur.
- **Impact:** The potential consequences if the risk occurs.
- **Risk Level:** The overall priority determined by considering likelihood and impact.

Risk ratings used:

| Rating | Meaning |
|---|---|
| Critical | Immediate management attention and urgent remediation required |
| High | Significant risk requiring prioritised corrective action |
| Medium | Risk requiring planned remediation and monitoring |
| Low | Limited risk requiring routine monitoring |

### 7.2 Risk Register

| Risk ID | Identified Risk | Likelihood | Impact | Risk Level |
|---|---|---|---|---|
| R-01 | Repeated customer database backup failures may cause unrecoverable data loss | High | Critical | Critical |
| R-02 | Customer database recovery exceeds the approved RPO | High | Critical | Critical |
| R-03 | Customer application recovery exceeds the approved RTO | High | High | High |
| R-04 | Financial database recovery performance is unverified | Medium | High | High |
| R-05 | Backup restoration tests are overdue | High | High | High |
| R-06 | Secondary AWS recovery environment is partially configured | High | High | High |
| R-07 | Incomplete recovery procedures may delay disaster response | High | High | High |

### 7.3 Risk Analysis

**R-01: Repeated Customer Database Backup Failures**

Repeated backup failures increase the possibility that current customer information cannot be restored following a disruption.

**R-02: Customer Database RPO Breach**

The simulated recovery exercise recorded 120 minutes of data loss against an approved RPO of 30 minutes. This creates a significant data integrity and operational risk.

**R-03: Customer Application RTO Breach**

The application required 6 hours to recover against a 4-hour target. Extended downtime may disrupt customer services and business operations.

**R-04: Unverified Financial Database Recovery**

Without recovery testing, management cannot demonstrate that financial data can be restored within the required 15-minute RPO.

**R-05: Overdue Backup Restoration Testing**

The absence of recent restoration tests reduces assurance that backup data is usable and recovery procedures are effective.

**R-06: Partially Configured Secondary Environment**

An incomplete recovery environment may delay service restoration during a major disruption.

**R-07: Incomplete Recovery Procedures**

Missing or incomplete procedures may cause confusion, inconsistent decision-making, and delays during disaster recovery.

### 7.4 Recommended Risk Treatment

| Risk ID | Recommended Treatment | Priority |
|---|---|---|
| R-01 | Investigate failed backup jobs and implement backup failure alerts | Critical |
| R-02 | Improve backup frequency and validate database recovery points | Critical |
| R-03 | Optimise recovery procedures and test against the approved RTO | High |
| R-04 | Conduct a financial database restoration exercise | High |
| R-05 | Establish and enforce a documented restoration testing schedule | High |
| R-06 | Complete and validate the secondary AWS environment | High |
| R-07 | Document, approve, and distribute disaster recovery procedures | High |

### 7.5 Risk Ownership and Monitoring

Management should assign accountable owners for each risk:

- Cloud Operations Team: Backup reliability and AWS recovery infrastructure.
- Database Administration Team: Database backups and restoration testing.
- IT Operations Manager: Application recovery and operational readiness.
- GRC Team: Risk tracking, evidence collection, and compliance monitoring.
- Senior Management: Risk acceptance, resource allocation, and oversight.

Risk owners should provide regular progress updates until corrective actions are completed and independently verified.

### 7.6 Overall Risk Assessment

The assessment identifies two Critical risks and five High risks.

The most urgent concerns are repeated customer database backup failures and the failure to meet the approved customer database RPO.

Management should prioritise these risks, assign accountable owners, establish remediation deadlines, and monitor corrective actions through the organisation's risk management process.

All risks and ratings are based on the fictional training scenario.

## 8. AWS Disaster Recovery Recommendations and BCDR Improvement Plan

### 8.1 Improvement Objectives

The organisation should strengthen its disaster recovery capabilities by:

1. Improving backup reliability.
2. Protecting critical business data.
3. Meeting approved RTO and RPO targets.
4. Improving recovery environment readiness.
5. Establishing regular restoration testing.
6. Strengthening recovery governance and accountability.

### 8.2 Recommended AWS Security and Recovery Controls

| AWS Service or Control | Recommendation | Expected Benefit |
|---|---|---|
| AWS Backup | Configure centralised backup plans and monitor backup job failures | Improved backup management |
| Amazon S3 | Use appropriate encryption, versioning, and access controls for supported backup storage | Better data protection |
| Amazon RDS | Configure appropriate automated backups and point-in-time recovery | Improved database recovery |
| Amazon EBS Snapshots | Establish suitable snapshot schedules and retention policies | Improved storage recovery |
| AWS Elastic Disaster Recovery | Evaluate replication for supported source servers | Improved recovery readiness |
| Amazon Route 53 | Configure and test suitable health checks and failover routing | Improved application availability |
| AWS CloudFormation | Maintain tested infrastructure templates | Faster and more consistent infrastructure recreation |
| AWS IAM | Apply least-privilege access to backup and recovery operations | Reduced unauthorised access risk |

### 8.3 Backup Management Improvements

The organisation should:

- Investigate the causes of failed customer database backup jobs.
- Configure automated alerts for failed or missed backups.
- Review backup schedules against approved RPO targets.
- Establish suitable backup retention policies.
- Restrict backup deletion permissions.
- Protect backup copies against accidental or malicious deletion.
- Perform periodic restoration tests.

Backup job completion alone does not prove that data can be successfully restored. Restoration testing must provide evidence of recoverability.

### 8.4 Disaster Recovery Improvements

The organisation should:

1. Complete the secondary AWS recovery environment.
2. Document dependencies between applications and databases.
3. Establish clear recovery sequences.
4. Test database and application restoration.
5. Evaluate an appropriate AWS disaster recovery strategy.
6. Measure actual recovery performance against approved RTO and RPO targets.
7. Record lessons learned after every recovery exercise.

### 8.5 BCDR Improvement Action Plan

| Action ID | Corrective Action | Responsible Team | Priority |
|---|---|---|---|
| A-01 | Investigate and resolve repeated database backup failures | Cloud Operations | Critical |
| A-02 | Review backup frequency against the customer database RPO | Database Administration | Critical |
| A-03 | Conduct customer database restoration testing | Database Administration | Critical |
| A-04 | Improve application recovery procedures to meet the 4-hour RTO | IT Operations | High |
| A-05 | Validate financial database recovery against its 15-minute RPO | Database Administration | High |
| A-06 | Complete secondary AWS environment configuration | Cloud Operations | High |
| A-07 | Establish monthly restoration testing and evidence retention | IT Operations | High |
| A-08 | Document and approve disaster recovery procedures | GRC and IT Management | High |

### 8.6 Suggested Implementation Timeline

| Period | Improvement Activities |
|---|---|
| First 7 days | Investigate backup failures, assign risk owners, and review backup configurations |
| Days 8–14 | Improve backup monitoring and perform database restoration tests |
| Days 15–30 | Complete recovery procedures and improve secondary environment readiness |
| Days 31–60 | Conduct application and financial database recovery exercises |
| Days 61–90 | Review results, verify remediation, and report remaining risks to management |

This is a proposed planning schedule, not evidence that the actions have been implemented.

### 8.7 Governance and Continuous Monitoring

The GRC team should maintain a risk register and track remediation progress.

Management should receive periodic reports covering:

- Backup job success and failure rates.
- Restoration test results.
- Actual recovery times.
- Actual data-loss measurements.
- Compliance with approved RTO and RPO targets.
- Outstanding disaster recovery risks.
- Corrective action completion status.

Recovery plans should be reviewed after significant changes to business operations, infrastructure, or security requirements.

### 8.8 Expected Outcomes

Successful implementation of the proposed improvements should help the organisation:

- Improve backup reliability.
- Reduce the likelihood of permanent data loss.
- Improve application and database recovery.
- Strengthen business continuity preparedness.
- Improve accountability and governance.
- Demonstrate recovery readiness through documented test evidence.

### 8.9 Section Conclusion

The organisation requires improvements in backup management, recovery testing, infrastructure readiness, and governance.

The recommended action plan prioritises the two Critical risks before addressing the remaining High risks.

All recommendations are proposed controls for the fictional training scenario. They have not been implemented or verified in a live AWS environment.

## 9. Executive Summary and Final Findings

### 9.1 Executive Summary

This assessment evaluated the business continuity and disaster recovery preparedness of CloudSecure Solutions Ltd., a fictional organisation operating its production infrastructure on Amazon Web Services (AWS).

The assessment focused on backup reliability, recovery readiness, business impact, Recovery Time Objectives (RTO), Recovery Point Objectives (RPO), and disaster recovery governance.

The simulated evidence identified significant weaknesses in backup management, restoration testing, recovery procedures, and secondary environment readiness.

A total of seven findings were documented, consisting of two Critical and five High risks.

### 9.2 Key Assessment Findings

The most significant findings were:

1. Repeated failures in customer database backup jobs.
2. Customer application recovery exceeded its approved 4-hour RTO by 2 hours.
3. Customer database data loss exceeded its approved 30-minute RPO by 90 minutes.
4. Financial database recovery performance could not be verified.
5. Backup restoration testing had not occurred for five months.
6. The secondary AWS recovery environment was partially configured.
7. Disaster recovery procedures were incomplete.

### 9.3 Overall Risk Rating

| Risk Classification | Number of Risks |
|---|---:|
| Critical | 2 |
| High | 5 |
| Medium | 0 |
| Low | 0 |
| **Total** | **7** |

### 9.4 Priority Recommendations

Management should prioritise:

- Investigating and resolving customer database backup failures.
- Improving backup frequency to support the approved RPO.
- Conducting documented database restoration tests.
- Improving application recovery performance.
- Validating financial database recovery capabilities.
- Completing the secondary AWS environment.
- Documenting and regularly testing disaster recovery procedures.

### 9.5 GRC and Security Assessment Conclusion

The assessment demonstrates that backup availability alone is insufficient to establish disaster recovery readiness.

Organisations must demonstrate that backups can be restored successfully and that critical systems can recover within approved business objectives.

The organisation should strengthen its backup controls, recovery procedures, technical readiness, and governance arrangements.

Management should assign accountable risk owners, approve remediation deadlines, and require evidence before closing identified risks.

### 9.6 Analyst Professional Reflection

Through this exercise, I developed practical understanding of:

1. Business Continuity Planning and Disaster Recovery.
2. RTO and RPO analysis.
3. Business Impact Analysis.
4. AWS backup and recovery services.
5. Evidence-based risk identification.
6. Risk register development.
7. Disaster recovery control recommendations.
8. GRC reporting and management communication.

These skills contribute to my professional development toward SOC Analyst, GRC Analyst, and Cloud Security Analyst responsibilities.

### 9.7 Assessment Limitations

This assessment was conducted using a fictional training scenario and simulated evidence.

No live AWS infrastructure, production systems, or real organisational records were accessed.

The risk ratings and recommendations are illustrative and would require validation, business-owner input, and supporting evidence in a real organisational assessment.

### 9.8 Final Assessment Statement

The simulated assessment identified significant business continuity and disaster recovery weaknesses.

The organisation should prioritise critical backup and recovery risks, strengthen its AWS disaster recovery controls, and establish regular recovery testing.

The proposed improvements provide a structured foundation for strengthening operational resilience and demonstrating effective GRC oversight.

## 10. Knowledge Assessment and GRC Analyst Reflection

### 10.1 Knowledge Assessment

This section evaluates my understanding of business continuity, disaster recovery, AWS recovery services, and GRC risk management.

The assessment covers:

- Business Continuity Planning and Disaster Recovery.
- Recovery Time Objective (RTO).
- Recovery Point Objective (RPO).
- Business Impact Analysis.
- AWS backup and disaster recovery services.
- Disaster recovery strategies.
- Risk identification and treatment.
- Recovery testing and governance.

### 10.2 Key Knowledge Demonstrated

Through this exercise, I demonstrated the ability to:

1. Explain the purpose of BCP and disaster recovery.
2. Differentiate between RTO and RPO.
3. Analyse simulated AWS backup records.
4. Identify backup and recovery control weaknesses.
5. Calculate RTO and RPO breaches.
6. Evaluate business impacts of technology disruptions.
7. Develop a qualitative risk register.
8. Recommend appropriate AWS recovery controls.
9. Prepare an executive disaster recovery assessment report.

### 10.3 Practical Calculations

**Customer Application RTO Breach**

- Approved RTO: 4 hours.
- Actual recovery time: 6 hours.
- RTO breach: 2 hours.

**Customer Database RPO Breach**

- Approved RPO: 30 minutes.
- Actual data loss: 120 minutes.
- RPO breach: 90 minutes.

These calculations demonstrate how recovery performance can be evaluated against approved business requirements.

### 10.4 GRC Analyst Reflection

This exercise strengthened my understanding of how technology recovery capabilities support business resilience.

I learned that an organisation must not only maintain backups but also regularly test restoration procedures and verify that recovery objectives can be achieved.

I also developed practical skills in evidence analysis, business impact assessment, risk prioritisation, remediation planning, and management reporting.

These capabilities are relevant to GRC, IT risk management, cloud security, and operational resilience.

### 10.5 Final Learning Outcome

I have completed a simulated AWS Business Continuity and Disaster Recovery assessment covering:

- BCP and disaster recovery fundamentals.
- AWS backup and recovery evidence.
- RTO and RPO compliance analysis.
- Business Impact Analysis.
- Risk assessment and risk register development.
- AWS disaster recovery recommendations.
- BCDR improvement planning.
- Executive reporting and professional reflection.

**Portfolio Status:** Day 19 practical assessment completed, pending final review and GitHub publication.