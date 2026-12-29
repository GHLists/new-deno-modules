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

## Latest list — 2026-12-29 04:56 UTC

New modules created between 2026-12-29 03:19 UTC and 2026-12-29 04:56 UTC.

[Full CSV](data/new-deno-modules-2026-12-29T04-56-06-700513Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-29 03:24:46 | [ballast/core](https://jsr.io/ballast/core) | 0.1.0 | 11 |  |
| 2026-12-29 04:12:31 | [ballast/obs](https://jsr.io/ballast/obs) | 0.1.0 | 5 |  |
| 2026-12-29 04:12:51 | [ballast/twitch](https://jsr.io/ballast/twitch) | 0.1.0 | 23 |  |
| 2026-12-29 04:13:05 | [ballast/cli](https://jsr.io/ballast/cli) | 0.1.0 | 64 |  |
| 2026-12-29 04:18:11 | [morganhalephoto/squareimg](https://jsr.io/morganhalephoto/squareimg) | 0.1.0 | 76 |  |
| 2026-12-29 04:51:53 | [alexindigo/gitter](https://jsr.io/alexindigo/gitter) | 0.1.0 | 82 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
