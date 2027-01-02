# PASS 2 RUN RECORD — VeilSight Governance v2.0.0, executed on this bench

Run 2026-12-31 (America/Chicago) at the principal's direction — the first
execution of Damon's code on this bench; every prior verification
(2026-12-18 → 2026-12-30) was static, his code read and never run.
Execution form: fresh unpack of the tarball of record (180,157 B,
SHA-256 ec6883e754ab90b2db80cd4aa2263e2df286db39d2bbe5278358c7e22bab3579,
matching its sidecar), PYTHONDONTWRITEBYTECODE=1, inside the
no-network sandbox (run-sandboxed; inputs declared, private /tmp and
home). Environment: Python 3.12.3 (his reference run: 3.13),
cryptography 51.0.1, numpy 2.6.0, slhdsa 0.2.5 (the implementation
already held on this bench), reportlab absent (as on his bench).

## Selftest — EXIT=0, all checks PASS, values matching his reference run

- MANIFEST.sha256: 137/137 exact match, 0 extra files
- py_compile: 110/110 Python files clean
- zero-leak hygiene: 0 private keys, 0 HMAC secrets, 0 .pyc
- gate ledger: rows=4 chain=OK policy_pin=OK verify=61.7ms (his: 136.3ms)
- gate checkpoint: checkpoint_20261228T012928Z.json bytes=23,459
  identity=veilsight-oracle-pqc-v22-01 verify=11.9ms (his: 36.2ms)
- negative tamper suite: 3/3 rejected (rc!=0)
- crypto_suite: aes256_gcm / fernet / ed25519 / slhdsa all True
- core module imports + SVG badge render OK; reportlab note identical

Timings differ (this bench is faster); every count, verdict, size and
identity matches his stated run exactly.

## CLI exercises — fresh bench-generated keys (identity bench-pass2-01)

Keys generated in-sandbox by the suite's own generate_hybrid_keys
(Ed25519 + SLH-DSA-SHA2-128f pair), held only in the run's scratch dir.

- veilsight-gate eval (signed, fresh ledger chained from genesis):
  ALLOW / STRUCTURAL_INTEGRITY_CONFIRMED (sign 152.4ms);
  BLOCK / THRESHOLD_BLOCK_DRIFT at entropy 0.7 (sign 169.1ms) — the
  Dec 25 live specimen's reason, reproduced on demand;
  DENY / THRESHOLD_DENY_ENTROPY_STRESS at entropy 0.9 (sign 156.1ms).
  A fourth signed ALLOW was appended to a copy of his bench ledger
  (his 4 receipts + this bench's 1).
- veilsight-verify: original bench ledger PASS (rows=4, 65.0ms);
  fresh bench ledger PASS under the bench keys (rows=3, 32.3ms);
  the mixed 5-receipt ledger FAILS CLOSED at row 4 under his keys
  alone (signature_invalid identity=bench-pass2-01 — an unknown kid
  is refused, not skipped) and PASSES whole (rows=5, chain=OK,
  policy_pin=OK, 54.8ms) with a merged public dir holding both
  signers' keys. Two-signer verification demonstrated live.
- veilsight-audit: original ledger PASS (entries=4, tip 48edf9cd…);
  fresh ledger PASS under the bench pub dir (entries=3, tip
  1b10a66a…). (A first audit run pointed at the wrong pub dir failed
  at index 0 — this bench's invocation error, cured by the rerun;
  recorded so the FAIL is not mistaken for a suite result.)
- veilsight-checkpoint: sealed over the fresh ledger (entries=3,
  root 8ee7fef9808450527c4ca5cb…, sign 218.7ms);
  veilsight-verify checkpoint PASS (23,446 bytes, identity
  bench-pass2-01, verify 39.5ms).
- veilsight-key-rotate --dry-run: exercised — resolves the keyring's
  active identity (the 2026-12-26 rotated kid
  veilsight-oracle-pqc-v22-20261226T200234Z) and reports the pending
  rotation (new kid + public fingerprint) without writing.
- veilsight-lockdown engage / release: NOT exercisable on this
  bench, by design. Both are signed acts under the oracle identity;
  they resolve the keyring's active key and fail closed
  (FileNotFoundError: no hybrid private key pair) because the
  tarball ships zero private keys. status reads fine
  ({"lockdown": false}). Bound of Pass 2: the operator-plane acts
  (lockdown, live rotation) are exercisable only by the key holder;
  on a third-party bench they refuse, which is the fail-closed
  property itself, observed rather than assumed.

## Grade

Execution grade, whole suite surface as exercised above. What Pass 2
adds over Pass 1: the suite's behavior when run — deterministic
decisions at the policy thresholds, hybrid signing at ~150–220ms per
act on this bench, fail-closed refusal of unknown signers and of
keyless operator acts — is now observed, not inferred from source.
Not exercised: the MCP proxy and OTEL export CLIs (network-shaped
surfaces, outside the offline pass), and gate serve (the loopback
sidecar mode).
