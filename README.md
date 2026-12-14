<div align="center">

<img src="entropy_banner.svg" alt="Entropy Checker Banner" width="100%">

<br>

**A small Python tool that estimates how hard a password is to guess by brute force.**

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
[![Security](https://img.shields.io/badge/Security-Cryptography-16a34a?style=for-the-badge&logo=shield&logoColor=white)](#)
[![CLI](https://img.shields.io/badge/Interface-CLI-0f172a?style=for-the-badge&logo=gnome-terminal&logoColor=white)](#)

*Scores a password by its length and the kinds of characters it uses.*

</div>

<br>

# Password Entropy Checker

Type a password and get its entropy in bits, with suggestions if it is weak. It runs on your computer, sends nothing, and needs only the Python standard library.

## Run it

```bash
git clone https://github.com/mishal636/password-entropy-checker.git
cd password-entropy-checker
python password_entropy_checker.py
```

```text
Password Entropy Checker
Enter password: pass

Entropy: 18.80 bits

[!] Warning: Your password has low entropy.
Consider these improvements:
- Increase password length.
- Add uppercase letters.
- Add digits.
- Include symbols.
```

## The maths

```text
E = L × log₂(R)

E  entropy in bits
L  length of the password
R  number of characters it could be built from
```

| Characters used | Adds to R |
|---|---|
| Lowercase | 26 |
| Uppercase | 26 |
| Digits | 10 |
| Symbols | 32 |

Every extra bit doubles the number of guesses needed. Below 60 bits, the tool calls the password weak.

## What it cannot tell you

The formula assumes every character was picked at random. People do not do that, so `Password123!` scores well but is one of the first things an attacker tries. A better checker would also look for common words, keyboard patterns and leaked passwords.

## Read more

- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
