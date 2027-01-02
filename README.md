# VeilSight Governance Suite (`veilsight-governance` v2.1.3)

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

## Included Standalone CLIs (`bin/` — 11 Executables)

| CLI | Role |
|---|---|
| `bin/vs-gov` | Top-level entry point, preflight `doctor`, `pack` & full offline `selftest` harness |
| `bin/veilsight-gate` | Fail-closed policy & structural-integrity action gate |
| `bin/veilsight-verify` | Read-only offline receipt, chain, policy-pin & PQC verifier |
| `bin/veilsight-mass-audit` | Batch offline auditing of chat & interaction transcripts (`v2.1.3`) |
| `bin/veilsight-mcp-proxy` | Offline execution gate proxy for MCP tool calls |
| `bin/veilsight-otel-export` | Export verified governance telemetry in OTel format |
| `bin/veilsight-audit` | Audit ledger inspection and deterministic replay |
| `bin/veilsight-checkpoint` | Pairwise SHA-256 CT-style Merkle checkpoint sealing |
| `bin/veilsight-key-rotate` | Signed key rotation and append-only keyring management |
| `bin/veilsight-lockdown` | Emergency fail-closed lockdown trigger |
| `bin/veilsight-pack` | Bit-for-bit reproducible release tarball packager (`v2.1.3`) |

---

## Cold Verification (Zero Network, ~10 Seconds)

**Prerequisites (`pyproject.toml`):** Python `>= 3.10`, `cryptography >= 42.0`, `numpy >= 1.24`; optional `slhdsa` for live hybrid FIPS 205 PQC signing/verification; optional `reportlab >= 4.0` and `Pillow >= 10.0` for PDF export.

Download the `v2.1.3` release archive from GitHub Releases and verify its SHA-256 before unpacking:

```bash
curl -LO https://github.com/05221975/veilsight-governance/releases/download/v2.1.3/veilsight-governance-v2.1.3.tar.gz
echo "196f5d320fab012b838e8e42ec84042909cf5e04e9dab8d47640405756082bad  veilsight-governance-v2.1.3.tar.gz" | sha256sum -c -
tar -xzf veilsight-governance-v2.1.3.tar.gz
```

Unpack into a clean directory (or `--network=none` container) and run with bytecode generation disabled so Python does not write stray `.pyc` files into the verified tree:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 bin/vs-gov selftest
echo "EXIT=$?"
```

### Reference Verification Output (`v2.1.3`, Python 3.13, `EXIT=0`)

* `MANIFEST.sha256`: **146/146** exact match, `0` extra files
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

### Independent Verification (Pass 2 & Pass 3 — [Rigel Randolph](https://www.linkedin.com/in/rigel-randolph-62b171313))

Two independent, adversarial execution audits were performed by **[Rigel Randolph](https://www.linkedin.com/in/rigel-randolph-62b171313)** with full replayable evidence archives and SHA-256 manifests published under [`audits/`](audits/) so third-party evaluators can replay every check locally.

#### Pass 2 — Offline Core & Cross-Boundary Receipt Seam (`v2.0.0` Core, 2026-12-31)
* **Target & Evidence:** `v2.0.0` core release tarball (`180,157` bytes, SHA-256 `ec6883e754ab90b2db80cd4aa2263e2df286db39d2bbe5278358c7e22bab3579`, carried into `v2.1.1`). Replayable archive: [`audits/pass2/veilsight-pass2-archive-2027-01-01.zip`](audits/pass2/veilsight-pass2-archive-2027-01-01.zip) (`238,163` bytes, SHA-256 `22c636978898fe879aaaa0b29b56f8902b2d5f07fb066f7a56df9b522852dd25`, `20/20` manifest match in [`ARCHIVE__MANIFEST__01.txt`](audits/pass2/ARCHIVE__MANIFEST__01.txt)).
* **Verified paths:** Zero-network sandbox (`PYTHONDONTWRITEBYTECODE=1`, Python 3.12.3, `slhdsa 0.2.5`). Cold `selftest` passed (`EXIT=0`: `137/137` manifest, `110/110` `py_compile`, zero private keys/HMAC secrets/`.pyc`, `3/3` negative tamper rejections). Fresh bench hybrid keys reproduced deterministic `ALLOW`, `BLOCK` (`0.7`), and `DENY` (`0.9`) receipts (`~152–169 ms`), Merkle checkpoint (`23,446` bytes), `veilsight-audit`, and `veilsight-key-rotate --dry-run`.
* **Two-signer symmetry (replayed on `v2.1.1`):** `ledger_mixed.jsonl` failed closed under either single public key set alone (`row=4` on Rigel's bench; `row=0` on local `v2.1.1` replay) and verified whole (`rows=5`, `chain=OK`, `policy_pin=OK`) once both public key directories were merged.
* **Observed refusals & scope:** `veilsight-lockdown engage/release` failed closed as designed (`no hybrid private key pair` because the release ships zero private keys); network/loopback surfaces were out of scope for Pass 2.

#### Pass 3 — Second-Box Live Loopback, Operator Plane & MCP Proxy (`v2.1.1`, 2027-01-01)
* **Target & Evidence:** `veilsight-governance-v2.1.1.tar.gz` (`194,009` bytes, SHA-256 `fd260813d15c6ff12dab24aba2e813608377e356d4a6eaf66280a0f834d8eb43`, `145/145` manifest match, `113/113` `py_compile`, `selftest EXIT=0`, zero shipped private keys). Replayable archive: [`audits/pass3/veilsight-pass3-archive.zip`](audits/pass3/veilsight-pass3-archive.zip) (`325,778` bytes, SHA-256 `b3066ec8dda88327447ea12c9b22f49b179a7d321d2df788dc31a4c328d6e863`, `27/27` manifest match in [`ARCHIVE__MANIFEST__02.txt`](audits/pass3/ARCHIVE__MANIFEST__02.txt), full log in [`RUN__PASS3__01.md`](audits/pass3/RUN__PASS3__01.md)). Loopback-only (`127.0.0.1`), disposable bench oracle keys only (`0` private keys in return archive, verified by byte-level scan).
* **Phase 1 — Operator plane (`Steps 1–5 PASS`):** `gate serve` on loopback returned `200 ALLOW` with signed receipts (`"network_access":false,"ai_layer":false`); live `veilsight-lockdown engage` flipped identical probes immediately to `403 FAIL_CLOSED` (`LOCKDOWN_ACTIVE`) with **no sidecar restart**; `release` restored `200 ALLOW`; live `veilsight-key-rotate` rotated `bench-pass3-oracle` to `veilsight-oracle-pqc-v22-20270101T234611Z`, with pre- and post-rotation receipts verifying individually under both key IDs.
* **Phase 2 — Loopback MCP proxy (`3/3 PASS`):** Benign `echo_status` executed with a signed `ALLOW` receipt (`ledger_index 6`); high-entropy `system_exec` (`0.95`) was blocked at the proxy (`-32001`, `VEILSIGHT_GATE_DENY`, `ledger_index 7`) before reaching the downstream tool server; stopping `gate serve` forced `VEILSIGHT_GATE_FAIL_CLOSED` (`SIDECAR_UNREACHABLE`).
* **Findings resolved in `v2.1.2` (core cryptographic seam intact):**
  1. **`veilsight-verify ledger` vs. operator event rows (Phase 1 Step 6):** Exits `1` at `row=1` (`policy_id_missing_or_invalid=None`) because the verifier enforces a gate `policy_id` on every row while WORM `lockdown` and `key-rotate` event rows carry none. Rigel verified the cryptographic seam itself is intact (shipped gate-only ledger passes `4/4`, per-receipt cold checks pass under both key IDs, and all 6 Phase 1 rows recompute and hybrid-verify independently).
  2. **`veilsight-mass-audit` anchoring vs. tamper diff & wrapper path (Phase 3):** Clean batch audit passed (`audited=3`, `exit 0`, WORM chain intact), but a 1-byte valid-UTF-8 content flip re-anchors under a new hash (`exit 0`); only a decode-breaking byte (`0xFF`) exits `2` at `read`. Bare invocation also required setting `PYTHONPATH=<suite>/src:<suite>` for the `dynamics` import, and `lockdown`/`key-rotate` resolve state ROOT-relatively. All four tooling edges are patched and verified in **`v2.1.2`** (`gate_receipts.jsonl` replays `8/8` `PASS` with `op_events=3`; Variant A 1-byte flip caught under both `--expected-hashes` and `--verify-ledger`).

---

## Commercial Licensing & Instant Checkout (Stripe)
- **Tier 1 — Team / Production ($499/year):** https://buy.stripe.com/28E4gz6LZ0mz9d31N1eZ207 *(up to 10 seats / 25 nodes; internal use only; all `v2.x` releases)*
- **Tier 2 — Compliance & Mass-Audit Setup Pack ($2,500 one-time):** https://buy.stripe.com/28E9ATgmzfhtblb0IXeZ208 *(up to 25 seats / 50 nodes + compliance policy pack & mass-audit setup)*
- **Tier 3 — 90-Day OEM / Partner Integration Pilot ($5,000 one-time):** https://buy.stripe.com/28E7sL8U78T5dtj3V9eZ20b *(non-production pilot, 100% creditable toward OEM license)*
- **Tier 4 — Enterprise Air-Gapped / OEM Redistribution (from $25,000/year):** Contact RA144 Cosmic Technologies LLC (see `COMMERCIAL_LICENSE.md`)
- **Verified Release Archive (`v2.1.3`) SHA-256:** `196f5d320fab012b838e8e42ec84042909cf5e04e9dab8d47640405756082bad`
