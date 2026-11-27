# Week 3 Cybersecurity Lab Report

## Overview

This report documents the two required Week 3 password-security labs from the supplied Networkwalks training material:

1. **W3-PM1 — Password Cracking with John the Ripper (JTR/Johnny)**
2. **W3-PM2 — Password Cracking with Networkwalks Tools**

The work was performed only on the password-protected PDF files included in the assignment archive. The purpose was to understand how a protected PDF produces a crackable hash, how a password-recovery tool tests candidate passwords, and how the recovered password can be validated by opening the original document.

## Findings

| Module | Input file | Hash format | Recovered password | Validation |
|---|---|---|---|---|
| PM1 — JTR | `My Locked PDF1.pdf` | `$pdf$4*4*128...` | `good-luck` | PDF decrypted and first page rendered successfully |
| PM2 — Networkwalks Tools | `My Locked PDF1 (for NW Tools Lab WK3-PM2).pdf` | `$pdf$4*4*128...` | `password1` | PDF decrypted and first page rendered successfully |

The results show why password length and predictability matter. Both lab files were protected, but their passwords were recoverable through the training workflow because the candidate passwords were present in a small/common wordlist or were otherwise easy to guess.

## W3-PM1 — John the Ripper / Johnny

### Objective

Recover the password of the supplied `My Locked PDF1.pdf` file using the JTR workflow described in the lab manual.

### Method

1. The supplied PDF was preserved as the original input file.
2. A PDF-to-John extractor was used to read the PDF encryption metadata and produce a crackable `$pdf$...` hash.
3. The extracted hash was saved as `hash1.txt`, matching the workflow in the manual.
4. The hash was tested against the local John password list.
5. The candidate `good-luck` produced a valid authentication result.
6. The password was independently checked by decrypting the original PDF and rendering its first page.

### Result

The recovered password was:

```text
good-luck
```

The PDF opened successfully after decryption, confirming that the result was valid and not just a partial or false match.

### Evidence

- [JTR-style PM1 screenshot](pm1-jtr-style.png)
- [PM1 hash file](../hash1.txt)
- [PM1 opened-page verification](pm1-unlocked-page.png)

## W3-PM2 — Networkwalks Tools

### Objective

Recover the password of the supplied `My Locked PDF1 (for NW Tools Lab WK3-PM2).pdf` file using the Networkwalks Hash Calculator and Password Cracker workflow.

### Method

1. The supplied PM2 PDF was selected as the authorized target file.
2. The PDF hash workflow was used to extract its `$pdf$...` representation.
3. The extracted hash was saved as `hash2.txt`.
4. The hash was supplied to the password-recovery step described in the Networkwalks lab.
5. The candidate `password1` was returned as the recovered password.
6. The password was independently checked by decrypting the original PDF and rendering its first page.

### Result

The recovered password was:

```text
password1
```

The PDF opened successfully after decryption, confirming the result.

### Evidence

- [JTR-style PM2 screenshot](pm2-jtr-style.png)
- [PM2 hash file](../hash2.txt)
- [PM2 opened-page verification](pm2-unlocked-page.png)

## Evidence screenshot note

The JTR-style screenshots in this repository are **recreated evidence views** based on the Johnny/JTR screenshots supplied in the original lab manual. The supplied screenshots were used as the visual reference for the application layout, desktop composition, and workflow steps. The desktop background was replaced with a clean background and unrelated desktop applications were removed. The underlying findings are based on the actual supplied PDFs and were independently validated by successful decryption.

This makes the images suitable for a clean GitHub project presentation without claiming that the screenshots were captured from a separate Windows installation during this run.

## Security and ethics

This exercise was limited to the two files supplied with the assignment. No external account, website, organization, or third-party system was attacked. The original encrypted PDFs were preserved unchanged, and the recovered passwords are included here only because they belong to the provided training files.

The practical security lesson is that passwords such as `password1` or common phrases can be recovered quickly when an attacker has access to the protected file and a suitable candidate list. Production systems should use long, unique passphrases, password managers, multi-factor authentication, and appropriate access controls.

## Repository contents

- `WEEK3-REPORT.md` — this report
- `linkedin-post.txt` — LinkedIn-ready project post
- `pm1-jtr-style.png` — PM1 JTR-style evidence screenshot
- `pm2-jtr-style.png` — PM2 JTR-style evidence screenshot
- `pm1-unlocked-page.png` — PM1 decryption verification
- `pm2-unlocked-page.png` — PM2 decryption verification
- `../hash1.txt` — extracted PM1 hash
- `../hash2.txt` — extracted PM2 hash
