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

## Latest list — 2026-12-10 20:21 UTC

New modules created between 2026-12-10 19:18 UTC and 2026-12-10 20:21 UTC.

[Full CSV](data/new-deno-modules-2026-12-10T20-21-12-839122Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-10 19:20:13 | [shibisty/grapesjs-forms](https://jsr.io/shibisty/grapesjs-forms) | 0.2.0 | 35 |  |
| 2026-12-10 19:22:29 | [shibisty/grapesjs-site-pages](https://jsr.io/shibisty/grapesjs-site-pages) | 2.16.0 | 41 |  |
| 2026-12-10 19:26:37 | [shibisty/grapesjs-storage](https://jsr.io/shibisty/grapesjs-storage) | 1.6.0 | 47 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
