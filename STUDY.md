# e246y-level-e-selector-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001523 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-01T10:56:45Z |
| Merkle root | `9481351005bc1038ce9316c1dae0fb56bce98227df235c75cf6750798818a49f` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **LEVEL_E_PARTIAL** |
| Files | 11 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e246y-level-e-selector-2026-12-01/`.

## Contents

- `E246Y_DEVIATIONS.json`
- `E246Y_ENGINE_FREEZE.json`
- `E246Y_PREREGISTRATION.json`
- `E246Y_ROWS.json`
- `E246Y_RUN_REPORT.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `REPORT.md`
- `SALT.revealed.json`
- `VERIFICATION_RESULTS.json`
- `verify_e246y_offline.py`
