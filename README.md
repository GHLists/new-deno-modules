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

## Latest list — 2026-12-14 16:22 UTC

New modules created between 2026-12-14 15:19 UTC and 2026-12-14 16:22 UTC.

[Full CSV](data/new-deno-modules-2026-12-14T16-22-36-98667Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-14 15:21:47 | [vidimus/mcp-openradioss](https://jsr.io/vidimus/mcp-openradioss) | 0.1.0 | 64 | Explicit nonlinear drop-test, FSAE crashworthiness absorber sizing, SAE J211 CF… |
| 2026-12-14 15:23:15 | [vidimus/mcp-orbit](https://jsr.io/vidimus/mcp-orbit) | 0.1.0 | 82 | Deterministic orbital mechanics & J2 perturbations, Sun-Synchronous Orbit (SSO)… |
| 2026-12-14 15:46:04 | [kenqe/kenqe](https://jsr.io/kenqe/kenqe) | 0.1.0 | 76 |  |
| 2026-12-14 15:52:26 | [skmtc/cake-shop](https://jsr.io/skmtc/cake-shop) | 0.1.1 | 82 |  |
| 2026-12-14 15:58:24 | [vidimus/mcp-energy-grid](https://jsr.io/vidimus/mcp-energy-grid) | 0.1.0 | 70 | Deterministic solar PV + BESS + Carnot heat pump seasonal microgrid dispatch, g… |
| 2026-12-14 15:58:45 | [vidimus/mcp-openvsp](https://jsr.io/vidimus/mcp-openvsp) | 0.1.0 | 64 | Deterministic aircraft & rotor conceptual aerodynamics MCP server: BEMT propell… |
| 2026-12-14 16:02:38 | [vidimus/mcp-elmer](https://jsr.io/vidimus/mcp-elmer) | 0.1.0 | 64 | Coupled 2D/axial electro-thermal busbar Joule heating (AC skin effect, contact… |
| 2026-12-14 16:04:12 | [vidimus/mcp-harness](https://jsr.io/vidimus/mcp-harness) | 0.1.0 | 64 | Deterministic WireViz-compatible wire harness & cable assembly audit (pin-to-pi… |
| 2026-12-14 16:16:46 | [vidimus/mcp-requirements](https://jsr.io/vidimus/mcp-requirements) | 0.1.0 | 64 | Deterministic Systems Engineering Requirements Management MCP server (StrictDoc… |
| 2026-12-14 16:20:14 | [vidimus/mcp-xyce](https://jsr.io/vidimus/mcp-xyce) | 0.1.0 | 64 | RF Power Amplifier Harmonic Balance (P1dB, OIP3, PAE, harmonics, Rollett K), IB… |
| 2026-12-14 16:21:16 | [vidimus/mcp-ate](https://jsr.io/vidimus/mcp-ate) | 0.1.0 | 70 | Deterministic Factory Automated Test Equipment (OpenHTF / TofuPilot-compatible)… |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
