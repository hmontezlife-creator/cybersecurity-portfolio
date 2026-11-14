# Conducting a Security Audit: Botium Toys

**Status:** Complete

## Scenario
Botium Toys is a small U.S. toy company with one physical location (office, storefront, and warehouse) and a fast-growing online presence serving customers in the U.S. and abroad. The IT manager ordered an internal IT audit using the NIST Cybersecurity Framework (CSF) to assess risks, maintain compliance (PCI DSS, GDPR, SOC), and secure critical assets. The risk assessment scored overall risk at **8/10** due to missing controls and weak compliance practices.

## What I did
- Reviewed the audit scope, goals, asset inventory, and risk assessment.
- Mapped the findings against administrative, technical, and physical control categories.
- Completed a controls and compliance checklist and wrote recommendations for the IT manager.

## Controls assessment checklist
Does Botium Toys currently have this control in place?

| Control | Yes/No |
|---|---|
| Least privilege | No |
| Disaster recovery plans | No |
| Password policies | No |
| Separation of duties | No |
| Firewall | Yes |
| Intrusion detection system (IDS) | No |
| Backups | No |
| Antivirus software | Yes |
| Manual monitoring, maintenance, and intervention for legacy systems | No |
| Encryption | No |
| Password management system | No |
| Locks (offices, storefront, warehouse) | Yes |
| Closed-circuit television (CCTV) surveillance | Yes |
| Fire detection/prevention (fire alarm, sprinkler system, etc.) | Yes |

## Compliance checklist

### PCI DSS
| Best practice | Yes/No |
|---|---|
| Only authorized users have access to customers' credit card information | No |
| Credit card information is stored, accepted, processed, and transmitted internally, in a secure environment | No |
| Implement data encryption procedures to better secure credit card transaction touchpoints and data | No |
| Adopt secure password management policies | No |

### GDPR
| Best practice | Yes/No |
|---|---|
| E.U. customers' data is kept private/secured | No |
| There is a plan in place to notify E.U. customers within 72 hours if their data is compromised/there is a breach | Yes |
| Ensure data is properly classified and inventoried | No |
| Enforce privacy policies, procedures, and processes to properly document and maintain data | Yes |

### SOC type 1 / SOC type 2
| Best practice | Yes/No |
|---|---|
| User access policies are established | No |
| Sensitive data (PII/SPII) is confidential/private | No |
| Data integrity ensures the data is consistent, complete, accurate, and has been validated | Yes |
| Data is available to individuals authorized to access it | Yes |

## Recommendations
To improve its security posture and better protect sensitive information, Botium Toys should implement:
1. Least privilege, separation of duties, and access control policies so only authorized staff can access cardholder data and PII/SPII.
2. Encryption for credit card and customer data.
3. An intrusion detection system (IDS).
4. Regular backups and a disaster recovery plan.
5. A stronger password policy enforced by a centralized password management system.
6. A regular maintenance schedule and clear intervention methods for legacy systems.
7. Asset classification and inventory to support GDPR and the NIST CSF Identify function.

## Skills demonstrated
- Security auditing with the NIST CSF
- Risk assessment review
- Control categories and types (administrative, technical, physical; preventative, detective, corrective, deterrent)
- Compliance frameworks: PCI DSS, GDPR, SOC 1/SOC 2

## Files
- [Completed controls and compliance checklist (PDF)](Botium_Toys_Controls_and_Compliance_Checklist.pdf) ([Word version](Botium_Toys_Controls_and_Compliance_Checklist.docx))
- [Full security audit write-up (PDF)](Botium_Toys_Security_Audit.pdf) ([Word version](Botium_Toys_Security_Audit.docx))
