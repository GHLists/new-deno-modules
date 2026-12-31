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

## Latest list — 2026-12-31 04:21 UTC

New modules created between 2026-12-31 03:20 UTC and 2026-12-31 04:21 UTC.

[Full CSV](data/new-deno-modules-2026-12-31T04-21-14-139482Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-31 03:50:48 | [ballast/adb](https://jsr.io/ballast/adb) | 0.9.0 | 41 |  |
| 2026-12-31 03:50:57 | [ballast/effect-adb](https://jsr.io/ballast/effect-adb) | 0.9.0 | 41 |  |
| 2026-12-31 03:51:07 | [ballast/google-cast](https://jsr.io/ballast/google-cast) | 0.9.0 | 41 |  |
| 2026-12-31 03:51:16 | [ballast/effect-google-cast](https://jsr.io/ballast/effect-google-cast) | 0.9.0 | 35 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
