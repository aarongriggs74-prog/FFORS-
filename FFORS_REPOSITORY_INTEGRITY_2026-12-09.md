# FFORS repository integrity audit

Date: 2026-12-09. Scope: read-only archival checks on the user-supplied GitHub ZIP snapshot, not live repository access or executable testing.

Archive: `FFORS--main.zip` (1,042,694 bytes).

Archive SHA-256: `2a4c4c3a67db8baeb53ac46f7a978cd276f7e9468235f1b32ac05f3b5bff06ec`.

## Results

- Outer and embedded ZIP CRC checks passed.
- All 17 root files were hashed; all eight principal HTML versions matched prior copies or documented fingerprints.
- Four files match previous separately supplied file bytes; six match prior documented hashes; one matches a receipt inside this ZIP only; six have recorded hashes but no comparison reference established. Zero mismatches among comparisons performed.
- No identical root-file byte content was found.
- The embedded ZIP holds a renamed copy of the standalone reporting preview with identical SHA-256. Preserve both until a separate archive retention decision.
- README includes all eight versions. Minor formatting defect: an extra trailing pipe in the UI 1.6a-r1 row.

## Inventory and evidence

| File | Bytes | Status | Comparison evidence |
|---|---:|---|---|
| `FFORS_1.6c_preview.zip` | 121,027 | RECORDED_NO_REFERENCE | No comparison reference established |
| `FFORS_Batch_2026_12_03T03_17_14_737Z.json` | 14,431 | MATCH_INTERNAL_RECORD_ONLY | Receipt inside same ZIP: FFORS_UI_1_5_Administrative_Acceptance.json |
| `FFORS_CFG_2_19048c49.json` | 2,284 | RECORDED_NO_REFERENCE | No comparison reference established |
| `FFORS_LC_Presentation_Preference.json` | 110 | RECORDED_NO_REFERENCE | No comparison reference established |
| `FFORS_UI_1_3.html` | 340,705 | MATCH_PRIOR_RECORD | Library: FFORS_UI_1_5_QA.json (2026-12-02) |
| `FFORS_UI_1_4.html` | 345,373 | MATCH_PRIOR_RECORD | Library: FFORS_UI_1_5_QA.json (2026-12-02) |
| `FFORS_UI_1_5.html` | 346,686 | MATCH_PRIOR_RECORD | Prior FFORS_UI_1_6a_Closeout.json (2026-12-04) |
| `FFORS_UI_1_5_Administrative_Acceptance.json` | 2,682 | RECORDED_NO_REFERENCE | No comparison reference established |
| `FFORS_UI_1_6_Presentation_Acceptance.json` | 1,502 | RECORDED_NO_REFERENCE | No comparison reference established |
| `FFORS_UI_1_6_Presentation_Preview.html` | 347,746 | MATCH_PRIOR_RECORD | Prior FFORS_UI_1_6a_Closeout.json (2026-12-04) |
| `FFORS_UI_1_6a_Administrative_Preview.html` | 350,058 | MATCH_PRIOR_RECORD | Prior FFORS_UI_1_6a_Closeout.json (2026-12-04) |
| `FFORS_UI_1_6a_Closeout.json` | 1,578 | MATCH_PRIOR_COPY | Prior conversation upload: FFORS_UI_1_6a_Closeout.json |
| `FFORS_UI_1_6a_r1_Reporting_Preview.html` | 350,800 | MATCH_PRIOR_COPY | Prior conversation upload: FFORS_UI_1_6a_r1_Reporting_Preview (1).html |
| `FFORS_v1_6cD_CLOSEOUT.md` | 1,839 | MATCH_PRIOR_COPY | Prior conversation upload: FFORS_v1_6cD_CLOSEOUT(1).md |
| `README.md` | 809 | RECORDED_NO_REFERENCE | No comparison reference established |
| `escort-simulator-REALISM_v1_4u.html` | 242,030 | MATCH_PRIOR_RECORD | Library: FFORS_v1_4u_INDEPENDENT_AUDIT.txt (2026-11-04); MASTER_HISTORICAL_VERSION_INDEX.csv |
| `escort-simulator-REALISM_v1_6b.html` | 322,923 | MATCH_PRIOR_COPY | Prior conversation upload: escort-simulator-REALISM_v1_6b.html |

## Limitations

Matching historical fingerprints demonstrates byte consistency with the available records, not independent authentication of the original releases, executable behavior, or physical validity. No simulation was run, no source was modified, and no repository files were deleted, moved, or renamed. The accompanying SHA256SUMS.txt records the 17-file input snapshot only; it does not cover files added later.
