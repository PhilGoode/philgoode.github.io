# NorCal Systems Research

Source for the public NorCal Systems Research website.

The site documents an independently operated, capture-first honeypot and threat-intelligence research program. It publishes sanitized architecture notes, methodology, selected findings, and links to the open-source projects used by the lab.

The website is the concise current program overview. The longer-form research journal remains at [norcalsystems.org](https://norcalsystems.org/), and the companion [Honeypot Field Notes](https://github.com/PhilGoode/honeypot-field-notes) repository holds durable methodology, findings, and sanitized tools.

## Public-safety boundary

This repository must never contain:

- `.env` files of any kind, including examples or backups
- API keys, tokens, passwords, private keys, or webhook secrets
- live infrastructure addresses, private routes, or management URLs
- captured credentials, malware, raw packet captures, or unsanitized logs

Run `scripts/verify-public-safe.sh` before every commit and push.

## Local preview

Serve the repository root with any static HTTP server. No build step, package manager, analytics, external fonts, or runtime secrets are required.

## Status

Local draft. Publication requires operator review and approval.

## Licensing

Original HTML, CSS, JavaScript, and supporting software are licensed under the
[Apache License 2.0](LICENSE). Original prose, diagrams, reports, and research
content are licensed under
[Creative Commons Attribution 4.0](CONTENT-LICENSE.md).

These grants apply only to material NorCal Systems Research has authority to
license. Upstream projects retain their own copyright, licenses, notices,
names, and trademarks. See [THIRD_PARTY.md](THIRD_PARTY.md), [NOTICE](NOTICE),
and the site's [licensing page](licensing.html).
