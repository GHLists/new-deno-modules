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

## Latest list — 2026-12-27 17:19 UTC

New modules created between 2026-12-27 16:19 UTC and 2026-12-27 17:19 UTC.

[Full CSV](data/new-deno-modules-2026-12-27T17-19-39-314463Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-27 16:22:33 | [wildboar/charging](https://jsr.io/wildboar/charging) | 1.0.0 | 76 |  |
| 2026-12-27 16:23:14 | [wildboar/cif](https://jsr.io/wildboar/cif) | 1.0.0 | 76 |  |
| 2026-12-27 16:23:59 | [wildboar/credssp](https://jsr.io/wildboar/credssp) | 1.0.0 | 88 |  |
| 2026-12-27 16:24:20 | [wildboar/csta](https://jsr.io/wildboar/csta) | 1.0.0 | 47 |  |
| 2026-12-27 16:24:44 | [wildboar/dfr](https://jsr.io/wildboar/dfr) | 1.0.0 | 47 |  |
| 2026-12-27 16:25:44 | [wildboar/emrtd](https://jsr.io/wildboar/emrtd) | 1.0.0 | 76 |  |
| 2026-12-27 16:26:29 | [wildboar/gdt](https://jsr.io/wildboar/gdt) | 1.0.0 | 76 |  |
| 2026-12-27 16:34:47 | [frantss/temporal-fns](https://jsr.io/frantss/temporal-fns) | 0.1.1 | 47 |  |
| 2026-12-27 16:52:52 | [satsertif/render](https://jsr.io/satsertif/render) | 0.1.1 | 100 | Draw text fields onto PNG, JPEG, or PDF templates with custom TTF/OTF fonts and… |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
