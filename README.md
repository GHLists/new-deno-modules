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

## Latest list — 2026-12-09 06:19 UTC

New modules created between 2026-12-09 05:19 UTC and 2026-12-09 06:19 UTC.

[Full CSV](data/new-deno-modules-2026-12-09T06-19-10-182701Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-09 05:35:38 | [stephansama/auto-readme](https://jsr.io/stephansama/auto-readme) | 0.8.1 | 17 |  |
| 2026-12-09 05:44:33 | [ninjabuilder/agent-brief](https://jsr.io/ninjabuilder/agent-brief) | 0.1.0 | 82 |  |
| 2026-12-09 06:03:28 | [knock/javascript](https://jsr.io/knock/javascript) | 1.1.0 | 52 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
