# ksr25l-long-horizon-memory-rsi-2026-12-02

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001657 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-02T22:04:30Z |
| Merkle root | `76790d6cec7bc528daafc6fbf97304cfd5c538cb88045a7dba0246bf651b9fba` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **LONG_HORIZON_PERSISTENCE_PARTIAL** |
| Files | 12 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr25l-long-horizon-memory-rsi-2026-12-02/`.

## Contents

- `KSR25L_FREEZE.json`
- `KSR25L_GATES.json`
- `KSR25L_REPORT.json`
- `KSR25L_REPORT.md`
- `KSR25L_RESULTS.json`
- `KSR25L_ROWS.json`
- `KSR25L_TAMPER.json`
- `KSR25L_TRINITY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `SIGNATURE.json`
- `verify_ksr25l_offline.py`
