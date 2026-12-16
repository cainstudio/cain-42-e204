# Checksum notes

Checked 16 December 2026 at commit `a908fa4`, as part of an internal check of every checksum list in the public CAIN-42 repositories.

Some checksum lists here name files that are not in this repository, or whose contents differ from the listed checksum. The lists and the files have been left exactly as they were. This note only records the differences.

| | Entries |
|---|---:|
| Entries in all checksum lists | 30 |
| Present here, but different from the listed checksum | 1 |
| Not in this repository; identical copy in another public CAIN-42 repository | 0 |
| Not in any public CAIN-42 repository | 11 |

## Files that differ from the listed checksum

Each of these files has only one version in this repository's public history. The difference was therefore already there when the file was first published here.

| List | File | Listed | Published | What was found |
|---|---|---|---|---|
| `E204_EVIDENCE_MANIFEST.json` | `IP_MANIFEST.json` | `32794af98f2f` | `eb7cac875a4b` | The listed version is in this repository at `bundle/IP_MANIFEST.json`. |

## Listed files that are not here

Entries with no public copy: 11. Found in the project's private archive: 0. Not found there either: 11. Outside readers cannot check the private archive.

Some lists name withheld source code on purpose, so that its checksum is on record. Others name files that were never uploaded. The lists do not always say which, so this note does not guess.

| List | Copy in another public repository | No public copy |
|---|---:|---:|
| `IP_MANIFEST.json` | 0 | 6 |
| `bundle/IP_MANIFEST.json` | 0 | 5 |

Every entry, with its full checksum and the location of any public copy, is in [`CHECKSUM_GAPS.csv`](CHECKSUM_GAPS.csv).

## Limits of this check

It compares checksums only. It does not test whether any result is correct, and archives such as `.zip` files were not opened. The private archive was searched by file name, so a renamed copy could have been missed. It was run by the project itself and is not an external review.
