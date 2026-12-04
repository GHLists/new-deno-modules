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

## Latest list — 2026-12-04 09:22 UTC

New modules created between 2026-12-04 08:19 UTC and 2026-12-04 09:22 UTC.

[Full CSV](data/new-deno-modules-2026-12-04T09-22-40-121561Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-04 08:23:39 | [nostrwatch/utils](https://jsr.io/nostrwatch/utils) | 0.4.2 | 23 |  |
| 2026-12-04 08:23:45 | [nostrwatch/logger](https://jsr.io/nostrwatch/logger) | 0.0.9 | 52 |  |
| 2026-12-04 08:23:49 | [nostrwatch/nostrings](https://jsr.io/nostrwatch/nostrings) | 0.6.4 | 82 |  |
| 2026-12-04 08:25:24 | [nostrwatch/nocap](https://jsr.io/nostrwatch/nocap) | 0.10.3 | 23 |  |
| 2026-12-04 08:25:27 | [nostrwatch/kuma](https://jsr.io/nostrwatch/kuma) | 0.1.5 | 47 |  |
| 2026-12-04 08:25:30 | [nostrwatch/auditor](https://jsr.io/nostrwatch/auditor) | 0.1.0 | 23 |  |
| 2026-12-04 08:25:34 | [nostrwatch/nocap-info-adapter-default](https://jsr.io/nostrwatch/nocap-info-adapter-default) | 1.2.5 | 29 |  |
| 2026-12-04 08:25:37 | [nostrwatch/schemata-js-ajv](https://jsr.io/nostrwatch/schemata-js-ajv) | 1.0.6 | 52 |  |
| 2026-12-04 08:25:40 | [nostrwatch/relay-charts](https://jsr.io/nostrwatch/relay-charts) | 0.1.0 | 76 |  |
| 2026-12-04 08:25:43 | [nostrwatch/nocap-geo-adapter-default](https://jsr.io/nostrwatch/nocap-geo-adapter-default) | 1.2.5 | 29 |  |
| 2026-12-04 08:25:46 | [nostrwatch/nocap-every-adapter-default](https://jsr.io/nostrwatch/nocap-every-adapter-default) | 1.6.8 | 29 |  |
| 2026-12-04 08:26:15 | [nostrwatch/nocap-dns-adapter-default](https://jsr.io/nostrwatch/nocap-dns-adapter-default) | 1.1.10 | 29 |  |
| 2026-12-04 08:26:31 | [nostrwatch/nostrawl](https://jsr.io/nostrwatch/nostrawl) | 0.2.2 | 41 |  |
| 2026-12-04 08:26:40 | [nostrwatch/negentropy](https://jsr.io/nostrwatch/negentropy) | 0.0.1 | 82 |  |
| 2026-12-04 08:26:45 | [nostrwatch/nocap-websocket-adapter-default](https://jsr.io/nostrwatch/nocap-websocket-adapter-default) | 1.5.3 | 29 |  |
| 2026-12-04 08:26:48 | [nostrwatch/nocap-ssl-adapter-default](https://jsr.io/nostrwatch/nocap-ssl-adapter-default) | 1.4.10 | 29 |  |
| 2026-12-04 08:27:23 | [nostrwatch/relay-chronicle](https://jsr.io/nostrwatch/relay-chronicle) | 1.0.0 | 82 |  |
| 2026-12-04 08:27:26 | [nostrwatch/publisher-nostrtools](https://jsr.io/nostrwatch/publisher-nostrtools) | 0.1.0 | 29 |  |
| 2026-12-04 08:27:30 | [nostrwatch/websocket](https://jsr.io/nostrwatch/websocket) | 0.0.2 | 52 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
