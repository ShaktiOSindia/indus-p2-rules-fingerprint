# Fingerprint of frozen measurement rules (Indus script, paper 2)

This repository fixes in public, before any analysis is run, the SHA-256 fingerprint of a measurement
specification. The full specification will be published here later; anyone can then check that it is the text
fixed today, unchanged.

| | |
|---|---|
| Document | Measurement rules for the second paper of a series on the Indus script ("P2 rules", version 4) |
| SHA-256 | `14d6e02b37b1c5222d9d067ac62042d4e47b25434d7a7858d47ef3ff2f6e8f22` |
| Form hashed | the file as UTF-8 with LF line endings, 27,678 bytes |
| Fixed | 28 November 2026, before any analysis under these rules was run |
| Author | Praveen Khanna (ORCID 0009-0000-7052-4406) |
| Paper 1 code | https://github.com/ShaktiOSindia/indus-two-regimes-code (tag v1.0-chr2027) |

To check a published copy (Python 3, standard library only):

    python -c "import hashlib,sys; print(hashlib.sha256(open(sys.argv[1],'rb').read().replace(b'\r\n', b'\n')).hexdigest())" P2_RULES.md

The time in a Git commit is set by the author's computer. An independent record of when this page existed is the
Internet Archive snapshot listed below.

Internet Archive snapshots (taken right after publication):

- this README at the publishing commit, archived 2026-11-28 11:34:57 UTC:
  https://web.archive.org/web/20261128113457/https://raw.githubusercontent.com/ShaktiOSindia/indus-p2-rules-fingerprint/c310bb5fbd131141a96f01fb6dabb23317aca549/README.md
- the repository page, archived 2026-11-28 11:33:34 UTC:
  https://web.archive.org/web/20261128113334/https://github.com/ShaktiOSindia/indus-p2-rules-fingerprint
