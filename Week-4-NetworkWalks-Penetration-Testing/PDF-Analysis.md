# Week 4 – PDF File Analysis

## 1. Objective
The objective of this phase was to examine PDF documents identified during the authorised assessment and investigate whether their metadata or protection mechanisms revealed security weaknesses.

## 2. Tools Used
- ExifTool
- qpdf
- NetworkWalks password-cracking tool

## 3. Analysis Activities

### PDF Metadata Examination
ExifTool was used to inspect document metadata, including:
- Document author
- Creator application
- Subject and title
- Keywords
- Additional embedded metadata

The examination revealed information about the document-generation environment and internal file references.

### PDF Protection Assessment
The PDF documents were examined to understand their encryption and access restrictions.

qpdf was used to inspect PDF encryption properties and investigate document access.

### Password Recovery Investigation
The supplied password-cracking tool was used during the assessment to investigate the protection applied to the files.

## 4. Security Observations
Document metadata may disclose internal usernames, software versions, document-generation details and operational information.

Weak document passwords or inadequate protection mechanisms may also increase the risk of unauthorised access to sensitive documents.

## 5. Recommendations
- Remove unnecessary metadata before publishing documents.
- Apply strong, unique passwords to sensitive PDF files.
- Use appropriate encryption mechanisms.
- Restrict access to confidential documents.
- Review document-generation and file-sharing processes.

## 6. Learning Outcome
This exercise improved my practical understanding of digital document analysis, metadata examination, PDF encryption and password-security assessment.
