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

## Latest list — 2026-12-29 02:19 UTC

New modules created between 2026-12-29 01:19 UTC and 2026-12-29 02:19 UTC.

[Full CSV](data/new-deno-modules-2026-12-29T02-19-44-404988Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-29 01:41:49 | [goker/droparea](https://jsr.io/goker/droparea) | 2.0.0 | 100 | Zero-dependency accessible drag-and-drop file & image upload zone |
| 2026-12-29 02:05:42 | [goker/flipclock](https://jsr.io/goker/flipclock) | 3.0.0 | 100 | Zero-dependency accessible mechanical split-flap clock, countdown, and stopwatch |
| 2026-12-29 02:10:31 | [eigenbasis/core](https://jsr.io/eigenbasis/core) | 0.1.0 | 64 |  |
| 2026-12-29 02:10:57 | [eigenbasis/preact](https://jsr.io/eigenbasis/preact) | 0.1.0 | 82 |  |
| 2026-12-29 02:11:47 | [eigenbasis/react](https://jsr.io/eigenbasis/react) | 0.1.0 | 82 |  |
| 2026-12-29 02:12:06 | [eigenbasis/solid](https://jsr.io/eigenbasis/solid) | 0.1.0 | 82 |  |
| 2026-12-29 02:12:32 | [eigenbasis/svelte](https://jsr.io/eigenbasis/svelte) | 0.1.0 | 82 |  |
| 2026-12-29 02:12:56 | [eigenbasis/vue](https://jsr.io/eigenbasis/vue) | 0.1.0 | 82 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
