[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fghost-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/ghost) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/ghost)](https://hub.docker.com/r/readystack/ghost)

# Ghost: ReadyStack build kit

The offline build kit for the Docker image `readystack/ghost:v6.81.0-CE-ubuntu24.04-r2`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [v6.81.0-CE-ubuntu24.04-r2](https://github.com/readystack-dev/ghost/releases/tag/v6.81.0-CE-ubuntu24.04-r2)
- Image: [`docker.io/readystack/ghost:v6.81.0-CE-ubuntu24.04-r2`](https://hub.docker.com/r/readystack/ghost/tags), manifest digest `sha256:8457006727482fd41745f927019bf8b810cb381f1d2f70be1b96e4ffdca377c3`
- Product page: https://readystack.dev/products/ghost
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=ghost

## The image

Single container (Node.js, `node index.js`, one foreground process) running Ghost. It REQUIRES an EXTERNAL MySQL 8 database the operator provisions and points the container at via database__connection__host/port/user/password/database env vars — there is NO embedded/SQLite database in production (SQLite is dev-only and unsupported in production; Ghost starts on it without any warning, so configure MySQL 8). On first start Ghost auto-runs knex-migrator to create its schema. NOT a multi-service cluster, but NOT self-contained: a MySQL 8 server is a hard external dependency; the content/ dir + DB must persist.

## Who uses Ghost and why

Writers, independent publishers and media teams who run a publication with a newsletter and paid memberships.

Ghost is an open-source publishing platform for running a website, email newsletters, memberships and paid subscriptions from one place.

A typical use: A journalist leaves a newspaper to publish independently. On Ghost each article appears on the website and goes out as a newsletter, readers sign up as free or paying members, and the publication and its audience stay on a site the writer controls.

From the upstream project's own description: https://github.com/TryGhost/Ghost, https://ghost.org/docs/introduction/.

Ghost is distributed under its upstream licence (MIT); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [v6.81.0-CE-ubuntu24.04-r2 release](https://github.com/readystack-dev/ghost/releases/tag/v6.81.0-CE-ubuntu24.04-r2): `ReadyStack-ghost-v6.81.0-CE-ubuntu24.04-r2.tar.gz` (536.6 MB), SHA-256 `da8990edec5899b5b2949fb139449377d82e0d24a9f60ebc8c2c1985c1b7d585`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-ghost-v6.81.0-CE-ubuntu24.04-r2.rebuild.json.sigstore ReadyStack-ghost-v6.81.0-CE-ubuntu24.04-r2.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-ghost-v6.81.0-CE-ubuntu24.04-r2.tar.gz
cd v6.81.0-CE-ubuntu24.04-r2
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-ghost-v6.81.0-CE-ubuntu24.04-r2.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/ghost/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
