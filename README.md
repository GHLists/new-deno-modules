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

## Latest list — 2026-12-09 07:20 UTC

New modules created between 2026-12-09 06:19 UTC and 2026-12-09 07:20 UTC.

[Full CSV](data/new-deno-modules-2026-12-09T07-20-11-15093Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-09 06:19:29 | [knock/react](https://jsr.io/knock/react) | 1.1.0 | 52 |  |
| 2026-12-09 06:23:43 | [knock/sessions](https://jsr.io/knock/sessions) | 1.1.0 | 52 |  |
| 2026-12-09 06:27:10 | [knock/node](https://jsr.io/knock/node) | 1.1.0 | 52 |  |
| 2026-12-09 06:30:31 | [knock/nextjs](https://jsr.io/knock/nextjs) | 1.1.0 | 47 |  |
| 2026-12-09 06:49:08 | [luroa/spec](https://jsr.io/luroa/spec) | 0.1.0 | 88 | Unlimited AI video & image generator on paid plans: print-sharp pictures and vi… |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
