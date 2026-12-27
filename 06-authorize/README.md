# Step 6 – Authorize: PermitTrack Authorization Package

- **Framework:** NIST SP 800-37 Rev. 2 – Authorize Step
- **System:** PermitTrack – Online Permit Application Portal
- **Agency:** Federal Public Lands Agency (FPLA) – fictional
- **Security categorization:** Moderate
- **Document status:** Final v1.0

> This is a training project. The agency, system, people and data are fictional.

---

## R-1 – Authorization Package

| Document | Location | Status |
|----------|----------|--------|
| Prepare – system context, boundary, stakeholders | [Step 1](../01-prepare/README.md) | Complete |
| Security categorization | [Step 2](../02-categorize/README.md) | Approved |
| Control selection and tailoring | [Step 3](../03-select/README.md) | Approved |
| System Security Plan (SSP) | [Step 4](../04-implement/README.md) | Complete |
| Security Assessment Report (SAR) | [Step 5](../05-assess/README.md) | Final |
| Plan of Action and Milestones (POA&M) | This document | Complete |
| Executive summary and ATO recommendation | This document | Complete |

---

## Plan of Action and Milestones (POA&M)

The POA&M tracks every open weakness from the SAR. Findings closed during the assessment (PT-02, PT-04, PT-06) are not included.

### POA&M-01 – Staff Account Reviews Not Performed Every 90 Days

| Field | Detail |
|-------|--------|
| Source | SAR finding PT-01 |
| Control | AC-2(j) |
| Risk level | Moderate |
| Weakness | Quarterly staff account reviews missed during a staffing change; only one review in 12 months |
| Point of contact | System Owner (Chief, Permits Division) |
| Resources required | None beyond existing staff time |
| Scheduled completion | 2027-03-31 |
| Status | Open |

**Milestones:**
1. Complete a full staff account review – 2027-02-15
2. Configure recurring quarterly service desk reminders and assign a backup reviewer – 2027-02-28
3. Complete the next scheduled review on time and provide evidence to the ISSO – 2027-03-31

### POA&M-02 – Weekly Audit Reviews Not Consistently Documented

| Field | Detail |
|-------|--------|
| Source | SAR finding PT-03 |
| Control | AU-6 |
| Risk level | Low |
| Weakness | No ISSO review log entries for 8 of 26 weeks |
| Point of contact | ISSO |
| Resources required | None |
| Scheduled completion | 2027-02-28 |
| Status | Open |

**Milestones:**
1. Assign a backup reviewer and add a recurring weekly calendar reminder – 2027-02-07
2. Record four consecutive weeks of reviews, including "no findings" weeks – 2027-02-28

### POA&M-03 – Incident Response Annex Not Reviewed Annually

| Field | Detail |
|-------|--------|
| Source | SAR finding PT-05 |
| Control | IR-8 |
| Risk level | Low |
| Weakness | IR annex last reviewed 14 months ago; two outdated contacts |
| Point of contact | ISSO |
| Resources required | None |
| Scheduled completion | 2027-02-28 |
| Status | Open |

**Milestones:**
1. Update contacts and review the annex with the System Owner and FPLA SOC – 2027-02-14
2. Obtain System Owner approval and add the annual review date to the ISSO calendar – 2027-02-28

### POA&M-04 – Web Application Scanning Not Implemented

| Field | Detail |
|-------|--------|
| Source | SAR finding PT-07; disclosed in SSP |
| Control | RA-5 (supplemental) |
| Risk level | Moderate |
| Weakness | Quarterly dynamic web application scanning (DAST) not yet in place |
| Point of contact | ISSO; FPLA Vulnerability Management team |
| Resources required | DAST tool licensing (FPLA enterprise license available) |
| Scheduled completion | 2027-03-31 |
| Status | Open |

**Milestones:**
1. Configure the DAST tool for PermitTrack in the staging environment – 2027-02-28
2. Run the first authenticated DAST scan against production – 2027-03-15
3. Triage results and add any findings to the POA&M – 2027-03-31

### POA&M Summary

| ID | Control | Risk | Due | Status |
|----|---------|------|-----|--------|
| POA&M-01 | AC-2(j) | Moderate | 2027-03-31 | Open |
| POA&M-02 | AU-6 | Low | 2027-02-28 | Open |
| POA&M-03 | IR-8 | Low | 2027-02-28 | Open |
| POA&M-04 | RA-5 | Moderate | 2027-03-31 | Open |

---

## R-2 – Risk Analysis and Determination

### What Was Fixed

The three most serious findings were remediated and verified by the assessor before authorization:
- **PT-06 (High):** unpatched web server vulnerability – patched and confirmed by rescan
- **PT-02 (Moderate):** inactive staff accounts, including an administrator – job fixed and accounts disabled
- **PT-04 (Moderate):** exposed administrative port – closed and confirmed by rescan

### Residual Risk

| Finding | Risk | Why the Risk Is Limited |
|---------|------|-------------------------|
| POA&M-01 | Moderate | Inactive accounts are now disabled automatically (PT-02 fixed), which reduces the impact of missed manual reviews |
| POA&M-02 | Low | FPLA SOC monitors SIEM alerts 24/7; only the documentation of the ISSO's weekly review is missing |
| POA&M-03 | Low | The FPLA-wide Incident Response Plan remains current and in force |
| POA&M-04 | Moderate | Monthly infrastructure scans, MFA for all users, RBAC, and SIEM monitoring reduce web application risk until DAST is in place |

### Determination

The overall residual risk to FPLA operations, assets and individuals is **Low to Moderate**. This is within FPLA's risk tolerance for public-facing systems as defined in the FPLA Risk Management Strategy (Step 1, P-2). No open findings are rated High or Critical.

---

## R-3 – Risk Response

| Finding | Response | Explanation |
|---------|----------|-------------|
| POA&M-01 | Mitigate | Fix the process; the automated disable job reduces risk in the meantime |
| POA&M-02 | Mitigate | Fix the documentation; SOC monitoring covers detection |
| POA&M-03 | Mitigate | Update the annex; the agency plan covers the gap |
| POA&M-04 | Mitigate | Implement DAST; existing controls reduce risk until then |

No risks are accepted without remediation, and none are transferred.

---

## Executive Summary and ATO Recommendation

**To:** Deputy Director, FPLA (Authorizing Official)
**From:** PermitTrack ISSO
**Subject:** Authorization to Operate Recommendation – PermitTrack (FPLA-PT-001)

PermitTrack is a moderate-impact public-facing system that lets members of the public apply and pay for special-use permits online. The FPLA Independent Assessment Team assessed 28 controls across six control families from 2027-01-11 to 2027-01-22. Twenty-three controls were satisfied. Seven findings were identified; the three most serious, including one High-risk vulnerability, were remediated and verified during the assessment. Four Low and Moderate findings remain open and are tracked in the POA&M with completion dates no later than 2027-03-31.

The residual risk is Low to Moderate and within FPLA's risk tolerance.

**Recommendation:** Grant an **Authorization to Operate (ATO) with conditions**:
1. All POA&M items are completed by their scheduled dates.
2. The ISSO reports POA&M status to the AO monthly.
3. Any new High or Critical finding is reported to the AO within 2 business days.
4. Failure to meet these conditions triggers an AO review of the authorization.

---

## R-4 – Authorization Decision

| Item | Detail |
|------|--------|
| Decision | **Authorization to Operate – with conditions** |
| Authorizing Official | Deputy Director, FPLA |
| Decision date | 2027-02-05 (fictional) |
| Authorization termination date | 2030-02-04 (3 years), unless revoked or transitioned to ongoing authorization |
| Conditions | As listed in the ATO recommendation above |

The AO accepts the residual risk described in this package on behalf of FPLA.

## R-5 – Authorization Reporting

The authorization decision, conditions and termination date are recorded in the FPLA system inventory (FPLA-PT-001) and reported in FPLA's FISMA reporting. The decision, SSP, SAR and POA&M are provided to the System Owner, ISSO, ISSM and Privacy Officer.

---

## Next Step

Step 7 – Monitor: define how PermitTrack's controls, POA&M and risk are monitored after authorization.
