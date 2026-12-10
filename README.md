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

## Latest list — 2026-12-10 10:22 UTC

New modules created between 2026-12-10 09:21 UTC and 2026-12-10 10:22 UTC.

[Full CSV](data/new-deno-modules-2026-12-10T10-22-00-007943Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-10 09:23:37 | [luroa/ffmpeg](https://jsr.io/luroa/ffmpeg) | 0.1.0 | 64 |  |
| 2026-12-10 09:23:49 | [luroa/pricing](https://jsr.io/luroa/pricing) | 0.1.0 | 64 |  |
| 2026-12-10 09:26:26 | [telegramts/formatters](https://jsr.io/telegramts/formatters) | 3.0.0 | 76 |  |
| 2026-12-10 09:38:22 | [telegramts/collection](https://jsr.io/telegramts/collection) | 2.1.0 | 70 |  |
| 2026-12-10 09:44:59 | [telegramts/types](https://jsr.io/telegramts/types) | 1.34.0 | 82 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
