---
title: OTP Vault — Privacy Policy
description: Privacy policy for the OTP Vault Android app (com.otpvault.app)
---

# OTP Vault — Privacy Policy

**Effective date:** 2026-06-13
**App:** OTP Vault (`com.otpvault.app`)
**Developer:** Eduard Pustobaiev

## The short version

OTP Vault collects **nothing**. There are no accounts, no sign-up, no analytics, no
tracking, no advertising, and no cloud. Everything you add to the app — your
one-time-password (OTP) secrets, account names, and notes — is stored **only on your
device**, encrypted at rest. We have no servers and never receive your data.

## What the app stores, and where

Everything OTP Vault stores lives in the app's private storage on your device:

- **OTP secrets** (the keys that generate your 6-digit codes), and any **notes** you
  add, are **encrypted at rest** with a key derived from your master password
  (AES‑256‑GCM with an Argon2id key-derivation function). They cannot be read without
  your password.
- **Account names and issuer labels** (e.g. "GitHub", "alice@example.com") are stored
  locally to let you search and organize your list.
- **App settings** (theme, auto-lock timer, and similar preferences).

None of this is transmitted off your device by the app. We cannot see it, and we have
no ability to recover it — if you forget your master password, the data cannot be
restored. This is by design.

## Network activity

OTP Vault makes **no automatic network connections**. It does not phone home, sync,
or report anything.

There is exactly **one** network request the app can make, and only when **you**
choose to run it: the optional **"Time check" diagnostic** in Settings. When you tap
it, the app sends a request to `cloudflare.com` to read the current time from the
server's response, so it can warn you if your device clock has drifted (a drifted
clock makes valid codes get rejected). This request **contains none of your data** —
no secrets, no account names, no identifiers. As with any internet request, the
destination server can see your device's IP address; the app neither collects nor
stores it. If you never open the Time check, the app makes no network requests at all.

## Permissions

- **Camera** — used **only** to scan QR codes when you add an account or import from
  another authenticator. Scanning happens entirely on your device. The camera is
  **never recorded**, and the app does **not** request microphone access.
- **Biometrics (fingerprint / face)** — used **only** to unlock your vault, if you
  enable it. Biometric authentication is handled by your operating system; the app
  never sees your fingerprint or face data. Your master password always remains the
  fallback.

## Data sharing

OTP Vault shares your data with **no one**. There are no third-party SDKs, no
advertising networks, and no analytics providers in the app.

**Backups are under your control.** When you create an encrypted backup file, the app
hands it to your operating system's share sheet so *you* can send it where you choose
(for example, a private transfer to your other phone). The app itself never uploads
your backup anywhere. Backup files are encrypted with your password; keep the file and
the password on separate channels.

## Data retention and deletion

Because all data is stored only on your device, **uninstalling OTP Vault permanently
deletes all of it**. You can also delete individual accounts within the app at any
time. We hold no copies, because we never receive any.

## Children's privacy

OTP Vault is a utility for managing your own login codes and is not directed at
children. It collects no personal information from anyone, including children.

## Changes to this policy

If this policy changes, the updated version will be published at this URL with a new
effective date. Material changes will be reflected in the app's release notes.

## Contact

Questions about this policy or the app's privacy practices:
**eduardpustobaev@gmail.com**
