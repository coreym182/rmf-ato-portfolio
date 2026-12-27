# Step 5 – Assess: PermitTrack Security Assessment

- **Framework:** NIST SP 800-37 Rev. 2 – Assess Step; NIST SP 800-53A Rev. 5
- **System:** PermitTrack – Online Permit Application Portal
- **Agency:** Federal Public Lands Agency (FPLA) – fictional
- **Security categorization:** Moderate
- **Assessment period:** 2027-01-11 to 2027-01-22 (fictional)
- **Document status:** Final v1.0

> This is a training project. The agency, system, people, data and dates are fictional.

---

## A-1 – Assessor Selection

| Item | Detail |
|------|--------|
| Assessor | FPLA Independent Assessment Team (Security Control Assessor) |
| Independence | The team reports to the FPLA CISO, not to the PermitTrack System Owner, and had no role in implementing PermitTrack controls |
| Team | Lead Assessor, Technical Assessor, Documentation Assessor |

---

## A-2 – Security Assessment Plan

### Scope

All controls documented in the PermitTrack SSP for the six families in scope: AC, AU, CM, IA, IR and RA. Inherited controls are verified by confirming the provider's authorization and the inheritance documentation, not by retesting the provider.

### Assessment Methods (NIST SP 800-53A)

| Method | What It Involves | Examples for PermitTrack |
|--------|------------------|--------------------------|
| Examine | Reviewing documents, configurations, records and logs | Account review records, CCB minutes, SIEM retention settings, IR annex |
| Interview | Discussions with responsible personnel | System Owner, ISSO, System Administrators, FPLA SOC analyst |
| Test | Exercising the control to see if it works as described | Failed-login lockout test, port scan, role-based access tests, inactive account query |

### Rules of Engagement

- Testing is performed in production during approved windows, with the System Owner's written approval.
- No denial-of-service or destructive testing.
- Test accounts are created for each application role and removed after the assessment.
- Any critical finding is reported to the System Owner and ISSO immediately, not held for the final report.

### Schedule

| Phase | Dates |
|-------|-------|
| Document review (Examine) | 2027-01-11 to 2027-01-13 |
| Interviews | 2027-01-14 to 2027-01-15 |
| Technical testing | 2027-01-18 to 2027-01-20 |
| Report drafting | 2027-01-21 to 2027-01-22 |

---

## A-3 – Control Assessment Results

| Control | Name | Methods | Result |
|---------|------|---------|--------|
| AC-2 | Account Management | Examine, Interview, Test | **Other Than Satisfied** (PT-01, PT-02) |
| AC-3 | Access Enforcement | Test | Satisfied |
| AC-6 | Least Privilege | Examine, Test | Satisfied |
| AC-7 | Unsuccessful Logon Attempts | Test | Satisfied |
| AC-17 | Remote Access | Examine, Test | Satisfied |
| AC-18 | Wireless Access | — | Not applicable (scoped out) |
| AU-2 | Event Logging | Examine, Test | Satisfied |
| AU-3 | Content of Audit Records | Examine | Satisfied |
| AU-6 | Audit Record Review | Examine, Interview | **Other Than Satisfied** (PT-03) |
| AU-9 | Protection of Audit Information | Examine, Test | Satisfied |
| AU-11 | Audit Record Retention | Examine | Satisfied |
| CM-2 | Baseline Configuration | Examine | Satisfied |
| CM-3 | Configuration Change Control | Examine, Interview | Satisfied |
| CM-6 | Configuration Settings | Examine, Test | Satisfied |
| CM-7 | Least Functionality | Test | **Other Than Satisfied** (PT-04) |
| CM-8 | System Component Inventory | Examine, Test | Satisfied |
| IA-2 | Identification and Authentication (Org. Users) | Examine | Satisfied (inherited, verified) |
| IA-5 | Authenticator Management | Examine, Test | Satisfied |
| IA-8 | Identification and Authentication (Non-Org. Users) | Test | Satisfied |
| IA-11 | Re-authentication | Test | Satisfied |
| IR-2 | Incident Response Training | Examine | Satisfied (inherited, verified) |
| IR-4 | Incident Handling | Examine, Interview | Satisfied |
| IR-5 | Incident Monitoring | Examine | Satisfied |
| IR-6 | Incident Reporting | Interview | Satisfied |
| IR-8 | Incident Response Plan | Examine | **Other Than Satisfied** (PT-05) |
| RA-2 | Security Categorization | Examine | Satisfied |
| RA-3 | Risk Assessment | Examine | Satisfied |
| RA-5 | Vulnerability Monitoring and Scanning | Examine, Interview, Test | **Other Than Satisfied** (PT-06, PT-07) |
| RA-7 | Risk Response | Examine, Interview | Satisfied |

**Summary:** 28 controls assessed. 23 Satisfied (including 2 inherited, verified). 5 Other Than Satisfied, producing 7 findings. 1 additional control was not applicable.

---

## A-4 – Security Assessment Report: Findings

Risk levels combine likelihood and impact for this moderate-impact, public-facing system.

### PT-01 – Staff Account Reviews Not Performed Every 90 Days

- **Control:** AC-2(j)
- **Method:** Examine, Interview
- **Criteria:** The SSP requires staff accounts to be reviewed every 90 days.
- **Finding:** Service desk records show only one review in the past 12 months (2026-06-03). The System Owner confirmed reviews were missed during a staffing change.
- **Evidence:** Service desk account review tickets, January 2026 – January 2027.
- **Risk level:** Moderate
- **Recommendation:** Schedule recurring quarterly reviews with automatic service desk reminders and a named backup reviewer.

### PT-02 – Inactive Staff Accounts Not Disabled

- **Control:** AC-2(3)
- **Method:** Test
- **Criteria:** Staff accounts must be disabled after 90 days of inactivity.
- **Finding:** A query of the user database found 3 staff accounts inactive for more than 90 days that were still enabled, including 1 System Administrator account. The automated disable job only checks accounts created after a 2026 code change; older accounts were excluded.
- **Evidence:** Database query output, 2027-01-18; job configuration file.
- **Risk level:** Moderate
- **Recommendation:** Fix the disable job to include all accounts, disable the 3 accounts, and verify the job weekly.

### PT-03 – Weekly Audit Reviews Not Consistently Documented

- **Control:** AU-6
- **Method:** Examine, Interview
- **Criteria:** The ISSO must review audit records weekly and document each review.
- **Finding:** The ISSO review log has no entries for 8 of the last 26 weeks. The FPLA SOC's automated alerting was operating throughout, so detection of high-priority events was not affected.
- **Evidence:** ISSO review log, July 2026 – January 2027.
- **Risk level:** Low
- **Recommendation:** Assign a backup reviewer and add a weekly reminder; record "no findings" weeks explicitly.

### PT-04 – Unnecessary Port Open on Application Server

- **Control:** CM-7
- **Method:** Test
- **Criteria:** Only the ports and services PermitTrack needs may be enabled.
- **Finding:** An internal port scan found TCP port 8080 open on the application server, exposing an administrative interface left enabled after testing. The port is not reachable from the internet but is reachable from the internal FPLA network.
- **Evidence:** Port scan results, 2027-01-19.
- **Risk level:** Moderate
- **Recommendation:** Disable the interface and close port 8080; add a port check to the deployment pipeline.

### PT-05 – Incident Response Annex Not Reviewed Annually

- **Control:** IR-8
- **Method:** Examine
- **Criteria:** The PermitTrack incident response annex must be reviewed every year.
- **Finding:** The annex was last reviewed 14 months ago. Two contacts listed have left FPLA.
- **Evidence:** IR annex revision history.
- **Risk level:** Low
- **Recommendation:** Review and update the annex and add the review date to the ISSO's annual calendar.

### PT-06 – High-Severity Vulnerability Past Remediation Deadline

- **Control:** RA-5
- **Method:** Examine, Test
- **Criteria:** High-severity vulnerabilities must be fixed within 30 days.
- **Finding:** A High-severity vulnerability in the web server package has been open for 47 days. The vulnerable component is on the public-facing web server.
- **Evidence:** FPLA vulnerability scan report, 2027-01-05; confirmed by assessor rescan, 2027-01-19.
- **Risk level:** High
- **Recommendation:** Patch the web server package immediately and confirm with a rescan.

### PT-07 – Web Application Scanning Not Implemented

- **Control:** RA-5 (supplemental)
- **Method:** Examine, Interview
- **Criteria:** Step 3 added dynamic web application scanning (DAST) as a supplemental control.
- **Finding:** DAST has not been implemented. The SSP correctly records it as planned with a target date of 2027-03-31.
- **Evidence:** SSP RA-5 statement; interview with ISSO.
- **Risk level:** Moderate
- **Recommendation:** Implement quarterly DAST by the target date.

---

## A-5 – Initial Remediation Actions

Some findings were fixed during the assessment period and reassessed by the assessor.

| Finding | Action Taken | Reassessment | Status |
|---------|-------------|--------------|--------|
| PT-02 | Disable job fixed; 3 inactive accounts disabled | Assessor re-ran query 2027-01-21: no inactive enabled accounts | **Closed** |
| PT-04 | Admin interface disabled; port 8080 closed | Assessor rescan 2027-01-21: port closed | **Closed** |
| PT-06 | Web server package patched | Assessor rescan 2027-01-22: vulnerability no longer present | **Closed** |

### Open Findings

| Finding | Control | Risk Level |
|---------|---------|-----------|
| PT-01 | AC-2(j) | Moderate |
| PT-03 | AU-6 | Low |
| PT-05 | IR-8 | Low |
| PT-07 | RA-5 | Moderate |

Open findings move to the Plan of Action and Milestones (POA&M) in Step 6.

---

## A-6 – Plan of Action and Milestones

The POA&M is developed from the open findings above and included in the authorization package in [Step 6 – Authorize](../06-authorize/README.md).

---

## Next Step

Step 6 – Authorize: assemble the authorization package (SSP, SAR, POA&M), analyze remaining risk, and prepare the ATO recommendation for the Authorizing Official.
