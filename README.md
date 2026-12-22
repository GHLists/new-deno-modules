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

## Latest list — 2026-12-22 10:23 UTC

New modules created between 2026-12-22 09:21 UTC and 2026-12-22 10:23 UTC.

[Full CSV](data/new-deno-modules-2026-12-22T10-23-30-2354Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-22 09:41:00 | [doctor/memory](https://jsr.io/doctor/memory) | 0.0.1 | 29 |  |
| 2026-12-22 10:07:25 | [nullradix/automerge-network-libp2p](https://jsr.io/nullradix/automerge-network-libp2p) | 0.1.0 | 100 | A browser-compatible libp2p network adapter for Automerge |
| 2026-12-22 10:07:39 | [jund-fauz/google-apps-script-types](https://jsr.io/jund-fauz/google-apps-script-types) | 0.2.0 | 88 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
