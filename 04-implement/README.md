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

*Part 2 (IA, IR and RA) continues below.*
