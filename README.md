# New Deno modules

Hourly lists of modules newly published to
[JSR](https://jsr.io/), the package registry built by the Deno team and the
successor to [deno.land/x](https://deno.land/x). JSR has no "recently created"
feed, so the list is built by diffing the registry's full
[package sitemap](https://jsr.io/sitemap-packages.xml) against the previous
run and verifying each unseen package's ``createdAt`` timestamp through the
[JSR API](https://jsr.io/docs/api).
A GitHub Actions workflow runs every hour, fetches the modules created since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-deno-modules-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-01 05:20 UTC

New modules created between 2026-12-01 04:20 UTC and 2026-12-01 05:20 UTC.

[Full CSV](data/new-deno-modules-2026-12-01T05-20-16-832889Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-01 04:26:44 | [rabbit-company/ed25519](https://jsr.io/rabbit-company/ed25519) | 1.0.0 | 100 | Ed25519 signatures for JavaScript, compiled to WebAssembly from RustCrypto |
| 2026-12-01 04:41:23 | [rabbit-company/x-wing](https://jsr.io/rabbit-company/x-wing) | 1.0.0 | 100 | X-Wing hybrid post-quantum key encapsulation (X25519 + ML-KEM-768) for JavaScri… |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
