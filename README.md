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

## Latest list — 2026-12-09 13:19 UTC

New modules created between 2026-12-09 12:20 UTC and 2026-12-09 13:19 UTC.

[Full CSV](data/new-deno-modules-2026-12-09T13-19-19-220753Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-09 12:38:22 | [taskade/temporal-parser](https://jsr.io/taskade/temporal-parser) | 1.2.3 | 64 |  |
| 2026-12-09 12:48:05 | [movoa/movoa-embed](https://jsr.io/movoa/movoa-embed) | 0.1.0 | 52 |  |
| 2026-12-09 12:48:06 | [movoa/movoa-mcp](https://jsr.io/movoa/movoa-mcp) | 0.1.0 | 52 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
