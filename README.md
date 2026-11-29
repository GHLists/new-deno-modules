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

## Latest list — 2026-11-29 21:19 UTC

New modules created between 2026-11-29 20:21 UTC and 2026-11-29 21:19 UTC.

[Full CSV](data/new-deno-modules-2026-11-29T21-19-01-935891Z.csv)

| Created (UTC) | Package | Version | Score | Description |
| :------------ | :------ | :------ | ----: | :---------- |
| 2026-11-29 20:23:45 | [sunasty/pii-redactor](https://jsr.io/sunasty/pii-redactor) | 1.0.1 | 94 | Zero-dependency reversible PII tokenizer and GDPR redactor for emails, IBANs (M… |
| 2026-11-29 20:29:19 | [sunasty/einvoice-parser](https://jsr.io/sunasty/einvoice-parser) | 1.0.1 | 88 | Zero-dependency EN 16931, Factur-X, ZUGFeRD, and XRechnung (CII & UBL 2.1) XML… |
| 2026-11-29 20:29:49 | [sunasty/email-headers](https://jsr.io/sunasty/email-headers) | 1.0.1 | 82 | Zero-dependency RFC 5322/2047 email header forensics, Received hop latency wate… |
| 2026-11-29 20:29:52 | [sunasty/asn1-pki](https://jsr.io/sunasty/asn1-pki) | 1.0.1 | 100 | Zero-dependency ASN.1 DER parser/encoder, X.509 & PKCS#10 CSR inspector, CA/Bro… |

## Data source

Data comes from the [JSR registry](https://jsr.io/) and its
[API](https://api.jsr.io/). Package metadata is provided by the package
authors. This project is not affiliated with or endorsed by the Deno team or
Deno Land Inc.
