# PCI-DSS v4.0 Gap Assessment Maple Financial Corp

**Framework:** PCI-DSS v4.0 (mandatory from March 31, 2024)
**Industry:** Financial Services Canadian Regional Bank (Federally Regulated)
**Entity (Fictional):** Maple Financial Corp Ontario, Quebec, and British Columbia operations
**Assessment Type:** Internal Gap Assessment (Pre-QSA Engagement)
**Auditor:** Edem Messiga, ISO 27001 Certified Lead Auditor Internal Audit Division
**Assessment Period:** May 1 to 23, 2026 (15 business days)

---

## Why Financial Services?

Canadian banks are among the most heavily regulated PCI-DSS environments in the world. As Tier 1 merchants processing millions of card transactions monthly, they operate under the dual weight of PCI-DSS v4.0 and OSFI's technology and cyber risk guidelines (B-10 and B-13). This makes them one of the most demanding and realistic contexts for a GRC practitioner to simulate and one of the most valued by employers in the Canadian financial sector.

This project simulates a pre-QSA internal gap assessment for a fictional Tier 1 Canadian bank, using the same methodology, evidence types, management response structure, and regulatory cross-referencing that a real internal auditor would apply in a federally regulated financial institution.

---

## Engagement Context

Maple Financial Corp processes approximately 2.1 million card transactions per month across its merchant banking, retail payments, and corporate card divisions. The bank's Cardholder Data Environment (CDE) spans on-premise card processing servers in a Toronto data centre and a cloud-hosted merchant portal in Azure Canada East.

This engagement was triggered as a mandatory pre-QSA readiness exercise ahead of the annual Qualified Security Assessor (QSA) assessment scheduled for September 2026. The prior PCI-DSS v3.2.1 QSA report (June 2024) identified three findings two were remediated, one is carried forward as an ongoing control weakness.

---

## Scope

**CDE Components:**
- On-premise card processing servers (8 servers, VLAN 10, Toronto DC)
- Cloud-hosted merchant portal (Azure Canada East, dedicated CDE resource group)
- Azure Key Vault (HSM-backed encryption key management)
- Perimeter firewalls (Cisco ASA primary, Palo Alto secondary), DMZ
- Identity and access management (Active Directory, CyberArk PAM, Duo Security MFA)
- Security monitoring (Splunk SIEM, Rapid7 InsightVM)
- 18 third-party service providers with CDE access

**Requirements Assessed:**

| Requirement | Domain | Controls |
|---|---|---|
| Req 1 | Network Security Controls | 3 |
| Req 2 | Secure System Configurations | 2 |
| Req 3 | Cardholder Data Protection | 3 |
| Req 4 | Encryption in Transit | 2 |
| Req 6 | Secure Software Development | 2 |
| Req 7 | Access Control Least Privilege | 3 |
| Req 8 | Authentication and Identity | 4 |
| Req 10 | Audit Logging and Monitoring | 3 |
| Req 11 | Security Testing | 2 |
| Req 12 | Policy and Governance | 4 |

---

## Key Findings

| CAP | Control | Finding | Rating |
|---|---|---|---|
| CAP-001 | MFC-8.1 | SSH key-based access to 6 payment servers bypasses MFA entirely | **Critical** |
| CAP-002 | MFC-3.2 | Master encryption key MEK-CDE-01 not rotated in 16 months | High |
| CAP-003 | MFC-7.2 | Active CDE account retained 80 days after employee role transfer | High |
| CAP-004 | MFC-6.2 | 3 vulnerability SLA breaches; 1 Critical CVE unpatched 8 days; 1 recurrence | High |
| CAP-006 | MFC-3.1 | Back Office Admin full-PAN access undocumented for 7+ years | High |
| CAP-007 | MFC-8.2 | 2 generic/shared accounts active in CDE | High |
| CAP-008 | MFC-6.1 | Production release to CDE deployed without AppSec sign-off | High |
| CAP-009 | MFC-4.2 | Certificate expiring in 35 days; auto-renewal failed undetected | High |

**Overall Compliance:** 14 of 28 controls compliant (50%) | 1 Not Tested
**Corrective Actions:** 15 CAPs (1 Critical, 10 High, 4 Medium)
**QSA Readiness Opinion:** Not ready Critical and High findings must be remediated before September 2026 QSA

---

## Deliverables

| File | Description |
|---|---|
| `MFC_PCI_DSS_v4_Audit_Workbook.xlsx` | 3-tab workbook: Engagement Overview (scope, regulatory context, findings summary with formulas), Control Assessment (25 controls with full audit procedures, evidence, root cause, management response), Corrective Action Plan (15 CAPs with remediation steps and evidence requirements) |
| `MFC_PCI_DSS_v4_Gap_Assessment_Report.docx` | Formal internal audit report: executive summary, engagement methodology, sampling rationale, regulatory cross-references (OSFI B-10/B-13), detailed findings with evidence descriptions, medium findings summary table, CAP master tracker, pre-QSA readiness opinion, and auditor's observations |

---

## What Makes This Project Realistic

**Nuanced findings** not every finding is a simple "control missing" gap. This project includes:
- A compensating control scenario (TLS 1.1 on a legacy endpoint with vendor dependency Appendix B documented)
- A recurrence finding (CVE patched at OS level but not application layer reveals systematic gap)
- A process bypass with retrospective clean result (SDLC AppSec gate bypassed for a deadline but retrospective review found no vulnerabilities still a control failure)
- An access review that technically ran on time but used a stale HR extract a systemic process gap, not an isolated error
- An inactive account policy gap specific to leave-of-absence and secondment nuanced, not just "account not disabled"

**Realistic evidence descriptions** each control includes specific evidence references: named firewall devices (Cisco ASA, Palo Alto), specific CVE numbers, named Azure services (Key Vault, Front Door), specific server names (SRV-PAY-01), named tools (CyberArk, Duo, Rapid7, Splunk, SonarQube), and ServiceNow change ticket references.

**Management responses** every gap includes a realistic management response showing what a real bank's leadership team would say, including escalation to CISO and CTO for the Critical finding.

**Regulatory cross-referencing** findings are mapped to OSFI B-10, B-13, and Corporate Governance guidelines essential for any GRC engagement in a Canadian regulated financial institution.

---

## Methodology

The assessment followed a risk-based approach aligned with PCI SSC testing procedures for v4.0 and IIA International Standards, across four phases:

1. **Planning** Prior QSA report review, evidence request list, risk prioritization, engagement letter
2. **Fieldwork** Document review, authenticated vulnerability scans, log sampling, system testing, 12 stakeholder interviews
3. **Analysis** Root cause analysis, management response review, risk rating, OSFI cross-referencing
4. **Reporting** Draft issued for factual review, management responses incorporated, final report issued

**Sampling approach:** Attribute sampling for user account testing (n=15/284, 95% confidence); risk-stratified server sampling (n=5/47); judgmental firewall rule sampling (n=15/1,847 stratified by traffic direction); judgmental SDLC release sampling (n=5/31, prioritizing payment-adjacent releases).

---

## Regulatory Context

| Regulation | Relevance to This Engagement |
|---|---|
| PCI-DSS v4.0 (PCI SSC, 2022) | Primary framework mandatory for Tier 1 merchants since March 2024 |
| OSFI Guideline B-10 (2023) | Third-party risk applicable to TPSP findings (CAP-013) |
| OSFI Guideline B-13 (2022) | Technology and cyber risk applicable to access, vulnerability, and logging findings |
| OSFI Corporate Governance (2023) | Applicable to policy and risk assessment findings |
| PCMLTFA / FINTRAC | Cross-referenced in IRP and logging requirements |

---

## Skills Demonstrated

- PCI-DSS v4.0 control assessment across all 12 requirements
- Risk-stratified audit sampling methodology with documented rationale
- Compensating control design and PCI-DSS Appendix B documentation
- Vulnerability management control testing (SLA breach analysis, recurrence identification)
- Privileged access management assessment (CyberArk, SSH key authentication controls)
- Certificate lifecycle management control testing
- SDLC security gate assessment and OWASP ASVS alignment
- Audit log completeness assessment (auditd, Splunk, field-level verification)
- TPSP PCI-DSS compliance verification (AOC review, expiry tracking)
- OSFI regulatory cross-referencing in a Canadian FI context
- Pre-QSA readiness opinion writing
- Management response review and root cause analysis

---

## Lessons Learned

Working through this project reinforced several real-world GRC realities:

**Findings are rarely black and white.** The TLS 1.1 finding is partially compliant not a simple gap because a documented compensating control is in place and a vendor upgrade is on the roadmap. Knowing when to apply Appendix B and how to frame it is a skill that separates junior from senior GRC practitioners.

**Recurrence findings signal systemic gaps.** CVE-2024-44881 reappeared because the patching procedure did not address compound vulnerabilities (OS + application layer). Finding the root cause of a recurrence is more valuable than simply flagging the CVE again.

**Sampling methodology must be defensible.** Every sampling decision in this project includes a rationale (population size, confidence level, risk stratification). A QSA or senior manager will ask why you chose n=15 having an answer is essential.

**Management responses matter.** The CISO and CTO were briefed on the Critical finding during fieldwork, not at report delivery. In a real engagement, surfacing critical risks early allows management to begin remediation before the report is finalized a better outcome for everyone.

---

## Related Projects

| Repository | Framework |
|---|---|
| [GRC-SOC2-TypeI-CareSync](../GRC-SOC2-TypeI-CareSync) | SOC 2 Type I Healthcare SaaS (EHR platform) |
| [GRC-ISO27001-GovTech-Ontario](../GRC-ISO27001-GovTech-Ontario) | ISO 27001 Provincial Government Digital Services |
| [GRC-NIST-CSF-NovaSaaS](../GRC-NIST-CSF-NovaSaaS) | NIST CSF 2.0 Canadian B2B SaaS company |
| [GRC-PIA-PIPEDA-CanRetail](../GRC-PIA-PIPEDA-CanRetail) | PIA Canadian Retail Loyalty Program |

---

## About the Author

**Edem Messiga**
ISO 27001 Certified Lead Auditor | Cybersecurity GRC | Bilingual EN/FR
[linkedin.com/in/edem-messiga](https://linkedin.com/in/edem-messiga)

> All entities, individuals, findings, CVE attributions, systems, and data in this project are entirely fictional and created for portfolio and professional development purposes only. No real organizations, card data, or security incidents are represented.
