# FFORS AIR-2 — Current repository integrity audit

Audit date: 2026-12-13.

## Source and scope

- Input: `FFORS--main (4).zip` (1,050,158 bytes).
- ZIP SHA-256: `df94935bb9135d2f99aa912a241c825213ea4e721c11b3359960d8e2a8875b21`.
- ZIP comment (snapshot commit identifier): `6271bef003bf665cd1e0369abfda08ff13032b86`.
- Comparison input: `FFORS--archive-2026-12-09.zip`.
- Scope: read-only file inventory, checksum verification, JSON syntax, relative README links and duplicate detection. No executable or physical validation, live remote authentication or simulator changes.

## Observed results

- 21 regular files; outer and embedded ZIP CRC checks passed.
- Root `SHA256SUMS.txt`: all 18 listed paths present, all 18 hashes match. Two AIR-1 records are not covered. The manifest itself is excluded from its own coverage by design.
- All 19 historical filenames retained; 17 files byte-identical after path reorganization, README and root manifest changed, two AIR-1 files added.
- All eight HTML files, including both frozen baselines, are byte-identical to the December 9 ZIP.
- Both AIR-1 files match the separately supplied original corrective documents byte for byte; uploaded AIR-1 manifest validates all 19 files in the historical ZIP.
- All six JSON files parse; all eight README relative version links resolve.
- No identical standalone file pairs; the embedded ZIP contains a byte-identical copy of the standalone reporting preview. Retain both.

## Proposed documentation-only correction

Retain the archived release and its historical manifest unchanged. Replace only the current main-branch root `SHA256SUMS.txt` with the accompanying updated manifest, and add this report at repository root in the same commit. Git history retains the previous main-branch manifest. The updated manifest covers the 20 existing files other than itself plus this report (21 entries for a projected 22-file tree). Paths are relative to the repository root. Exclusion: `SHA256SUMS.txt` cannot hash itself. No other file should change. The proposed manifest has been tested against the projected tree, not a post-upload remote snapshot.

## Acceptance status

Local audit and documentation preparation complete. Repository upload and independent post-upload comparison of the proposed files remain pending. If the branch has changed since the audited ZIP, regenerate against the new snapshot before committing. Hash matches establish byte consistency only, not authenticity or operational validity.

## Observed input inventory

| Path | Bytes | SHA-256 |
|---|---:|---|
| `FFORS_REPOSITORY_INTEGRITY_2026-12-09.md` | 3,605 | `c668835df9a35ec8d6bf68ac5240096ac25c66164527206df52cdc725a9bd73b` |
| `README.md` | 2,223 | `799a6f4c1b0c9d3f83f4a6fa73b0a09028a3df0a2a10d59a9bc9528c5f7f7899` |
| `SHA256SUMS.txt` | 1,906 | `760f6e6f0003ab903e2558d536988844b51e74546c50a847c9ccd9c7641925cd` |
| `archives/FFORS_1.6c_preview.zip` | 121,027 | `cf294913c3b410bd1248828dbf89870971d23107ada8e80bfc695714c23dc668` |
| `baselines/escort-simulator-REALISM_v1_4u.html` | 242,030 | `7a193956de72e8fde8dc5f11f425a7b42f17ab56cf1f7ee24f62e7a5d4f130db` |
| `baselines/escort-simulator-REALISM_v1_6b.html` | 322,923 | `60e4e1c51a26de89369e12ce08b94993008db381fd68e90dbaca119bc10d189e` |
| `config/FFORS_CFG_2_19048c49.json` | 2,284 | `9965a8b5e2b2fa5462164382f741dca8678e66a0adef3742610c81f6ccf18137` |
| `config/FFORS_LC_Presentation_Preference.json` | 110 | `e4f0e527b6c99095de7a6473509fbe6e4f24897940d502c5f540635d6069f0b8` |
| `previews/FFORS_UI_1_6_Presentation_Preview.html` | 347,746 | `ba8347ec4bebec28bf7cbeb6859eb3dfacaee2f4d25cd25c43de60a71343c426` |
| `previews/FFORS_UI_1_6a_Administrative_Preview.html` | 350,058 | `255e9daedea5369dabfc97603f86edec84c21bd560addd68f4d63a74a6501dc4` |
| `previews/FFORS_UI_1_6a_r1_Reporting_Preview.html` | 350,800 | `c24cd49e3083c4f898edbd8e1b9b7e6655fcee50b686bbcb7440339800ba0b28` |
| `validation/FFORS_AIR1_ARCHIVE_RECONCILIATION_2026-12-13.md` | 2,992 | `a6ab201aa37daf4ba9b7d1b5726db1904bea05d032ae6d3d76aaf76feb22de14` |
| `validation/FFORS_ARCHIVE_2026-12-09.sha256` | 1,835 | `804d773a3231fd09f8518e65feff6794429000c2a4f36e03a14dd131f1bf41eb` |
| `validation/FFORS_Batch_2026_12_03T03_17_14_737Z.json` | 14,431 | `ea4f5550ea0653b7a6d7ae965fdc72073852e2d030222c2d7a6303ff481ba231` |
| `validation/FFORS_UI_1_5_Administrative_Acceptance.json` | 2,682 | `702a4bacb8c7fb478ab32b992ed814ec05987326633ca30908af5956745b3365` |
| `validation/FFORS_UI_1_6_Presentation_Acceptance.json` | 1,502 | `496ff4c20124a7a6378609b10e896ded8e7f1e53474ac8063e42d38f00cf7202` |
| `validation/FFORS_UI_1_6a_Closeout.json` | 1,578 | `d09bd43f78a5cfeeb3edc392168b45ef7a7752aac87ca741c3038bf28400d5a4` |
| `validation/FFORS_v1_6cD_CLOSEOUT.md` | 1,839 | `ebad2b1eb81db47492fbbf01c0f702acb303cf44011f1d99a1ff003aa6601cd0` |
| `versions/FFORS_UI_1_3.html` | 340,705 | `ca3aeee66e0f29b81499462aeb43362eb992b7709de2eea575c2925fd8cbc7f3` |
| `versions/FFORS_UI_1_4.html` | 345,373 | `1c932e7441f69f59fc4877a56da9d9fc65c8f0c31c57635e61c648d70a256c24` |
| `versions/FFORS_UI_1_5.html` | 346,686 | `e7e662026050c3494ec057aadb6195ac2eb00b74b8685438652aee39ada49dec` |
