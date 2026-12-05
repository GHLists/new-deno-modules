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

## Latest list — 2026-12-05 14:21 UTC

New modules created between 2026-12-05 13:19 UTC and 2026-12-05 14:21 UTC.

[Full CSV](data/new-deno-modules-2026-12-05T14-21-11-797612Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-05 13:25:26 | [yaks/dom](https://jsr.io/yaks/dom) | 0.2.36 | 88 |  |
| 2026-12-05 13:34:54 | [yaks/copy](https://jsr.io/yaks/copy) | 0.2.36 | 94 | An app's copy as a file of keyed snippets: read by key, filled by slot, set by… |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
