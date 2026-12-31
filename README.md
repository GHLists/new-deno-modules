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

## Latest list — 2026-12-31 05:23 UTC

New modules created between 2026-12-31 04:21 UTC and 2026-12-31 05:23 UTC.

[Full CSV](data/new-deno-modules-2026-12-31T05-23-07-212512Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-31 04:53:06 | [tundraconnect/github](https://jsr.io/tundraconnect/github) | 0.1.0 | 100 | Typed GitHub REST API client: create, read, update, label and comment on issues… |
| 2026-12-31 04:53:08 | [tundraconnect/gitlab](https://jsr.io/tundraconnect/gitlab) | 0.1.0 | 100 | Typed GitLab REST API client for gitlab.com and self-managed servers: create, r… |
| 2026-12-31 04:53:11 | [tundraconnect/gitea](https://jsr.io/tundraconnect/gitea) | 0.1.0 | 100 | Typed Gitea and Forgejo API client, Codeberg included: create, read, update, la… |
| 2026-12-31 04:55:30 | [ballast/effect-zigbee](https://jsr.io/ballast/effect-zigbee) | 0.10.0 | 35 |  |
| 2026-12-31 04:55:49 | [ballast/zigbee](https://jsr.io/ballast/zigbee) | 0.10.0 | 35 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
