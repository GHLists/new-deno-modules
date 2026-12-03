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

## Latest list — 2026-12-03 11:22 UTC

New modules created between 2026-12-03 10:19 UTC and 2026-12-03 11:22 UTC.

[Full CSV](data/new-deno-modules-2026-12-03T11-22-55-026113Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-03 10:40:08 | [vizmaster/viz-math](https://jsr.io/vizmaster/viz-math) | 0.1.0 | 52 |  |
| 2026-12-03 10:43:12 | [vizmaster/viz-fintech](https://jsr.io/vizmaster/viz-fintech) | 0.1.0 | 52 |  |
| 2026-12-03 10:43:54 | [vizmaster/viz-slidev](https://jsr.io/vizmaster/viz-slidev) | 0.1.0 | 52 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
