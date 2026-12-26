# PENETRATION-TESTING-REPORT-MEDIROZA-GENERAL-HOSPITAL
NETWORKWALKS | CYBERSECURITY &amp; ETHICAL HACKING INTERNSHIP

**CONFIDENTIAL – FOR AUTHORISED PERSONNEL ONLY**

| Report Details       | Information                                                  |
| -------------------- | ------------------------------------------------------------ |
| **Pentester**        | Prudence Selasi Dela-Boso                                    |
| **Batch**            | B082                                                         |
| **Programme**        | NetworkWalks Cybersecurity Internship                        |
| **Client/Target**    | Mediroza General Hospital                                    |
| **Target URL**       | [https://medirozahospital.com](https://medirozahospital.com) |
| **Assessment Type**  | Black-Box Penetration Testing                                |
| **Project Duration** | Week 4                                                       |
| **Report Date**      | 06/12/2026                                                   |
| **Authorization**    | Authorized educational assessment under NetworkWalks         |

---

## 1. Executive Summary

As part of the Week 4 Cybersecurity and Ethical Hacking internship with NetworkWalks, a penetration test was conducted on Mediroza General Hospital's website to identify security weaknesses and assess the potential exposure of sensitive information.

The assessment focused on the hospital's publicly accessible web application, particularly its patient portal and exposed server directories.

The testing revealed several security vulnerabilities that could allow an unauthorized individual to access confidential information without valid login credentials.

The assessment began with reconnaissance, which revealed hidden directories through the website's `robots.txt` file. Further investigation uncovered a patient login portal with username enumeration and SQL injection vulnerabilities. These weaknesses allowed authentication to be bypassed, granting access to three encrypted patient lab reports.

The assessment continued by examining the encryption protecting the downloaded reports. The passwords protecting the PDF files were weak enough to be recovered through wordlist-based password testing.

Further investigation of the PDF metadata revealed information pointing to an old backup directory on the server. This directory was publicly accessible and contained an unprotected SQL database backup. The backup exposed confidential hospital staff salary records and shareholder information.

A total of **7 security findings** were identified:

- **3 Critical**
- **2 High**
- **2 Medium**

The findings demonstrate significant weaknesses in authentication, file protection, information disclosure and backup management.

Immediate attention is recommended, particularly for the SQL injection vulnerability and the publicly accessible backup directory, as these present the greatest risks to the confidentiality of the hospital's information.

---

## 2. Scope and Methodology

### 2.1 Scope of Assessment

The assessment focused on the following target:

- **In-scope:** [https://medirozahospital.com](https://medirozahospital.com)
- **Areas examined:**
  - Publicly accessible website information.
  - Patient login portal.
  - Patient report directory.
  - PDF file protection and metadata.
  - Publicly accessible backup directory.
  - Exposed database backup.

### 2.2 Tools Used

The following tools and resources were used during the assessment:

| Tool                          | Purpose                                                                           |
| ----------------------------- | --------------------------------------------------------------------------------- |
| Kali Linux                    | Environment used for cybersecurity testing                                        |
| Curl                          | Retrieved the website's robots.txt file during reconnaissance                     |
| Web Browser                   | Accessed and examined the patient login portal and exposed directories            |
| NetworkWalks Hash Calculator  | Generated hashes from encrypted PDF files                                         |
| NetworkWalks Password Cracker | Tested PDF password hashes against wordlists                                      |
| JTR Wordlist                  | Provided a larger wordlist for password testing                                   |
| qpdf                          | Decrypted password-protected PDF files                                            |
| ExifTool                      | Examined metadata contained in PDF documents                                      |
| wget                          | Retrieved the exposed SQL database backup                                         |
| Text Editor / ChatGPT         | Assisted in reviewing and presenting the SQL database contents in readable tables |

### 2.3 Testing Methodology

The assessment followed three main milestones:

**Milestone 1: Initial Access**

- Conducted reconnaissance using the website's `robots.txt` file.
- Identified hidden directories and located the patient login page.
- Tested the login page for username enumeration.
- Identified an SQL injection vulnerability.
- Confirmed that authentication could be bypassed.
- Accessed and retrieved the three patient report files.

**Milestone 2: Cracking the Encryption**

- Generated hashes from the downloaded PDF files.
- Tested the first two reports using the password cracker's built-in wordlist.
- Used the JTR wordlist when the initial wordlist could not recover the third report's password.
- Recovered the passwords protecting all three reports.
- Created an unlocked copy of the third report for further analysis.

**Milestone 3: Deep Reconnaissance**

- Examined the PDF metadata using ExifTool.
- Identified information pointing to an old backup directory.
- Connected the metadata information to the directory previously discovered during reconnaissance.
- Found an exposed SQL database backup.
- Retrieved and reviewed the database contents.
- Identified confidential staff salary and shareholder information.
- Connected the metadata information to the corresponding staff record.

### 2.4 Limitations

The assessment was limited to the specified target website and the activities covered in the Week 4 practical exercise.

No additional limitations were documented in the supplied solution.

---

## 3. Findings and Evidence of Vulnerabilities

Seven security findings were identified during the assessment. They are presented below according to their respective milestones.

### Finding 1: Username Enumeration on the Patient Login Page

**Milestone:** M1 – Initial Access

**Risk Rating:** MEDIUM

**Affected Location:** `patient/login.php`

**Description:**

During the examination of the patient login page, different responses were observed when testing an invalid username and an existing username.

The application returned a message indicating that a username could not be found when an invalid username was entered. However, when the username `admin` was tested with an incorrect password, the application returned a different response indicating that the password was incorrect.

This difference revealed that the `admin` account existed on the system.

The application therefore disclosed information about valid user accounts through its login error messages.

**Evidence:**
![alt text](https://github.com/PrudenceSelasiDela-Boso/PENETRATION-TESTING-REPORT-MEDIROZA-GENERAL-HOSPITAL/blob/main/3%20user%20not%20found.png)
![alt text](https://github.com/PrudenceSelasiDela-Boso/PENETRATION-TESTING-REPORT-MEDIROZA-GENERAL-HOSPITAL/blob/main/4%20user%20as%20admin.png)
![alt text](https://github.com/PrudenceSelasiDela-Boso/PENETRATION-TESTING-REPORT-MEDIROZA-GENERAL-HOSPITAL/blob/main/5%20incorrect%20password.png)

**Impact:**

- An unauthorized individual could identify valid usernames.
- The information could make subsequent attempts to compromise user accounts easier.
- The vulnerability weakens the confidentiality of account information.

---

### Finding 2: SQL Injection Authentication Bypass

**Milestone:** M1 – Initial Access

**Risk Rating:** CRITICAL

**Affected Location:** `patient/login.php`

**Description:**

Further testing of the patient login page revealed an SQL injection vulnerability.

When a single quotation mark was entered into the username field, the application returned a database syntax error. This indicated that user input was being handled insecurely within the database query.

Further testing confirmed that the login authentication mechanism could be bypassed through SQL injection.

The successful bypass granted access to the patient portal without valid login credentials. Once inside, three patient lab reports were visible and available for download.

**Evidence:**
![alt text](https://github.com/PrudenceSelasiDela-Boso/PENETRATION-TESTING-REPORT-MEDIROZA-GENERAL-HOSPITAL/blob/main/7%20by%20pass%20login.png)

**Impact:**

- Authentication controls could be bypassed.
- Unauthorized access to the patient portal was achieved.
- Three confidential patient lab reports became accessible.
- Patient information was exposed without valid credentials.

---

### Finding 3: Patient PDF Reports Accessible After Authentication Bypass

**Milestone:** M1 – Initial Access

**Risk Rating:** HIGH

**Affected Location:** `patient/reports/`

**Description:**

Following the successful login bypass, three patient lab report files were accessible through the patient portal.

Although the files were password-protected, they could still be retrieved from the portal without legitimate authentication.

This demonstrated that the application did not adequately prevent unauthorized users from accessing confidential patient documents.

**Evidence:**
![alt text](https://github.com/PrudenceSelasiDela-Boso/PENETRATION-TESTING-REPORT-MEDIROZA-GENERAL-HOSPITAL/blob/main/8%20login%20successful.png)

**Impact:**

- Confidential patient documents were accessible following the authentication bypass.
- Sensitive health information was placed at risk.
- File-level password protection did not compensate for the application's broken access controls.

---

### Finding 4: Weak Password Protection on Patient PDF Reports

**Milestone:** M2 – Crack the Encryption

**Risk Rating:** HIGH

**Affected Location:** `patient_report_*.pdf`

**Description:**

The three patient lab reports retrieved from the portal were protected using password-based PDF encryption.

However, the passwords were not sufficiently strong to resist wordlist-based password testing.

The assessment involved generating hashes for the encrypted PDF files and submitting them to the NetworkWalks Password Cracker.

The built-in wordlist successfully recovered the passwords for the first and second reports.

The initial wordlist did not recover the password for the third report. A larger JTR wordlist was subsequently used, which successfully recovered the remaining password.

The recovered passwords allowed the encrypted PDF files to be decrypted using qpdf.

**Evidence:**
![alt text](https://github.com/PrudenceSelasiDela-Boso/PENETRATION-TESTING-REPORT-MEDIROZA-GENERAL-HOSPITAL/blob/main/10%20pdf%201%20password.png)
![alt text](https://github.com/PrudenceSelasiDela-Boso/PENETRATION-TESTING-REPORT-MEDIROZA-GENERAL-HOSPITAL/blob/main/12%20pdf%202%20password.png)
![alt text](https://github.com/PrudenceSelasiDela-Boso/PENETRATION-TESTING-REPORT-MEDIROZA-GENERAL-HOSPITAL/blob/main/14%20pdf%203%20password.png)


**Impact:**

- Password protection on the reports could be defeated.
- The contents of all three patient lab reports were recovered.
- Confidential health information was exposed.
- Weak file passwords significantly reduced the effectiveness of the encryption.

---

### Finding 5: Sensitive Information Disclosure Through PDF Metadata

**Milestone:** M3 – Deep Reconnaissance

**Risk Rating:** MEDIUM

**Affected Location:** `patient_report_3.pdf`

**Description:**

After obtaining an unlocked copy of the third patient report, ExifTool was used to examine its metadata.

The metadata contained additional information about the document, including:

- **Author:** j.malik
- **Comments:** A note indicating that a database backup had been moved to the `/old` directory before a site migration and should not be deleted.

This information provided an important clue about a potentially forgotten backup directory on the hospital's server.

The discovery demonstrated how information embedded in documents can unintentionally reveal internal system details.

**Evidence:**
![alt text](https://github.com/PrudenceSelasiDela-Boso/PENETRATION-TESTING-REPORT-MEDIROZA-GENERAL-HOSPITAL/blob/main/16%20%20exiftool.png)


**Impact:**

- Internal information about the hospital's file management was exposed.
- The metadata revealed the existence and location of an old database backup.
- Information intended for internal use could assist further reconnaissance.

---

### Finding 6: Exposed Backup Directory With Directory Listing Enabled

**Milestone:** M3 – Deep Reconnaissance

**Risk Rating:** CRITICAL

**Affected Location:** `/old/`

**Description:**

During the initial reconnaissance, the website's `robots.txt` file revealed the existence of an `/old` directory.

The directory was revisited during deep reconnaissance after information from the PDF metadata pointed to the same location.

Further examination revealed that directory listing was enabled. This allowed the contents of the directory to be viewed through a web browser without authentication.

The directory contained a database backup file named:

`mediroza_db_backup_2019.sql`

The presence of this file in a publicly accessible directory exposed information that should have been restricted to authorized personnel.

**Evidence:**

**1. Directory Discovered During Reconnaissance**
![alt text](https://github.com/PrudenceSelasiDela-Boso/PENETRATION-TESTING-REPORT-MEDIROZA-GENERAL-HOSPITAL/blob/main/1%20robots.txt%20disallowed.png)

**2. The /old directory contained a .sql file, a database backup in raw text format containing the SQL commands used to recreate tables and insert data.**
![alt text](https://github.com/PrudenceSelasiDela-Boso/PENETRATION-TESTING-REPORT-MEDIROZA-GENERAL-HOSPITAL/blob/main/17%20open%20backup%20file.png)


**Impact:**

- Internal backup files were publicly accessible.
- Unauthorized individuals could identify files stored in the directory.
- The exposed directory created an opportunity for confidential database information to be retrieved.
- Sensitive hospital information was placed at significant risk.

---

### Finding 7: Exposure of Confidential Staff Salary and Shareholder Information

**Milestone:** M3 – Deep Reconnaissance

**Risk Rating:** CRITICAL

**Affected Location:** `old/mediroza_db_backup_2019.sql`

**Description:**

The database backup file discovered in the exposed `/old` directory was accessible without authentication.

The file was downloaded for examination and found to contain SQL database records, including information relating to hospital employees and shareholders.

The database contained:

- Hospital staff names.
- Job titles and departments.
- Monthly salary information.
- Shareholder names.
- Shareholding percentages.
- Share classes.
- Other personal and contact information.

Further examination of the database revealed a connection between the PDF metadata and the staff records.

The author identified in the PDF metadata matched an individual in the staff database who was listed as the IT Systems Administrator. This connection helped establish the relationship between the metadata clue and the exposed backup.

**Evidence:**
![alt text](https://github.com/PrudenceSelasiDela-Boso/PENETRATION-TESTING-REPORT-MEDIROZA-GENERAL-HOSPITAL/blob/main/18%20mediroza-old-sql-opened.png)


**Impact:**

- Confidential employee salary information was exposed.
- Shareholder identities and ownership information were accessible.
- Personal and contact information contained in the database was exposed.
- The confidentiality of internal hospital business records was compromised.
- The exposure could create privacy, financial and reputational risks for the hospital.

---

## 4. Findings Summary and Risk Ratings

The assessment identified seven vulnerabilities across the patient portal, PDF documents and backup directory.

| # | Vulnerability                                                                    | Affected Location                 | Milestone | Risk     |
| - | -------------------------------------------------------------------------------- | --------------------------------- | --------- | -------- |
| 1 | Username enumeration on login page                                               | `patient/login.php`               | M1        | MEDIUM   |
| 2 | SQL injection authentication bypass                                              | `patient/login.php`               | M1        | CRITICAL |
| 3 | Patient PDF reports accessible after login bypass                                | `patient/reports/`                | M1        | HIGH     |
| 4 | Weak passwords protecting encrypted PDF files                                    | `patient_report_*.pdf`            | M2        | HIGH     |
| 5 | Sensitive information disclosed through PDF metadata                             | `patient_report_3.pdf`            | M3        | MEDIUM   |
| 6 | Exposed backup directory with directory listing enabled                          | `/old/`                           | M3        | CRITICAL |
| 7 | Confidential staff salary and shareholder information exposed in database backup | `old/mediroza_db_backup_2019.sql` | M3        | CRITICAL |

### Risk Distribution

\<PRIVATE_PERSON>

- **Critical:** 3 findings
- **High:** 2 findings
- **Medium:** 2 findings
- **Low:** 0 findings

**Overall Assessment:** HIGH RISK

The results indicate that the website has significant security weaknesses, particularly in authentication and the protection of sensitive files and database backups.

---

## 5. Recommendations and Remediation

The following recommendations are proposed to address the identified vulnerabilities and improve the security of Mediroza General Hospital's website.

| # | Finding                      | Recommended Remediation                                                                                                                            |
| - | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 | Username enumeration         | Ensure the login page displays the same error message for incorrect usernames and passwords. Avoid revealing whether an account exists.            |
| 2 | SQL injection                | Implement parameterized queries or prepared statements. Ensure user input is never directly incorporated into SQL queries.                         |
| 3 | Patient PDF access           | Store patient reports outside publicly accessible directories and implement proper authentication and authorization checks before allowing access. |
| 4 | Weak PDF passwords           | Use strong, randomly generated passwords and appropriate encryption standards for sensitive documents.                                             |
| 5 | PDF metadata disclosure      | Remove unnecessary internal metadata from documents before making them available to users.                                                         |
| 6 | Exposed backup directory     | Disable directory listing, remove publicly accessible backup files and relocate backups to secure storage outside the web root.                    |
| 7 | Exposed database information | Encrypt database backups, restrict access to authorized personnel and establish secure backup management procedures.                               |

### General Security Recommendations

In addition to addressing the individual findings, the following measures are recommended:

- Conduct regular vulnerability assessments and penetration tests.
- Implement secure coding practices throughout the web application.
- Apply the principle of least privilege when granting access to sensitive information.
- Review access controls for patient records and internal hospital documents.
- Ensure sensitive information is encrypted both at rest and in transit.
- Establish proper procedures for storing, managing and deleting old database backups.
- Regularly review website directories for forgotten or publicly accessible files.
- Train relevant personnel on secure information and document management.

---

## 6. Conclusion

The Week 4 penetration testing exercise revealed several security weaknesses within Mediroza General Hospital's website, demonstrating how multiple vulnerabilities can combine to expose sensitive information.

The assessment began with a simple reconnaissance exercise that identified hidden website directories through the `robots.txt` file. Further investigation uncovered a patient login page vulnerable to username enumeration and SQL injection, allowing access to confidential patient reports without valid credentials.

Although the reports were password-protected, their weak passwords made it possible to recover their contents. Further examination of the PDF metadata revealed information pointing to an old backup directory that was also identified during the initial reconnaissance.

The exposed directory contained an unprotected SQL database backup with confidential employee salary records, shareholder information and other personal data.

The most significant findings were the SQL injection vulnerability and the publicly accessible backup directory, both of which created serious risks to the confidentiality of the hospital's information.

This assessment highlights the importance of secure authentication, proper access control, strong file encryption, metadata management and secure database backup practices.

Addressing these vulnerabilities should be a priority to reduce the risk of unauthorized access and protect the confidentiality of patient and internal hospital information.

---

## 7. Evidence Index

The following screenshots provide supporting evidence for the findings identified during the assessment.

| Screenshot                         | Related Finding | Description                                          |
| ---------------------------------- | --------------- | ---------------------------------------------------- |
| `robots.png`                       | 1, 6            | Hidden directories identified through robots.txt     |
| `username-enumeration.png`         | 1               | Different login responses revealing a valid username |
| `sql-injection-error.png`          | 2               | Database error confirming SQL injection              |
| `login-bypass.png`                 | 2               | Successful authentication bypass                     |
| `patient-portal-access.png`        | 2, 3            | Patient portal access and reports listed             |
| `patient-reports-listed.png`       | 3               | Three patient reports available in the portal        |
| `pdf-files-downloaded.png`         | 3               | Downloaded PDF files                                 |
| `pdf-locked.png`                   | 3, 4            | Password-protected PDF report                        |
| `hash-calculator.png`              | 4               | PDF hash generation                                  |
| `password-recovery.png`            | 4               | Password recovery for the first reports              |
| `jtr-wordlist.png`                 | 4               | JTR wordlist used for the third report               |
| `report-3-password-recovered.png`  | 4               | Successful password recovery                         |
| `pdf-decryption.png`               | 4               | Decryption of password-protected PDF                 |
| `pdf-metadata.png`                 | 5               | Metadata extracted from the third report             |
| `old-directory.png`                | 6               | Publicly accessible old directory                    |
| `sql-backup-file.png`              | 7               | Exposed SQL database backup                          |
| `sql-database-contents.png`        | 7               | Contents of the downloaded database                  |
| `metadata-database-connection.png` | 7               | Connection between metadata and staff records        |

---

## 8. Disclaimer

This report was prepared as part of the NetworkWalks Cybersecurity and Ethical Hacking Internship, Week 4 practical assessment.

The findings documented in this report are based on the supplied practical exercise and its results. The assessment was conducted for educational purposes under NetworkWalks' authorization.

The techniques and findings documented here must not be applied to any system without explicit written permission from its owner.

**END OF REPORT**

---

**Prepared by:** [Your Full Name]

**NetworkWalks Cybersecurity Internship – Batch B082**
