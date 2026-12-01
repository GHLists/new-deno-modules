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

## Latest list — 2026-12-01 17:21 UTC

New modules created between 2026-12-01 16:22 UTC and 2026-12-01 17:21 UTC.

[Full CSV](data/new-deno-modules-2026-12-01T17-21-47-043317Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-01 16:23:47 | [superstudio/vellum-core](https://jsr.io/superstudio/vellum-core) | 0.1.0 | 29 |  |
| 2026-12-01 16:26:28 | [superstudio/vellum-compiler-bedrock](https://jsr.io/superstudio/vellum-compiler-bedrock) | 0.1.0 | 29 |  |
| 2026-12-01 16:28:46 | [superstudio/vellum-cli](https://jsr.io/superstudio/vellum-cli) | 0.1.0 | 29 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
