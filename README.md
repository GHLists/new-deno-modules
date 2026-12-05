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

## Latest list — 2026-12-05 07:20 UTC

New modules created between 2026-12-05 06:22 UTC and 2026-12-05 07:20 UTC.

[Full CSV](data/new-deno-modules-2026-12-05T07-20-33-785261Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-05 06:36:41 | [gsrjs/penumbra-black-plague](https://jsr.io/gsrjs/penumbra-black-plague) | 0.1.4 | 64 |  |
| 2026-12-05 06:38:12 | [gsrjs/amnesia-tdd](https://jsr.io/gsrjs/amnesia-tdd) | 0.1.4 | 70 |  |
| 2026-12-05 06:38:28 | [gsrjs/amnesia-amfp](https://jsr.io/gsrjs/amnesia-amfp) | 0.1.4 | 70 |  |
| 2026-12-05 06:38:48 | [gsrjs/wolf3d](https://jsr.io/gsrjs/wolf3d) | 0.1.3 | 58 |  |
| 2026-12-05 06:44:42 | [gsrjs/quake2](https://jsr.io/gsrjs/quake2) | 0.1.4 | 58 |  |
| 2026-12-05 06:44:58 | [gsrjs/realrtcw](https://jsr.io/gsrjs/realrtcw) | 0.1.3 | 52 |  |
| 2026-12-05 06:45:28 | [gsrjs/doom3](https://jsr.io/gsrjs/doom3) | 0.1.6 | 64 |  |
| 2026-12-05 06:47:13 | [gsrjs/quake4](https://jsr.io/gsrjs/quake4) | 0.1.3 | 52 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
