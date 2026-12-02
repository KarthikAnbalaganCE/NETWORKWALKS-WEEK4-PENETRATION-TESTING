# NETWORKWALKS-WEEK4-PENETRATION-TESTING-B084

## WEEK4-PENETRATION TESTING and VULNERABILITY ASSESMENT

**A cybersecurity assessment and documentation project completed as part of the NETWORKWALKS Cybersecurity Internship – Batch B084. This project covers reconnaissance, web application observations, portal review, PDF security concepts, evidence management, and professional penetration-testing reporting in a controlled training environment.**

This repository documents my Week 4 practical cybersecurity project as part of my internship at Networkwalks.

The project involved an authorized black-box penetration-testing exercise against the assigned target, https://medirozahospital.com, focusing on reconnaissance, web enumeration, authentication testing, PDF password cracking, and metadata analysis.

**Scope and Authorization:** Testing was restricted to the assigned target under written authorization. Activities outside the defined scope, social engineering, and denial-of-service testing were excluded.

## Objectives

- Perform reconnaissance and web enumeration.
- Identify exposed directories and authentication weaknesses.
- Test the assigned login functionality.
- Investigate patient portal access and available PDF reports.
- Extract PDF hashes and recover report passwords.
- Decrypt the assigned PDF reports.
- Examine PDF metadata for additional investigation clues.
- Document findings and remediation recommendations.

## Tools Used

- Kali Linux
- cURL
- WHOIS
- DNSRecon
- NSLookup
- WhatWeb
- wafw00f
- Nmap/Zenmap
- Networkwalks Hash Calculator
- Networkwalks Password Cracker
- John the Ripper (JTR)
- qpdf
- ExifTool
- GitHub

## Methodology

The project followed these stages:

1. Reconnaissance
2. Web and directory enumeration
3. Authentication and SQL injection testing
4. Patient portal investigation
5. PDF hash extraction and password cracking
6. PDF decryption
7. Metadata analysis
8. Risk assessment and documentation


## There's two modules
## Module 1 — Initial Access and Web Testing
## Module 2 — PDF Password Cracking and Metadata Analysis




## Findings and Risk Ratings

| ID | Finding | Risk |
|---|---|---|
| F-01 | Username enumeration | Medium |
| F-02 | SQL injection authentication bypass | Critical |
| F-03 | Patient PDF report accessibility | High |
| F-04 | Weak PDF passwords | High |
| F-05 | Sensitive PDF metadata disclosure | Medium |
| F-06 | Exposed old directory listing | To be assessed |

Risk ratings are based on the observations from the assigned project.

## Recommendations and Remediation

- **Prevent username enumeration:** Use consistent authentication error messages.
- **Fix SQL injection:** Implement parameterized queries and prepared statements.
- **Strengthen access controls:** Restrict access to confidential patient reports.
- **Improve PDF protection:** Use strong passwords and secure credential management.
- **Remove sensitive metadata:** Sanitize document metadata before publishing files.
- **Secure directory access:** Disable unnecessary directory listing.
- **Protect database backups:** Store backup files outside publicly accessible web directories.

## Executive Summary

The Week 4 assessment involved reconnaissance, web enumeration, authentication testing, SQL injection investigation, PDF password recovery, and metadata analysis.

The assessment identified potential security weaknesses related to authentication, document protection, and publicly accessible web resources.

## Conclusion

This project provided practical experience with black-box penetration testing, reconnaissance, web enumeration, authentication testing, PDF password cracking, metadata analysis, evidence collection, and remediation planning.

## Acknowledgement

Thanks to **NETWORKWALKS** and **Waqas Karim (CCIE)** for the learning opportunity and guidance through the cybersecurity internship.

## Disclaimer

This repository is for educational and authorized assessment documentation. All activities must remain within the written scope and rules of the training engagement. Sensitive information must not be disclosed. Only evidence-backed observations are presented; unverified outcomes are explicitly labeled.


## KARTHIK ANBALAGAN
