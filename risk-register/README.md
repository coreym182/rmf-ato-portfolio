# Risk Register: PermitTrack

> Sample work. The agency, system and data are fictional.

**Purpose:** Track the main security risks to PermitTrack, who owns each one and what is being done about it.

**Method:** Likelihood and impact are rated Low, Moderate or High, based on NIST SP 800-30. Controls are mapped to NIST SP 800-53 and ISO/IEC 27001:2022 Annex A.

## Risks

| ID | Risk | Likelihood | Impact | Rating | Existing Controls | Treatment | Owner |
|---|---|---|---|---|---|---|---|
| R-01 | Someone gains unauthorized access to applicants' personal information | Moderate | Moderate | **Moderate** | MFA, role-based access | **Mitigate:** complete staff account reviews every 90 days | System Owner |
| R-02 | An attacker exploits a flaw in the public web application | Moderate | Moderate | **Moderate** | Monthly vulnerability scans, patching | **Mitigate:** start web application scanning by 2027-03-31 | System Owner |
| R-03 | A staff member misuses access to applicant records | Low | Moderate | **Low** | Role-based access, audit logs | **Mitigate:** document weekly log reviews | System Owner |
| R-04 | An outage makes the portal unavailable | Moderate | Low | **Low** | Backups, paper application process | **Accept:** the paper process keeps permits moving | Authorizing Official |
| R-05 | The payment processor is compromised | Low | Moderate | **Low** | PermitTrack never stores card numbers | **Transfer:** the processor handles card data under contract; review its security yearly | System Owner |

## Control Mapping

| Risk | NIST SP 800-53 | ISO 27001 Annex A |
|---|---|---|
| R-01 | AC-2, IA-2 | A.5.18 Access rights, A.8.5 Secure authentication |
| R-02 | RA-5 | A.8.8 Technical vulnerabilities, A.8.29 Security testing |
| R-03 | AU-6 | A.8.15 Logging, A.8.16 Monitoring activities |
| R-04 | CP-9, CP-10 | A.8.13 Information backup, A.5.30 ICT readiness |
| R-05 | SA-9 | A.5.19 Supplier relationships, A.5.22 Supplier monitoring |

## Top Priorities

R-01 and R-02 come first because they are rated highest and involve the public's personal information.

## Review

The register is reviewed every year and after any major system change.
