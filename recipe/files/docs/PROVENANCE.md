# Provenance — BookStack (`v26.12.1-CE-ubuntu24.04-r1`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/BookStackApp/BookStack
- Revision built: `v26.12.1` (commit `e3198608d9f6c797ab31fec8b3fa38821ed45f33`)
- Source tree: `2414b3f69cf45372ccc541fa1ee04d2b6f2a4bfc9cc96bed2aa3c44660349d0c` over 2649 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-php`; base image `ubuntu:24.04`
- Built with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1798561678` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/bookstack:v26.12.1-CE-ubuntu24.04-r1` — index digest `sha256:e0146a27edb6e759606712c0b51a584b0bda026a549592167b4fd3cf399811c6` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:9a20e50780df48099866f8c3f8f5c1d3435059762efa0353c7be1ecdced7b6e6` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/bookstack:v26.12.1-CE-ubuntu24.04-r1`

## Pinned inputs, and why

- 46 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 2, image digests 3, language runtimes and toolchains 2, dependency versions readystack sets 27, pins in the kit's dockerfiles 3, readystack's build engine 2, dependencies upstream chose 2, services the release checks run beside 3).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-bookstack-v26.12.1-CE-ubuntu24.04-r1.trail.json`, published beside this archive and signed with the release key (`ReadyStack-bookstack-v26.12.1-CE-ubuntu24.04-r1.trail.json.sigstore`), and readable at https://readystack.dev/products/bookstack/trail/v26.12.1-CE-ubuntu24.04-r1.

