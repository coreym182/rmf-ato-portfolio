# ISO 27001 Gap Assessment: PermitTrack

> Sample work. The agency, system, data and dates are fictional.

**Purpose:** Compare PermitTrack's security with selected ISO/IEC 27001:2022 controls, identify gaps and recommend fixes.

**Scope:** Ten Annex A controls. This is a sample review, not a full ISO 27001 audit.

**Ratings:**
- **Met:** the control is in place and evidence supports it
- **Partly met:** the control exists but has a gap
- **Not met:** the control is not in place

## Summary

| Met | Partly Met | Not Met |
|---|---|---|
| 6 | 3 | 1 |

## Results

| ISO 27001 Control | NIST SP 800-53 | Status | Evidence |
|---|---|---|---|
| A.5.9 Inventory of assets | CM-8 | **Met** | Asset list in Step 1 |
| A.5.18 Access rights | AC-2 | **Partly met** | Access is role-based, but 90-day account reviews were missed |
| A.5.19 Supplier relationships | SA-9 | **Met** | Cloud and payment providers are FedRAMP-authorized |
| A.5.24 Incident management planning | IR-8 | **Partly met** | Agency plan is current, but the PermitTrack annex is out of date |
| A.8.5 Secure authentication | IA-2 | **Met** | MFA is required for all users |
| A.8.8 Technical vulnerabilities | RA-5 | **Met** | Monthly scans; High finding patched and confirmed by rescan |
| A.8.9 Configuration management | CM-7 | **Met** | Exposed admin port closed and confirmed by rescan |
| A.8.15 Logging | AU-2 | **Met** | Audit logs are sent to the agency SIEM |
| A.8.16 Monitoring activities | AU-6 | **Partly met** | The SOC monitors alerts 24/7, but weekly log reviews are not documented |
| A.8.29 Security testing | RA-5, SA-11 | **Not met** | No web application scanning is in place |

## Gaps and Recommendations

| Priority | Gap | Related Risk | Recommendation | Due |
|---|---|---|---|---|
| 1 | No web application scanning | R-02 | Set up scanning in staging, then scan production every quarter | 2027-03-31 |
| 2 | Missed account reviews | R-01 | Assign an owner and schedule reviews every 90 days | 2027-03-31 |
| 3 | Undocumented log reviews | R-03 | Record the date, reviewer and result each week | 2027-02-28 |
| 4 | Outdated incident response annex | Not in register | Update contacts and procedures, then review yearly | 2027-02-28 |

## Conclusion

Most of the controls reviewed are in place. The main gap is web application testing, because PermitTrack is open to the public and holds personal information.

## Related Documents

[Risk Register](../risk-register/README.md) | [NIST Assessment](../05-assess/README.md) | [Corrective Actions](../06-authorize/README.md)
