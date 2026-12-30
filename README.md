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

## Latest list — 2026-12-30 20:23 UTC

New modules created between 2026-12-30 19:21 UTC and 2026-12-30 20:23 UTC.

[Full CSV](data/new-deno-modules-2026-12-30T20-23-00-360585Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-30 19:27:14 | [codemonument/event-bus-rxjs](https://jsr.io/codemonument/event-bus-rxjs) | 1.0.0 | 82 |  |
| 2026-12-30 19:51:45 | [ballast/effect-elgato-keylight](https://jsr.io/ballast/effect-elgato-keylight) | 0.9.0 | 35 |  |
| 2026-12-30 19:51:56 | [ballast/elgato-keylight](https://jsr.io/ballast/elgato-keylight) | 0.9.0 | 41 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
