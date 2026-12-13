# FFORS AIR-1 — Archival integrity reconciliation

Audit date: 2026-12-13. Historical release tag: `archive-2026-12-09`.

## Source and scope

- Source: user-supplied `FFORS--archive-2026-12-09.zip` (1,047,463 bytes).
- ZIP comment: `d27a3671e9ec1476b8428fe5dad982478d2deffa` (matches the abbreviated commit displayed on the supplied GitHub release screenshot; not an independent remote authentication).
- ZIP SHA-256: `cd0be0079f8b5b2af30700ab4d19adeb5ece931de65d145d17829d64a71a87ae`.
- Scope: read-only byte inventory and checksums; no simulator execution or engine changes.

## Historical discrepancy

The archived `FFORS_REPOSITORY_INTEGRITY_2026-12-09.md` describes a prior 17-file snapshot named `FFORS--main.zip`. It states the accompanying checksum list covers that input snapshot. The actual archived `SHA256SUMS.txt` instead contains 49 entries, including unrelated controls, runner, inputs and schema paths absent from this archive. 48 referenced paths are missing, 1 present path mismatches and 0 entries match. The exact provenance of that historical list is not established. This is a manifest scope/consistency defect, not proof of corrupted simulator files.

| Present path | Historical expected SHA-256 | Observed SHA-256 |
|---|---|---|
| `README.md` | `518d3d4ab38c835e10e881153a66b0ba6b2d8756ddd5b11aaa17e9b7d07a5979` | `1f11acc997f1b9b312f92d9fa9a8415e4af2a8347794e295304ec4c79aef4aa0` |

## Corrective evidence

- New manifest: `FFORS_ARCHIVE_2026-12-09.sha256`.
- Manifest SHA-256: `804d773a3231fd09f8518e65feff6794429000c2a4f36e03a14dd131f1bf41eb`.
- Coverage: all 19 regular ZIP file entries, including the historical checksum manifest and historical audit report. The ZIP wrapper directory is excluded.
- ZIP CRC test: PASS.
- Reopened ZIP and compared every generated manifest entry: 19/19 PASS; no missing or extra file paths.
- Original ZIP SHA-256 unchanged after processing: PASS.

These newly generated fingerprints establish a reference for future comparisons to the downloaded snapshot. They do not establish prior authenticity, independent historical hash agreement, executable behavior, or physical/operational validity.

## Repository disposition

Preserve the existing tag, release, and original archive bytes. Add this report and the new manifest as separate documentation files on `main`; do not overwrite the historical `SHA256SUMS.txt` or move the tag. Manifest paths are relative to the extracted archive root, not the current `main` tree. The live repository was not accessed or modified during this audit. Repository upload and post-upload verification remain pending.

## Repeat verification (optional, on a system with sha256sum)

Extract the original ZIP into a separate directory. In the extracted `FFORS--archive-2026-12-09` directory, run `sha256sum -c /path/to/FFORS_ARCHIVE_2026-12-09.sha256` using the actual location of the new manifest. Expect 19 OK results. Do not compare this historical manifest against the evolving main branch.
