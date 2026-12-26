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

## Latest list — 2026-12-26 18:20 UTC

New modules created between 2026-12-26 17:19 UTC and 2026-12-26 18:20 UTC.

[Full CSV](data/new-deno-modules-2026-12-26T18-20-29-407017Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-26 17:29:38 | [cosys/macer](https://jsr.io/cosys/macer) | 0.3.0 | 88 |  |
| 2026-12-26 17:30:37 | [cosys/cbor](https://jsr.io/cosys/cbor) | 0.3.0 | 88 |  |
| 2026-12-26 17:31:29 | [cosys/meta](https://jsr.io/cosys/meta) | 0.3.0 | 88 |  |
| 2026-12-26 17:31:57 | [cosys/parquet](https://jsr.io/cosys/parquet) | 0.1.1 | 88 |  |
| 2026-12-26 17:32:28 | [cosys/arrow-flight](https://jsr.io/cosys/arrow-flight) | 0.1.1 | 88 |  |
| 2026-12-26 17:32:56 | [cosys/datafusion](https://jsr.io/cosys/datafusion) | 0.1.1 | 88 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
