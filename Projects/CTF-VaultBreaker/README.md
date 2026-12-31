# 🚩 Operation VaultBreaker — Cyber Range & CTF

> Self-built, reproducible CTF combining a CEH-style cyber range with a custom encrypted password manager (**VaultX**).
> Designed as a 3-stage, clue-chained challenge where each flag unlocks the path to the next.

> ⚠️ **No spoilers here.** This write-up documents the *design and build* of the range. The actual flag values, the vault master password, and step-by-step solutions are intentionally **left out** so the challenge stays playable. (A private solutions guide exists separately.)

---

## 🎯 Concept

A fictional company, **AtlasPay**, with a sloppy deployment and a sysadmin who reuses personal details in passwords. Players chain findings across three stages — web, network, and crypto — to reach a final encrypted vault.

```
Stage 1 (web)      →  Stage 2 (network)   →  Stage 3 (crypto)
OWASP Juice Shop      Metasploitable 2        VaultX encrypted vault
leaked-file clue      service exploit → root  clues → crack master pw
```

Flags are **not handed over** — each stage leaks a clue that feeds the next, so players must actually work the path rather than grab a string.

---

## 🧱 Stage 1 — Web (OWASP Juice Shop)

Juice Shop running as a Docker container on Kali. A leaked internal note is planted in the app's file-serving path, hinting that a default/demo admin account was never disabled. Players use that to authenticate as admin and retrieve the first flag from inside the application data.

![Juice Shop](./screenshots/01-juiceshop-home.png)
![Admin access](./screenshots/02-juiceshop-admin-login.png)

---

## 🧱 Stage 2 — Network (Metasploitable 2)

A vulnerable host on the lab network (`192.168.228.0/24`). Players scan it, identify a well-known vulnerable FTP service, and exploit it for a root shell where the second flag — and a prerequisite for Stage 3 — is waiting.

![Metasploitable exploit](./screenshots/03-metasploitable-vsftpd.png)

---

## 🧱 Stage 3 — Crypto (VaultX)

**VaultX** is a custom local encrypted password manager written for this range (Python + `cryptography`). The final flag lives inside a real `.enc` vault whose master password must be reconstructed from the clues gathered in Stages 1 and 2.

**Vault file format**

```
MAGIC(4)="VLTX" | VERSION(1) | SALT(16) | NONCE(12) | AES-GCM ciphertext+tag
```

- **Key derivation:** scrypt (n=2¹⁵, r=8, p=1)
- **Encryption:** AES-GCM, with the header authenticated as AAD
- **CLI:** `init` / `add` / `get` / `list` / `delete` (master password via `getpass`)
- Wrong-password attempts are rejected by the GCM auth tag (tamper/again-ciphertext safe)

![VaultX crypto test](./screenshots/04-vaultx-crypto-test.png)
![VaultX add entry](./screenshots/05-vaultx-add-entry.png)

> The master password is designed to be crackable with a small **custom** wordlist built from the story clues — not from rockyou — so the final stage rewards reasoning, not brute force.

---

## 🛠️ Stack

`Kali Linux` · `Docker` · `OWASP Juice Shop` · `Metasploitable 2` · `Metasploit` · `Nmap` · `Python` · `cryptography (scrypt + AES-GCM)` · `VMware`

---

## 🧠 What it demonstrates

Web exploitation · service enumeration & exploitation · privilege escalation · applied cryptography (authenticated encryption, KDF design) · CTF/challenge design with chained clues · reproducible lab building.

---

## 📂 Source code

The VaultX source and the range build/rebuild scripts are kept out of this public folder to avoid leaking the solution path. If you'd like them for review, they can be shared privately.
