# Step 3 – Select: PermitTrack

- **Framework:** NIST SP 800-37 Rev. 2 – Select Step; NIST SP 800-53 Rev. 5; NIST SP 800-53B
- **System:** PermitTrack – Online Permit Application Portal
- **Agency:** Federal Public Lands Agency (FPLA) – fictional
- **Security categorization:** Moderate (see [Step 2](../02-categorize/README.md))
- **Document status:** Draft v1.0

> This is a training project. The agency, system, people and data are fictional.

---

## Purpose

The Select step chooses the security controls PermitTrack needs, tailors them to the system, and records who is responsible for each one.

**Scope of this training document:** the full moderate baseline contains roughly 290 controls and enhancements. This document covers six control families in depth:

| Family | Name | What It Covers |
|--------|------|----------------|
| AC | Access Control | Who can access what, and how access is granted, limited and removed |
| AU | Audit and Accountability | What events are logged, how logs are protected, reviewed and retained |
| CM | Configuration Management | Secure baselines, change control, and system inventory |
| IA | Identification and Authentication | How users and devices prove who they are |
| IR | Incident Response | How incidents are detected, handled and reported |
| RA | Risk Assessment | Categorization, risk assessments and vulnerability scanning |

---

## S-1 – Control Selection

PermitTrack is categorized as **Moderate**, so the **NIST SP 800-53B moderate baseline** is selected as the starting point.

---

## S-2 – Control Tailoring

Tailoring actions used for PermitTrack, as defined in NIST SP 800-53B:

1. **Identifying common controls:** controls FPLA provides agency-wide
2. **Applying scoping considerations:** removing controls that do not apply, with justification
3. **Assigning parameter values:** filling in organization-defined values
4. **Supplementing:** adding controls or enhancements beyond the baseline where risk requires it

### Policy and Procedure Controls (-1 Controls)

Every family begins with a "-1" control (AC-1, AU-1, CM-1, IA-1, IR-1, RA-1) requiring a documented policy and procedures. These are **common controls** provided by FPLA's agency-wide security policies. PermitTrack inherits them.

---

### AC – Access Control

| Control | Name | Enhancements (Moderate) | Allocation |
|---------|------|-------------------------|------------|
| AC-2 | Account Management | (1), (2), (3), (4), (5), (13) | System-specific |
| AC-3 | Access Enforcement | — | System-specific |
| AC-6 | Least Privilege | (1), (2), (5), (7), (9), (10) | System-specific |
| AC-7 | Unsuccessful Logon Attempts | — | System-specific |
| AC-17 | Remote Access | (1), (2), (3), (4) | Hybrid (FPLA VPN + PermitTrack admin access) |

**Parameter assignments:**
- **AC-2:** staff accounts reviewed **every 90 days**; inactive accounts disabled after **90 days**; public applicant accounts disabled after **2 years** of inactivity
- **AC-7:** account locked after **5 consecutive failed attempts within 15 minutes**; lock lasts **30 minutes** or until released by an administrator

**Scoping decision:**
- **AC-18 (Wireless Access):** *Not applicable.* PermitTrack is cloud-hosted and has no wireless components within its boundary. Wireless at the physical data center is the IaaS provider's responsibility (inherited).

---

### AU – Audit and Accountability

| Control | Name | Enhancements (Moderate) | Allocation |
|---------|------|-------------------------|------------|
| AU-2 | Event Logging | — | System-specific |
| AU-3 | Content of Audit Records | (1) | System-specific |
| AU-6 | Audit Record Review, Analysis, and Reporting | (1), (3) | Hybrid (PermitTrack + FPLA SIEM) |
| AU-9 | Protection of Audit Information | (4) | Hybrid |
| AU-11 | Audit Record Retention | — | Hybrid |

**Parameter assignments:**
- **AU-2:** logged events include successful and failed logins, account changes, privilege use, access to applicant PII, permit decision changes, and configuration changes
- **AU-6:** audit records reviewed **weekly**, and immediately on SIEM alerts
- **AU-11:** audit records retained for **12 months in active storage and 18 months in cold storage**, in line with OMB M-21-31

---

### CM – Configuration Management

| Control | Name | Enhancements (Moderate) | Allocation |
|---------|------|-------------------------|------------|
| CM-2 | Baseline Configuration | (2), (3), (7) | System-specific |
| CM-3 | Configuration Change Control | (2), (4) | System-specific |
| CM-6 | Configuration Settings | — | Hybrid (FPLA hardening standards + system settings) |
| CM-7 | Least Functionality | (1), (2), (5) | System-specific |
| CM-8 | System Component Inventory | (1), (3) | Hybrid (IaaS provider for physical hardware) |

**Parameter assignments:**
- **CM-2:** baseline configuration reviewed **annually** and after any major change
- **CM-6:** configuration settings follow **CIS Benchmarks** for the operating system, web server and database
- **CM-8:** inventory updated **as part of every change** and reviewed **quarterly**

---

### IA – Identification and Authentication

| Control | Name | Enhancements (Moderate) | Allocation |
|---------|------|-------------------------|------------|
| IA-2 | Identification and Authentication (Organizational Users) | (1), (2), (8), (12) | Inherited (FPLA identity provider) |
| IA-5 | Authenticator Management | (1), (2), (6) | Hybrid |
| IA-8 | Identification and Authentication (Non-Organizational Users) | (1), (2), (4) | System-specific |
| IA-11 | Re-authentication | — | System-specific |

**Parameter assignments:**
- **IA-2:** FPLA staff authenticate through the FPLA identity provider using **PIV card or phishing-resistant MFA**
- **IA-5:** public applicant passwords follow **NIST SP 800-63B** (minimum 12 characters, checked against known-breached passwords, no forced periodic changes)
- **IA-8:** public applicants authenticate with **email-verified accounts plus MFA** (authenticator app or SMS)
- **IA-11:** re-authentication required after **30 minutes of inactivity** and before changing account details

**Note on IA-8:** public applicants are "non-organizational users." Because PermitTrack serves the public, IA-8 is one of the most important controls for this system.

---

### IR – Incident Response

| Control | Name | Enhancements (Moderate) | Allocation |
|---------|------|-------------------------|------------|
| IR-2 | Incident Response Training | — | Common (FPLA) |
| IR-4 | Incident Handling | (1) | Hybrid (FPLA SOC + PermitTrack team) |
| IR-5 | Incident Monitoring | — | Hybrid |
| IR-6 | Incident Reporting | (1), (3) | Hybrid |
| IR-8 | Incident Response Plan | — | Hybrid (FPLA plan + PermitTrack annex) |

**Parameter assignments:**
- **IR-6:** suspected incidents reported to the FPLA SOC **within 1 hour** of discovery; FPLA reports to CISA per federal requirements
- **IR-8:** PermitTrack incident response annex reviewed **annually** and after any major incident

---

### RA – Risk Assessment

| Control | Name | Enhancements (Moderate) | Allocation |
|---------|------|-------------------------|------------|
| RA-2 | Security Categorization | — | System-specific (completed in Step 2) |
| RA-3 | Risk Assessment | (1) | System-specific |
| RA-5 | Vulnerability Monitoring and Scanning | (2), (5), (11) | Hybrid (FPLA scanning service + PermitTrack remediation) |
| RA-7 | Risk Response | — | System-specific |

**Parameter assignments:**
- **RA-3:** risk assessment updated **annually** and after significant changes
- **RA-5:** authenticated vulnerability scans **monthly** and after significant changes; remediation timelines: **Critical – 15 days, High – 30 days, Moderate – 90 days, Low – 180 days**

**Supplemental control:**
- **RA-5 web application scanning (supplemented):** because PermitTrack is public-facing with input forms, **dynamic web application scanning (DAST)** is added **quarterly**, beyond the baseline infrastructure scanning.

---

## S-3 – Control Allocation Summary

| Allocation Type | Meaning | PermitTrack Examples |
|-----------------|---------|----------------------|
| Common | Provided by FPLA for all systems | All -1 policy controls, IR-2 |
| Inherited | Provided by an external system and accepted as-is | IA-2 (FPLA identity provider), physical security (IaaS) |
| Hybrid | Shared between FPLA or a provider and PermitTrack | AU-6, CM-8, IR-4, RA-5 |
| System-specific | Implemented entirely by PermitTrack | AC-2, AC-3, AC-7, IA-8, CM-2 |

---

## S-4 – Documentation of Planned Implementations

Planned implementations for each selected control are documented in the System Security Plan in [Step 4 – Implement](../04-implement/README.md).

## S-5 – Continuous Monitoring Strategy

The system-level continuous monitoring strategy is documented in Step 7 – Monitor.

## S-6 – Plan Review and Approval

| Role | Action | Status |
|------|--------|--------|
| ISSO | Prepared control selection and tailoring | Complete |
| System Owner | Reviewed | Complete |
| ISSM | Reviewed against FPLA tailoring guidance | Complete |
| Authorizing Official | Approved control selection | Approved |

---

## Next Step

Step 4 – Implement: write System Security Plan (SSP) implementation statements for the selected controls.
