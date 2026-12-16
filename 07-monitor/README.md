# Step 7 – Monitor: PermitTrack Continuous Monitoring Plan

- **Framework:** NIST SP 800-37 Rev. 2 – Monitor Step; NIST SP 800-137 (ISCM)
- **System:** PermitTrack – Online Permit Application Portal
- **Agency:** Federal Public Lands Agency (FPLA) – fictional
- **Security categorization:** Moderate
- **Authorization:** ATO with conditions, granted 2027-02-05, terminates 2030-02-04
- **Document status:** Final v1.0

> This is a training project. The agency, system, people and data are fictional.

---

## Purpose

This plan describes how PermitTrack's security posture is monitored after authorization, so the Authorizing Official always has current information about the system's risk. It follows the FPLA ISCM Strategy (Step 1, P-7) and NIST SP 800-137.

---

## M-1 – System and Environment Changes

All changes follow the CM-3 change control process. The ISSO reviews each change request for security impact.

### Significant Change Triggers

A change is **significant** and requires the ISSO to notify the AO, and may require reassessment or reauthorization, if it involves:

| Trigger | Example |
|---------|---------|
| New interconnection | Connecting PermitTrack to another agency's system |
| New type of data | Collecting Social Security numbers or card data directly |
| Change in hosting | Moving to a different cloud provider or data center |
| Major architecture change | Replacing the application framework or database |
| New user population | Opening the system to a new category of users |
| Change in categorization | Any change that could raise an impact rating |
| Major incident | A confirmed breach of applicant PII |

Routine changes such as patches, minor code releases and configuration adjustments within the approved baseline are handled through normal change control and do not require AO notification.

---

## M-2 – Ongoing Assessments

Controls are assessed on a schedule based on how often they change and how much risk they carry.

| Control | Monitoring Activity | Frequency | Method | Responsible |
|---------|--------------------|-----------|--------|-------------|
| RA-5 | Authenticated vulnerability scans | Monthly | Automated | FPLA Vulnerability Management team |
| RA-5 (supplemental) | Web application scans (DAST) | Quarterly (once implemented) | Automated | FPLA Vulnerability Management team |
| CM-6 | Configuration compliance scans against CIS Benchmarks | Weekly | Automated | System Administrator |
| CM-8 | Automated component discovery | Weekly | Automated | System Administrator |
| CM-7 | Port and service review | Quarterly | Automated + manual review | System Administrator |
| AU-6 | SIEM alert monitoring | Continuous | Automated | FPLA SOC |
| AU-6 | ISSO review of PermitTrack reports | Weekly | Manual | ISSO |
| AC-2 | Staff account review | Every 90 days | Manual | System Owner |
| AC-2(3) | Inactive account job verification | Weekly | Automated + spot check | System Administrator |
| AC-6 | Privileged account review | Every 90 days | Manual | System Owner |
| IR-8 | IR annex review | Annually | Manual | ISSO |
| RA-3 | Risk assessment update | Annually and after significant change | Manual | ISSO |
| All selected controls | Independent assessment of one-third of controls | Annually (full coverage every 3 years) | Examine, Interview, Test | FPLA Independent Assessment Team |

### Annual Assessment Rotation

| Year | Families Assessed by Independent Team |
|------|----------------------------------------|
| Year 1 (2028) | AC, AU |
| Year 2 (2029) | CM, IA |
| Year 3 (2030) | IR, RA |

High-risk controls (RA-5, AC-2, CM-6) are monitored continuously through automation, in addition to the rotation.

---

## M-3 – Ongoing Risk Response

New findings from scans, assessments, audits or incidents are handled as follows:

1. The ISSO reviews the finding and assigns a risk level.
2. Findings that can be fixed within the remediation timeline are fixed and verified.
3. Findings that cannot be fixed immediately are added to the POA&M with an owner, milestones and due date.
4. Any new High or Critical finding is reported to the AO within 2 business days (ATO condition 3).
5. Risk acceptance requires written AO approval.

### Remediation Timelines

| Severity | Remediation Deadline |
|----------|---------------------|
| Critical | 15 days |
| High | 30 days |
| Moderate | 90 days |
| Low | 180 days |

---

## M-4 – Authorization Package Updates

| Document | Update Trigger | Responsible |
|----------|---------------|-------------|
| SSP | Any change to how a control is implemented; reviewed annually | ISSO |
| SAR | Each annual assessment | FPLA Independent Assessment Team |
| POA&M | Updated monthly; new items added as found | ISSO |
| Risk assessment | Annually and after significant change | ISSO |
| Categorization | After any change to information types or users | ISSO; System Owner |

---

## M-5 – Security and Privacy Reporting

| Report | Audience | Frequency | Content |
|--------|----------|-----------|---------|
| POA&M status report | Authorizing Official | Monthly (ATO condition 2) | Open items, milestones met or missed, new items |
| Security metrics dashboard | System Owner, ISSM | Monthly | Metrics listed below |
| Annual security status | Authorizing Official | Annually | Assessment results, risk trend, recommendation on continued authorization |
| FISMA reporting input | FPLA CIO | As required | System status for agency FISMA reporting |

### Security Metrics

| Metric | Target |
|--------|--------|
| Vulnerabilities past remediation deadline | 0 |
| Configuration compliance (CIS Benchmark score) | 95% or higher |
| Staff account reviews completed on time | 100% |
| Inactive enabled accounts over 90 days | 0 |
| ISSO weekly reviews documented | 100% |
| POA&M items past due | 0 |
| Unauthorized components detected | 0 |

---

## M-6 – Ongoing Authorization

PermitTrack's current ATO ends on 2030-02-04. FPLA will evaluate moving PermitTrack to **ongoing authorization** once the continuous monitoring program has operated for at least one year with the metrics above consistently met. Under ongoing authorization, the AO reviews current monitoring data on a regular schedule instead of performing a full reauthorization every three years.

---

## M-7 – System Disposal

When PermitTrack is retired:
1. Applicant records are transferred or retained according to the FPLA records schedule.
2. Data on decommissioned storage is sanitized according to NIST SP 800-88.
3. Accounts, interconnections and credentials are removed.
4. The system is removed from the FPLA inventory and FISMA reporting.
5. The AO is notified that the authorization has ended.

---

## Project Complete

This completes the RMF lifecycle for PermitTrack:

| Step | Output |
|------|--------|
| 1 – Prepare | Context, roles, boundary, information types |
| 2 – Categorize | FIPS 199 categorization: Moderate |
| 3 – Select | Tailored 800-53 controls for six families |
| 4 – Implement | System Security Plan |
| 5 – Assess | Security Assessment Plan and Report (7 findings) |
| 6 – Authorize | POA&M, risk determination, ATO with conditions |
| 7 – Monitor | Continuous monitoring plan |
