# keylogger_sw
## Overview

This repository contains minimal Python keylogger examples and small utilities intended to teach how keystroke capture, simple symmetric encryption (Fernet), and decryption work. The implementations are intentionally simple and "not" production-ready. They are designed for controlled, offline lab environments such as isolated virtual machines.

## Contents
keylogger_sw/
├─ keylogger.py                      # Minimal keylogger that writes raw keystrokes to keystrokes.log
├─ keyloggerwithencryption.py        # Keylogger that encrypts keystrokes with Fernet and appends to keystrokes_encrypted.log
├─ generate_saving_aeskey.py         # Generates a Fernet key and writes secret.key
├─ decrypting_logfile.py             # Reads keystrokes_encrypted.log and secret.key, prints decrypted keystrokes
├─ secret.key                        # Example key file (sensitive) — treat as secret
├─ README.md                         # This file

## Prerequisites

* Python 3.8+ (3.10+ recommended)
* `pip` for installing dependencies

Recommended: run inside an isolated virtual machine or virtualenv with networking disabled.
## Dependencies
Add this to `requirements.txt`:
pynput
cryptography

Install with:
```bash
python -m pip install -r requirements.txt
# or
python -m pip install pynput cryptography
```


## Quick Usage (lab-only)

1. **Generate a key** (run once):

```bash
python generate_saving_aeskey.py
# creates `secret.key`
```

2. **Run the encrypted keylogger** (lab VM / test account only):

```bash
python keyloggerwithencryption.py
# appends encrypted entries to `keystrokes_encrypted.log`
```

3. **Decrypt collected logs** (offline, secure environment):

```bash
python decrypting_logfile.py
# reads secret.key and prints plaintext keystrokes
```

---

## File descriptions (short)

* `keylogger.py` — captures keystrokes using `pynput` and appends plaintext to `keystrokes.log`.
* `keyloggerwithencryption.py` — captures keystrokes and encrypts each event with a Fernet key; writes encrypted lines to `keystrokes_encrypted.log`.
* `generate_saving_aeskey.py` — generates a Fernet key and saves it to `secret.key`.
* `decrypting_logfile.py` — reads `keystrokes_encrypted.log`, uses `secret.key` to decrypt and display keystrokes.
* `secret.key` — example key file included for testing (sensitive; treat as secret).

---

## Security & Safe-handling Guidance

* **Only run on machines you own or where you have explicit, written permission** to test.
* Use an **isolated VM**, with networking disabled, for any experiments.
* Treat `secret.key` as highly sensitive. Anyone with the key can decrypt logs.
* The code **does not** filter or redact sensitive input (passwords, tokens, personal data).
* Limit runtime, clear logs and keys securely after testing, and permanently delete artifacts if not required.
* Consider additional controls: ephemeral test accounts, non-production data, and secure audit trails.

---

