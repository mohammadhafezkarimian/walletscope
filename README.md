# WalletScope — Crypto-Wallet Security Auditor for Windows

**Know which of your company PCs hold wallet software — and what that exposes.**

WalletScope audits Windows machines for crypto-wallet applications, extensions and leftover wallet data, and reports the risk in plain language for owners and IT staff.

## Features

- Full-machine scan with a **signed detection database**
- **Scan history & diffing** — see exactly what appeared or changed between scans
- **Fleet dashboard** — collect and compare results across many machines
- Verdicts and risk levels a non-technical owner can act on
- Portable single-EXE build, plus a one-click installer (per-user, no admin needed)
- Runs on Windows 10 / 11

## Licensing & anti-tamper

- Permanent activation keys signed with **ECDSA**; the same key works across every update
- Trial state mirrored across **14 independent stores** with timestamp camouflage and rollback tolerance — casual tampering does not reset the trial
- Licence state lives outside the program folder and survives uninstall/reinstall
- Honest engineering note: an offline lock raises the cost of abuse; it is not marketed as "unbreakable"

## Verification

- **254 automated tests, 0 failures**, in both the standard (5-day) and extended (10-day) trial configurations
- 19 hostile fixtures scanned with zero crashes; zero-network behaviour proven by code audit
- Delivery packages are hash-audited (520 files) with no source code or key material inside

## Tech

C# / .NET · WPF · NSIS installer · ECDSA licensing

---
*Built by Simorgh Studio — contact via the profile page.*
