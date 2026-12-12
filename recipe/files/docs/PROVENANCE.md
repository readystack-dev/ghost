# Provenance — Ghost (`v6.81.0-CE-ubuntu24.04-r3`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/TryGhost/Ghost
- Upstream release: `v6.81.0` (commit `48a020108dd2b375d6ca887b977635bb37e64060`), the source revision of the release artifact this image is built from
- Release artifact: https://registry.npmjs.org/ghost/-/ghost-6.81.0.tgz (sha256 `56cacd96c84407f13ee01c541ff5b0e10424bf28626d6291071d0240bb0c2cb4`); the build installs it
- Source tree: `b39ae0980bb0dbe56a2a9a16e1d3c193276b5dfe04823bb46fbf87934bb6ed8b` over 9956 files [`docs/provenance/SOURCE_TREE_HASH.json`] — upstream's tree at that revision, cloned for the licence and Community Edition audit; the image is not built from it
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-node`; base image `ubuntu:24.04`
- Built with `--network=none` from the vendored upstream release artifact, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1797063890` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/ghost:v6.81.0-CE-ubuntu24.04-r3` — index digest `sha256:68e14726933383bb27bff7ab8fa5ea4282089ff9ac47d9d5812197760f524d94` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:dc050ca0492e91721b6e96ecffcf97482d4143ac8164375176d6b51d06e1235a` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/ghost:v6.81.0-CE-ubuntu24.04-r3`

## Pinned inputs, and why

- 19 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 1, image digests 1, language runtimes and toolchains 1, dependency versions readystack sets 4, files the vendor stage downloads 1, pins in the kit's dockerfiles 3, readystack's build engine 1, dependencies upstream chose 2, services the release checks run beside 3).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-ghost-v6.81.0-CE-ubuntu24.04-r3.trail.json`, published beside this archive and signed with the release key (`ReadyStack-ghost-v6.81.0-CE-ubuntu24.04-r3.trail.json.sigstore`), and readable at https://readystack.dev/products/ghost/trail/v6.81.0-CE-ubuntu24.04-r3.

