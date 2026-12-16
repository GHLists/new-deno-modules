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

## Latest list — 2026-12-16 14:20 UTC

New modules created between 2026-12-16 13:22 UTC and 2026-12-16 14:20 UTC.

[Full CSV](data/new-deno-modules-2026-12-16T14-20-26-358103Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-16 13:37:21 | [sunrain113/webaudio-diagnostics-snippets](https://jsr.io/sunrain113/webaudio-diagnostics-snippets) | 1.3.0 | 76 |  |
| 2026-12-16 13:42:08 | [sunrain113/minecraft-trivia-bot-engine](https://jsr.io/sunrain113/minecraft-trivia-bot-engine) | 1.2.0 | 47 |  |
| 2026-12-16 13:42:26 | [sunrain113/rarity-trivia-scorer-js](https://jsr.io/sunrain113/rarity-trivia-scorer-js) | 1.0.0 | 70 |  |
| 2026-12-16 13:44:18 | [sunrain113/advent-ics-midnight-js](https://jsr.io/sunrain113/advent-ics-midnight-js) | 1.2.0 | 70 |  |
| 2026-12-16 13:44:39 | [sunrain113/vanilla-js-calendar-story-snippets](https://jsr.io/sunrain113/vanilla-js-calendar-story-snippets) | 1.2.0 | 52 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
