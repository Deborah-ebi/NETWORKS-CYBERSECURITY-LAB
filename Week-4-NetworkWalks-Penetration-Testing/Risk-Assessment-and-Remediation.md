# Week 4 – Risk Assessment and Remediation

## 1. Overview
This document summarises the security risks identified during the authorised NetworkWalks Week 4 black-box penetration-testing exercise and provides recommended remediation measures.

## 2. Risk Assessment

| ID | Finding | Proposed Severity |
|---|---|---|
| F-01 | Unauthorised access to patient-report PDFs | High |
| F-02 | Sensitive information disclosed through PDF metadata | Medium |
| F-03 | Externally exposed FTP service | Medium |
| F-04 | Exposed POP3 and IMAP mail services | Medium |
| F-05 | DNSSEC not enabled | Low |
| F-06 | Internal path information disclosed through robots.txt | Low |
| F-07 | Publicly accessible database backup containing sensitive organisational records | Critical |

## 3. Findings and Remediation

### F-01: Unauthorised Access to Patient-Report PDFs
**Severity:** High

**Risk:** Unauthorised access to confidential patient documents may result in the disclosure of sensitive medical information.

**Recommendation:**
- Enforce authentication and authorisation checks.
- Restrict access to patient-report directories.
- Apply appropriate file-storage permissions.
- Monitor access to sensitive medical documents.

### F-02: PDF Metadata Disclosure
**Severity:** Medium

**Risk:** Document metadata may reveal internal usernames, software information and operational details.

**Recommendation:**
- Remove unnecessary metadata before sharing documents.
- Establish secure document-generation procedures.
- Review metadata during document publication.

### F-03: Externally Exposed FTP Service
**Severity:** Medium

**Risk:** An exposed FTP service may increase the attack surface, particularly if authentication or configuration controls are weak.

**Recommendation:**
- Disable FTP if it is not required.
- Prefer secure alternatives such as SFTP.
- Enforce strong authentication.
- Restrict access to trusted systems.

### F-04: Exposed POP3 and IMAP Services
**Severity:** Medium

**Risk:** Insecure mail-service configurations may expose authentication credentials and email communications.

**Recommendation:**
- Enforce encrypted mail connections.
- Disable unencrypted authentication.
- Restrict access to mail services where appropriate.
- Review mail-server configurations.

### F-05: DNSSEC Not Enabled
**Severity:** Low

**Risk:** Without DNSSEC, DNS responses lack DNSSEC-based authenticity validation, increasing exposure to certain DNS spoofing and cache-poisoning attacks.

**Recommendation:**
- Implement DNSSEC where supported.
- Validate DNS records and signing configurations.
- Monitor DNS infrastructure for suspicious changes.

### F-06: Information Disclosure Through robots.txt
**Severity:** Low

**Risk:** Disallowed paths may reveal directory names or application areas that an attacker could investigate further.

**Recommendation:**
- Avoid listing sensitive internal paths in publicly accessible robots.txt files.
- Enforce access restrictions independently of robots.txt.
- Review publicly exposed application directories.

### F-07: Publicly Accessible Database Backup
**Severity:** Critical

**Risk:** An exposed database backup containing employee salary records and shareholder information creates a significant confidentiality risk.

**Recommendation:**
- Remove database backups from publicly accessible directories.
- Store backups outside the web root.
- Enforce authentication and access restrictions.
- Encrypt backup files.
- Implement secure backup-retention and disposal procedures.
- Conduct regular external exposure assessments.

## 4. Overall Security Assessment
The assessment identified weaknesses involving document access, information disclosure, exposed network services and insecure backup storage.

The publicly accessible database backup represents the most significant identified confidentiality risk and requires immediate remediation.

## 5. Conclusion
The exercise demonstrated the importance of secure file storage, properly configured network services, effective access controls and continuous security monitoring.

It also reinforced the importance of evidence-based risk classification and actionable remediation recommendations.

## 6. Responsible Disclosure
This public portfolio document intentionally excludes confidential records, credentials, sensitive technical artefacts and personal information.
