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

## Latest list — 2026-12-05 18:20 UTC

New modules created between 2026-12-05 17:20 UTC and 2026-12-05 18:20 UTC.

[Full CSV](data/new-deno-modules-2026-12-05T18-20-38-530201Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-05 17:55:41 | [skmtc/gen-csharp-stj](https://jsr.io/skmtc/gen-csharp-stj) | 0.1.0 | 52 |  |
| 2026-12-05 17:56:52 | [skmtc/gen-csharp-http](https://jsr.io/skmtc/gen-csharp-http) | 0.1.0 | 47 |  |
| 2026-12-05 17:57:24 | [skmtc/gen-erlang-json](https://jsr.io/skmtc/gen-erlang-json) | 0.1.0 | 58 |  |
| 2026-12-05 17:57:32 | [skmtc/gen-erlang-httpc](https://jsr.io/skmtc/gen-erlang-httpc) | 0.1.0 | 41 |  |
| 2026-12-05 17:58:30 | [skmtc/gen-java-http](https://jsr.io/skmtc/gen-java-http) | 0.1.0 | 47 |  |
| 2026-12-05 17:58:37 | [skmtc/gen-php-dto](https://jsr.io/skmtc/gen-php-dto) | 0.1.0 | 58 |  |
| 2026-12-05 17:59:38 | [skmtc/gen-php-guzzle](https://jsr.io/skmtc/gen-php-guzzle) | 0.1.0 | 47 |  |
| 2026-12-05 17:59:48 | [skmtc/gen-swift-codable](https://jsr.io/skmtc/gen-swift-codable) | 0.1.0 | 52 |  |
| 2026-12-05 17:59:58 | [skmtc/gen-swift-urlsession](https://jsr.io/skmtc/gen-swift-urlsession) | 0.1.0 | 47 |  |
| 2026-12-05 18:02:32 | [skmtc/gen-scala-circe](https://jsr.io/skmtc/gen-scala-circe) | 0.1.0 | 52 |  |
| 2026-12-05 18:03:12 | [skmtc/gen-scala-sttp](https://jsr.io/skmtc/gen-scala-sttp) | 0.1.0 | 41 |  |
| 2026-12-05 18:03:25 | [skmtc/gen-ruby-data](https://jsr.io/skmtc/gen-ruby-data) | 0.1.0 | 58 |  |
| 2026-12-05 18:03:37 | [skmtc/gen-ruby-faraday](https://jsr.io/skmtc/gen-ruby-faraday) | 0.1.0 | 47 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
