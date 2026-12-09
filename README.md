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

## Latest list — 2026-12-09 22:19 UTC

New modules created between 2026-12-09 21:19 UTC and 2026-12-09 22:19 UTC.

[Full CSV](data/new-deno-modules-2026-12-09T22-19-32-464689Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-09 21:29:50 | [calumet/elise-blocks](https://jsr.io/calumet/elise-blocks) | 0.7.0 | 100 |  |
| 2026-12-09 21:30:38 | [calumet/elise-editor](https://jsr.io/calumet/elise-editor) | 0.2.1 | 64 |  |
| 2026-12-09 21:46:47 | [rulespace/rulespace](https://jsr.io/rulespace/rulespace) | 0.1.0 | 17 |  |
| 2026-12-09 22:01:29 | [applesauce/concord-cli](https://jsr.io/applesauce/concord-cli) | 0.4.0 | 88 | A cli tool for agents built on @applesauce/concord |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
