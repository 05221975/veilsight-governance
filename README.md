# VeilSight Governance Suite (`veilsight-governance` v2.1.1)

**Standalone, offline, deterministic execution-boundary governance and NIST FIPS 205 post-quantum audit suite.** Zero network dependencies. Zero AI/LLM layer in the enforcement path.

---

## Core Capabilities

* **Boundary Gate & Policy Pinning (`bin/veilsight-gate`, `bin/veilsight-verify`, `core/`):** Fail-closed policy evaluation, 64-hex `policy_sha256` digest pinning, mandatory `kid` pinning, and hybrid `Ed25519` + **NIST FIPS 205 `SLH-DSA`** signatures.
* **MCP Proxy & OTel Export (`bin/veilsight-mcp-proxy`, `bin/veilsight-otel-export`):** Drop-in local execution gating for Model Context Protocol (MCP) tool calls and structured OpenTelemetry audit export.
* **Mass Chat & Transcript Auditing (`bin/veilsight-mass-audit`, `src/vs_chat/audit/mass_chat_auditor.py`, `src/vs_chat/core_bridge.py`):** Offline batch auditing of multi-turn conversation logs and interaction transcripts for structural drift, entropy spikes, and Point-of-No-Return (PONR) lock transitions.
* **Structural Dynamics & Two-Key Override (`src/vs_chat/`, `src/chat_core/`, `src/dynamics/`):** Deterministic entropy, drift, SRI, and PONR state transitions (`SAFE` / `THROTTLE` / `BLOCK` / `FAIL_CLOSED`) with dual-key human override attestation.
* **Audit, Replay, Key Rotation & Lockdown (`bin/veilsight-audit`, `bin/veilsight-checkpoint`, `bin/veilsight-key-rotate`, `bin/veilsight-lockdown`, `src/integrity/`, `src/veilsight_trust/`):** Append-only WORM hash-chained JSONL ledger, strict offline replay, `MANIFEST.sha256` hygiene verification, CT-style pairwise SHA-256 Merkle checkpoints, key rotation, revocation lists, and emergency lockdown.
* **Deterministic Cryptography & Anchoring (`src/veilsight_gov/crypto_suite.py`, `src/veilchain/`):** Hybrid PQC (`Ed25519` + `SLH-DSA`), `AES-256-GCM`, `Fernet`, and hash-only external anchor compatibility.

### Claim Boundary

VeilSight measures deterministic structural dynamics, enforces SHA-256-pinned policies, and produces tamper-evident cryptographic audit records. **It does not claim to infer semantic intent, truth, or sentiment.**

---

## Included Standalone CLIs (`bin/` — 10 Executables)

| CLI | Role |
|---|---|
| `bin/vs-gov` | Top-level entry point & full offline `selftest` harness |
| `bin/veilsight-gate` | Fail-closed policy & structural-integrity action gate |
| `bin/veilsight-verify` | Read-only offline receipt, chain, policy-pin & PQC verifier |
| `bin/veilsight-mass-audit` | Batch offline auditing of chat & interaction transcripts (`v2.1.1`) |
| `bin/veilsight-mcp-proxy` | Offline execution gate proxy for MCP tool calls |
| `bin/veilsight-otel-export` | Export verified governance telemetry in OTel format |
| `bin/veilsight-audit` | Audit ledger inspection and deterministic replay |
| `bin/veilsight-checkpoint` | Pairwise SHA-256 CT-style Merkle checkpoint sealing |
| `bin/veilsight-key-rotate` | Signed key rotation and append-only keyring management |
| `bin/veilsight-lockdown` | Emergency fail-closed lockdown trigger |

---

## Cold Verification (Zero Network, ~10 Seconds)

**Prerequisites (`pyproject.toml`):** Python `>= 3.10`, `cryptography >= 42.0`, `numpy >= 1.24`; optional `slhdsa` for live hybrid FIPS 205 PQC signing/verification; optional `reportlab >= 4.0` and `Pillow >= 10.0` for PDF export.

Download the `v2.1.1` release archive from GitHub Releases and verify its SHA-256 before unpacking:

```bash
curl -LO https://github.com/05221975/veilsight-governance/releases/download/v2.1.1/veilsight-governance-v2.1.1.tar.gz
echo "fd260813d15c6ff12dab24aba2e813608377e356d4a6eaf66280a0f834d8eb43  veilsight-governance-v2.1.1.tar.gz" | sha256sum -c -
tar -xzf veilsight-governance-v2.1.1.tar.gz
```

Unpack into a clean directory (or `--network=none` container) and run with bytecode generation disabled so Python does not write stray `.pyc` files into the verified tree:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 bin/vs-gov selftest
echo "EXIT=$?"
```

### Reference Verification Output (`v2.1.1`, Python 3.13, `EXIT=0`)

* `MANIFEST.sha256`: **145/145** exact match, `0` extra files
* `py_compile`: **113/113** Python files clean
* Zero-leak hygiene: `0` private keys, `0` HMAC secrets, `0` `.pyc`
* Gate ledger (`receipts.jsonl`, 4 rows): `chain=OK`, `policy_pin=OK`, verify `~136 ms`
* Gate checkpoint (`checkpoint_20261228T012928Z.json`, `23,459` bytes): verify `~35 ms`
* Negative tamper suite: **3/3 rejected** (`rc!=0`)
* `crypto_suite`: `aes256_gcm: True`, `fernet: True`, `ed25519: True`, `slhdsa: True`
* Core module imports + SVG badge render: `OK`

---

## Post-Quantum Readiness & Multi-Signer Receipt Seam (EO 14412 / NIST FIPS 205)
Under Executive Order 14412 (June 22, 2026) and NIST's December 30, 2026 transition timeline—which deprecated elliptic curves under 384 bits (including Ed25519) immediately and disallows them standalone after December 31, 2027—VeilSight seals execution receipts and Merkle checkpoints with stateless hash-based **SLH-DSA (NIST FIPS 205)** paired with transitional **Ed25519** in a hybrid signature, alongside pure SHA-256 digests for external hash-only anchoring.

**Cross-Boundary Receipt Seam:** Independent systems can append receipts to a single hash-chained ledger without sharing private keys or exposing source internals. Offline verification (`bin/veilsight-verify`) fails closed on any unrecognized signer and passes the full chain once each system's public keys are placed in the verifier trust directory.

---

## License & Commercial Use

Dual-licensed by **RA144 Cosmic Technologies LLC** (Patent Pending — U.S. Provisional No. `63/976,790`):

* **Free** for personal, academic, non-profit, and 30-day sandbox evaluation — see [`LICENSE.md`](LICENSE.md).
* **Commercial production, MCP/SaaS deployment, client audits, or OEM embedding** requires a paid Commercial License — see [`COMMERCIAL_LICENSE.md`](COMMERCIAL_LICENSE.md).

---

### Independent Verification (Pass 2 — Rigel, 2026-12-31)

An independent, offline Pass 2 execution audit was performed by **Rigel** (`bench-pass2-01`) inside a zero-network sandbox (`PYTHONDONTWRITEBYTECODE=1`, Python 3.12.3, `slhdsa 0.2.5`) against the **`v2.0.0` core release tarball** (`180,157` bytes, SHA-256 `ec6883e754ab90b2db80cd4aa2263e2df286db39d2bbe5278358c7e22bab3579`)—the core engine carried unchanged into `v2.1.1` (`bin/veilsight-mass-audit` layered on top).

* **Verified paths:** Cold `selftest` passed (`EXIT=0`: `137/137` manifest match, `110/110` `py_compile`, zero private keys/HMAC secrets/`.pyc`, `3/3` negative tamper rejections). Live CLI runs under fresh bench-generated hybrid keys reproduced deterministic `ALLOW`, `BLOCK` (`0.7` entropy), and `DENY` (`0.9` entropy) receipts (`~152–169 ms` per hybrid signature), Merkle checkpoint verification (`23,446` bytes), `veilsight-audit`, and `veilsight-key-rotate --dry-run`.
* **Two-signer receipt seam (replayed locally on `v2.1.1`):** The 5-row cross-boundary ledger (`ledger_mixed.jsonl`) failed closed under either single public key directory alone (`row=4` on Rigel's bench; `row=0` on local `v2.1.1` replay) and passed whole (`rows=5`, `chain=OK`, `policy_pin=OK`) once both public key sets were merged. Pass 2 archive manifest verified `20/20` exact SHA-256 and byte-size match.
* **Observed refusals (by design):** `veilsight-lockdown engage/release` failed closed (`FileNotFoundError: no hybrid private key pair`) because the release archive ships zero private keys; `status` read `{"lockdown": false}`.
* **Out of scope for offline Pass 2:** Network/loopback surfaces (`bin/veilsight-mcp-proxy`, OTEL export, `gate serve`).

---

## Commercial Licensing & Instant Checkout (Stripe)
- **Tier 1 — Team / Startup ($499 one-time):** https://buy.stripe.com/9B6eVd0nB0mzexn63heZ206
- **Tier 2 — Compliance & Mass-Audit Setup Pack ($1,250):** https://buy.stripe.com/bJe14n5HVb1dblb77leZ205
- **Tier 3 — 90-Day OEM / Partner Integration Pilot ($2,500):** https://buy.stripe.com/8x26oH5HV1qD2OF0IXeZ204
- **Verified Release Archive (`v2.1.1`) SHA-256:** `fd260813d15c6ff12dab24aba2e813608377e356d4a6eaf66280a0f834d8eb43`
