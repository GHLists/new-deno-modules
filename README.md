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

## Latest list — 2026-12-26 21:20 UTC

New modules created between 2026-12-26 20:20 UTC and 2026-12-26 21:20 UTC.

[Full CSV](data/new-deno-modules-2026-12-26T21-20-58-524966Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-26 20:28:47 | [shibisty/grapesjs-co2](https://jsr.io/shibisty/grapesjs-co2) | 0.1.0 | 41 |  |
| 2026-12-26 20:51:53 | [thaivisa/thailand-visa-calendar](https://jsr.io/thaivisa/thailand-visa-calendar) | 1.0.0 | 76 | Zero-dependency Thailand visa-free stay calculator (30-day & rolling 90/180-day… |
| 2026-12-26 20:51:57 | [thaivisa/thailand-travel-budget](https://jsr.io/thaivisa/thailand-travel-budget) | 1.0.0 | 76 | Zero-dependency Thailand travel budget calculator (THB) with 4-language (EN/ZH/… |
| 2026-12-26 20:52:02 | [thaivisa/winter-card-frost](https://jsr.io/thaivisa/winter-card-frost) | 1.0.0 | 70 | Zero-dependency CSS snow effect, HTML5 Canvas snowfall animation, irregular sno… |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
