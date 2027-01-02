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

## Latest list — 2027-01-02 10:22 UTC

New modules created between 2027-01-02 09:18 UTC and 2027-01-02 10:22 UTC.

[Full CSV](data/new-deno-modules-2027-01-02T10-22-07-757568Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2027-01-02 09:41:44 | [netsi/openrouter](https://jsr.io/netsi/openrouter) | 0.1.1 | 58 |  |
| 2027-01-02 09:44:17 | [netsi/openrouter-elements](https://jsr.io/netsi/openrouter-elements) | 0.1.1 | 58 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
