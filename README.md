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

## Latest list — 2026-12-14 11:19 UTC

New modules created between 2026-12-14 10:19 UTC and 2026-12-14 11:19 UTC.

[Full CSV](data/new-deno-modules-2026-12-14T11-19-19-780693Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-14 10:48:56 | [zuke/astro](https://jsr.io/zuke/astro) | 1.0.0 | 100 | Typed Astro CLI task wrappers for Zuke builds — dev, build, preview, check, syn… |
| 2026-12-14 11:16:34 | [vidimus/cli](https://jsr.io/vidimus/cli) | 0.1.0 | 52 | Vidimus Bridge — Zero-Docker local engineering runtime, hybrid Local/Cloud Code… |
| 2026-12-14 11:16:40 | [vidimus/mcp-lca](https://jsr.io/vidimus/mcp-lca) | 0.1.0 | 70 | Deterministic ISO 14040 Product Carbon Footprint (PCF), EU CBAM, RoHS 3 / REACH… |
| 2026-12-14 11:17:02 | [vidimus/mcp-battery](https://jsr.io/vidimus/mcp-battery) | 0.1.0 | 82 | Electrochemical-thermal battery pack sizing, PyBaMM SPMe/DFN & coupled 2-RC The… |
| 2026-12-14 11:17:47 | [vidimus/mcp-fluids-1d](https://jsr.io/vidimus/mcp-fluids-1d) | 0.1.0 | 70 | Deterministic 1D thermo-hydraulic pipe network, pump NPSH/BEP, epsilon-NTU heat… |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
