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

## Latest list — 2026-12-10 19:18 UTC

New modules created between 2026-12-10 18:21 UTC and 2026-12-10 19:18 UTC.

[Full CSV](data/new-deno-modules-2026-12-10T19-18-42-604871Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-10 18:27:30 | [shibisty/grapesjs-fonts](https://jsr.io/shibisty/grapesjs-fonts) | 0.3.1 | 29 |  |
| 2026-12-10 18:29:34 | [shibisty/grapesjs-plugins-manager](https://jsr.io/shibisty/grapesjs-plugins-manager) | 1.1.1 | 47 |  |
| 2026-12-10 18:32:25 | [shibisty/grapesjs-export-jsx](https://jsr.io/shibisty/grapesjs-export-jsx) | 1.1.1 | 70 |  |
| 2026-12-10 18:37:46 | [shibisty/grapesjs-blueprints](https://jsr.io/shibisty/grapesjs-blueprints) | 0.6.0 | 70 |  |
| 2026-12-10 18:40:12 | [shibisty/grapesjs-sidebar-tools](https://jsr.io/shibisty/grapesjs-sidebar-tools) | 2.5.0 | 70 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
