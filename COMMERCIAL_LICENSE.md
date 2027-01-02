# VeilSight Governance Suite — Commercial License & Order Schedule (v1.1)

**Licensor:** RA144 Cosmic Technologies LLC ("Licensor"), Holly Hill, Florida, USA
**Product:** `veilsight-governance` v2.x Standalone Offline Governance & PQC Audit Suite
**Contact:** demonrice@gmail.com | (386) 999-8389

> **Note:** Payment of an applicable tier fee via an authorized Licensor Stripe Checkout link or countersigned invoice constitutes acceptance of this Commercial License for the selected tier ("Order"). This template is a commercial software license structure prepared for standard B2B sales; enterprise buyers requiring custom riders may request a countersigned Order Form.

---

## 1. Commercial License Tiers

| Tier | Scope of Grant | Fee Structure | Ideal Buyer |
|---|---|---|---|
| **Tier 1 — Team / Production Commercial License** | Non-exclusive internal production use for **1 legal entity** (up to **10 seats / 25 enforcement nodes**), covering all `v2.x` minor/patch releases (`v2.1.0+`). Includes commercial use of all **11 offline CLIs** (`veilsight-gate`, `veilsight-mcp-proxy`, `veilsight-mass-audit`, `veilsight-otel-export`, `veilsight-verify`, `veilsight-pack`, etc.) with hybrid Ed25519 + NIST FIPS 205 (SLH-DSA) WORM receipts. Internal use only; no OEM redistribution. | **$499 / year** (recurring annual license) | AI agent teams, MCP server builders, indie SaaS & dev-tools shops |
| **Tier 2 — Compliance & Mass-Audit Setup Pack** | Non-exclusive internal production license for **1 legal entity** (up to **25 seats / 50 enforcement nodes**, `v2.x` branch) **PLUS**: one custom SHA-256-pinned policy contract tailored to buyer's tool/chat workflow, one configured `veilsight-mass-audit` / `veilsight-mcp-proxy` starter bundle, a cold-verified `MANIFEST.sha256` + Merkle checkpoint proof bundle, and a 1-page EO 14412 / NIST FIPS 205 (SLH-DSA) architecture compliance brief. Internal use only; no OEM redistribution. | **$2,500 one-time** (ACH Direct Debit or card) | Security engineers, boutique AI consultancies, fractional CISOs, Web3/fintech ops |
| **Tier 3 — 90-Day OEM / Partner Integration Pilot** | Non-exclusive **90-day non-production integration pilot** authorizing buyer to evaluate and integrate `veilsight-gate`, `veilsight-verify`, and hash-only anchor output into one partner platform or settlement rail (no production resale rights), with transition path to an annual enterprise license or commercial OEM redistribution agreement. | **$5,000 one-time pilot** (100% creditable toward annual/OEM agreement) | Infrastructure platforms, agent gateways, cross-chain settlement & compliance vendors |
| **Tier 4 — Enterprise Air-Gapped / OEM Redistribution** | Multi-enclave or unlimited air-gapped production deployment, FIPS 205 key-rotation onboarding, custom compliance profiles, or commercial OEM redistribution rights under a countersigned Order Form / OEM addendum. | **From $25,000 / year** (direct invoice / custom Order Form) | Regulated enterprises, defense/finance enclaves, platform OEMs |

---

## 2. Grant of Rights (Non-Exclusive, No Buyout)

Subject to full payment of applicable fees, Licensor grants Licensee a **non-exclusive, non-transferable, non-sublicensable** (except as expressly authorized in writing under an OEM addendum) license to install, execute, and modify the Software strictly within the Scope of Grant for the purchased Tier.

* **No Ownership Transfer:** Licensor retains sole and exclusive ownership of all copyrights, trade secrets, trademarks, and patent rights in the Software, including rights associated with U.S. Provisional Patent Application No. **63/976,790** and any continuations, divisionals, or utility filings claiming priority thereto.
* **No Exclusive Assignment or Obligation:** Nothing in this Agreement grants an exclusive license, assignment, or security interest in any patent or patent application of Licensor or its founders.
* **Confidentiality & Trade Secrets:** Only the files delivered in the signed `veilsight-governance-v2.x` release archive (`MANIFEST.sha256`) are licensed. Licensor's separate multi-domain primitives, datasets, and research weights remain excluded trade secrets.

## 3. Verification & Delivery Integrity

Every commercial delivery includes:
1. Reproducible release archive (`veilsight-governance-v2.x.tar.gz`) and matching `.sha256` checksum;
2. File-level `MANIFEST.sha256` verification passing `PYTHONDONTWRITEBYTECODE=1 python3 bin/vs-gov selftest` (`EXIT=0`) in a `--network=none` container; and
3. Zero embedded private keys, zero HMAC secrets, and zero external telemetry phone-home.

Licensee generates and controls its own signing keys (`Ed25519` + `SLH-DSA` FIPS 205) locally; Licensor never holds or accesses Licensee private keys.

## 4. Support & Updates

* **Tier 1:** Email bug-report intake and access to `v2.x` security/maintenance patches during the active term (no guaranteed SLA).
* **Tier 2 & Tier 3:** Includes up to **3 business days** of async configuration review (Tier 2) or **14 days** of technical integration correspondence (Tier 3) via email.
* **Tier 4:** Custom SLA, air-gapped enclave onboarding, and dedicated integration support per countersigned Order Form.

## 5. Warranty Disclaimer & Limitation of Liability

THE SOFTWARE IS PROVIDED **"AS IS"** WITHOUT WARRANTY OF ANY KIND. TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, LICENSOR'S TOTAL CUMULATIVE LIABILITY ARISING OUT OF OR RELATED TO THIS LICENSE SHALL NOT EXCEED THE TOTAL FEES ACTUALLY PAID BY LICENSEE TO LICENSOR IN THE TWELVE (12) MONTHS IMMEDIATELY PRECEDING THE EVENT GIVING RISE TO LIABILITY.

## 6. Governing Law

This Commercial License is governed by and construed in accordance with the laws of the **State of Florida**, without regard to conflict-of-law principles. Any dispute shall be brought exclusively in the state or federal courts having jurisdiction over **Volusia County, Florida**.
