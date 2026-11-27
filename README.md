# Password Cracking — Week 3 Project

A controlled cybersecurity lab covering password recovery from supplied password-protected PDFs using **John the Ripper / Johnny** and **Networkwalks tools**.

> **Educational lab only:** Every test in this repository was performed against the files supplied with the training assignment. Do not use these techniques against systems or files without explicit authorization.

## Project objectives

- Understand how a password-protected PDF produces a crackable `$pdf$...` representation.

- Extract PDF encryption hashes for authorized testing.

- Practice a wordlist-based recovery workflow with John the Ripper / Johnny.

- Practice the Networkwalks Hash Calculator and Password Cracker workflow.

- Validate a recovered password by opening the original protected PDF.

- Document the process with reproducible evidence and screenshots.

## Lab modules

| Module | Technique | Target | Result |
| --- | --- | --- | --- |
| [W3-PM1 — JTR / Johnny](W3-PM1-JTR.md) | PDF hash extraction and wordlist recovery | `My Locked PDF1.pdf` | `good-luck` |
| [W3-PM2 — Networkwalks Tools](W3-PM2-Networkwalks.md) | Networkwalks PDF hash and password-recovery workflow | `My Locked PDF1 (for NW Tools Lab WK3-PM2).pdf` | `password1` |

## Tools and technologies

| Tool | Purpose |
| --- | --- |
| John the Ripper / Johnny | Test candidate passwords against the extracted PDF hash. |
| PDF-to-John extractor | Convert PDF encryption metadata into `$pdf$...` format. |
| Networkwalks Hash Calculator | Extract a crackable hash from a password-protected PDF. |
| Networkwalks Password Cracker | Test the extracted hash using the lab recovery workflow. |
| PDF reader / `qpdf` | Verify that the recovered password opens the protected file. |

## Workflow summary

1. Preserve the supplied encrypted PDF as the original evidence file.

1. Extract the PDF hash and save it as a text file.

1. Load the hash into the authorized recovery workflow.

1. Record the candidate password returned by the tool.

1. Validate the candidate by decrypting or opening the original PDF.

1. Capture the result and document the security lesson.

## Findings

Both files were recoverable because the lab passwords were weak or predictable candidates. PM1 recovered `good-luck`; PM2 recovered `password1`. Successful decryption confirmed both findings.

The important defensive lesson is that access to an encrypted file plus a common password candidate list can make weak passwords recoverable. Production environments should use long, unique passphrases, password managers, multi-factor authentication, and appropriate file-access controls.

## Evidence

- [PM1 JTR / Johnny-style evidence](evidence/pm1-johnny-jtr.png)

- [PM2 Networkwalks evidence](evidence/pm2-networkwalks-jtr-style.png)

- [Decryption verification](evidence/decryption-verification.png)

- [PM1 opened-page verification](evidence/pm1-unlocked-page.png)

- [PM2 opened-page verification](evidence/pm2-unlocked-page.png)

- [PM1 extracted hash](hashes/pm1-pdf-hash.txt)

- [PM2 extracted hash](hashes/pm2-pdf-hash.txt)

- [Detailed project report](reports/WEEK3-REPORT.md)

- [LinkedIn post draft](linkedin-post.md)

## Screenshot note

The JTR-style evidence images are recreated evidence views based on the Johnny/JTR screenshots included in the supplied lab manual. The original screenshots were used as the visual reference for the application layout and workflow. The desktop background was cleaned up, while the underlying findings were validated against the supplied PDFs.

## Author

**Mohamed Zouari**
Cybersecurity learner | Ethical hacking and network security

## Disclaimer

This project is for educational and authorized lab use only. Password-recovery tools must only be used against files and systems that you own or have explicit permission to test.
