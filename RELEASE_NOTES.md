# Ghost v6.81.0 — ReadyStack release `v6.81.0-CE-ubuntu24.04-r1`

Generated 2026-12-06 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/ghost:v6.81.0-CE-ubuntu24.04-r1` (linux/amd64). Index digest `sha256:9c6aca595c7363792c4536abb9c8c6359cf0d07b9574953e75ee94d931ee04f4` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:84f8ea20e87ebdfe4820769d1e18c8a36370fc2400489c5d317561e837b21f0f` [`TARGET_DIGEST.txt`].
- **Upstream:** Ghost v6.81.0 built from upstream's published release artifact https://registry.npmjs.org/ghost/-/ghost-6.81.0.tgz (sha256 `56cacd96c84407f13ee01c541ff5b0e10424bf28626d6291071d0240bb0c2cb4`); its source is `v6.81.0` of https://github.com/TryGhost/Ghost — upstream notes: https://github.com/TryGhost/Ghost/releases/tag/v6.81.0 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `node`.
- **Build:** `source-rebuild-node`, built offline with `--network=none`.
- **Supersedes:** ReadyStack release `v6.80.0-CE-ubuntu24.04-r1`.

## What changed in this release

- Upstream version v6.80.0 → v6.81.0.
- This release moves Ghost from 6.80.0 to 6.81.0, a release of upstream's newer 6.81.x line: Node.js 26 joins the supported engines, Admin has new colours, and it fixes bulk unscheduling of scheduled posts, members keeping paid access after their gift ended, site pages hanging on themes with recursive layouts, and upgrades to 6.80 failing on Percona XtraDB Cluster databases. The image now runs Node.js 26.14.0 (was 22.23.5), the version Ghost 6.81.0's .nvmrc names. Upstream's release notes list what changed: https://github.com/TryGhost/Ghost/releases/tag/v6.81.0. 6.81.0 adds three database migrations, which Ghost runs when it starts: an index on email recipients, a table for post segments, and moving members whose gift has ended, and who have no other paid access, to free. The image keeps DOMPurify at 3.5.0 or later (CVE-2026-144292), and its Ubuntu 24.04 packages are brought to the archive's current versions when it is built, which includes OpenSSL 3.0.13-0ubuntu3.18 (USN-9466-1). Settings, ports and data volumes are those of the release this supersedes (v6.80.0-CE-ubuntu24.04-r1): replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-04)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `node` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/ghost:v6.81.0-CE-ubuntu24.04-r1` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Setup at /ghost makes whoever completes it first the site Owner. Complete it before exposing the site.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:84f8ea20e87ebdfe4820769d1e18c8a36370fc2400489c5d317561e837b21f0f`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (2 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /` (200), `GET /ghost/api/admin/site/` (200); the suite checks nothing else.

## Known issues

- **high** (upstream): First visitor can claim the administrator account until setup is completed [`RSD-ghost-a52b93646f`]

## Defects fixed

- 18 problems found before release and fixed before it shipped (18 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/ghost:v6.81.0-CE-ubuntu24.04-r1
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

