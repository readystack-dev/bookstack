# BookStack v26.12.1 — ReadyStack release `v26.12.1-CE-ubuntu24.04-r1`

Generated 2026-12-30 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/bookstack:v26.12.1-CE-ubuntu24.04-r1` (linux/amd64). Index digest `sha256:e0146a27edb6e759606712c0b51a584b0bda026a549592167b4fd3cf399811c6` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:9a20e50780df48099866f8c3f8f5c1d3435059762efa0353c7be1ecdced7b6e6` [`TARGET_DIGEST.txt`].
- **Upstream:** BookStack v26.12.1 built from source at `v26.12.1` of https://github.com/BookStackApp/BookStack — upstream notes: https://github.com/BookStackApp/BookStack/releases/tag/v26.12.1 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `bookstack`.
- **Build:** `source-rebuild-php`, built offline with `--network=none`.
- **Supersedes:** ReadyStack release `v26.09.3-CE-ubuntu24.04-r14`.

## What changed in this release

- Upstream version v26.09.3 → v26.12.1.
- This release moves BookStack from 26.09.3 to 26.12.1, a release of upstream's newer 26.12.x line. Upstream's release notes list what changed: https://github.com/BookStackApp/BookStack/releases/tag/v26.12.1

## Security status at release (measured 2026-12-29)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `bookstack` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/bookstack:v26.12.1-CE-ubuntu24.04-r1` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:9a20e50780df48099866f8c3f8f5c1d3435059762efa0353c7be1ecdced7b6e6`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 3 of 3 use cases passed (3 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /status` (200), `GET /login` (200), `GET /robots.txt` (200); the suite checks nothing else.

## Known issues

- None recorded.

## Defects fixed

- 52 problems found before release and fixed before it shipped (52 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/bookstack:v26.12.1-CE-ubuntu24.04-r1
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

