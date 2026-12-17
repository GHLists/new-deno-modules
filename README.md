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

## Latest list — 2026-12-17 17:19 UTC

New modules created between 2026-12-17 16:23 UTC and 2026-12-17 17:19 UTC.

[Full CSV](data/new-deno-modules-2026-12-17T17-19-06-182783Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-17 16:43:59 | [denext/lean](https://jsr.io/denext/lean) | 0.1.0 | 94 | Opt-in Lean 4 formal verification for Denext apps: verified security, auth, bil… |
| 2026-12-17 16:44:07 | [denext/skia](https://jsr.io/denext/skia) | 0.1.0 | 100 | GPU-accelerated Skia graphics, charts, interactive widgets, and server-side PNG… |
| 2026-12-17 16:44:14 | [denext/supabase](https://jsr.io/denext/supabase) | 0.1.0 | 100 | First-class Supabase client & cookie-backed SSR auth for Denext, powered by Bra… |
| 2026-12-17 16:52:51 | [o-industrial/packs](https://jsr.io/o-industrial/packs) |  |  | Packs |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
