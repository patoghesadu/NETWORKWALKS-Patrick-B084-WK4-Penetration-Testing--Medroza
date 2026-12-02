# NETWORKWALKS-PATRICK-B084-WK4-PM-PENTEST-MEDIROZA
> Week 4 Black-Box Penetration Testing Project | Networkwalks Cybersecurity Internship | B084


# PENETRATION TESTING REPORT — MEDIROZA HOSPITAL

A detailed black-box penetration testing report covering the key findings, including initial access, offline password recovery, exposure of sensitive data, and recommended security measures to strengthen healthcare infrastructure.


⚠️ Disclaimer

This project was carried out as part of my cybersecurity training with the Networkwalks Cybersecurity Internship program.

All testing activities were performed on the approved training target, Mediroza General Hospital, strictly within the scope of the authorized learning environment.

The tools, commands, and techniques shared in this repository are intended for learning and educational purposes only. They should never be used to test or access any website, network, application, system, or data without the owner's clear permission.

I have also taken steps to protect sensitive information by removing or hiding confidential details discovered during the assessment. Only information relevant to the project, its findings, and the knowledge gained has been included in this public repository.
---


🎯 Project Overview

This project presents a detailed black-box penetration testing assessment carried out on the simulated Mediroza General Hospital environment as part of Week 4 of the Networkwalks Cybersecurity Internship (Batch B084).

The exercise was conducted in a controlled and authorized training environment, following a structured penetration testing approach. It covered several stages of the assessment, including reconnaissance, enumeration, initial access, data security testing, analysis of critical security exposures, and the preparation of a professional penetration testing report.

The project highlights the practical skills gained during the exercise, the security issues identified, and recommendations for improving the overall security of healthcare systems.

The engagement was completed across four milestones:

| Milestone | Objective | Status |
|---|---|---|
| M1 – Initial Access | Recon the target and retrieve 3 confidential (encrypted) patient PDF reports | ✅ Complete |
| M2 – Data Extraction | Crack the encryption on all 3 retrieved PDFs | ✅ Complete |
| M3 – Critical Exposure | Find a further critical data exposure on the server | ✅ Complete |
| M4 – Reporting | Write a full professional penetration testing report | ✅ Complete |

🛠️ Tools & Technologies

The following tools and technologies were used where applicable during the assessment:

Tool| Purpose
WHOIS| Domain and registration information gathering
nslookup| DNS information and resolution
WhatWeb| Web technology fingerprinting
Gobuster| Directory and resource enumeration
ffuf| Web content discovery and fuzzing
curl| HTTP requests and response analysis
sqlmap| Authorized SQL injection testing
Networkwalks hash Calculator| PDF password hash extraction
John the Ripper| Password security testing
pdfcrack| Authorized PDF password testing
ExifTool| Metadata analysis
qpdf| PDF inspection and processing
pdftotext| Text extraction from PDF documents

«Tool usage was limited to the authorized training environment.»

---

🔍 M1 — Reconnaissance & Initial Access

Profiled the domain with WHOIS, nslookup, and WhatWeb, then enumerated directories/file. This led to discovering and accessing a restricted patient portal exposing 3 encrypted, downloadable pathology PDF reports.

<img width="480" height="473" alt="Whois" src="https://github.com/user-attachments/assets/c93b4050-a343-41a7-a97b-8b1958af8427" />

Recon

---

<img width="649" height="290" alt="Dnsrecon -d" src="https://github.com/user-attachments/assets/0234e928-1ade-43a4-83dc-b8d0856adf1a" />

Directory Enumeration

---


Patient portal access:
<img width="878" height="380" alt="Lap reports" src="https://github.com/user-attachments/assets/51f3f4ea-67a9-486e-acc2-4a95cd62a8db" />



Full step-by-step evidence 

---

 ## 🔍 M2 — Password Cracking

Extracted PDF hashes with `(https://networkwalks.com/hash-calculator/)`with password Cracker https://networkwalks.com/password-cracker/

Two PDF files were successfully tested using a small curated wordlist, while the third required a larger wordlist.

<img width="721" height="407" alt="Password Cracker1" src="https://github.com/user-attachments/assets/96bc2a85-51b2-40e7-ba50-4e37123baa22" />
<img width="679" height="385" alt="Password cracker2" src="https://github.com/user-attachments/assets/b604c845-59d7-4030-a842-2129c8f18624" />
<img width="686" height="385" alt="Password Cracker3" src="https://github.com/user-attachments/assets/ad7fc0c5-521b-4e0c-be8e-2a59efa7b40d" />

**Lesson learned:** When one password-cracking tool encounters a file-format or parser compatibility issue, switching to an alternative tool designed for the target file format can help validate the finding.

Evidence of Patient Report
<img width="692" height="436" alt="Evidence of cracked1" src="https://github.com/user-attachments/assets/a1f2d57e-e6bb-4e2b-8904-9e8d400b008f" />
<img width="685" height="440" alt="Evidence of cracked2" src="https://github.com/user-attachments/assets/4fe85320-9aa6-4503-8209-f2b2257a5d5e" />
<img width="684" height="438" alt="Evidence of cracked3" src="https://github.com/user-attachments/assets/5d5dc987-4096-44bd-b03a-6efad8f23a8f" />


 🔍 M3 — Critical Data Exposure

I used ExifTool to examine the metadata of the decrypted PDF files. During the review, I noticed an internal comment in one of the documents that mentioned a backup directory left behind after a website migration. I followed up on this discovery and found that directory listing was enabled, allowing access to the directory's contents. Among the files was an internal database backup containing staff records and shareholder/equity information. These were the two main data sets I was expected to identify during this stage of the assessment.

<img width="407" height="281" alt="Exiftool3" src="https://github.com/user-attachments/assets/f8f54f9e-89c8-44a9-8fd5-ba84203a0960" />
<img width="827" height="383" alt="Metadata" src="https://github.com/user-attachments/assets/15fc4c8d-1694-45f6-97c5-1271a5b6351e" />

Lesson learned: Document metadata is an underrated recon surface — a single forgotten comment field can reveal a much larger security exposure.

{Redacted evidence of the extracted salary/shareholder data 

<img width="593" height="317" alt="Employee Salary" src="https://github.com/user-attachments/assets/c202b08f-011b-4758-90cd-c0cba5e9a0b0" />
<img width="580" height="329" alt="Stakeholders&#39; Salary" src="https://github.com/user-attachments/assets/f21f7552-0e92-430e-afed-96359badcaae" />

---

📄 M4 — Professional Penetration Testing Report

Objective

Milestone 4 documents the complete penetration-testing engagement in a professional security assessment report.

The report includes:

- Executive Summary
- Scope
- Methodology
- Tools Used
- Assessment Timeline
- Technical Findings
- Evidence
- Risk Classification
- Business Impact
- Technical Impact
- Remediation Recommendations
- Conclusion

Final Reports
[Download Penetration Testing Report (PDF)](B083_Week4_Penetration_Testing_Report_COMPLETE.pdf)

---


📊 Key Findings (Summary)
| # | Finding | Risk |
|---|---|---|
| 1 | Weak/absent access control on the patient portal | 🔴 Critical |
| 2 | Trivially weak passwords protecting encrypted patient PDFs | 🔴 Critical |
| 3 | Sensitive internal comments left in document metadata | 🟠 High |
| 4 | Legacy backup directory publicly exposed with directory listing enabled | 🔴 Critical |
(Full evidence, screenshots, and remediation steps are in the report PDF — sensitive raw

«Risk classifications above are documented for the training assessment and should be interpreted together with the detailed evidence and impact analysis in the final report.»

---

🔎 Finding 1 — Access Control Exposure

Description

A weakness in access-control enforcement was identified during the authorized assessment.

The issue demonstrated that resources intended to have restricted access could potentially be accessed without sufficient authorization controls.

Potential Impact

Depending on the exposed resource, improper access control could result in:

- Unauthorized information disclosure
- Exposure of patient-related information
- Privacy violations
- Unauthorized resource access
- Increased attack surface

Recommendation

Implement strong server-side authorization controls and ensure that every sensitive endpoint verifies the user's authentication and authorization status before returning protected resources.

---

🔎 Finding 2 — Weak Protection of Encrypted Documents

Description

Protected documents were subjected to authorized password-security testing.

The assessment demonstrated the importance of using strong, unique passwords and appropriate cryptographic protection for sensitive documents.

Potential Impact

Weak document passwords may allow unauthorized individuals to recover sensitive information if encrypted files are obtained.

Recommendation

- Use strong, randomly generated passwords.
- Avoid predictable passwords.
- Use modern encryption standards.
- Apply appropriate key-management practices.
- Avoid distributing sensitive files through publicly accessible locations.
- Monitor access to protected documents.

---

🔎 Finding 3 — Sensitive Metadata Exposure

Description

Document metadata was reviewed during the assessment.

Metadata can unintentionally reveal internal information about documents, users, systems, workflows or organizational processes.

Potential Impact

Metadata exposure may assist attackers during reconnaissance and provide additional information about the target environment.

Recommendation

Organizations should:

- Remove unnecessary metadata before publishing files.
- Establish document-sanitization procedures.
- Review files before external distribution.
- Use automated metadata-cleaning processes where appropriate.
- Include metadata review in secure document-handling policies.

---

🔎 Finding 4 — Legacy / Backup Resource Exposure

Description

The assessment investigated potentially exposed legacy or backup resources within the authorized environment.

Legacy resources should not remain publicly accessible after migration or deployment changes.

Potential Impact

Exposed backup files or directories can potentially disclose:

- Application information
- Configuration information
- Database content
- Internal documentation
- User information
- Organizational information

Recommendation

- Remove unnecessary backup files from public directories.
- Disable directory listing.
- Store backups outside publicly accessible web roots.
- Apply strict access controls.
- Encrypt sensitive backups.
- Regularly audit legacy resources.
- Include backup exposure checks in deployment procedures.

---

## 💬 Troubleshooting Note

During Milestone 2, `pdf2john` was used to extract the password hashes from the encrypted PDF files for testing with John the Ripper. However, John the Ripper returned:

`No password hashes loaded`

even though PDF support was available.

Instead of repeatedly troubleshooting the same hash-parser issue, the testing approach was changed to `pdfcrack`, which works directly against the PDF file without requiring an intermediate hash file.

This alternative approach successfully validated the password security of the authorized test PDFs.

**Lesson learned:** When a security tool encounters a file-format or parser compatibility issue, verify the tool configuration first and then consider an alternative tool designed to work directly with the target file format.

---
🧪 Evidence Handling

All evidence collected during the engagement was handled according to the requirements of the training exercise.

Evidence was categorized into:

Reconnaissance Evidence
Enumeration Evidence
Access Evidence
Security Testing Evidence
Metadata Evidence
Exposure Evidence
Reporting Evidence

Sensitive information was redacted before being placed in the public GitHub repository.

---

🛡️ Remediation Summary

The following security improvements are recommended:

Access Control

- Implement server-side authorization.
- Apply least-privilege principles.
- Restrict sensitive endpoints.
- Test authorization controls regularly.

Data Protection

- Use strong encryption.
- Use strong passwords.
- Protect encryption keys.
- Avoid storing sensitive files in public locations.

Web Security

- Disable unnecessary directory listing.
- Remove legacy files.
- Remove unused endpoints.
- Regularly perform web-content discovery during security assessments.

Metadata Security

- Sanitize documents before external distribution.
- Remove unnecessary comments and internal information.
- Establish secure document-handling procedures.

Backup Security

- Store backups outside the public web directory.
- Encrypt backups.
- Restrict backup access.
- Monitor backup storage.
- Regularly remove obsolete backup files.

---


---

📝 Lessons Learned

This Week 4 assessment provided practical experience in:

- Performing structured reconnaissance
- Understanding web application attack surfaces
- Enumerating web resources
- Identifying access-control weaknesses
- Performing authorized password-security testing
- Analyzing document metadata
- Investigating legacy resources
- Handling sensitive security evidence
- Redacting confidential information
- Assigning risk levels
- Writing professional penetration-testing reports

A major lesson from the engagement was that security weaknesses are often connected.

A seemingly small exposure, such as an overlooked file, metadata field or legacy resource, can provide additional information that helps identify more significant security risks.

---

💡 Security Best Practices

Organizations should continuously:

1. Review public-facing assets.
2. Enforce strong authentication and authorization.
3. Protect sensitive documents.
4. Remove unnecessary metadata.
5. Secure backup files.
6. Disable directory listing where unnecessary.
7. Remove legacy resources.
8. Monitor exposed services.
9. Conduct regular vulnerability assessments.
10. Perform authorized penetration testing.

---

🎓 Internship Information

Program: Networkwalks Cybersecurity Internship
Batch: B083
Week: 04
Project: Full Black-Box Penetration Testing
Target: Mediroza General Hospital
Participant: Rutuja Medhekar

---

👩‍💻 Author

Rutuja Medhekar

Cybersecurity Intern
Networkwalks Cybersecurity Internship
Batch B083
🔗 LinkedIn: (https://lnkd.in/p/dsyk4jQG)

---

📌 Project Status

Component| Status
Reconnaissance| ✅ Completed
Enumeration| ✅ Completed
Initial Access| ✅ Completed
Data Security Testing| ✅ Completed
Metadata Analysis| ✅ Completed
Critical Exposure Analysis| ✅ Completed
Evidence Collection| ✅ Completed
Risk Assessment| ✅ Completed
Remediation Planning| ✅ Completed
Professional Report| ✅ Completed
README Documentation| ✅ Completed

---

⚠️ Responsible Disclosure & Ethics

This repository is intended strictly for educational and cybersecurity training purposes.

The techniques demonstrated here should only be performed:

- Against systems you own;
- Against systems for which you have explicit authorization; or
- Within a controlled cybersecurity training/laboratory environment.

Unauthorized access, data extraction, password attacks, vulnerability exploitation, or testing against third-party systems may be illegal and may cause real-world harm.

Always obtain explicit permission before performing security testing.

---

⭐ Final Note

This project demonstrates the practical application of penetration-testing concepts learned during Week 4 of the Networkwalks Cybersecurity Internship.

The engagement follows a structured approach from:

Reconnaissance → Enumeration → Initial Access → Security Testing → Exposure Analysis → Risk Assessment → Remediation → Professional Reporting

---

© 2026 Rutuja Medhekar | Networkwalks Cybersecurity Internship | Batch B083


