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

## Latest list — 2026-12-08 21:22 UTC

New modules created between 2026-12-08 20:19 UTC and 2026-12-08 21:22 UTC.

[Full CSV](data/new-deno-modules-2026-12-08T21-22-23-457389Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-08 20:20:07 | [print-portal/client](https://jsr.io/print-portal/client) | 0.3.1 | 100 | Print from anywhere using ContextVM |
| 2026-12-08 20:40:23 | [kysely/supabase](https://jsr.io/kysely/supabase) | 0.3.0 | 76 | A toolkit (type translators for now) that allows using your existing Supabase s… |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
