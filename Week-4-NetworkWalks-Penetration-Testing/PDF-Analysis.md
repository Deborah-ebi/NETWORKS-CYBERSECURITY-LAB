# Week 4 – PDF File Analysis

## 1. Objective
The objective of this phase was to examine the three PDF documents recovered during the authorised assessment, investigate their encryption mechanisms, inspect their metadata and recover access to their contents.

## 2. Tools Used
- ExifTool
- qpdf
- NetworkWalks Hash calulator and Password Cracker

## 3. Analysis Activities

### 3.1 PDF Metadata Examination
ExifTool was used to inspect the metadata of the recovered PDF documents, including:
- Document author
- Creator application
- Document title and subject
- Keywords
- Additional embedded metadata

The examination revealed document-generation details and internal file references.

### 3.2 PDF Encryption Assessment
qpdf was used to inspect the encryption properties of the recovered PDF documents.

### 3.3 Hash Grabbing, Password Recovery and Decryption
The NetworkWalks hash calculatot and password-cracking tool was used to get the pdf hashes and recover the password required to access the protected PDF documents.

Following password recovery, qpdf was successfully used to decrypt the PDF files, producing accessible versions of the documents.

This demonstrated how weak document passwords and inadequate protection mechanisms can expose sensitive files to unauthorised access.

## 4. Security Observations
- PDF metadata disclosed internal document information.
- Password protection on the recovered documents was successfully bypassed through password recovery.
- The documents could subsequently be decrypted and their contents accessed.

## 5. Recommendations
- Use strong, unique passwords for sensitive documents.
- Apply appropriate encryption mechanisms.
- Remove unnecessary metadata before sharing documents.
- Restrict access to confidential files.
- Regularly review document-storage and sharing practices.

## 6. Learning Outcome
This exercise strengthened my practical understanding of PDF metadata analysis, encryption assessment, password recovery and document decryption.
