# Step 2 – Categorize: PermitTrack

- **Framework:** NIST SP 800-37 Rev. 2 – Categorize Step; FIPS 199; NIST SP 800-60 Vol. 1 and 2
- **System:** PermitTrack – Online Permit Application Portal
- **Agency:** Federal Public Lands Agency (FPLA) – fictional
- **Document status:** Draft v1.0

> This is a training project. The agency, system, people and data are fictional.

---

## Purpose

The Categorize step determines how much harm would result if PermitTrack's information were disclosed, altered or made unavailable. The result, the security categorization, decides which NIST SP 800-53 control baseline is selected in Step 3.

---

## C-1 – System Description

PermitTrack is a public-facing web application that lets members of the public apply and pay for special-use permits on FPLA-managed lands. FPLA staff review and decide on applications. The system is hosted on FedRAMP-authorized cloud infrastructure and connects to a third-party payment processor, the FPLA identity provider and the FPLA SIEM.

Full details of stakeholders, assets, boundary and information types are in [Step 1 – Prepare](../01-prepare/README.md).

---

## C-2 – Security Categorization

### FIPS 199 Impact Definitions

| Level | Potential Impact |
|-------|------------------|
| Low | Limited adverse effect on organizational operations, assets or individuals |
| Moderate | Serious adverse effect on organizational operations, assets or individuals |
| High | Severe or catastrophic adverse effect on organizational operations, assets or individuals |

### Information Type Ratings

Each information type identified in Step 1 (task P-12) is rated for confidentiality (C), integrity (I) and availability (A). Ratings start from the provisional levels in NIST SP 800-60 Vol. 2 and are adjusted for PermitTrack's specific use. Adjustments are explained below.

| Information Type | C | I | A |
|------------------|---|---|---|
| Applicant PII | Moderate | Moderate | Low |
| Permit application data | Low | Moderate | Low |
| Payment transaction records | Low | Moderate | Low |
| Permit decisions | Low | Moderate | Low |
| System audit logs | Moderate | Moderate | Low |

### Rationale

**Applicant PII**
- **Confidentiality – Moderate:** disclosure of names, addresses and contact details of members of the public could lead to identity theft, harassment or loss of public trust in FPLA. This is a serious, not catastrophic, harm. The data is covered by the Privacy Act.
- **Integrity – Moderate:** altered contact or identity data could send permits or notices to the wrong person.
- **Availability – Low:** applicants can still apply through the paper fallback process.

**Permit application data**
- **Confidentiality – Low:** event details and locations are largely made public once a permit is issued.
- **Integrity – Moderate:** altered dates, locations or group sizes could lead to unsafe or conflicting use of public lands.
- **Availability – Low:** paper fallback exists.

**Payment transaction records**
- **Confidentiality – Low:** PermitTrack stores only payment confirmations and amounts. Card numbers stay with the payment processor and are outside the boundary.
- **Integrity – Moderate:** altered payment records could cause financial loss or wrongly mark permits as unpaid.
- **Availability – Low:** records can be reconciled with the payment processor.

**Permit decisions**
- **Confidentiality – Low:** decisions are communicated to applicants and are not sensitive.
- **Integrity – Moderate:** an altered approval or denial could grant unauthorized use of federal land or wrongly deny a lawful applicant.
- **Availability – Low:** decisions can be reissued manually.

**System audit logs**
- **Confidentiality – Moderate:** logs reveal user activity, system details and security events that could help an attacker.
- **Integrity – Moderate:** tampered logs would hide malicious activity and undermine investigations.
- **Availability – Low:** logs are also forwarded to the FPLA SIEM, so a local loss is recoverable.

### High-Water Mark

The system categorization takes the highest rating in each column:

| Security Objective | Highest Rating |
|--------------------|----------------|
| Confidentiality | Moderate |
| Integrity | Moderate |
| Availability | Low |

### Security Categorization Statement

SC PermitTrack = {(confidentiality, MODERATE), (integrity, MODERATE), (availability, LOW)}

**Overall system impact level: MODERATE**

Under FIPS 200, a system's overall impact level is the highest value across the three objectives. PermitTrack is therefore a **moderate-impact system**, and the NIST SP 800-53B **moderate baseline** applies in Step 3.

---

## C-3 – Review and Approval

| Role | Action | Status |
|------|--------|--------|
| ISSO | Prepared categorization | Complete |
| System Owner | Reviewed categorization | Complete |
| Privacy Officer | Reviewed PII ratings | Complete |
| Authorizing Official | Approved categorization | Approved |

The categorization is recorded in the FPLA system inventory (System ID FPLA-PT-001) and will be reviewed if the system's information types, users or interconnections change.

---

## Next Step

Step 3 – Select: apply the NIST SP 800-53B moderate baseline, focus on six control families (AC, AU, CM, IA, IR, RA), and tailor selected controls with documented justification.
