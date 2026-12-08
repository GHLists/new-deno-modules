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

## Latest list — 2026-12-08 08:21 UTC

New modules created between 2026-12-08 07:19 UTC and 2026-12-08 08:21 UTC.

[Full CSV](data/new-deno-modules-2026-12-08T08-21-57-498903Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-08 07:39:43 | [gyoza/codepark-markdown](https://jsr.io/gyoza/codepark-markdown) | 0.3.0 | 58 |  |
| 2026-12-08 07:48:41 | [vidimus/constraint-solver](https://jsr.io/vidimus/constraint-solver) | 0.1.1 | 76 |  |
| 2026-12-08 07:48:55 | [vidimus/mcp-dfm](https://jsr.io/vidimus/mcp-dfm) | 0.8.1 | 64 |  |
| 2026-12-08 07:49:18 | [vidimus/mcp-dxf](https://jsr.io/vidimus/mcp-dxf) | 0.1.3 | 64 |  |
| 2026-12-08 07:49:49 | [vidimus/mcp-chrono](https://jsr.io/vidimus/mcp-chrono) | 0.8.1 | 64 |  |
| 2026-12-08 07:49:53 | [vidimus/mcp-ecad](https://jsr.io/vidimus/mcp-ecad) | 0.1.4 | 64 |  |
| 2026-12-08 07:50:21 | [vidimus/mcp-onshape](https://jsr.io/vidimus/mcp-onshape) | 0.2.0 | 82 |  |
| 2026-12-08 07:50:24 | [vidimus/mcp-modelica](https://jsr.io/vidimus/mcp-modelica) | 0.8.1 | 64 |  |
| 2026-12-08 07:50:52 | [vidimus/mcp-prusaslicer](https://jsr.io/vidimus/mcp-prusaslicer) | 0.10.1 | 70 |  |
| 2026-12-08 07:51:05 | [vidimus/mcp-rf](https://jsr.io/vidimus/mcp-rf) | 0.1.3 | 70 |  |
| 2026-12-08 07:51:50 | [vidimus/mcp-spice](https://jsr.io/vidimus/mcp-spice) | 0.10.1 | 64 |  |
| 2026-12-08 07:51:57 | [vidimus/mcp-erpnext](https://jsr.io/vidimus/mcp-erpnext) | 3.6.2 | 70 |  |
| 2026-12-08 07:52:21 | [vidimus/mcp-syson](https://jsr.io/vidimus/mcp-syson) | 0.10.1 | 70 |  |
| 2026-12-08 07:52:39 | [vidimus/mcp-telemetry](https://jsr.io/vidimus/mcp-telemetry) | 0.1.3 | 70 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
