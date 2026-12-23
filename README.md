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

## Latest list — 2026-12-23 18:19 UTC

New modules created between 2026-12-23 17:23 UTC and 2026-12-23 18:19 UTC.

[Full CSV](data/new-deno-modules-2026-12-23T18-19-44-144968Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-23 17:40:43 | [escapebase44/base44-database-limits](https://jsr.io/escapebase44/base44-database-limits) | 1.0.0 | 100 | Base44 storage and database limits. Check which plan fits a record or CSV impor… |
| 2026-12-23 17:41:22 | [hzrd149/nostrocket-cli](https://jsr.io/hzrd149/nostrocket-cli) | 0.1.1 | 94 | A cli tool for interacting with nostrocket |
| 2026-12-23 17:49:56 | [escapebase44/base44-code-export](https://jsr.io/escapebase44/base44-code-export) | 1.0.0 | 88 | Compare Base44 code exports from ZIP or GitHub. Check whether a change to your… |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
