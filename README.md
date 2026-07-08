# 🔐 Ransomware using ChaCha20

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Language-PowerShell-5391FE?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Cipher-ChaCha20-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Library-BouncyCastle-orange?style=for-the-badge" />
</p>

<p align="center">
  <b>PowerShell utilities for encrypting and decrypting files using the ChaCha20 stream cipher with PBKDF2 key derivation.</b>
</p>

---

## ⚠️ Disclaimer

> **For educational purposes only**

- ❌ Do not use these scripts to encrypt files you do not own.
- ✅ Only use on systems you own or are authorized to test.
- ⚖️ The author assumes no responsibility for misuse or data loss.

---

# 📖 Overview

This project contains two PowerShell scripts that encrypt and decrypt files inside a directory using:

- 🔐 ChaCha20 stream cipher
- 🔑 PBKDF2 (Rfc2898DeriveBytes)
- 🧂 Random 16-byte salt per file
- 🎲 Random 8-byte nonce (IV) per file
- 📂 Folder-based processing
- ⚡ In-place processing (original files are removed)

Each encrypted file stores:

- Salt (16 bytes)
- Nonce / IV (8 bytes)
- Ciphertext

Encrypted files receive the `.encrypted` extension by default.

---

## 🔄 Encryption Flow

```text
User Password
      +
 Random Salt (16 bytes)
      │
      ▼
 PBKDF2 (100000 iterations)
      │
      ▼
 256-bit Key
      │
      ▼
 Random Nonce (8 bytes)
      │
      ▼
 ChaCha20 Encryption
      │
      ▼
 Output File
 ┌────────────────────────────┐
 │ Salt │ Nonce │ Ciphertext │
 └────────────────────────────┘
      │
      ▼
 Original File Deleted
```

---

## 🔄 Decryption Flow

```text
Encrypted File
      │
      ▼
Extract Salt + Nonce
      │
      ▼
Password
      +
Extracted Salt
      │
      ▼
PBKDF2 (100000 iterations)
      │
      ▼
256-bit Key
      │
      ▼
ChaCha20 Decryption
      │
      ▼
Original File Restored
      │
      ▼
Encrypted File Deleted
```

---

# ⚡ Quick Start

## Encrypt Files

```powershell
.\Encrypt-ChaCha20.ps1 `
    -FolderPath "C:\Users\Public\TestFolder" `
    -Password "MySecurePassword123"
```

---

## Encrypt Using a Custom Extension

```powershell
.\Encrypt-ChaCha20.ps1 `
    -FolderPath "C:\Users\Public\TestFolder" `
    -Password "MySecurePassword123" `
    -OutputExtension ".chacha20"
```

---

## Decrypt Files

```powershell
.\Decrypt-ChaCha20.ps1 `
    -FolderPath "C:\Users\Public\TestFolder" `
    -Password "MySecurePassword123"
```

---

## Decrypt Custom Extension

```powershell
.\Decrypt-ChaCha20.ps1 `
    -FolderPath "C:\Users\Public\TestFolder" `
    -Password "MySecurePassword123" `
    -InputExtension ".chacha20"
```

---

# 📂 Project Structure

| File | Description |
|------|-------------|
| `Encrypt-ChaCha20.ps1` | Encrypts all files in a folder |
| `Decrypt-ChaCha20.ps1` | Restores encrypted files |
| `BouncyCastle.Cryptography.dll` | Cryptographic library required by both scripts |

---

# 🔧 Encryption Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `FolderPath` | ✅ | Folder containing files to encrypt |
| `Password` | ✅ | Password used to derive the encryption key |
| `OutputExtension` | Optional | Extension for encrypted files (default: `.encrypted`) |

---

# 🔧 Decryption Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `FolderPath` | ✅ | Folder containing encrypted files |
| `Password` | ✅ | Password used during encryption |
| `InputExtension` | Optional | Extension of encrypted files (default: `.encrypted`) |

---

# 🔑 Cryptography Details

| Property | Value |
|-----------|-------|
| Algorithm | ChaCha20 |
| Key Size | 256 bits |
| Key Derivation | PBKDF2 |
| PBKDF2 Iterations | 100,000 |
| Salt Size | 16 bytes |
| Nonce / IV Size | 8 bytes |
| Random Generator | RNGCryptoServiceProvider |
| Cryptographic Library | BouncyCastle |

---

# 📦 Encrypted File Format

Every encrypted file follows the structure below:

```text
+----------------+----------------+----------------------+
| Salt (16 B)    | Nonce (8 B)    | Encrypted Data (...) |
+----------------+----------------+----------------------+
```

The salt and nonce are stored unencrypted because they are required for decryption.

---

# 🖥️ Console Features

Both scripts provide a simple console interface including:

- 📂 Folder validation
- 📄 Automatic file discovery
- 📈 Processing statistics
- ⏱ Execution timer
- ✅ Success messages
- ⚠️ Warning messages
- ❌ Error reporting
- 📊 Encryption / decryption summary

---

# 📋 Example Output

```text
============================================================
        CHACHA20 FILE ENCRYPTION PROCESS
============================================================

[INFO] Processing 52 file(s)...

[OK] Encrypted: document.pdf
[OK] Encrypted: image.jpg
[OK] Encrypted: notes.txt

============================================================
                ENCRYPTION SUMMARY
============================================================

Total files processed : 52
Successfully encrypted: 52
Failed to encrypt     : 0
Time elapsed          : 00:00:04
```

---

# 🛡️ Features

- 🔐 ChaCha20 stream cipher
- 🔑 PBKDF2 key derivation
- 🧂 Random salt generated for every file
- 🎲 Random nonce generated for every file
- 📂 Folder-wide encryption
- ⚡ In-place processing
- 🗑 Original files removed after successful processing
- 📊 Execution statistics
- ❌ Error handling
- 📝 Well-documented PowerShell source

---

# ⚠️ Security Notes

This project is intended as an educational implementation of ChaCha20 encryption.

Current characteristics include:

- Each file uses a unique random salt.
- Each file uses a unique random nonce.
- PBKDF2 performs **100,000 iterations** for key derivation.
- Entire files are loaded into memory before processing.
- Original files are deleted only after successful encryption/decryption.
- No authentication tag (MAC) is included, meaning ciphertext integrity is **not verified**. An authenticated encryption mode such as **ChaCha20-Poly1305** would be recommended for production environments.

---

# 📋 Requirements

- 🪟 Windows 10 / Windows 11
- ⚡ PowerShell 5.1+
- 🔐 BouncyCastle.Cryptography.dll
- 🔧 .NET Framework Cryptography APIs

---

# ✅ Compatibility

| Operating System | Status |
|-----------------|--------|
| Windows 10 | ✔️ Supported |
| Windows 11 | ✔️ Supported |
| PowerShell 5.1 | ✔️ Supported |
| PowerShell 7+ | ✔️ Supported |

---

# 🌟 Highlights

- Native PowerShell implementation
- ChaCha20 stream cipher
- BouncyCastle cryptographic engine
- PBKDF2 password-based key derivation
- Random salt and nonce per encrypted file
- Automatic folder processing
- Simple command-line interface
- Execution statistics
- Clean and documented source code

---

<p align="center">
Made for educational purposes 📚
</p>