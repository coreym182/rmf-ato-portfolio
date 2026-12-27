# GRC Analyst Portfolio: PermitTrack

A complete walkthrough of the **NIST Risk Management Framework (RMF)** for a fictional federal system, from preparation through authorization and continuous monitoring. Each step produces the documents an ISSO, RMF analyst, or security control assessor creates in real federal GRC work.

> **Training project:** the agency (Federal Public Lands Agency), system (PermitTrack), people and data are fictional. The frameworks, processes and document structures follow current NIST guidance.

---

## The Scenario

**PermitTrack** is a public-facing web portal that lets members of the public apply and pay for special-use permits on federal lands. FPLA staff review and approve applications.

The system collects personal information from the public, connects to a third-party payment processor, and runs on FedRAMP-authorized cloud infrastructure, which makes it a realistic **moderate-impact** federal system.

---
## Portfolio Projects

| Project | What It Shows | Framework |
|---|---|---|
| [Risk Register](risk-register/README.md) | Identifying, rating and treating risk | NIST SP 800-30 |
| [ISO 27001 Gap Assessment](gap-assessment/README.md) | Checking controls against a standard and recommending fixes | ISO/IEC 27001:2022 |
| [RMF Authorization Package](#rmf-lifecycle) | Taking a system through all seven RMF steps | NIST SP 800-37, 800-53 |

---## RMF Lifecycle

| Step | Document | What It Covers |
|------|----------|----------------|
| 1 | [Prepare](01-prepare/README.md) | Roles, mission, assets, authorization boundary, information types, initial risk assessment |
| 2 | [Categorize](02-categorize/README.md) | FIPS 199 ratings for each information type; high-water mark; overall Moderate categorization |
| 3 | [Select](03-select/README.md) | NIST SP 800-53B moderate baseline; tailoring, parameter values, scoping, and control allocation for six families |
| 4 | [Implement](04-implement/README.md) | System Security Plan (SSP) with implementation statements for each control |
| 5 | [Assess](05-assess/README.md) | Security Assessment Plan and Security Assessment Report (SAR) using NIST SP 800-53A methods |
| 6 | [Authorize](06-authorize/README.md) | POA&M, residual risk analysis, ATO recommendation, and authorization decision |
| 7 | [Monitor](07-monitor/README.md) | Continuous monitoring plan, significant change triggers, metrics, and reporting |

---

## Key Results

- **Categorization:** Moderate – SC = {(C, MODERATE), (I, MODERATE), (A, LOW)}
- **Control families in scope:** Access Control (AC), Audit and Accountability (AU), Configuration Management (CM), Identification and Authentication (IA), Incident Response (IR), Risk Assessment (RA)
- **Controls assessed:** 28 – 23 satisfied, 5 other than satisfied (1 additional control was not applicable)
- **Findings:** 7 total – 3 remediated and verified during assessment (including 1 High), 4 tracked in the POA&M
- **Authorization decision:** ATO with conditions, 3-year authorization

---

## Skills Demonstrated

- Defining an authorization boundary and identifying inherited, common, hybrid and system-specific controls
- Security categorization using FIPS 199 and NIST SP 800-60
- Selecting and tailoring NIST SP 800-53 Rev. 5 controls, including parameter assignments and scoping decisions
- Writing testable SSP implementation statements
- Planning and conducting control assessments using examine, interview and test methods
- Writing evidence-based assessment findings with risk ratings and recommendations
- Building a POA&M with owners, milestones and due dates
- Analyzing residual risk against organizational risk tolerance
- Writing an ATO recommendation for an Authorizing Official
- Designing a continuous monitoring program with defined metrics and reassessment triggers

---

## Frameworks and References

| Reference | Used For |
|-----------|----------|
| NIST SP 800-37 Rev. 2 | Risk Management Framework – all seven steps |
| FIPS 199 | Security categorization |
| FIPS 200 | Minimum security requirements and overall impact level |
| NIST SP 800-60 Vol. 1 and 2 | Information types and provisional impact levels |
| NIST SP 800-53 Rev. 5 | Security and privacy controls |
| NIST SP 800-53B | Control baselines |
| NIST SP 800-53A Rev. 5 | Control assessment procedures |
| NIST SP 800-63B | Authentication and password requirements |
| NIST SP 800-137 | Information Security Continuous Monitoring |
| NIST SP 800-88 | Media sanitization at system disposal |
| OMB M-21-31 | Audit log retention requirements |

---

## Repository Structure

```
rmf-ato-portfolio/
├── README.md
├── 01-prepare/
├── 02-categorize/
├── 03-select/
├── 04-implement/
├── 05-assess/
├── 06-authorize/
└── 07-monitor/
```

---

## About

Built by [coreym182](https://github.com/coreym182) as hands-on training in federal GRC and RMF authorization work.4-implement/README.md) | System Security Plan (SSP) with implementation statements for each control |
