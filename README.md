
Enterprise Vulnerability Assessment Lab

14-Day Professional Vulnerability Assessment | Risk Analysis | Remediation | Retesting

"Project" (https://img.shields.io/badge/Project-Vulnerability%20Assessment-blue)
"Duration" (https://img.shields.io/badge/Duration-14%20Days-orange)
"Level" (https://img.shields.io/badge/Level-Beginner%20to%20Intermediate-green)
"Focus" (https://img.shields.io/badge/Focus-Defensive%20Security-red)
"Environment" (https://img.shields.io/badge/Environment-Virtualized%20Lab-purple)

---

1. Project Overview

The Enterprise Vulnerability Assessment Lab is a structured, 14-day practical cybersecurity project designed to simulate the responsibilities of a Junior Vulnerability Assessment Analyst working within an enterprise IT environment.

The project focuses on identifying, validating, analyzing, prioritizing, and remediating security weaknesses across multiple technology environments, including:

- Network infrastructure.
- Windows and Linux endpoints.
- Web applications.
- APIs.
- Active Directory.
- Database systems.
- Container environments.
- Cloud and infrastructure configurations.

Unlike basic vulnerability scanning exercises, this project emphasizes the complete vulnerability assessment lifecycle.

The assessment process involves asset discovery, vulnerability identification, manual validation, risk analysis, remediation planning, implementation, and retesting.

All activities are documented with technical evidence, assessment reports, remediation records, and professional security documentation.

Primary Objective:

To develop and demonstrate practical vulnerability assessment and vulnerability management skills through an evidence-based enterprise laboratory project.

---

2. Project Objectives

The project aims to achieve the following objectives:

Asset Discovery and Enumeration

- Identify and document laboratory assets.
- Discover active hosts, IP addresses, and exposed network services.
- Establish an assessment scope and asset inventory.

Vulnerability Identification

- Conduct network vulnerability assessments.
- Assess Windows and Linux security configurations.
- Perform web application and API security assessments.
- Evaluate Active Directory security configurations.
- Examine database and container security.

Vulnerability Analysis

- Research vulnerabilities using CVE databases.
- Interpret CVSS scores and severity ratings.
- Validate automated scanner findings.
- Identify false positives and informational findings.
- Evaluate vulnerabilities based on technical and business risk.

Remediation and Verification

- Develop remediation recommendations.
- Apply corrective security configurations.
- Perform follow-up assessments.
- Compare before-and-after evidence.
- Document residual risks.

Professional Documentation

- Maintain a vulnerability register.
- Produce technical assessment reports.
- Prepare an executive summary.
- Document remediation activities.
- Develop a final project presentation.

---

3. Laboratory Architecture

The project uses a virtualized cybersecurity environment built with Oracle VirtualBox.

3.1 Laboratory Infrastructure

System| Purpose| Example IP
Kali Linux| Vulnerability assessment workstation| 192.168.56.102
Windows Server 2019| Active Directory and DNS| 192.168.56.115
Windows 10| Endpoint security assessment| 192.168.56.116
Ubuntu Server| Linux assessment and scanner management| 192.168.56.121
Docker Test Host| Vulnerable web applications, APIs and containers| Lab-assigned IP

Note: IP addresses are illustrative. Actual addresses will be documented according to the configured laboratory environment.

3.2 Supporting Security Infrastructure

The laboratory may also incorporate:

Technology| Purpose
Wazuh| Endpoint security monitoring and event visibility
Splunk| Security log analysis and investigation
VirtualBox| Virtual machine management
Docker| Containerized vulnerable applications

Wazuh and Splunk provide supplementary monitoring capabilities during assessment activities. They do not replace direct vulnerability validation.

---

4. Tools and Technologies

The project incorporates industry-recognized vulnerability assessment and security analysis tools.

Category| Tools| Purpose
Operating Systems| Kali Linux, Ubuntu, Windows Server| Assessment environments
Network Discovery| Nmap| Host discovery and service enumeration
Vulnerability Scanning| Nessus| Automated vulnerability assessment
Vulnerability Scanning| Greenbone/OpenVAS| Open-source vulnerability scanning
Linux Security| Lynis| Linux security auditing
Windows Security| PowerShell| Windows configuration assessment
Web Security| Burp Suite| HTTP traffic inspection and web testing
Web Security| OWASP ZAP| Automated web application testing
Vulnerable Applications| OWASP Juice Shop| Web application security assessment
API Security| Postman| API request and response analysis
API Security| OWASP crAPI| Vulnerable API assessment
Active Directory| BloodHound| AD relationship and privilege analysis
Container Security| Trivy| Container image vulnerability scanning
IaC Security| Checkov| Infrastructure-as-code security assessment
Vulnerability Research| NVD, CVE.org| CVE research
Threat Intelligence| CISA KEV| Known exploited vulnerability research
Security Monitoring| Wazuh| Endpoint monitoring
SIEM| Splunk| Security event investigation

---

5. Fourteen-Day Assessment Roadmap

The project is divided into 14 practical assessment phases.

Each phase has a defined objective and expected deliverable.

Day| Assessment Phase| Expected Deliverable
01| Laboratory Preparation, Scope and Asset Discovery| Lab architecture and asset inventory
02| Network Discovery and Vulnerability Assessment| Network assessment report
03| Linux Host Security Assessment| Linux security assessment
04| Windows Host Security Assessment| Windows security assessment
05| Nessus Vulnerability Scanning| Nessus scan report
06| Greenbone/OpenVAS Assessment| OpenVAS report and scanner comparison
07| Web Application Security Assessment| Web vulnerability assessment
08| API Security Assessment| API security report
09| Active Directory Security Assessment| AD security assessment
10| Database Security Assessment| Database assessment report
11| Container and Cloud Configuration Assessment| Container and configuration report
12| CVE Research and Risk Prioritization| Vulnerability risk register
13| Remediation and Retesting| Remediation and verification report
14| Final Assessment and Documentation| Executive summary and final technical report

---

6. Vulnerability Assessment Methodology

The project follows a structured vulnerability management lifecycle.

DISCOVER → IDENTIFY → VALIDATE → PRIORITIZE → REMEDIATE → RETEST

6.1 Asset Discovery

Identify systems, applications, network services, IP addresses, and exposed ports within the authorized laboratory scope.

Activities:

- Host discovery.
- Port scanning.
- Service enumeration.
- Asset identification.
- Scope documentation.

Tools: Nmap, PowerShell.

6.2 Vulnerability Identification

Identify potential vulnerabilities and security weaknesses across the laboratory infrastructure.

Activities:

- Automated vulnerability scanning.
- Operating system assessment.
- Service vulnerability identification.
- Application security testing.
- Configuration review.

Tools: Nessus, OpenVAS, Lynis, Burp Suite, OWASP ZAP.

6.3 Vulnerability Validation

Investigate scanner results to determine whether reported vulnerabilities are genuinely present.

Activities:

- Verify affected software versions.
- Examine system configurations.
- Review technical evidence.
- Research associated CVEs.
- Identify false positives.
- Confirm affected assets.

6.4 Risk Analysis and Prioritization

Evaluate the technical severity and potential business impact of validated vulnerabilities.

Assessment considerations:

- CVSS score.
- Exploitability.
- Network exposure.
- Asset criticality.
- Known exploitation activity.
- Confidentiality impact.
- Integrity impact.
- Availability impact.

6.5 Remediation

Develop and implement appropriate corrective actions.

Examples:

- Software patching.
- Security configuration changes.
- Access-control improvements.
- Service hardening.
- Removal of unnecessary services.
- Permission corrections.
- Container image updates.

6.6 Retesting and Verification

Repeat the original assessment to determine whether remediation was successful.

Activities:

- Rescan affected systems.
- Repeat configuration checks.
- Compare original and updated findings.
- Capture verification evidence.
- Update vulnerability status.
- Document residual risks.

---

7. Vulnerability Documentation and Evidence Management

Every validated finding must be documented using a standardized vulnerability reporting format.

7.1 Vulnerability Finding Template

Each finding should contain:

Field| Description
Finding ID| Unique vulnerability reference
Vulnerability Title| Name of identified weakness
Affected Asset| System or application affected
Discovery Method| Tool or assessment procedure
CVE/CWE| Associated vulnerability identifier
CVSS Score| Technical severity score
Severity| Critical, High, Medium, Low or Informational
Technical Evidence| Supporting assessment evidence
Validation| Procedure used to confirm the finding
Business Impact| Potential organizational consequences
Remediation| Recommended corrective action
Responsible Owner| Assigned remediation owner
Due Date| Target remediation date
Status| Open, In Progress, Remediated or Accepted
Retest Result| Verification outcome
Residual Risk| Remaining risk after remediation

7.2 Finding Classification

Findings should be categorized appropriately:

- Confirmed Vulnerability.
- Potential Vulnerability.
- Informational Observation.
- False Positive.
- Not Applicable.

Only validated findings should be presented as confirmed vulnerabilities.

---

8. Risk Analysis and Prioritization

The project uses CVSS as a technical severity assessment mechanism while incorporating additional business and environmental considerations.

8.1 Severity Classification

Severity| CVSS Range
Critical| 9.0 – 10.0
High| 7.0 – 8.9
Medium| 4.0 – 6.9
Low| 0.1 – 3.9
None| 0.0

8.2 Risk Assessment Considerations

Vulnerability prioritization considers:

1. Technical severity.
2. Exploit availability.
3. Known exploitation activity.
4. Asset importance.
5. Network exposure.
6. Potential business impact.
7. Existing security controls.

The objective is to prioritize vulnerabilities based on actual organizational risk rather than relying exclusively on scanner severity ratings.

---

9. Remediation and Retesting

A minimum of five validated findings will be selected for remediation during the project.

Each remediation exercise must follow a documented verification process.

Remediation Workflow

1. Identify and document the vulnerability.
2. Capture original technical evidence.
3. Determine the appropriate corrective action.
4. Back up relevant configurations where necessary.
5. Implement the remediation.
6. Record the changes made.
7. Repeat the original assessment.
8. Capture updated technical evidence.
9. Compare before-and-after results.
10. Update the vulnerability register.

Remediation Status

Status| Meaning
Open| Vulnerability identified but not remediated
In Progress| Corrective action underway
Remediated| Corrective action implemented
Verified| Remediation successfully retested
Partially Remediated| Some risk remains
Risk Accepted| Authorized decision to retain the risk

A vulnerability must not be marked as successfully remediated without supporting verification evidence.

---

10. GitHub Repository Structure

The repository follows a modular structure to make individual assessment activities easy to navigate, review, and reproduce.

Enterprise-Vulnerability-Assessment-14-Days/
│
├── README.md
│
├── 01-Lab-Architecture/
│   ├── README.md
│   ├── network-diagram.png
│   ├── asset-inventory.xlsx
│   └── assessment-scope.md
│
├── 02-Network-Assessment/
│   ├── README.md
│   ├── nmap-results/
│   ├── service-enumeration/
│   └── report.pdf
│
├── 03-Host-Assessment/
│   ├── README.md
│   ├── linux/
│   │   ├── README.md
│   │   ├── lynis-results/
│   │   └── report.md
│   │
│   └── windows/
│       ├── README.md
│       ├── powershell-results/
│       └── report.md
│
├── 04-Nessus-Assessment/
│   ├── README.md
│   ├── scan-results/
│   ├── vulnerability-evidence/
│   └── report.pdf
│
├── 05-OpenVAS-Assessment/
│   ├── README.md
│   ├── scan-results/
│   └── report.pdf
│
├── 06-Web-Application-Assessment/
│   ├── README.md
│   ├── burp-suite/
│   ├── zap-results/
│   └── report.md
│
├── 07-API-Security-Assessment/
│   ├── README.md
│   ├── postman-collections/
│   ├── crapi-results/
│   └── report.md
│
├── 08-Active-Directory-Assessment/
│   ├── README.md
│   ├── bloodhound-results/
│   └── report.md
│
├── 09-Database-Assessment/
│   ├── README.md
│   ├── configuration-review/
│   └── report.md
│
├── 10-Container-Cloud-Assessment/
│   ├── README.md
│   ├── trivy-results/
│   ├── checkov-results/
│   └── report.md
│
├── 11-Risk-Analysis/
│   ├── README.md
│   ├── risk-register.xlsx
│   ├── cve-research/
│   └── prioritization-report.md
│
├── 12-Remediation-and-Retesting/
│   ├── README.md
│   ├── remediation-records/
│   ├── before-evidence/
│   ├── after-evidence/
│   └── retest-report.md
│
└── 13-Final-Report/
    ├── README.md
    ├── executive-summary.pdf
    ├── technical-assessment-report.pdf
    └── project-presentation.pdf

Each major directory should contain a README.md explaining:

- Assessment objective.
- Scope of the assessment.
- Tools used.
- Assessment methodology.
- Procedures performed.
- Technical findings.
- Evidence collected.
- Recommendations.
- Assessment results.

---

11. Expected Project Deliverables

At the end of the 14-day project, the repository should contain the following documentation and evidence.

No.| Deliverable
01| Laboratory architecture and network diagram
02| Assessment scope and asset inventory
03| Network discovery and enumeration report
04| Linux security assessment
05| Windows security assessment
06| Nessus vulnerability assessment
07| OpenVAS vulnerability assessment
08| Nessus versus OpenVAS comparison
09| Web application security assessment
10| API security assessment
11| Active Directory security assessment
12| Database security assessment
13| Container security assessment
14| CVE research documentation
15| Vulnerability risk register
16| Remediation records
17| Before-and-after retesting evidence
18| Executive summary
19| Final technical assessment report
20| Project presentation

---

12. Learning Outcomes and Professional Competencies

This project is designed to demonstrate practical competencies relevant to the following cybersecurity roles:

- Junior Vulnerability Assessment Analyst.
- Vulnerability Management Analyst.
- Junior Security Analyst.
- SOC Analyst.
- Information Security Analyst.
- Penetration Testing Intern.

Technical Competencies

- Network discovery and enumeration.
- Vulnerability scanning.
- Windows and Linux security assessment.
- Web application security testing.
- API security assessment.
- Active Directory security analysis.
- CVE and CVSS research.
- Vulnerability validation.
- Risk prioritization.
- Security remediation.
- Retesting and verification.

Professional Competencies

- Technical documentation.
- Vulnerability reporting.
- Evidence management.
- Risk communication.
- Remediation tracking.
- Executive reporting.
- Security assessment methodology.

---

13. Security and Ethical Considerations

All assessment activities must be conducted within an authorized laboratory environment.

The following principles apply:

- Only assess systems owned by you or for which you have explicit authorization.
- Do not scan public IP ranges or unauthorized third-party infrastructure.
- Keep vulnerable applications isolated from production networks.
- Use synthetic accounts and test data.
- Never publish passwords, API keys, access tokens, or private certificates.
- Sanitize internal IP addresses, hostnames, and sensitive infrastructure information before publishing evidence.
- Use non-destructive testing procedures.
- Maintain backups before making configuration changes.

---

14. Project Progress and Completion Tracking

The repository serves as the central documentation and evidence base for the 14-day assessment.

Each assessment phase should be marked complete only after the corresponding activities have been performed and supporting evidence has been documented.

Phase| Status
Laboratory Preparation| Pending
Network Assessment| Pending
Linux Assessment| Pending
Windows Assessment| Pending
Nessus Assessment| Pending
OpenVAS Assessment| Pending
Web Application Assessment| Pending
API Assessment| Pending
Active Directory Assessment| Pending
Database Assessment| Pending
Container and Cloud Assessment| Pending
Risk Analysis| Pending
Remediation and Retesting| Pending
Final Reporting| Pending

Project status should be updated as practical work progresses.

---

15. References and Learning Resources

The following resources provide technical documentation and reference materials for the assessment.

Resource| Purpose
"NIST National Vulnerability Database" (https://nvd.nist.gov/)| Vulnerability research
"CVE Program" (https://www.cve.org/)| CVE identification
"CISA Known Exploited Vulnerabilities" (https://www.cisa.gov/known-exploited-vulnerabilities-catalog)| Exploitation intelligence
"OWASP Top 10" (https://owasp.org/www-project-top-ten/)| Web application security
"OWASP API Security" (https://owasp.org/www-project-api-security/)| API security testing
"Greenbone Documentation" (https://greenbone.github.io/docs/)| OpenVAS guidance
"Trivy Documentation" (https://trivy.dev/)| Container vulnerability scanning
"Checkov Documentation" (https://www.checkov.io/)| Infrastructure security
"Nessus Documentation" (https://docs.tenable.com/)| Vulnerability scanning

---

16. Project Philosophy

A professional vulnerability assessment is not simply about running automated scanners and copying their results into a report.

It requires understanding the environment, identifying weaknesses, validating findings, evaluating business risk, recommending corrective actions, and demonstrating that remediation has been successful.

The quality of an assessment is determined not only by the vulnerabilities discovered but also by the accuracy of the analysis, the relevance of the recommendations, and the evidence supporting the final conclusions.

DISCOVER. IDENTIFY. VALIDATE. PRIORITIZE. REMEDIATE. RETEST.

Authorized Laboratory Use Only.
