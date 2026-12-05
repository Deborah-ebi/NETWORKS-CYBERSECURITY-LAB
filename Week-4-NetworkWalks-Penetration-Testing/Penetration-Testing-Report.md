# NetworkWalks Week 4 – Black-Box Penetration Testing Report

## 1. Executive Summary

As part of the NetworkWalks cybersecurity internship, I completed an authorised educational black-box penetration-testing assessment of a simulated hospital web environment.

The assessment involved external reconnaissance, investigation of exposed resources, PDF document analysis, sensitive-data exposure assessment and security risk evaluation.

The exercise demonstrated how weaknesses in access controls, document protection and backup storage can affect the confidentiality of organisational information.

## 2. Assessment Scope

**Project:** NetworkWalks Week 4 Penetration Testing Project

**Assessment type:** Black-Box Penetration Testing

**Environment:** Authorised educational simulation

**Objective:** Identify security weaknesses, assess potential impact and recommend remediation measures.

Testing activities were conducted within the authorised project scope.

## 3. Methodology

The assessment followed these stages:

1. Reconnaissance and information gathering.
2. Network service and technology enumeration.
3. Initial access investigation.
4. PDF metadata and encryption analysis.
5. Sensitive-data exposure investigation.
6. Risk assessment and remediation planning.

## 4. Tools Used

- Kali Linux
- Nmap / Zenmap
- WHOIS
- WhatWeb
- nslookup
- WAFW00F
- curl
- ExifTool
- qpdf
- NetworkWalks Hash Calulator and Password Cracker

## 5. Summary of Findings

| Finding | Proposed Severity |
|---|---|
| Patient-report document access weakness | High |
| PDF metadata information disclosure | Medium |
| Externally exposed FTP service | Medium |
| Exposed POP3 and IMAP services | Medium |
| DNSSEC configuration observation | Low |
| Directory-path information disclosure | Low |
| Publicly accessible database backup containing sensitive organisational records | Critical |

Severity classifications reflect the assessment evidence and should be interpreted within the educational testing environment.

## 6. Key Security Observations

### Document Security
The assessment involved examining protected PDF documents, inspecting their metadata, recovering passwords and successfully decrypting the files using qpdf.

### Network Exposure
Network enumeration identified externally accessible services that should be reviewed to ensure they are necessary and securely configured.

### Sensitive Data Exposure
An accessible database backup contained historical employee and shareholder records. This demonstrated the serious confidentiality risks associated with insecure backup storage.

## 7. Recommendations

- Enforce authentication and authorisation controls.
- Secure sensitive documents using strong encryption and passwords.
- Remove unnecessary document metadata.
- Disable unnecessary network services.
- Enforce encrypted mail connections.
- Review DNS security configurations.
- Restrict public access to sensitive directories.
- Store database backups outside publicly accessible web directories.
- Conduct regular vulnerability assessments and security reviews.

## 8. Learning Outcomes

This project strengthened my practical understanding of:

- External reconnaissance and enumeration.
- Web application security assessment.
- Network service identification.
- PDF metadata and encryption analysis.
- Password recovery and document decryption.
- Sensitive-data exposure assessment.
- Risk classification and remediation.
- Professional penetration-testing documentation.

## 9. Conclusion

The NetworkWalks Week 4 project provided practical experience in approaching an environment from an external attacker's perspective, investigating security weaknesses, analysing evidence and communicating security risks.

It reinforced that effective penetration testing requires more than identifying vulnerabilities. Findings must be validated, their impact assessed and practical remediation measures recommended.

## 10. Disclaimer

This was an authorised educational black-box penetration-testing project completed as part of the NetworkWalks Week 4 internship.

This public report excludes confidential records, credentials, sensitive technical artefacts and identifying information. Public disclosure is subject to project-organiser approval.
