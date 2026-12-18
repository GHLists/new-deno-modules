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

## Latest list — 2026-12-18 02:20 UTC

New modules created between 2026-12-18 01:21 UTC and 2026-12-18 02:20 UTC.

[Full CSV](data/new-deno-modules-2026-12-18T02-20-25-10587Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-18 01:45:50 | [solid-primitives/collections](https://jsr.io/solid-primitives/collections) | 0.1.0 | 70 |  |
| 2026-12-18 01:45:56 | [solid-primitives/post-message](https://jsr.io/solid-primitives/post-message) | 0.1.0 | 64 |  |
| 2026-12-18 01:46:05 | [solid-primitives/floating](https://jsr.io/solid-primitives/floating) | 0.1.1 | 64 |  |
| 2026-12-18 01:46:12 | [solid-primitives/dismissable](https://jsr.io/solid-primitives/dismissable) | 0.1.0 | 82 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
