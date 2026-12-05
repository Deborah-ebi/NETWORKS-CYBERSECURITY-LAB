# Week 4 – Reconnaissance and Information Gathering

## 1. Objective
The objective of this phase was to gather information about the authorised assessment target and identify its externally exposed infrastructure and potential attack surface.

## 2. Tools Used
- WHOIS
- nslookup
- WhatWeb
- Nmap
- WAFW00F
- curl

## 3. Activities Performed

### WHOIS
Used to gather domain registration and DNS information.

### DNS Enumeration
Used nslookup to resolve the target domain and identify its associated IP address.

### Web Technology Fingerprinting
Used WhatWeb to identify technologies and server-related information exposed by the web application.

### Port and Service Scanning
Used Nmap to identify externally accessible ports and associated services.

### Web Application Firewall Detection
Used WAFW00F to check for a detectable Web Application Firewall (WAF).

### HTTP Response Inspection
Used curl to inspect HTTP responses and redirection behaviour.

## 4. Key Observations
The reconnaissance phase identified web-server technologies, externally exposed services, DNS information and a detectable LiteSpeed WAF fingerprint.

Some web requests returned access restrictions. These observations were recorded for further assessment.

## 5. Security Considerations
- Review exposed services and restrict unnecessary network access.
- Ensure externally accessible services are securely configured.
- Review DNS security configuration.
- Assess web access controls and server information disclosure.
- Validate WAF configuration and effectiveness.

## 6. Learning Outcome
This phase improved my understanding of external reconnaissance, service enumeration, technology fingerprinting and attack-surface identification.
