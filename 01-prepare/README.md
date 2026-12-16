# Step 1 – Prepare: PermitTrack

- **Framework:** NIST SP 800-37 Rev. 2, Risk Management Framework – Prepare Step
- **System:** PermitTrack – Online Permit Application Portal
- **Agency:** Federal Public Lands Agency (FPLA) – fictional
- **Document status:** Draft v1.0

> This is a training project. The agency, system, people and data are fictional.

---

## Purpose

The Prepare step sets up the context for managing security and privacy risk before the system is categorized. It identifies who is responsible, what the system does, what it is made of, where its boundary is, and what information it handles.

---

## Organization-Level Preparation (P-1 to P-7)

These tasks are performed by FPLA at the agency level. PermitTrack inherits them.

| Task | Description | PermitTrack Status |
|------|-------------|--------------------|
| P-1 | Risk management roles | Defined by FPLA Office of the CIO |
| P-2 | Risk management strategy | FPLA Risk Management Strategy v3.2 – low-to-moderate risk tolerance for public-facing systems |
| P-3 | Organization-wide risk assessment | Completed annually by FPLA |
| P-4 | Tailored control baselines | FPLA uses the NIST SP 800-53B baselines with agency tailoring |
| P-5 | Common control identification | FPLA provides common controls (security awareness training, physical security, incident response program) |
| P-6 | Impact-level prioritization | Not used by FPLA (optional task) |
| P-7 | Continuous monitoring strategy | FPLA ISCM Strategy v2.0 |

---

## System-Level Preparation (P-8 to P-18)

### P-8 – Mission and Business Focus

PermitTrack supports FPLA's mission of managing public use of federal lands. It lets members of the public apply for and pay for special-use permits (commercial filming, group events, guided outfitting) online. FPLA staff use it to review, approve or deny applications.

If PermitTrack is unavailable, applications fall back to a paper and email process. This delays permits but does not stop FPLA's core mission.

### P-9 – System Stakeholders

| Role | Name (fictional) | Responsibility |
|------|------------------|----------------|
| Authorizing Official (AO) | Deputy Director, FPLA | Accepts risk and grants the ATO |
| System Owner | Chief, Permits Division | Owns the system and its budget; responsible for security |
| Information System Security Manager (ISSM) | FPLA Security Program Office | Oversees security across FPLA systems |
| Information System Security Officer (ISSO) | Assigned ISSO | Day-to-day security, documentation, POA&M tracking |
| Privacy Officer | FPLA Senior Agency Official for Privacy | Reviews PII handling and the Privacy Impact Assessment |
| Security Control Assessor (SCA) | Independent assessment team | Assesses controls in Step 5 |
| Users | Public applicants, permit reviewers, system administrators | Use the system |

### P-10 – Asset Identification

| Asset | Description |
|-------|-------------|
| Web front end | Public-facing web application (HTTPS) |
| Application server | Processes applications and workflow logic |
| Database server | Stores applicant records and permit data |
| File storage | Uploaded documents (maps, insurance certificates) |
| Admin workstations | FPLA-managed laptops used by staff to access the system |
| Hosting environment | FedRAMP-authorized cloud infrastructure (IaaS) |

### P-11 – Authorization Boundary

**Inside the boundary:**
- Web front end, application server, database server, file storage
- Application code, configurations and audit logs

**Outside the boundary (interconnections):**
- Cloud IaaS provider – FedRAMP-authorized; physical and infrastructure controls are inherited
- Third-party payment processor – FedRAMP-authorized; handles card data, so PermitTrack never stores card numbers
- FPLA identity provider – staff single sign-on with PIV/MFA
- FPLA SIEM – receives PermitTrack audit logs

Each external connection requires an Interconnection Security Agreement (ISA) or equivalent service agreement.

### P-12 – Information Types

Information types are listed here and rated for impact in Step 2 (Categorize) using NIST SP 800-60.

| Information Type | Description |
|------------------|-------------|
| Applicant PII | Names, addresses, phone numbers, email addresses |
| Permit application data | Event details, locations, dates, attached documents |
| Payment transaction records | Payment confirmation and amount (no card numbers) |
| Permit decisions | Approvals, denials, conditions, reviewer notes |
| System audit logs | User activity, logins, administrative actions |

### P-13 – Information Life Cycle

1. **Collection:** applicant submits data through the web form
2. **Processing:** reviewers evaluate the application in the workflow
3. **Storage:** records are kept in the database and file storage
4. **Sharing:** payment details go to the payment processor; logs go to the FPLA SIEM
5. **Retention:** records are kept according to the FPLA records schedule (fictional: 7 years)
6. **Disposal:** records are securely deleted at the end of retention

### P-14 – Initial System Risk Assessment

| Risk | Likelihood | Impact | Notes |
|------|-----------|--------|-------|
| Unauthorized access to applicant PII | Moderate | Moderate | Public-facing, internet-accessible |
| Web application attacks (injection, XSS) | Moderate | Moderate | Public input forms |
| Insider misuse by staff | Low | Moderate | Reviewers can see PII |
| Service outage | Moderate | Low | Paper fallback exists |
| Third-party payment processor compromise | Low | Moderate | Card data stays with the processor |

This risk assessment is updated after control selection and assessment.

### P-15 – Security and Privacy Requirements

- Federal Information Security Modernization Act (FISMA)
- Privacy Act of 1974 – applicant PII is a system of records
- OMB Circular A-130
- FPLA security and privacy policies
- A Privacy Impact Assessment (PIA) is required because the system collects PII from the public

### P-16 – Enterprise Architecture Placement

PermitTrack is part of the FPLA Public Services segment of the enterprise architecture. It shares the agency identity provider and SIEM with other FPLA public-facing systems.

### P-17 – Requirements Allocation

| Requirement Source | Allocated To |
|--------------------|-------------|
| Physical and infrastructure security | Cloud IaaS provider (inherited) |
| Card data protection | Payment processor (inherited) |
| Security awareness training, agency IR program | FPLA (common controls) |
| Application security, access control, audit logging | PermitTrack (system-specific) |

### P-18 – System Registration

PermitTrack is registered in the FPLA system inventory as:

- **System ID:** FPLA-PT-001 (fictional)
- **Type:** Major application
- **Hosting:** Cloud (IaaS)
- **Status:** In development, pending ATO

---

## Next Step

Step 2 – Categorize: rate each information type for confidentiality, integrity and availability using FIPS 199 and NIST SP 800-60, then determine the system's overall impact level.
