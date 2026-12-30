# elog1-public-anchor

Public hash commitments for the ELOG/1 audit log. This repository contains
hashes only: no strategy parameters, no account data, no personal data, no salt.

## Anchor files

Each file under `anchors/` is a canonical JSON record (UTF-8, keys sorted,
2-space indent, trailing LF) committing to the state of a private audit log
at a point in time:

- `anchors/genesis-2026-12-31.json` — genesis anchor: snapshot-chain genesis
  hash, 69-combination manifest hash, simulation-script hash registry hash,
  per-script hashes, and the frozen DoD-04 design document hash.

Records marked `"interim_anchor": true` are interim genesis anchoring only.
Full DoD-04 anchoring (salted commitments, OpenTimestamps proofs, checkpoint
receipts) will be added after independent review. An interim anchor is not
DoD-04 acceptance.

## Verification

1. Recompute the SHA-256 of an anchor file; it must match the fingerprint
   confirmed out-of-band by the owner.
2. Check the commit history: `main` is protected against force-push and
   branch deletion, so published anchors cannot be silently rewritten.
3. Cross-check the hashes inside the record against the private log's
   manifest, script registry, and snapshot chain (owner-side verification).

## Append-only policy

Anchor files are only added, never modified or deleted. Corrections are
published as new anchor records referencing the superseded one.
