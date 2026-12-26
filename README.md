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

## Latest list — 2026-12-26 22:21 UTC

New modules created between 2026-12-26 21:20 UTC and 2026-12-26 22:21 UTC.

[Full CSV](data/new-deno-modules-2026-12-26T22-21-56-584435Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-26 21:53:02 | [thaivisa/thailand-tm47-calendar](https://jsr.io/thaivisa/thailand-tm47-calendar) | 1.0.0 | 76 | Zero-dependency Thailand Immigration TM47 90-day reporting window and TM30 24-h… |
| 2026-12-26 21:53:07 | [thaivisa/thailand-tax-residency](https://jsr.io/thaivisa/thailand-tax-residency) | 1.0.0 | 76 | Zero-dependency Thailand 180-day tax residency day counter (Revenue Code Sectio… |
| 2026-12-26 21:53:12 | [thaivisa/thailand-dtv-rules](https://jsr.io/thaivisa/thailand-dtv-rules) | 1.0.0 | 76 | Zero-dependency Destination Thailand Visa (DTV) 180-day stay & extension calcul… |
| 2026-12-26 21:53:17 | [thaivisa/thailand-living-cost-dataset](https://jsr.io/thaivisa/thailand-living-cost-dataset) | 1.0.0 | 76 | Zero-dependency Thailand monthly cost-of-living calculator (THB) and 6-city exp… |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
