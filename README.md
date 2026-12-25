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

## Latest list — 2026-12-25 15:20 UTC

New modules created between 2026-12-25 14:21 UTC and 2026-12-25 15:20 UTC.

[Full CSV](data/new-deno-modules-2026-12-25T15-20-13-926094Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-25 14:41:40 | [nova-violet-role/caliber-user-sdk](https://jsr.io/nova-violet-role/caliber-user-sdk) | 1.0.2 | 52 | The user driver of Collyrida: pace what you send to AI providers, settle every… |
| 2026-12-25 14:41:47 | [nova-violet-role/caliber-provider-sdk](https://jsr.io/nova-violet-role/caliber-provider-sdk) | 1.0.2 | 35 |  |
| 2026-12-25 14:41:48 | [nova-violet-role/regile](https://jsr.io/nova-violet-role/regile) | 0.1.1 | 23 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
