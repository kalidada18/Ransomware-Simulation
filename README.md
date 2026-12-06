# Ransomware Simulation

## Overview

This project simulates ransomware behavior in a controlled, isolated lab environment. It is designed to help security researchers, students, and defenders understand the core mechanics of a ransomware attack — file encryption, ransom note delivery, and C2 key exfiltration — so that effective detection rules, incident response playbooks, and backup strategies can be developed and tested.

> **Scope:** Intended exclusively for use in isolated lab environments (e.g., air-gapped VMs, local test directories). Never deploy against production systems or any system you do not own and have explicit written authorization to test.

## Features

- **Fernet Symmetric Encryption** — All target files are encrypted using the `cryptography` library's Fernet scheme (AES-128-CBC + HMAC-SHA256). Encrypted files receive a `.locked` extension; originals are deleted after encryption.
- **Ransom Note Generation** — A `payransom.txt` note is written to the target directory, containing the Base64-encoded encryption key and simulated payment instructions.
- **C2 Key Exfiltration** — The encryption key is transmitted over a raw TCP socket to a local C2 listener (`c2_server.py`), replicating the key-exfil behavior common in real-world ransomware families.
- **File Decryption** — A standalone `decrypt.py` script restores encrypted files to their original state using the key from the ransom note, removing the `.locked` extension.

## Architecture

### Attack Flow

1. `c2_server.py` binds a TCP listener (default `127.0.0.1:4444`) and waits for an incoming connection.
2. `ransomware.py` runs on the target host:
   - Generates a fresh Fernet key.
   - Walks the target directory and encrypts every file, appending `.locked`.
   - Writes `payransom.txt` with the key and instructions.
   - Connects to the C2 listener and transmits the raw key bytes.
3. `decrypt.py` accepts the key from `payransom.txt` and reverses the encryption, restoring original filenames.

### Component Roles

| File | Role |
|---|---|
| `c2_server.py` | Simulated attacker-controlled C2 receiver |
| `ransomware.py` | Encryption engine + C2 exfiltration client |
| `decrypt.py` | Decryption utility (key recovery path) |
| `payransom.txt` | Ransom note + Base64 key (auto-generated) |

## Requirements & Setup

**Python:** 3.8+

**Dependencies:**

```bash
pip install cryptography
```

**Recommended environment:** A dedicated VM or an air-gapped host. Add the project directory to your antivirus exclusion list before running — Defender and most AV engines will quarantine `ransomware.py` on sight.

> On Windows: *Windows Security → Virus & threat protection → Manage settings → Exclusions → Add an exclusion → Folder*

## Usage

### Step 1 — Start the C2 listener

Open a terminal and start the receiver first. It must be listening before the ransomware runs.

```bash
python c2_server.py
# Listening on 127.0.0.1:4444 ...
```

### Step 2 — Run the ransomware simulation

In a second terminal, execute the encryption script. Point it at a **disposable test directory only**.

```bash
python ransomware.py
# [*] Encrypting: /path/to/testdir/file.txt -> file.txt.locked
# [*] Ransom note written: payransom.txt
# [*] Key sent to C2.
```

After execution:

- All files in the target directory will have a `.locked` extension.
- `payransom.txt` will contain the Base64-encoded Fernet key.
- The C2 terminal will confirm receipt of the key.

### Step 3 — Decrypt the files

Copy the key from `payransom.txt` when prompted, or pass it via stdin:

```bash
python decrypt.py
# Enter decryption key: <paste key from payransom.txt>
# [*] Decrypted: file.txt.locked -> file.txt
```

All `.locked` files will be restored to their original names and content.

## Project Structure

```
ransomware-sim/
├── c2_server.py          # TCP listener — simulates attacker C2 receiver
├── ransomware.py         # Encryption engine + C2 exfiltration client
├── decrypt.py            # Decryption utility
├── payransom.txt         # Auto-generated ransom note (created at runtime)
└── README.md
```

## Ethical & Legal Disclaimer

This simulation is provided strictly for **educational and defensive security research** in environments you own and control.

- **Do not** run this code on any system without explicit written authorization from the system owner.
- **Do not** deploy against production infrastructure, cloud environments, or shared networks.
- Unauthorized encryption of files constitutes a criminal offense under computer fraud statutes in most jurisdictions (e.g., 18 U.S.C. § 1030 in the US, Computer Misuse Act 1990 in the UK).

The authors assume no liability for misuse. By using this project you agree to operate within the bounds of applicable law and responsible disclosure principles.
