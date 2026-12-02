# Provenance — Ghost (`v6.80.0-CE-ubuntu24.04-r1`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/TryGhost/Ghost
- Upstream release: `v6.80.0` (commit `d38f897b92db219433880d7da48f5eb467f4b033`), the source revision of the release artifact this image is built from
- Release artifact: https://registry.npmjs.org/ghost/-/ghost-6.80.0.tgz (sha256 `48a9d950fb6e08fba2f0e186a2d1a535049fea1f1ae33d4135057dd960a8ad94`); the build installs it
- Source tree: `dfa2cb3d22336e2d9edd638c31c783eb65a198b15bf75b093297847a4a85edd7` over 9841 files [`docs/provenance/SOURCE_TREE_HASH.json`] — upstream's tree at that revision, cloned for the licence and Community Edition audit; the image is not built from it
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-node`; base image `ubuntu:24.04`
- Built with `--network=none` from the vendored upstream release artifact, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796211966` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/ghost:v6.80.0-CE-ubuntu24.04-r1` — index digest `sha256:d84d5377b448cef37fffc0d0840fa64b8db5cfd89513076e99fd37797cf74f4d` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:5306e7aafdcd2f09ab8a65ffb9c6245583db91817dcf615be3f148b331c15c33` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/ghost:v6.80.0-CE-ubuntu24.04-r1`

## Pinned inputs, and why

- 19 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 1, image digests 1, language runtimes and toolchains 1, dependency versions readystack sets 4, files the vendor stage downloads 1, pins in the kit's dockerfiles 3, readystack's build engine 1, dependencies upstream chose 2, services the release checks run beside 3).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-ghost-v6.80.0-CE-ubuntu24.04-r1.trail.json`, published beside this archive and signed with the release key (`ReadyStack-ghost-v6.80.0-CE-ubuntu24.04-r1.trail.json.sigstore`), and readable at https://readystack.dev/products/ghost/trail/v6.80.0-CE-ubuntu24.04-r1.

