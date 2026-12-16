# Step 4 – Implement: PermitTrack System Security Plan (Part 1)

- **Framework:** NIST SP 800-37 Rev. 2 – Implement Step; NIST SP 800-53 Rev. 5
- **System:** PermitTrack – Online Permit Application Portal
- **Agency:** Federal Public Lands Agency (FPLA) – fictional
- **Security categorization:** Moderate
- **Document status:** Draft v1.0

> This is a training project. The agency, system, people and data are fictional.

---

## Purpose

This System Security Plan (SSP) describes how each control selected in [Step 3](../03-select/README.md) is implemented for PermitTrack. It is the primary document the Security Control Assessor uses in Step 5.

---

## System Overview

| Component | Technology (fictional build) |
|-----------|------------------------------|
| Hosting | FedRAMP-authorized cloud IaaS |
| Web server | NGINX on Ubuntu Linux 24.04 LTS |
| Application | Python web application (Django) |
| Database | PostgreSQL 16 |
| File storage | Encrypted cloud object storage |
| Deployment | Git repository with CI/CD pipeline and infrastructure-as-code templates |
| Staff authentication | FPLA identity provider (SSO with PIV / phishing-resistant MFA) |
| Public authentication | PermitTrack applicant accounts with MFA |
| Logging | Application and OS logs forwarded to the FPLA SIEM |

### Application Roles

| Role | Users | Access |
|------|-------|--------|
| Applicant | Members of the public | Create and view their own applications only |
| Reviewer | FPLA permit staff | View and evaluate assigned applications |
| Permit Manager | FPLA supervisors | Approve or deny applications; assign reviewers |
| System Administrator | FPLA IT staff | Manage accounts, configuration and infrastructure; no access to approve permits |

---

## Implementation Status Key

| Status | Meaning |
|--------|---------|
| Implemented | Control is fully in place |
| Partially implemented | Some parts are in place; gaps are tracked |
| Planned | Not yet in place; target date set |
| Inherited | Provided by another system or provider |
| Not applicable | Scoped out in Step 3 with justification |

---

## AC – Access Control

### AC-2 – Account Management

- **Status:** Implemented
- **Origination:** System-specific
- **Responsible role:** System Administrator; System Owner (approvals)

| Part | Implementation |
|------|----------------|
| a. Account types | PermitTrack defines four account types: Applicant, Reviewer, Permit Manager and System Administrator. Shared and group accounts are prohibited. |
| b. Account managers | The Permits Division Chief is the account manager for staff accounts. Applicant accounts are self-registered. |
| c. Conditions for membership | Staff roles require employment in the Permits Division or FPLA IT and completion of FPLA security awareness training. |
| d. Authorized users and access | Each staff account is tied to a named FPLA employee and one role. |
| e. Approvals | Staff account requests are submitted through the FPLA service desk and approved by the Permits Division Chief before creation. |
| f. Create, modify, disable, remove | System Administrators create, modify, disable and remove staff accounts only after approved service desk tickets. |
| g. Monitoring | Account activity is logged and forwarded to the FPLA SIEM. |
| h. Notification | HR notifies the System Administrator within 1 business day of a staff departure or transfer. |
| i. Authorization | Access is granted based on job role and least privilege. |
| j. Review | The System Owner reviews all staff accounts every 90 days and documents the review in the service desk system. |
| k. Credential changes | Shared credentials are not used; individual credentials are reset on role change. |
| l. Alignment with personnel processes | Account changes are tied to HR onboarding and offboarding workflows. |

**Enhancements:**
- **AC-2(1) Automated management:** staff accounts are provisioned through the FPLA identity provider.
- **AC-2(2) Temporary accounts:** temporary staff accounts are set to expire automatically after 30 days.
- **AC-2(3) Disable accounts:** an automated daily job disables staff accounts inactive for 90 days and applicant accounts inactive for 2 years.
- **AC-2(4) Automated audit actions:** account creation, modification, disabling and removal are logged automatically.
- **AC-2(5) Inactivity logout:** users are logged out after 30 minutes of inactivity.
- **AC-2(13) High-risk individuals:** accounts are disabled within 1 hour of notification that a user poses significant risk.

### AC-3 – Access Enforcement

- **Status:** Implemented
- **Origination:** System-specific
- **Responsible role:** Application development team

PermitTrack enforces role-based access control (RBAC) in the application layer. Every request is checked against the user's assigned role before data is returned. Applicants can access only applications linked to their own account. Reviewers can access only applications assigned to them. Database access is restricted to the application service account; no user connects to the database directly.

### AC-6 – Least Privilege

- **Status:** Implemented
- **Origination:** System-specific
- **Responsible role:** System Owner; System Administrator

Each role has the minimum access needed for its duties. System Administrators manage infrastructure and accounts but cannot approve or deny permits, which keeps administrative and business functions separate. Administrators use separate non-privileged accounts for everyday work (AC-6(2)). Privileged functions are restricted to the System Administrator role (AC-6(1), AC-6(10)), privileged accounts are reviewed every 90 days (AC-6(7)), and use of privileged functions is logged (AC-6(9)).

### AC-7 – Unsuccessful Logon Attempts

- **Status:** Implemented
- **Origination:** System-specific
- **Responsible role:** Application development team

After 5 consecutive failed logon attempts within 15 minutes, PermitTrack locks the account for 30 minutes or until an administrator releases it. This applies to applicant accounts. Staff lockout is enforced by the FPLA identity provider using the same values. Lockout events are logged and forwarded to the SIEM.

### AC-17 – Remote Access

- **Status:** Implemented
- **Origination:** Hybrid (FPLA VPN provides remote connectivity; PermitTrack restricts administrative access)
- **Responsible role:** FPLA Network Operations; System Administrator

PermitTrack is a cloud-hosted web application, so all access is remote. Public and staff access to the application uses HTTPS with TLS 1.2 or higher. Administrative access to servers is allowed only through the FPLA VPN to a hardened bastion host (AC-17(3)), using encrypted SSH sessions (AC-17(2)). Remote sessions are logged (AC-17(1)). Privileged commands through remote access are restricted to approved System Administrators (AC-17(4)).

### AC-18 – Wireless Access

- **Status:** Not applicable
- **Justification:** scoped out in Step 3. PermitTrack has no wireless components within its boundary.

---

## AU – Audit and Accountability

### AU-2 – Event Logging

- **Status:** Implemented
- **Origination:** System-specific
- **Responsible role:** Application development team; System Administrator

PermitTrack logs the following events: successful and failed logons, account creation and changes, use of privileged functions, access to applicant PII records, creation or change of permit decisions, and configuration changes. The event list is reviewed annually by the ISSO with the FPLA SOC.

### AU-3 – Content of Audit Records

- **Status:** Implemented
- **Origination:** System-specific
- **Responsible role:** Application development team

Each audit record contains the event type, date and time (UTC), source IP address, user ID, affected record or component, and outcome (success or failure). AU-3(1) additional content: records of permit decision changes also capture the previous and new values.

### AU-6 – Audit Record Review, Analysis, and Reporting

- **Status:** Implemented
- **Origination:** Hybrid (FPLA SIEM and SOC; PermitTrack ISSO review)
- **Responsible role:** ISSO; FPLA SOC

Audit records are forwarded in near real time to the FPLA SIEM, where the FPLA SOC monitors automated alerts 24/7 (AU-6(1)). The ISSO reviews PermitTrack-specific reports weekly, focusing on privileged activity, lockouts, and access to PII, and records each review in the ISSO review log. Findings are reported to the System Owner. Audit data is correlated with other FPLA systems in the SIEM (AU-6(3)).

### AU-9 – Protection of Audit Information

- **Status:** Implemented
- **Origination:** Hybrid
- **Responsible role:** System Administrator; FPLA SOC

Local logs are writable only by the logging service and readable only by System Administrators. Logs are forwarded to the FPLA SIEM, which is a separate system that PermitTrack administrators cannot modify (AU-9(4)). Only FPLA SOC personnel have administrative access to the SIEM.

### AU-11 – Audit Record Retention

- **Status:** Implemented
- **Origination:** Hybrid
- **Responsible role:** FPLA SOC

Audit records are retained in the FPLA SIEM for 12 months in active storage and a further 18 months in cold storage, in line with OMB M-21-31. Local logs on PermitTrack servers are kept for 30 days.

---

## CM – Configuration Management

### CM-2 – Baseline Configuration

- **Status:** Implemented
- **Origination:** System-specific
- **Responsible role:** System Administrator

The PermitTrack baseline configuration is defined in infrastructure-as-code templates and server configuration files stored in the FPLA Git repository. The baseline is reviewed annually and after any major change (CM-2(2) automated support through the code repository). Previous baseline versions are retained for rollback (CM-2(3)). Laptops used by administrators traveling to high-risk locations receive a separate hardened configuration (CM-2(7)).

### CM-3 – Configuration Change Control

- **Status:** Implemented
- **Origination:** System-specific
- **Responsible role:** System Owner; FPLA Change Control Board (CCB)

All changes are submitted as change requests, reviewed by the FPLA CCB, and approved before deployment. Changes are deployed only through the CI/CD pipeline. Changes are tested in a separate staging environment before production (CM-3(2)). The ISSO is a member of the CCB and reviews each change for security impact (CM-3(4)).

### CM-6 – Configuration Settings

- **Status:** Implemented
- **Origination:** Hybrid (FPLA hardening standards; PermitTrack applies them)
- **Responsible role:** System Administrator

Servers are configured according to CIS Benchmarks for Ubuntu Linux, NGINX and PostgreSQL. Automated configuration scans run weekly and report deviations to the System Administrator. Approved deviations are documented with justification.

### CM-7 – Least Functionality

- **Status:** Implemented
- **Origination:** System-specific
- **Responsible role:** System Administrator

Only services required for PermitTrack are enabled. Public access is limited to HTTPS (port 443). Unneeded services, ports and packages are removed during build. Port and service usage is reviewed quarterly (CM-7(1)). Software execution is restricted through hardened builds (CM-7(2)), and only authorized software is permitted on servers (CM-7(5)).

### CM-8 – System Component Inventory

- **Status:** Implemented
- **Origination:** Hybrid (IaaS provider inventories physical hardware; PermitTrack inventories its virtual components)
- **Responsible role:** System Administrator

The PermitTrack component inventory is generated automatically from the cloud provider's asset inventory and the infrastructure-as-code templates. It lists each server, database, storage resource, software version and owner. The inventory is updated with every change and reviewed quarterly. CM-8(1): the inventory is updated as part of each installation, removal or update. CM-8(3): automated discovery runs weekly to detect unauthorized components.

---

## IA – Identification and Authentication

### IA-2 – Identification and Authentication (Organizational Users)

- **Status:** Inherited
- **Origination:** Inherited from the FPLA identity provider
- **Responsible role:** FPLA Identity and Access Management team

FPLA staff authenticate to PermitTrack through single sign-on with the FPLA identity provider. Staff must use multi-factor authentication for both privileged accounts (IA-2(1)) and non-privileged accounts (IA-2(2)). Authentication is replay-resistant (IA-2(8)). PIV credentials are accepted and electronically verified (IA-2(12)). PermitTrack does not store staff passwords. The FPLA identity provider holds its own ATO, and PermitTrack inherits this control as documented in the FPLA common control catalog.

### IA-5 – Authenticator Management

- **Status:** Implemented
- **Origination:** Hybrid (FPLA identity provider for staff; PermitTrack for applicant accounts)
- **Responsible role:** FPLA IAM team (staff); Application development team (applicants)

Staff authenticators are managed by the FPLA identity provider. For applicant accounts, PermitTrack enforces password rules based on NIST SP 800-63B: a minimum of 12 characters, checks against a list of known-breached passwords, and no forced periodic password changes (IA-5(1)). Passwords are stored only as salted hashes using a modern password-hashing algorithm. Applicant MFA enrollment uses an authenticator app or SMS. Initial authenticators are delivered only to the verified email address on the account (IA-5(6)). Public key-based authentication for administrators is validated against the FPLA certificate authority (IA-5(2)).

### IA-8 – Identification and Authentication (Non-Organizational Users)

- **Status:** Implemented
- **Origination:** System-specific
- **Responsible role:** Application development team

Members of the public are non-organizational users. Each applicant must create an individual account with a verified email address and enroll in MFA before submitting an application. Anonymous access is limited to public informational pages; no applicant data can be viewed or submitted without authentication. PIV credentials from other federal agencies are accepted for federal applicants (IA-8(1)). Only approved external authenticators are accepted (IA-8(2)), and PermitTrack follows defined identity profiles for applicant accounts (IA-8(4)).

### IA-11 – Re-authentication

- **Status:** Implemented
- **Origination:** System-specific
- **Responsible role:** Application development team

Users must re-authenticate after 30 minutes of inactivity and before changing account email, password, MFA settings, or contact information.

---

## IR – Incident Response

### IR-2 – Incident Response Training

- **Status:** Inherited
- **Origination:** Common control provided by FPLA
- **Responsible role:** FPLA Security Program Office

FPLA provides incident response training to all personnel with incident response roles within 30 days of assignment and annually thereafter. PermitTrack System Administrators and the ISSO complete this training as a condition of their roles.

### IR-4 – Incident Handling

- **Status:** Implemented
- **Origination:** Hybrid (FPLA SOC leads incident handling; PermitTrack team supports)
- **Responsible role:** FPLA SOC; ISSO; System Administrator

Incidents follow the FPLA incident handling process: preparation, detection and analysis, containment, eradication, and recovery, followed by lessons learned. The FPLA SOC leads handling. The PermitTrack ISSO and System Administrators support containment actions such as disabling accounts, isolating servers, and restoring from known-good backups. Automated SIEM alerts and ticket creation support the handling process (IR-4(1)).

### IR-5 – Incident Monitoring

- **Status:** Implemented
- **Origination:** Hybrid
- **Responsible role:** FPLA SOC; ISSO

All PermitTrack incidents are tracked in the FPLA incident tracking system with a unique incident number, timeline, actions taken, and resolution. The ISSO reviews open PermitTrack incidents weekly.

### IR-6 – Incident Reporting

- **Status:** Implemented
- **Origination:** Hybrid
- **Responsible role:** All PermitTrack personnel; ISSO; FPLA SOC

All personnel must report suspected incidents to the FPLA SOC within 1 hour of discovery through the SOC hotline or ticket portal. The FPLA SOC reports qualifying incidents to CISA as required for federal agencies. Automated SIEM alerts provide additional reporting (IR-6(1)). Incidents involving the payment processor are also reported to the provider under the interconnection agreement (IR-6(3)).

### IR-8 – Incident Response Plan

- **Status:** Implemented
- **Origination:** Hybrid (FPLA Incident Response Plan with a PermitTrack-specific annex)
- **Responsible role:** ISSO; System Owner

PermitTrack follows the FPLA Incident Response Plan. A PermitTrack annex adds system-specific contacts, the recovery procedures, the paper-application fallback process, and PII breach procedures that coordinate with the FPLA Privacy Officer. The annex is reviewed annually and after any major incident.

---

## RA – Risk Assessment

### RA-2 – Security Categorization

- **Status:** Implemented
- **Origination:** System-specific
- **Responsible role:** ISSO; System Owner; Authorizing Official

PermitTrack was categorized as Moderate using FIPS 199 and NIST SP 800-60, and the categorization was approved by the Authorizing Official. See [Step 2 – Categorize](../02-categorize/README.md).

### RA-3 – Risk Assessment

- **Status:** Implemented
- **Origination:** System-specific
- **Responsible role:** ISSO

An initial risk assessment was completed during the Prepare step (P-14) and updated after control selection. The risk assessment is updated annually and after significant changes, such as new interconnections or major releases. Supply chain risks from the IaaS provider and payment processor are included (RA-3(1)). Results are shared with the System Owner and the Authorizing Official.

### RA-5 – Vulnerability Monitoring and Scanning

- **Status:** Partially implemented
- **Origination:** Hybrid (FPLA scanning service; PermitTrack remediation)
- **Responsible role:** FPLA Vulnerability Management team; System Administrator; ISSO

**Implemented:** the FPLA scanning service runs authenticated vulnerability scans of all PermitTrack servers and databases monthly and after significant changes. Scanner vulnerability definitions are updated before each scan (RA-5(2)). Scans use privileged credentials for full visibility (RA-5(5)). Findings are remediated within these timelines: Critical – 15 days, High – 30 days, Moderate – 90 days, Low – 180 days. A public vulnerability disclosure channel is published on the FPLA website (RA-5(11)).

**Planned:** quarterly dynamic web application scanning (DAST), added as a supplemental control in Step 3, is not yet in place. Target implementation date: 2027-03-31. This gap is tracked for the POA&M.

### RA-7 – Risk Response

- **Status:** Implemented
- **Origination:** System-specific
- **Responsible role:** ISSO; System Owner

Findings from assessments, scans, audits and incidents are reviewed by the ISSO and System Owner. Each finding is remediated, mitigated, transferred, or accepted. Accepted risks require written approval from the Authorizing Official. Findings that are not fixed immediately are tracked in the POA&M.

---

## I-2 – Updating Implementation Information

This SSP reflects the controls as implemented at the time of writing. Any changes made during implementation or after assessment are updated here, so the SSP always matches the system as it actually exists.

## SSP Approval

| Role | Action | Status |
|------|--------|--------|
| ISSO | Prepared SSP | Complete |
| System Owner | Reviewed and accepted SSP | Complete |
| ISSM | Reviewed SSP | Complete |

---

## Next Step

Step 5 – Assess: the Security Control Assessor tests each control using NIST SP 800-53A methods (examine, interview, test) and documents results in a Security Assessment Report.
