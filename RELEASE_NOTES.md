# Ghost v6.80.0 — ReadyStack release `v6.80.0-CE-ubuntu24.04-r1`

Generated 2026-12-02 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/ghost:v6.80.0-CE-ubuntu24.04-r1` (linux/amd64). Index digest `sha256:d84d5377b448cef37fffc0d0840fa64b8db5cfd89513076e99fd37797cf74f4d` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:5306e7aafdcd2f09ab8a65ffb9c6245583db91817dcf615be3f148b331c15c33` [`TARGET_DIGEST.txt`].
- **Upstream:** Ghost v6.80.0 built from upstream's published release artifact https://registry.npmjs.org/ghost/-/ghost-6.80.0.tgz (sha256 `48a9d950fb6e08fba2f0e186a2d1a535049fea1f1ae33d4135057dd960a8ad94`); its source is `v6.80.0` of https://github.com/TryGhost/Ghost — upstream notes: https://github.com/TryGhost/Ghost/releases/tag/v6.80.0 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `node`.
- **Build:** `source-rebuild-node`, built offline with `--network=none`.
- **Supersedes:** ReadyStack release `v6.79.0-CE-ubuntu24.04-r1`.

## What changed in this release

- Upstream version v6.79.0 → v6.80.0.
- This release moves Ghost from 6.79.0 to 6.80.0, a release of upstream's newer 6.80.x line. Upstream's release notes list what changed: https://github.com/TryGhost/Ghost/releases/tag/v6.80.0

## Security status at release (measured 2026-12-02)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `node` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/ghost:v6.80.0-CE-ubuntu24.04-r1` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Setup at /ghost makes whoever completes it first the site Owner. Complete it before exposing the site.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:5306e7aafdcd2f09ab8a65ffb9c6245583db91817dcf615be3f148b331c15c33`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (2 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /` (200), `GET /ghost/api/admin/site/` (200); the suite checks nothing else.

## Known issues

- **high** (upstream): First visitor can claim the administrator account until setup is completed [`RSD-ghost-529edcd9df`]

## Defects fixed

- 9 problems found before release and fixed before it shipped (9 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/ghost:v6.80.0-CE-ubuntu24.04-r1
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

