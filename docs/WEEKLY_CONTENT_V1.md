# Weekly content v1 — DRAFT

This contract is a proposed implementation target for SS-V47-LEAGUE-001. No running client or publishing keys exist yet. No package may be released until management approves the completed Android integration, scores, map evidence and signature verification.

## Identity and schedule

- Week starts Sunday 07:00 UTC, matching the weekly Google Play Games reset; it ends at the next Sunday 07:00 UTC (exclusive).
- `week_code`: eight-character UTC start date YYYYMMDD, **string**, not ISO week number.
- `map_code`: week_code plus two-digit difficulty position (01 easy, 02 medium, 03 hard, 04 very_hard), **string**. Never reuse a map code for different bytes.
- A released week's map data must not be edited or replaced in-place. If a release is unusable, disable competitive scoring for it and seek management approval for the recovery procedure; do not silently substitute maps under the same identity.
- A new week is independent of local campaign saves and previous weekly results. Match league results to verified PGS player ID and week/map code, not the selected campaign slot.

## Bundle and acquisition

Public GitHub release asset: `weekly-pack.zip`. Fetch the fixed HTTPS latest-release URL listed in the README; use one ZIP to avoid split manifest/map races. Use a finite timeout, HTTP caching/ETags when available and bounded background retry. Do not send player IDs, tokens or saved game data to GitHub.

Expected archive entries only:

```
map_code.json
map_code.json.sig
maps/easy.json
maps/medium.json
maps/hard.json
maps/very_hard.json
```

The manifest must conform to schema/map_code.schema.json. The example is deliberately fictitious: never serve it to players. Each map will use the existing Son Satır level JSON contract, subject to engine validation. No executable code, scripts or arbitrary URLs are distributed.

### Integrity

- Proposed signature: ECDSA P-256 / SHA-256 (DER-encoded signature, stored as raw bytes in map_code.json.sig), over the exact UTF-8 bytes of map_code.json. Embed a trusted public-key allowlist by key_id in the application; any private key stays outside every public repository. Do not create a production key as part of this setup.
- Verify the signature and current schema/minimum app version before trusting manifest fields. Verify map paths, byte counts and SHA-256 over exact bytes.
- Reject unknown/duplicate archive entries, duplicate JSON keys, traversal, absolute paths, symlinks and oversized downloads/extraction; proposed bounds: 2 MiB zip, 1 MiB + 64 KiB total uncompressed, 64 KiB manifest, 1 KiB signature, 256 KiB per map. Enforce exact per-map bounds regardless of ZIP metadata.
- Validate all four maps against the engine and identifiers, and validate UTC timestamps, Sunday boundaries, exact seven-day duration, week_code/start date and map_code prefix. JSON Schema alone cannot verify cross-field constraints or hashes.
- Stage in temporary private storage; atomically switch active package only after every validation succeeds. On transfer failure, keep last validated package and report the error; expired content may be played as practice but cannot contribute to the current competitive score.
- Never use only device time as evidence for competitive week eligibility. Do not submit stale-week results or results from unverifiable/ambiguous week boundaries. An authoritative server is required for fully trusted competitive submissions; client-only PGS is not a complete anti-cheat system.

## Scoring (proposal; V47 game acceptance pending)

| Difficulty | Points per star | Maximum |
|---|---:|---:|
| easy | 100 | 300 |
| medium | 200 | 600 |
| hard | 300 | 900 |
| very_hard | 400 | 1200 |

Maximum weekly total: 3000. Only successful validated wins count; per map retain the highest earned star count, and credit only the positive improvement. Replays, account changes, new save slots and duplicate asynchronous callbacks must not duplicate points. Submit the absolute week's cumulative score to PGS, not increments. Do not upload campaign or editor results. Cross-device/account integrity requires specific acceptance; PGS maximum-score semantics alone do not merge per-map records.

## Release gate

1. Author the four maps in the private development repository; keep future content, solver answers and keys private.
2. Run engine validation, solver replay certification, difficulty review and physical-device acceptance.
3. Freeze exact map bytes, generate unique manifest, compute SHA-256, and sign with the approved release key.
4. Verify the packaged ZIP against the production client's validation rules.
5. Publish only the approved active week's asset; inspect the actual public download and record its SHA-256.
6. Keep past releases immutable. The next week uses a new tag (e.g. weekly-20270103), new code and new manifest.

No release, keys, maps or app integration are included in the initial repository configuration.
