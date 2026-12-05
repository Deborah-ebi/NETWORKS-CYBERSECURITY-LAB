# Week 4 – Critical Data Exposure Assessment

## 1. Objective
The objective of this phase was to investigate further information discovered during the assessment and determine whether sensitive organisational records were exposed through publicly accessible resources.

## 2. Investigation
During the assessment, an exposed SQL database backup associated with the hospital environment was identified.

The backup contained historical organisational records, including:
- Employee names and job titles.
- Departmental information.
- Employee salary records.
- Shareholder names.
- Shareholding percentages.
- Number of shares held and share classifications.

## 3. Data Exposure Observations
The database backup contained information that should ordinarily be restricted to authorised personnel.

The exposed records demonstrated the potential impact of inadequate access controls and insecure backup-file storage.

The backup was dated 2019. Therefore, its contents should be treated as historical records and not assumed to represent current employee or shareholder information.

## 4. Security Impact

Potential consequences of this exposure include:

- Employee privacy violations.
- Unauthorised disclosure of compensation information.
- Exposure of internal organisational information.
- Potential social engineering and targeted fraud.
- Reputational and regulatory consequences.

## 5. Risk Classification
**Proposed severity: Critical**

The exposure of an accessible database backup containing sensitive employee and shareholder information represents a significant confidentiality risk.

The final severity should be supported by the assessment's confirmed access conditions, data sensitivity and impact analysis.

## 6. Recommendations
- Remove database backups from publicly accessible web directories.
- Store backups outside the web root.
- Enforce authentication and access restrictions.
- Encrypt sensitive backups at rest.
- Establish secure backup-retention and disposal policies.
- Regularly scan public-facing infrastructure for exposed files.
- Review historical backups for sensitive information before storage or migration.

## 7. Learning Outcome
This phase strengthened my understanding of sensitive-data exposure, insecure backup storage, confidentiality risks and the importance of secure database administration.

## 8. Evidence Handling
Detailed employee and shareholder records have been excluded from this public portfolio to protect confidential information.
