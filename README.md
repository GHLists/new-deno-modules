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

## Latest list — 2026-12-29 21:19 UTC

New modules created between 2026-12-29 20:19 UTC and 2026-12-29 21:19 UTC.

[Full CSV](data/new-deno-modules-2026-12-29T21-19-38-579247Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-29 21:02:07 | [eigenfield/store](https://jsr.io/eigenfield/store) | 0.2.0 | 100 | A small reactive store for TypeScript: atoms, derived values and resources that… |
| 2026-12-29 21:02:33 | [eigenfield/store-preact](https://jsr.io/eigenfield/store-preact) | 0.2.0 | 100 | Preact hooks for Eigenfield Store. Experimental. |
| 2026-12-29 21:02:55 | [eigenfield/store-react](https://jsr.io/eigenfield/store-react) | 0.2.0 | 100 | React hooks for Eigenfield Store. Experimental. |
| 2026-12-29 21:03:14 | [eigenfield/store-solid](https://jsr.io/eigenfield/store-solid) | 0.2.0 | 100 | Solid primitives for Eigenfield Store. Experimental. |
| 2026-12-29 21:03:35 | [eigenfield/store-svelte](https://jsr.io/eigenfield/store-svelte) | 0.2.0 | 100 | Svelte functions for Eigenfield Store. Experimental. |
| 2026-12-29 21:03:54 | [eigenfield/store-vue](https://jsr.io/eigenfield/store-vue) | 0.2.0 | 100 | Vue composables for Eigenfield Store. Experimental. |
| 2026-12-29 21:04:20 | [saschawitaseck/webmcp-local](https://jsr.io/saschawitaseck/webmcp-local) | 0.1.0 | 88 | Zero-dependency TypeScript toolkit and CLI for local-business JSON-LD truth val… |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
