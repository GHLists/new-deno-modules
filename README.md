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

## Latest list — 2026-12-04 05:19 UTC

New modules created between 2026-12-04 04:19 UTC and 2026-12-04 05:19 UTC.

[Full CSV](data/new-deno-modules-2026-12-04T05-19-35-884124Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-04 04:40:59 | [get-knock/sessions](https://jsr.io/get-knock/sessions) | 1.0.0 | 52 |  |
| 2026-12-04 04:44:11 | [get-knock/node](https://jsr.io/get-knock/node) | 1.0.0 | 52 |  |
| 2026-12-04 04:50:37 | [get-knock/nextjs](https://jsr.io/get-knock/nextjs) | 1.0.0 | 52 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
