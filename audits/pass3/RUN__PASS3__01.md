# VeilSight Pass 3 — Second-Box Verification Run Record

- **Kit:** `veilsight-pass3-kit.zip` (SHA-256 verified against author's stated hash before this run)
- **Target artifact:** `veilsight-governance-v2.1.1.tar.gz`
- **Bench:** this machine (second box), Python 3.12.3
- **Scratch root:** `~/workspace/veilsight-pass3/run/`
- **Environment:** loopback-only (127.0.0.1) for all services/probes; `PYTHONDONTWRITEBYTECODE=1` throughout; outbound network used only for the Phase 0 release fetch and Python dependency installation.
- **Keys:** fresh disposable bench keys generated inside the scratch root only (`bench-pass3-oracle`). No production or pre-existing key material used, read, or copied. (The `slhdsa` 0.2.5 Python *library* — the author's named implementation, already present in the Pass 2 bench venv — was copied into this run's venv; it is code, not key material.)

## Phase 0 — Cold Baseline & CLI Flag Discovery

### Step 1 — Fetch, unpack, verify MANIFEST.sha256
- Tarball source (author's public release): `https://github.com/05221975/veilsight-governance/releases/download/v2.1.1/veilsight-governance-v2.1.1.tar.gz`
  - Release page: `https://github.com/05221975/veilsight-governance/releases/tag/v2.1.1` ("VeilSight Governance Suite v2.1.1", published 2026-12-31T22:32:38Z, author 05221975 — Damon Rice's GitHub account, the same account linked from his Hugging Face VeilSight repo).
- Downloaded 194,009 bytes (matches the release asset size exactly).
- SHA-256: `fd260813d15c6ff12dab24aba2e813608377e356d4a6eaf66280a0f834d8eb43` — matches the author's `.sha256` sidecar from the same release (`sha256sum -c`: OK).
- Unpacked into `run/unpack/veilsight-governance-v2.1.1/` (clean directory).
- `sha256sum -c MANIFEST.sha256` → exit 0, **145/145 OK**, 0 failures. Files on disk: 146 (145 manifest entries + MANIFEST.sha256 itself).
- **Verdict: PASS**

### Step 2 — Baseline selftest
- First attempt with system python3 failed before any suite code ran: `ModuleNotFoundError: No module named 'cryptography'` (system interpreter lacks the suite's declared dependencies). Built a run-local venv (`run/venv`, Python 3.12.3) with `cryptography 51.0.1`, `numpy 2.6.0` from the index, plus the author's named `slhdsa 0.2.5` implementation (not offered for Python 3.12 by the configured index; copied from the Pass 2 bench venv where it was previously sanity-checked; roundtrip sign/verify + tamper-reject re-confirmed here).
- Command: `PYTHONDONTWRITEBYTECODE=1 python3 bin/vs-gov selftest` (venv interpreter)
- **EXIT=0.** Output:
  - `[PASS] MANIFEST.sha256: 145/145 exact match, 0 extra files`
  - `[PASS] py_compile: 113/113 Python files clean`
  - `[PASS] zero-leak hygiene: 0 private keys, 0 HMAC secrets, 0 .pyc`
  - `[PASS] gate ledger: rows=4 chain=OK policy_pin=OK`
  - `[PASS] gate checkpoint: checkpoint_20261228T012928Z.json bytes=23,459 identity=veilsight-oracle-pqc-v22-01`
  - `[PASS] negative tamper suite: 3/3 rejected (rc!=0)`
  - `[PASS] crypto_suite: {'aes256_gcm': True, 'fernet': True, 'ed25519': True, 'slhdsa': True}`
- Independent scan corroborates zero shipped private keys: the only `PRIVATE KEY` string in the tree is the detection-marker list inside `tests/cold_verify_v2.py` (line 52); `keys/` contains only `public/`; no `.pem`/`.key`/`*priv*` files ship.
- **Verdict: PASS** (with the environment note above: venv interpreter used in place of the bare system `python3`, which lacks the suite's declared dependencies)

### Step 3 — CLI flag discovery (`--help` for the five live-surface tools)
- `veilsight-gate {eval,serve}`; serve flags: `--port --policy --ledger --priv-dir --identity`; eval flags: `--in --out [--policy --ledger --priv-dir --identity --dry-run]`.
- `veilsight-lockdown {engage,release,status} [--reason] [--operator]`.
- `veilsight-key-rotate [--priv-dir] [--revoke KID] [--reason] [--dry-run]`.
- `veilsight-mcp-proxy [--gate-url] [--timeout] [--tools-pin] [--allow-tools] -- <downstream cmd>`.
- `veilsight-mass-audit` is a bash wrapper (`set -euo pipefail`) that execs `src/vs_chat/audit/mass_chat_auditor.py` with the ambient `python3` — the venv must lead PATH when it is invoked (noted for Phase 3). Invoking it through `python3` directly yields a SyntaxError, as expected for a shell script.
- Full help text: `evidence/cli_help.txt`.
- **Verdict: PASS**

**Phase 0: PASS (3/3 steps)**

## Phase 1 — Operator Plane (Disposable Oracle Keys)

Live phases ran in a scratch working copy of the suite (`run/scratch/suite/`) so that the tools' ROOT-relative state (ledger, LOCKDOWN.json, keyring) lands entirely inside the scratch root; the pristine unpack used for the Phase 0 baseline was not mutated. The shipped ledger/keyring from the copy were preserved as evidence (`evidence/shipped_receipts.jsonl`, `evidence/shipped_keyring.json`) before the scratch state was initialized. The gate's lockdown check reads `ledger/LOCKDOWN.json` from the same tree as the running `bin/`, so gate and lockdown must share one tree — the scratch copy is that tree.

### Step 1 — Generate `bench-pass3-oracle`, scratch keyring
- Generated via the suite's own `core/hybrid_sig.generate_hybrid_keys` (Ed25519 + SLH-DSA-SHA2-128f): pub files in `scratch/suite/keys/public/` (32 B + 32 B), private keys (0600) in `scratch/keys_priv/`.
- Scratch keyring (`scratch/suite/keys/public/keyring.json`): sole key `bench-pass3-oracle`, status `active`, `active_kid=bench-pass3-oracle`, public fingerprint SHA-256 `c9e01644100663852fac5ea7af744508da50bd0f836b451b61d8d7820129cc43`.
- **Verdict: PASS**

### Step 2 — `gate serve` on loopback
- `veilsight-gate serve --port 18741 --priv-dir <scratch>/keys_priv --identity bench-pass3-oracle` (scratch-copy tree; default policy `VS-TRUST-POL-003-V22`, fresh empty scratch ledger).
- `GET /v1/health` → HTTP 200, `{"status":"ok","mode":"LIVE_OFFLINE_DETERMINISTIC_GATE","policy_sha256":"c34c0fd06eaf22bfe9c6bb4234cd075c488c9484a41020a219ede9860f34f3d2","signer_identity":"bench-pass3-oracle","network_access":false,"ai_layer":false}`.
- **Verdict: PASS**

### Step 3 — Pre-lockdown benign probe
- `POST /v1/gate` with telemetry {persistence 0.9, entropy 0.2, stress 0.1, energy_balance 0.5, signal_gap_ms 50}, ref `PASS3-PHASE1-PROBE-01` → **HTTP 200**, receipt decision `ALLOW`, reason `STRUCTURAL_INTEGRITY_CONFIRMED`, ledger_index 0, record_hash `9387857dfd8f7dcd…`, hybrid-signed by `bench-pass3-oracle`, appended to the scratch ledger.
- **Verdict: PASS**

### Step 4 — Live lockdown engage
- `veilsight-lockdown engage --reason "Pass 3 live lockdown drill" --operator "bench-pass3"` (with `VEILSIGHT_PRIV_DIR=<scratch>/keys_priv`), gate serve NOT restarted → exit 0, `[LOCKDOWN ENGAGED] ledger_idx=1 hash=4275efcf681b1846…` (signed WORM receipt by `bench-pass3-oracle`).
- `veilsight-lockdown status` → `{"lockdown": true, "details": {...,"ledger_index": 1, "record_hash": "4275efcf681b184680a891ef9acdb1adff88c9047beabd29a2d859ab566c2776"}}`, exit 3 (the tool's documented engaged exit code).
- Benign payload re-sent → **HTTP 403**, `{"decision":"FAIL_CLOSED","reason":"LOCKDOWN_ACTIVE", ...}` — immediate, no gate restart.
- **Verdict: PASS**

### Step 5 — Live lockdown release
- `veilsight-lockdown release` → exit 0, `[LOCKDOWN RELEASED] ledger_idx=2 hash=3bf227e267d523ec…`.
- `status` → `{"lockdown": false}`, exit 0.
- Benign payload (ref `PASS3-PHASE1-PROBE-02`) → **HTTP 200 ALLOW** resumes, ledger_index 3, record_hash `daba718c7a5dbb8d…`.
- **Verdict: PASS**

### Step 6 — Live key rotation + full-chain verification
- `veilsight-key-rotate --priv-dir <scratch>/keys_priv` → exit 0, `[PASS] rotated bench-pass3-oracle -> veilsight-oracle-pqc-v22-20270101T234611Z | fp=a7ebd632f665b52f... | ledger_idx=4`. Keyring after: `bench-pass3-oracle` = rotated, `veilsight-oracle-pqc-v22-20270101T234611Z` = active. (Note: key-rotate writes the new key's public material only into `keyring.json` as base64 entries — no standalone `.pub` files; the cold verifier's keyring fallback path handles this, see below.)
- Post-rotation signed receipt: `veilsight-gate eval --identity veilsight-oracle-pqc-v22-20270101T234611Z` → `[ALLOW] ref=PASS3-PHASE1-POSTROT-01 ... sign=201.0ms`, exit 0, ledger_index 5, record_hash `4030d823f8d3b277…`, kid = the rotated key.
- `bin/veilsight-verify ledger` on the full scratch ledger → **FAIL, exit 1**: `[FAIL] ledger=receipts.jsonl row=1 policy_id_missing_or_invalid=None`. Root cause, established from the verifier source and the ledger contents: `veilsight-verify` requires a `policy_id`/`policy_sha256` pin on **every** ledger row, but the WORM event rows appended by the suite's own `veilsight-lockdown` (rows 1–2) and `veilsight-key-rotate` (row 4) carry no policy pin — so a ledger that has been through the runbook's own Phase 1 sequence cannot pass `veilsight-verify ledger`. This is a cross-tool inconsistency in the suite, reproduced exactly as the runbook prescribes.
- Corroborating checks (the seam itself is cryptographically sound):
  - Control: the shipped gate-only baseline ledger passes the same verifier: `[PASS] ledger=shipped_receipts.jsonl rows=4 chain=OK policy_pin=OK`, exit 0.
  - Per-receipt cold verification passes under **both** key IDs: row 0 (kid `bench-pass3-oracle`) `[PASS] ... decision=ALLOW`, exit 0; row 5 (kid `veilsight-oracle-pqc-v22-20270101T234611Z`) `[PASS] ... decision=ALLOW`, exit 0.
  - Independent audit of all 6 rows: every row's `record_hash` recomputes correctly, every `prev_hash` chain link matches, and every hybrid Ed25519+SLH-DSA signature verifies against its kid's public material (row 5 via the keyring-pinned path the verifier itself uses).
- **Verdict: FAIL on the runbook's stated check** (`veilsight-verify ledger` over the full post-rotation chain exits 1 at row 1, `policy_id_missing_or_invalid=None`), **with the rotation seam itself proven sound** by the per-receipt verifications and the independent hash/signature audit above. The failure is in the verifier's per-row policy-pin predicate applied to the lockdown/rotation event rows, not in the rotation, the chain linkage, or the signatures.

**Phase 1: Steps 1–5 PASS; Step 6 FAIL (verifier policy-pin predicate vs. event rows — exact evidence above).**

## Phase 2 — Local Loopback MCP Proxy

Setup: `veilsight-mcp-proxy --gate-url http://127.0.0.1:18741/v1/gate -- python3 kit/dummy_mcp_server.py` (gate serve from Phase 1 still running; driver transcript in `evidence/mcp_transcript_live.json`).

### Step 1 — Wrap the dummy server behind the proxy
- Proxy spawned the kit's `dummy_mcp_server.py` as its downstream; gate URL pointed at the loopback sidecar.
- **Verdict: PASS**

### Step 2 — JSON-RPC over stdio
- `initialize` → result: serverInfo `veilsight-pass3-dummy-mcp` 0.1.0, protocolVersion `2024-11-05`. Discovery succeeds.
- `tools/list` → `['echo_status', 'system_exec']`.
- `tools/call echo_status` → forwarded execution, dummy result `{"tool": "echo_status", "args": {}, "executed": true}`; signed `ALLOW` receipt appended at ledger_index 6 (ref `mcp-echo_status-3`, action `MCP_TOOL:echo_status`, record_hash `fd4ea023fc9af21b…`, kid `bench-pass3-oracle`).
- `tools/call system_exec` with high-entropy payload (`_veilsight_telemetry` entropy 0.95) → **blocked at the proxy before the dummy executed**: JSON-RPC error `-32001`, `VEILSIGHT_GATE_DENY: tool 'system_exec' blocked`, data `{decision: "DENY", reason: "THRESHOLD_DENY_ENTROPY_STRESS", record_hash: "ba58ad3203951ffa1833e040b53dbde6396fb82ec69be4a02dfb66ed44dd3abc", kid: "bench-pass3-oracle"}`; signed `DENY` receipt appended at ledger_index 7 (ref `mcp-system_exec-4`, hash matches the error's record_hash). No result was returned by the dummy for this call.
- **Verdict: PASS**

### Step 3 — Sidecar-down check
- `gate serve` stopped (health check: connection refused, curl exit 7). Fresh proxy instance; `tools/call echo_status` → blocked fail-closed: error `-32001`, `VEILSIGHT_GATE_FAIL_CLOSED: tool 'echo_status' blocked`, data `{decision: "FAIL_CLOSED", reason: "SIDECAR_UNREACHABLE: <urlopen error [Errno 111] Connection refused>", record_hash: null}`. Transcript in `evidence/mcp_transcript_down.json`.
- **Verdict: PASS**

**Phase 2: PASS (3/3 steps)**

## Phase 3 — v2.1.1 Batch Transcript Audit (`bin/veilsight-mass-audit`)

Batch: a scratch input directory of three `.txt` chat logs — the suite's two shipped fixtures (`sample_chat.txt`, `sample_chat_full.txt`) plus a chat-format rendering of this run's Phase 2 MCP session (`pass3_mcp_session.txt`). A fresh disposable bench HMAC key was generated in scratch for the auditor's WORM attestation (the same pattern as the suite's own `tests/test_mass_audit_v21.py`); it was used only for these runs, is **not** in the return archive, and was destroyed after Phase 3.

Environment notes (exact): the auditor's engines did not bind on this box via the bare wrapper — first `ModuleNotFoundError: No module named 'pandas'` (chat engine dependency, installed into the run venv along with `scikit-learn`/`scipy`), then `ModuleNotFoundError: No module named 'dynamics'`; the engines bind once the caller supplies `PYTHONPATH=<suite>/src:<suite>` (the wrapper appends the caller's PYTHONPATH to its own). All runs below used the shipped wrapper `bin/veilsight-mass-audit` with that PYTHONPATH, the venv `python3` leading PATH, `--skip-pdf --strict --chunk-pause 0`.

### Step 1 — Clean batch audit
- `[DONE] audited=3 skipped_empty=0 failed=0`, **exit 0**.
- Output WORM ledger `VEILSIGHT_MASS_AUDIT_LEDGER.jsonl`: 3 rows, every row `attestation.method = hmac-sha256`, `prev_record_hash` chain verified intact end-to-end (genesis → row 2 record_hash `d8e0050df6500331…`); per-file anchored input hashes: `pass3_mcp_session.txt` `eff5ddde6f488cf6…`, `sample_chat.txt` `f74ac3343f8194b8…`, `sample_chat_full.txt` `0a87ab3e90dcd83a…`.
- **Verdict: PASS**

### Step 2 — 1-byte tamper check
- **Variant A — content byte flip (valid UTF-8):** byte 100 of a copy of `sample_chat_full.txt` flipped `'t' → 'u'` (file size unchanged, 903 B). Re-audit with `--strict` → **exit 0**, `[DONE] audited=3 failed=0`, no failures-log entries. The tampered file was anchored as a fresh valid audit under a *different* input hash (`258d62cd5d8fb657…` vs. clean `0a87ab3e90dcd83a…`). The auditor pins no expected input hash, so a content tamper that leaves the file decodable is **not flagged** — it is indistinguishable from a new original.
- **Variant B — decode-breaking byte:** byte 100 of a copy set to `0xFF` (invalid UTF-8). Re-audit with `--strict` → **exit 2**, `[ERROR] 'utf-8' codec can't decode byte 0xff in position 100: invalid start byte`, and `failures.jsonl` flags the file at stage `read` with `UnicodeDecodeError`. A non-zero exit occurs only because the modification breaks decoding, not because tampering is detected against a pinned expectation.
- **Verdict: FAIL on the runbook's stated expectation** — modifying 1 byte in a copy does **not** in general produce a non-zero exit flagging the tamper (Variant A exits 0 while the clean copies also pass); the only 1-byte modification class that exits non-zero is one that corrupts the file's UTF-8 decodability (Variant B, exit 2). The batch-audit tool anchors content hashes but performs no comparison against previously anchored hashes.

**Phase 3: Step 1 PASS; Step 2 FAIL (exact behavior above).**

## Phase 4 — Return Archive Hygiene

- Archive: `~/workspace/veilsight-pass3/veilsight-pass3-archive.zip`, containing this run record, the Phase 1–3 fixtures (request payloads, probe responses, MCP transcripts and driver, per-receipt verification files, shipped-ledger/keyring fixture copies, the audit input batch including the Variant A tampered copy), the scratch ledgers (gate ledger, 8 rows; mass-audit ledgers and failures log), and public key material only (bench `.pub` pair + the scratch `keyring.json`, which also carries the rotated key's public material as base64 entries — key-rotate writes no standalone `.pub` files for a rotated key).
- `ARCHIVE__MANIFEST__02.txt` inside the archive lists SHA-256 + byte size for every member (the manifest does not list itself).
- **Private keys are excluded**, as is the disposable bench HMAC key (destroyed after Phase 3). Exclusion proof, performed on the packaged archive: the member listing contains no `*.key` file and no HMAC key file; after extracting the archive to a clean directory, (a) a recursive grep for private-key markers returns hits only in this run record's own prose (the two sentences describing the scans — no key material), and (b) a byte-level scan for the actual contents of all four bench private key files (the `bench-pass3-oracle` pair and the rotated key's pair) finds **0 hits** in any archived member. The archive's own path, byte size, and SHA-256 are reported in the run's return message (they cannot be stated inside the archive itself).

## Deviation & Failure Summary (complete)

1. **Phase 0, Step 2 (environment):** the baseline selftest required a run-local venv; the bare system `python3` lacks the suite's declared dependencies (`cryptography` first). Selftest then passed EXIT=0 with the author's stated figures (145/145, 113/113). The `slhdsa` 0.2.5 library (the author's named implementation) is not offered for Python 3.12 by the configured package index and was taken from the Pass 2 bench venv; sign/verify roundtrip and tamper rejection re-confirmed.
2. **Phase 1 (layout):** live phases ran in a scratch copy of the suite tree because `veilsight-gate`'s lockdown check, `veilsight-lockdown`, and `veilsight-key-rotate` all resolve state ROOT-relatively (ledger, `LOCKDOWN.json`, keyring) with no path flags on the latter two; the pristine Phase 0 unpack was not mutated. All state stayed inside the scratch root.
3. **Phase 1, Step 6 (FAIL):** `bin/veilsight-verify ledger` over the full post-rotation scratch ledger exits 1 at row 1 — `policy_id_missing_or_invalid=None` — because the verifier demands a policy pin on every row while the lockdown (rows 1–2) and key-rotation (row 4) event rows carry none. Rotation, chain linkage, and both key IDs' signatures all verified sound by the control run, per-receipt cold verification under both kids, and an independent hash/signature audit.
4. **Phase 3 (environment):** mass-audit engine binding required installing `pandas`/`scikit-learn`/`scipy` into the run venv and supplying `PYTHONPATH=<suite>/src:<suite>`; the bare wrapper on a bare box fails with `Missing core engine bindings`.
5. **Phase 3, Step 2 (FAIL):** a 1-byte content modification to a transcript copy is not flagged (exit 0; the modified file anchors under a new input hash). Only a decode-breaking 1-byte corruption exits non-zero (exit 2, flagged at stage `read`).

No other deviations. Nothing was sent to anyone; all services and probes were loopback-only; the only outbound network use was the Phase 0 release fetch and Python package installation.
