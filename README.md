# Hardened Crypto Algorithms in C (`crypto-algorithms-hardened`)

<!-- AWS_TOP_BADGE_START -->
> **LIVE on AWS Marketplace (`$1,000/mo` flat per container, 100% Air-Gapped, Zero Sales Calls):** [Decode.IQ (C/C++ -> Safe Rust/Go, IBM i RPG -> Linux, Parity)](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) | [Cobol.IQ (52 Mainframe MCP Tools)](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4) | [All Listings](https://aws.amazon.com/marketplace/seller-profile?id=seller-iwwiy7ilmdwok)
> **100% Commercial Output Ownership (`$0` runtime tax):** Ship, modify, or sell generated/hardened code to clients with zero royalties or vendor lock-in.
<!-- AWS_TOP_BADGE_END -->


> **Maintained, Hardened Drop-in Fork of Brad Conte's Classic `B-Con/crypto-algorithms` Library**  
> *Audited, Patched, and Verified via DecodeIQ CodeTruth Engine*

[![License: Public Domain](https://img.shields.io/badge/License-Public%20Domain-blue.svg)](README.md)
[![Standards: NIST SP 800-38C / FIPS 197 / CERT-C](https://img.shields.io/badge/Standards-NIST%20SP%20800--38C%20%7C%20CERT--C-brightgreen.svg)]()
[![Status: Maintained](https://img.shields.io/badge/Status-Maintained%20Fork-orange.svg)]()

---

## 🛡️ Why This Fork Exists

`B-Con/crypto-algorithms` is one of the most popular lightweight C cryptographic collections on GitHub (~2,600+ stars), featuring clean implementations of **AES, Blowfish, DES/3DES, SHA-256, SHA-1, MD5, MD2, RC4, Base64, and ROT-13**.

However, the original repository has been unmaintained since **April 2015**. Over the last decade, changes in compiler optimizations (GCC 12+, Clang 15+) and modern cryptographic standards left several critical, silent vulnerabilities unaddressed:

1. **Critical AES-CCM Two-Time Pad Vulnerability:** A variable swap between `mac_len` and `nonce_len` froze the CTR counter to `0`, reusing key-streams across encrypted payloads.
2. **NIST SP 800-38C Non-Compliance:** Redundant 16-byte zero-block padding on exact-block associated data.
3. **C99 §6.5.7p4 Signed Shift Undefined Behavior:** Unsigned bytes promoted to `signed int` and shifted into bit 31 during AES key schedule generation.
4. **67 CERT-C EXP33 Uninitialized Stack Declarations:** Residual stack state in key schedules and cipher registers risking side-channel leakage.

---

## 🔧 What Was Fixed

* **100% Deterministic Remediation:** All 67 uninitialized variables across 10 modules initialized cleanly.
* **AES-CCM Counter Repaired:** Full alignment with NIST SP 800-38C Known Answer Tests.
* **UB Eliminated:** Safe unsigned 32-bit bitwise shifts.
* **100% ABI and Header Compatibility:** Drop-in replacement for `B-Con/crypto-algorithms`.
* **Full Forensic Report:** Read [`CRYPTO_ALGORITHMS_HARDENING_FORENSIC_REPORT.md`](CRYPTO_ALGORITHMS_HARDENING_FORENSIC_REPORT.md) for complete technical analysis.

---

## 🚀 Building & Running Tests

Compile with any standard C99+ compiler (GCC, Clang, MSVC):

```bash
# Compile and test AES
gcc -O2 aes.c aes_test.c -o test_aes && ./test_aes

# Compile and test SHA-256
gcc -O2 sha256.c sha256_test.c -o test_sha256 && ./test_sha256

# Compile and test Blowfish
gcc -O2 blowfish.c blowfish_test.c -o test_blowfish && ./test_blowfish
```

All 10 modules pass 100% of their test suites out of the box.

---

## 🦀 Safe Rust Alternative

Looking for a memory-safe, `#![forbid(unsafe_code)]` bare-metal alternative with zero heap allocations (`no_std`)?
Check out the **DecodeIQ Rust Verified Suite**:
👉 [`https://github.com/coboliqcom/tinycrypt-safe-rust`](https://github.com/coboliqcom/tinycrypt-safe-rust)

<!-- DECODEIQ_MCP_CTA_START -->
---

## Deploy Decode.IQ & Cobol.IQ on AWS Marketplace (100% Air-Gapped Containers)

Eliminate C/C++ memory undefined behavior, lift legacy C99/C++ to `#![forbid(unsafe_code)]` Safe Rust or Pure Safe Go, migrate IBM i (AS/400) RPG/DDS directories to Linux (`decodeiq move`), and verify COBOL migration parity with zero LLM hallucinations:

- **AWS Marketplace — Decode.IQ (LIVE):** [Decode.IQ - C/C++ to Safe Rust & IBM i RPG to Linux MCP Engine](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) — **`$1,000/month` flat per container** (SCMP Standard Contract, 17 MCP tools, real-time C/C++ LSP, `decodeiq`, `rpg2rust`, `rapidcobol`, 39.0 MB non-root Linux container).
- **AWS Marketplace — Cobol.IQ (LIVE):** [Cobol.IQ - COBOL & Mainframe MCP Engine for AI Agents and Humans](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4) — **`$1,000/month` flat per container** (52 deterministic mainframe COBOL/JCL/CICS/DB2/VSAM MCP tools, 42.2 MB non-root Linux container).
- **100% Commercial Output Ownership (`$0` Runtime Tax, Zero Lock-In):** Every line of code generated, lifted, or hardened by our engines (Safe Rust, Safe C, Safe Go, Java Spring Boot, Python FastAPI/Django, OpenAPI) belongs **100% to you**. Use it internally, ship it in commercial products, or sell it to your clients with **$0 runtime royalties, zero per-vCPU fees, and zero vendor lock-in**.
- **Compatible AI Agents & IDEs:** Streamable HTTP MCP (`0.0.0.0:8000/mcp`), stdio MCP, and real-time C/C++ LSP for Amazon Bedrock, Amazon Q Developer, Claude Code, Cursor, and VS Code.
- **Storefront, Live Demos & Enterprise Inquiries:** [AWS Seller Profile](https://aws.amazon.com/marketplace/seller-profile?id=seller-iwwiy7ilmdwok) | [coboliq.com/decodeiq](https://coboliq.com/decodeiq/) | `sales@coboliq.com` (async written inquiries, zero sales calls)
<!-- DECODEIQ_MCP_CTA_END -->
