# e425-ledger-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** The equal-experience ledger: parity 3/3, and the exceptions that move.

| | |
|---|---|
| OMEGA seal | OMEGA-000000589 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T16:12:18Z |
| Merkle root | `6970134b9fabcbe3c0236072d0a5fb0346fdf78048b45c7ed04d21990ed8ce61` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **EQUAL_EXPERIENCE_LEDGER_VERIFIED** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e425-ledger-2026-11-27/`.

## Contents

- `LEDGER_ACCEPTANCE_REGISTRY.json`
- `LEDGER_DEVIATIONS.json`
- `LEDGER_EXTERNAL_REVIEW_STATUS.json`
- `LEDGER_FINAL_REPORT.md`
- `LEDGER_LIMITATIONS.md`
- `LEDGER_MANIFEST.json`
- `LEDGER_NEXT_PLAN.md`
- `LEDGER_OMEGA_SEAL.json`
- `LEDGER_PREREGISTRATION.json`
- `LEDGER_PREREGISTRATION_FREEZE.json`
- `LEDGER_PUBKEY.pem`
- `LEDGER_PUBLIC_SUMMARY.md`
- `LEDGER_RUN_REPORT.json`
- `LEDGER_SIGNED_BODY.json`
- `LEDGER_SOURCES.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SMF_ARMS.json`
- `verify_ledger_offline.py`
