# W3-PM1 — Password Cracking with John the Ripper / Johnny

## Objective

Recover the password of the supplied `My Locked PDF1.pdf` file using the John the Ripper workflow described in the Week 3 lab manual.

## Procedure

1. Keep the supplied PDF unchanged as the original target.
2. Extract the PDF encryption metadata into a `$pdf$...` hash.
3. Save the result as `hash1.txt`.
4. Load the hash into Johnny / John the Ripper.
5. Start the password-recovery attack using a wordlist.
6. Validate the result by opening the original PDF.

Example workflow:

```bash
python3 pdf2john.py "My Locked PDF1.pdf" > hash1.txt
john hash1.txt
john --show hash1.txt
```

## Finding

The recovered password was:

```text
good-luck
```

The password was independently validated by decrypting the supplied PDF and rendering its first page.

## Evidence

![PM1 JTR evidence](https://private-us-east-1.manuscdn.com/sessionFile/80NuwX0wOLOODW29nHPjrl/sandbox/NgBRwC9o0VEEaOgq7VxHfY-images_1795774825598_na1fn_L2hvbWUvdWJ1bnR1L3dvcmsvYXNzaWdubWVudC9naXRodWItcmVwby9QYXNzd29yZC1DcmFja2luZy13ZWVrLTMtcHJvamVjdC9ldmlkZW5jZS9wbTEtam9obm55LWp0cg.png?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9wcml2YXRlLXVzLWVhc3QtMS5tYW51c2Nkbi5jb20vc2Vzc2lvbkZpbGUvODBOdXdYMHdPTE9PRFcyOW5IUGpybC9zYW5kYm94L05nQlJ3QzlvMFZFRWFPZ3E3VnhIZlktaW1hZ2VzXzE3OTU3NzQ4MjU1OThfbmExZm5fTDJodmJXVXZkV0oxYm5SMUwzZHZjbXN2WVhOemFXZHViV1Z1ZEM5bmFYUm9kV0l0Y21Wd2J5OVFZWE56ZDI5eVpDMURjbUZqYTJsdVp5MTNaV1ZyTFRNdGNISnZhbVZqZEM5bGRtbGtaVzVqWlM5d2JURXRhbTlvYm01NUxXcDBjZy5wbmciLCJDb25kaXRpb24iOnsiRGF0ZUxlc3NUaGFuIjp7IkFXUzpFcG9jaFRpbWUiOjE3OTcyOTI4MDB9fX1dfQ__&Key-Pair-Id=K2QY5QTL8JSY6C&Signature=MEQCIAvdG~sxTxVxPeAWTfc0dka4IUH3zI1JGlgFLLRcxp-5AiBJ1sYunD4UilsliMX7jpOLmqgIMPaoYMcySicJMyokhg__)

![PM1 opened PDF](https://private-us-east-1.manuscdn.com/sessionFile/80NuwX0wOLOODW29nHPjrl/sandbox/NgBRwC9o0VEEaOgq7VxHfY-images_1795774825598_na1fn_L2hvbWUvdWJ1bnR1L3dvcmsvYXNzaWdubWVudC9naXRodWItcmVwby9QYXNzd29yZC1DcmFja2luZy13ZWVrLTMtcHJvamVjdC9ldmlkZW5jZS9wbTEtdW5sb2NrZWQtcGFnZQ.png?Policy=eyJTdGF0ZW1lbnQiOlt7IlJlc291cmNlIjoiaHR0cHM6Ly9wcml2YXRlLXVzLWVhc3QtMS5tYW51c2Nkbi5jb20vc2Vzc2lvbkZpbGUvODBOdXdYMHdPTE9PRFcyOW5IUGpybC9zYW5kYm94L05nQlJ3QzlvMFZFRWFPZ3E3VnhIZlktaW1hZ2VzXzE3OTU3NzQ4MjU1OThfbmExZm5fTDJodmJXVXZkV0oxYm5SMUwzZHZjbXN2WVhOemFXZHViV1Z1ZEM5bmFYUm9kV0l0Y21Wd2J5OVFZWE56ZDI5eVpDMURjbUZqYTJsdVp5MTNaV1ZyTFRNdGNISnZhbVZqZEM5bGRtbGtaVzVqWlM5d2JURXRkVzVzYjJOclpXUXRjR0ZuWlEucG5nIiwiQ29uZGl0aW9uIjp7IkRhdGVMZXNzVGhhbiI6eyJBV1M6RXBvY2hUaW1lIjoxNzk3MjkyODAwfX19XX0_&Key-Pair-Id=K2QY5QTL8JSY6C&Signature=MEQCIBqT68W064U8Gr7-CKXXhMMV7ZsYo2JOvAlBXZOUbRnDAiAxXh9etaKC81kjSmzA6DR8GI1XGwYhc7uiwdsuhzpdSQ__)

[View the extracted PM1 hash](hashes/pm1-pdf-hash.txt)
