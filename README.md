Enterprise Vulnerability Assessment Lab Project

14-Day Professional Vulnerability Assessment | Risk Analysis | Remediation | Retesting

"Project" (https://img.shields.io/badge/Project-Vulnerability%20Assessment-blue)
"Duration" (https://img.shields.io/badge/Duration-14%20Days-orange)
"Level" (https://img.shields.io/badge/Level-Beginner%20to%20Intermediate-green)
"Focus" (https://img.shields.io/badge/Focus-Defensive%20Security-red)

1. Project Overview

This repository documents a hands-on, 14-day Enterprise Vulnerability Assessment Lab designed to simulate the responsibilities of a Junior Vulnerability Assessment Analyst working in an enterprise IT environment.

The project focuses on identifying security weaknesses across network infrastructure, Windows and Linux endpoints, web applications, APIs, Active Directory, databases, and container environments.

Rather than relying solely on automated vulnerability scanner results, this project follows a structured assessment methodology involving asset discovery, vulnerability identification, manual validation, risk analysis, remediation, and retesting.

The ultimate objective is to demonstrate practical vulnerability management skills through technical evidence, assessment reports, remediation records, and professional documentation.

2. Project Objectives

- Discover and document assets within an authorized laboratory environment.
- Identify exposed network services and potential security weaknesses.
- Conduct vulnerability assessments using Nessus and Greenbone/OpenVAS.
- Assess Windows and Linux endpoint security configurations.
- Evaluate web application and API security.
- Review Active Directory identity configurations and privilege risks.
- Assess database and container security configurations.
- Research CVEs and interpret CVSS severity ratings.
- Distinguish confirmed vulnerabilities from false positives and informational findings.
- Recommend appropriate remediation measures.
- Verify remediation through follow-up scans and configuration checks.
- Produce professional technical reports and an executive summary.

3. Laboratory Architecture

The project uses a virtualized cybersecurity laboratory built around VirtualBox.

Lab environment

System| Purpose| Example IP
Kali Linux| Vulnerability assessment workstation| 192.168.56.102
Windows Server 2019| Active Directory and DNS| 192.168.56.115
Windows 10| Endpoint security assessment| 192.168.56.116
Ubuntu Server| Linux assessment and scanner management| 192.168.56.121
Docker test host| Vulnerable web/API and container testing| Lab-assigned IP

Note: The IP addresses are illustrative laboratory addresses. Actual addresses should be documented according to the configured environment.

Wazuh and Splunk may also be used to observe security events generated during authorized testing. Their telemetry provides supplementary security evidence and does not replace direct vulnerability validation.

4. Tools and Technologies

Tool| Purpose
Kali Linux| Security assessment workstation
Nmap| Host discovery, port scanning and service enumeration
Nessus| Automated vulnerability scanning
Greenbone/OpenVAS| Open-source vulnerability assessment
Lynis| Linux security auditing
PowerShell| Windows security configuration assessment
Burp Suite| Web application traffic inspection
OWASP ZAP| Web application security testing
OWASP Juice Shop| Intentionally vulnerable web application
Postman| API security testing
OWASP crAPI| Vulnerable API testing environment
BloodHound| Active Directory relationship analysis
Trivy| Container image vulnerability scanning
Checkov| Infrastructure-as-code security assessment
NVD / CVE.org| Vulnerability research
CISA KEV| Known exploited vulnerability research
Wazuh| Security monitoring and endpoint visibility
Splunk| Log analysis and security event investigation

5. Fourteen-Day Assessment Roadmap

The project is divided into 14 practical assessment phases.

Day| Assessment Activity| Expected Deliverable
01| Lab preparation, asset discovery and scope| Asset inventory and scope document
02| Network vulnerability assessment| Network assessment report
03| Linux host vulnerability assessment| Linux assessment report
04| Windows host vulnerability assessment| Windows assessment report
05| Nessus vulnerability scanning| Nessus scan report
06| OpenVAS/Greenbone assessment| Scanner comparison report
07| Web application vulnerability assessment| Web assessment report
08| API vulnerability assessment| API security report
09| Active Directory vulnerability assessment| AD assessment report
10| Database vulnerability assessment| Database assessment report
11| Container and cloud configuration assessment| Container/cloud report
12| CVE research and risk analysis| Vulnerability risk register
13| Remediation and verification| Remediation and retest report
14| Final enterprise assessment and presentation| Final assessment portfolio

6. Vulnerability Assessment Methodology

The project follows a structured vulnerability management workflow:

Discover → Validate → Prioritize → Remediate → Retest

Phase 1: Discovery

Identify systems, applications, services, IP addresses and exposed ports within the authorized scope.

Phase 2: Vulnerability Identification

Use Nessus, OpenVAS and other assessment tools to identify potential vulnerabilities and configuration weaknesses.

Phase 3: Validation

Investigate scanner findings, examine affected software versions and configurations, and determine whether reported vulnerabilities are genuinely present.

Phase 4: Risk Prioritization

Evaluate technical severity alongside exploitability, asset criticality, exposure and potential business impact.

Phase 5: Remediation

Apply appropriate patches, configuration changes, access-control improvements and security hardening measures.

Phase 6: Retesting

Repeat relevant scans and configuration checks to establish whether the identified weaknesses have been successfully addressed.

7. Vulnerability Documentation

Every validated finding should be documented using a consistent reporting structure.

The findings register includes:

- Finding ID
- Vulnerability title
- Affected asset
- Discovery method
- CVE/CWE identifier, where applicable
- CVSS score and vector
- Severity classification
- Technical evidence
- Validation procedure
- Potential business impact
- Recommended remediation
- Responsible owner and due date
- Remediation status
- Retest result and residual risk

Findings should be classified appropriately as confirmed vulnerabilities, potential findings, informational observations, false positives or not applicable.

8. Risk Analysis and Prioritization

CVSS is used as one input when assessing technical severity. Risk prioritization also considers:

- Exploitability.
- Network exposure.
- Asset importance.
- Known exploitation activity.
- Confidentiality, integrity and availability impact.
- Existing security controls.
- Potential business consequences.

The objective is to identify which weaknesses require the most urgent attention rather than simply ranking findings by scanner severity.

9. Remediation and Verification

At least five validated findings should be selected for remediation during the project.

For each selected finding:

1. Document the original vulnerability.
2. Capture supporting evidence.
3. Identify the recommended corrective action.
4. Back up relevant configurations where necessary.
5. Apply the remediation.
6. Record the changes made.
7. Repeat the original assessment or configuration check.
8. Compare before-and-after evidence.
9. Update the finding status.
10. Document any remaining risk.

A finding should not be marked as fixed without supporting verification evidence.

10. Repository Structure

The repository is organized to make the assessment process easy to follow and independently review.

Enterprise-Vulnerability-Assessment-14-Days/
│
├── README.md
│
├── 01-Lab-Architecture/
│   ├── network-diagram.png
│   └── asset-inventory.xlsx
│
├── 02-Network-Assessment/
│   ├── nmap-results/
│   └── report.pdf
│
├── 03-Host-Assessment/
│   ├── linux/
│   └── windows/
│
├── 04-Nessus-Assessment/
│
├── 05-OpenVAS-Assessment/
│
├── 06-Web-Application/
│
├── 07-API-Assessment/
│
├── 08-Active-Directory/
│
├── 09-Database-Assessment/
│
├── 10-Container-Cloud/
│
├── 11-Risk-Analysis/
│   └── risk-register.xlsx
│
├── 12-Remediation/
│   └── before-after-evidence/
│
└── 13-Final-Report/
    ├── executive-summary.pdf
    ├── technical-report.pdf
    └── presentation.pdf

11. Expected Project Deliverables

At the completion of the project, the portfolio is expected to contain:

- Laboratory architecture and network diagram.
- Asset inventory and assessment scope.
- Network discovery and service enumeration results.
- Linux and Windows security assessment reports.
- Nessus vulnerability assessment report.
- OpenVAS vulnerability assessment report.
- Nessus versus OpenVAS comparison.
- Web application security assessment.
- API security assessment.
- Active Directory assessment.
- Database security assessment.
- Container security assessment.
- CVE research and vulnerability risk register.
- Evidence-backed remediation records.
- Before-and-after retesting evidence.
- Executive summary.
- Final technical assessment report.
- Project presentation.

12. Learning Outcomes and Professional Skills

This project is designed to demonstrate practical competencies relevant to:

- Junior Vulnerability Assessment Analyst.
- Vulnerability Management Analyst.
- Junior Security Analyst.
- SOC Analyst.
- Penetration Testing Intern.
- Information Security Analyst.

The key competencies include network scanning, endpoint security assessment, vulnerability management, CVE research, risk analysis, remediation verification, technical documentation and security reporting.

13. Security and Ethical Considerations

This project is conducted exclusively within an authorized laboratory environment.

- Only assess systems you own or have explicit permission to test.
- Do not scan public IP ranges or unauthorized third-party infrastructure.
- Keep intentionally vulnerable applications isolated.
- Use synthetic accounts and test data.
- Do not publish passwords, API keys, tokens or private certificates.
- Sanitize internal IP addresses, hostnames and sensitive infrastructure details before publishing evidence.
- Use non-destructive testing procedures.

14. Project Status

This repository serves as the documentation and evidence base for the 14-day practical assessment.

Individual activities and deliverables should be marked complete only after the relevant assessment has been performed and supporting evidence has been added.

15. References and Learning Resources

- "NIST National Vulnerability Database" (https://nvd.nist.gov/)
- "CVE Program" (https://www.cve.org/)
- "CISA Known Exploited Vulnerabilities Catalog" (https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- "OWASP Top 10" (https://owasp.org/www-project-top-ten/)
- "OWASP API Security" (https://owasp.org/www-project-api-security/)
- "Greenbone Documentation" (https://greenbone.github.io/docs/)
- "Trivy Documentation" (https://trivy.dev/)
- "Checkov Documentation" (https://www.checkov.io/)

---

Project Philosophy

A professional vulnerability assessment is not about running scanners and copying their results into a report.

It is about understanding the environment, identifying weaknesses, validating findings, evaluating business risk, recommending corrective actions and proving that remediation has worked.

Discover. Validate. Prioritize. Remediate. Retest.

Authorized laboratory use only. Evidence should be sanitized before public distribution.
