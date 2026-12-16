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

## Latest list — 2026-12-16 22:22 UTC

New modules created between 2026-12-16 21:21 UTC and 2026-12-16 22:22 UTC.

[Full CSV](data/new-deno-modules-2026-12-16T22-22-39-549942Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-16 21:27:08 | [bethelmind/b2b-email-verify](https://jsr.io/bethelmind/b2b-email-verify) | 1.0.0 | 58 |  |
| 2026-12-16 21:41:36 | [bethelmind/web-to-md](https://jsr.io/bethelmind/web-to-md) | 1.0.0 | 35 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
