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

## Latest list — 2026-12-15 02:22 UTC

New modules created between 2026-12-15 01:19 UTC and 2026-12-15 02:22 UTC.

[Full CSV](data/new-deno-modules-2026-12-15T02-22-00-766755Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-15 01:24:57 | [vidimus/mcp-mesh-mold](https://jsr.io/vidimus/mcp-mesh-mold) | 0.1.0 | 64 | Deterministic Cross-WLF injection mold filling, weld-line, 1D Fourier cooling,… |
| 2026-12-15 01:27:38 | [netscript/sms](https://jsr.io/netscript/sms) |  |  |  |
| 2026-12-15 01:34:38 | [vidimus/mcp-code-aster](https://jsr.io/vidimus/mcp-code-aster) | 0.1.0 | 58 | Thermo-elasto-plastic weldment distortion & IP65/EMI gasket sealing flatness, A… |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
