# Security

- Runs locally only: everything is processed on your own computer and
  other computers cannot connect to the tool. Account data, your
  certificate and its password are never sent to the developer.
- The certificate password is used in memory only — never stored,
  never sent out. Never upload your `.p12`/`.pfx` or password
  anywhere; the file uploaded to IDES (ides-support.com enrollment /
  Update Certificate) is the public certificate `.cer`/`.pem` only.
- Company data and export records (`fatca-records.json`) are encrypted
  with Windows DPAPI, bound to your Windows account on that PC.
  Account data is not stored.
- Network calls, only when you use the feature:
  - Gumroad licence verification when you activate a key (and periodic
    recheck). One key, one PC, bound to your company name.
  - Buy / IDES / IRS FFI List links open in your browser.
  - The IRS public certificate is selected by you from a file you
    download manually from ides-support.com — always use the latest.
- Optional Google Drive sync/backup (paid, opt-in only): an encrypted
  backup (Argon2id + AES-256-GCM, your password) is written to the
  "FATCA Piggy" folder in your own Google Drive. Google cannot read it.
  If you do not enable it, you are never asked.
- Trial mode exports an EXAMPLE ZIP with demo data only and needs no
  certificate; real filing ZIPs and paid features require a licence.
- Unsigned Windows executable: Windows may show a SmartScreen warning.
  Verify the SHA-256 in the Release notes before running.
- This repository contains documentation and images only — no source
  code. Report issues via GitHub Issues. Never post your certificate,
  password, GIIN documents or real account data.
