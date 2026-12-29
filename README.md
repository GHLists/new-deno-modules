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

## Latest list — 2026-12-29 12:19 UTC

New modules created between 2026-12-29 11:20 UTC and 2026-12-29 12:19 UTC.

[Full CSV](data/new-deno-modules-2026-12-29T12-19-53-011947Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-12-29 11:33:08 | [tsdocurator/app](https://jsr.io/tsdocurator/app) | 1.0.0 | 100 | Framework projects of tsdocurator: the templates for Vue, React, Svelte, Astro,… |
| 2026-12-29 11:33:13 | [tsdocurator/cli](https://jsr.io/tsdocurator/cli) | 1.0.0 | 100 | The tsdocurator command and the createModel library call that runs the whole pi… |
| 2026-12-29 11:33:18 | [tsdocurator/core](https://jsr.io/tsdocurator/core) | 1.0.0 | 100 | The model, the comment tree, the extractor and the plugin interface of tsdocura… |
| 2026-12-29 11:33:22 | [tsdocurator/program](https://jsr.io/tsdocurator/program) | 1.0.0 | 100 | Loads the TypeScript of each project, makes one program per project, and runs t… |
| 2026-12-29 11:33:27 | [tsdocurator/protected](https://jsr.io/tsdocurator/protected) | 1.0.0 | 100 | The reference middleware for the protected pages of a tsdocurator site: it give… |
| 2026-12-29 11:33:32 | [tsdocurator/resources](https://jsr.io/tsdocurator/resources) | 1.0.0 | 100 | Finds and renders the resources of a workspace (Markdown documents, READMEs and… |
| 2026-12-29 11:33:37 | [tsdocurator/runner](https://jsr.io/tsdocurator/runner) | 1.0.0 | 100 | The reference server of the tsdocurator Runner Protocol: compiles examples, and… |
| 2026-12-29 11:33:43 | [tsdocurator/runner-protocol](https://jsr.io/tsdocurator/runner-protocol) | 1.0.0 | 100 | The tsdocurator Runner Protocol: the messages, their JSON Schema, fixtures and… |
| 2026-12-29 11:33:49 | [tsdocurator/site](https://jsr.io/tsdocurator/site) | 1.0.0 | 100 | The default generator of tsdocurator: a static multi-page documentation site fr… |
| 2026-12-29 11:33:54 | [tsdocurator/theme](https://jsr.io/tsdocurator/theme) | 1.0.0 | 100 | The default design system of tsdocurator: tokens for the four themes of the des… |
| 2026-12-29 11:33:59 | [tsdocurator/workspace](https://jsr.io/tsdocurator/workspace) | 1.0.0 | 100 | Finds the projects of a workspace, gives each a role, and builds the module tre… |
| 2026-12-29 11:45:53 | [pagefacet/pagefacet](https://jsr.io/pagefacet/pagefacet) | 0.1.0 | 52 |  |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
