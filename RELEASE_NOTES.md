# Ghost v6.81.0 — ReadyStack release `v6.81.0-CE-ubuntu24.04-r2`

Generated 2026-12-09 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/ghost:v6.81.0-CE-ubuntu24.04-r2` (linux/amd64). Index digest `sha256:8457006727482fd41745f927019bf8b810cb381f1d2f70be1b96e4ffdca377c3` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:89c6a56a3f98fe9ef3165ccc2edcaf48c34670896854bb0e67fb55707cc890f8` [`TARGET_DIGEST.txt`].
- **Upstream:** Ghost v6.81.0 built from upstream's published release artifact https://registry.npmjs.org/ghost/-/ghost-6.81.0.tgz (sha256 `56cacd96c84407f13ee01c541ff5b0e10424bf28626d6291071d0240bb0c2cb4`); its source is `v6.81.0` of https://github.com/TryGhost/Ghost — upstream notes: https://github.com/TryGhost/Ghost/releases/tag/v6.81.0 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `node`.
- **Build:** `source-rebuild-node`, built offline with `--network=none`.
- **Supersedes:** ReadyStack release `v6.81.0-CE-ubuntu24.04-r1`.

## What changed in this release

- Upstream version unchanged (v6.81.0); ReadyStack rebuild.
- Ghost v6.81.0 is unchanged from the release this supersedes (v6.81.0-CE-ubuntu24.04-r1); this release rebuilds it. Changes: Node.js moves from 26.14.0 to 26.15.0; libc6 moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.13 (CVE-2026-136270); libc-bin moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.13 (UBUNTU-CVE-2026-100290, UBUNTU-CVE-2026-115819, UBUNTU-CVE-2026-121758, UBUNTU-CVE-2026-124024, ...). Settings, ports and data volumes are those of v6.81.0-CE-ubuntu24.04-r1: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-09)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `node` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/ghost:v6.81.0-CE-ubuntu24.04-r2` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Setup at /ghost makes whoever completes it first the site Owner. Complete it before exposing the site.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:89c6a56a3f98fe9ef3165ccc2edcaf48c34670896854bb0e67fb55707cc890f8`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (2 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /` (200), `GET /ghost/api/admin/site/` (200); the suite checks nothing else.

## Known issues

- **high** (upstream): First visitor can claim the administrator account until setup is completed [`RSD-ghost-851f9e076b`]

## Defects fixed

- 4 problems found before release and fixed before it shipped (4 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/ghost:v6.81.0-CE-ubuntu24.04-r2
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

