# VeilSight Governance Suite — Commercial License & Order Schedule (v1.0)

**Licensor:** RA144 Cosmic Technologies LLC ("Licensor"), Holly Hill, Florida, USA
**Product:** `veilsight-governance` v2.x Standalone Offline Governance & PQC Audit Suite
**Contact:** demonrice@gmail.com | (386) 999-8389

> **Note:** Payment of an applicable tier fee via an authorized Licensor Stripe Checkout link or countersigned invoice constitutes acceptance of this Commercial License for the selected tier ("Order"). This template is a commercial software license structure prepared for standard B2B sales; enterprise buyers requiring custom riders may request a countersigned Order Form.

---

## 1. Commercial License Tiers

| Tier | Scope of Grant | Fee Structure | Ideal Buyer |
|---|---|---|---|
| **Tier 1 — Team / Startup Commercial License** | Non-exclusive internal production use for **1 legal entity** (up to **25 seats / 50 deployed enforcement nodes**), covering all `v2.x` minor/patch releases (`v2.1.0`+). Includes commercial use of all 10 CLIs (`veilsight-gate`, `veilsight-mcp-proxy`, `veilsight-mass-audit`, `veilsight-otel-export`, `veilsight-verify`, etc.). | **$399 / year** (or **$499 one-time** perpetual for `v2.x` branch) | AI agent teams, MCP server builders, indie SaaS & dev-tools shops |
| **Tier 2 — Compliance & Mass-Audit Implementation Pack** | Everything in **Tier 1** (1-year commercial license) **PLUS**: one custom SHA-256-pinned policy contract tailored to buyer's tool/chat workflow, one configured `veilsight-mass-audit` / `veilsight-mcp-proxy` starter bundle, a cold-verified `MANIFEST.sha256` + Merkle checkpoint proof bundle, and a 1-page EO 14412 / NIST FIPS 205 (SLH-DSA) architecture compliance brief. | **$1,250 one-time** (ACH Direct Debit or card) | Security engineers, boutique AI consultancies, fractional CISOs, Web3/fintech ops |
| **Tier 3 — OEM / Embedded Partner Pilot** | Non-exclusive **90-day commercial integration pilot** authorizing buyer to integrate `veilsight-gate`, `veilsight-verify`, and hash-only anchor output into one partner platform or settlement rail (e.g., external continuity chain), with transition path to annual enterprise license or commercial usage royalty. | **$2,500 pilot** (credits toward annual/OEM agreement) | Infrastructure platforms, agent gateways, cross-chain settlement & compliance vendors |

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

## 5. Warranty Disclaimer & Limitation of Liability

THE SOFTWARE IS PROVIDED **"AS IS"** WITHOUT WARRANTY OF ANY KIND. TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, LICENSOR'S TOTAL CUMULATIVE LIABILITY ARISING OUT OF OR RELATED TO THIS LICENSE SHALL NOT EXCEED THE TOTAL FEES ACTUALLY PAID BY LICENSEE TO LICENSOR IN THE TWELVE (12) MONTHS IMMEDIATELY PRECEDING THE EVENT GIVING RISE TO LIABILITY.

## 6. Governing Law

This Commercial License is governed by and construed in accordance with the laws of the **State of Florida**, without regard to conflict-of-law principles. Any dispute shall be brought exclusively in the state or federal courts having jurisdiction over **Volusia County, Florida**.
