# File Library

> **AI-driven development.** This repository is part of Nuxt Layers, an experimental initiative that develops software with AI under human direction. The project owner decides requirements, governance, acceptance and releases. All contributions meet the same standards; see [CONTRIBUTING.md](CONTRIBUTING.md).

File Library gives artefacts that attach files to their own resources one set of attachment values and pure checks, without becoming a file management service.

This repository holds the target contract and declarations only; nothing is implemented or released.

## Capabilities

- Metadata normalisation and eligibility against file rules the caller supplies: exact types, suffixes and sizes.
- Reference, upload intent, transfer observation and delivery description checks, including revalidation under current rules.
- Stable failure codes with an Error Normalisation catalogue.
- Synchronous, framework-independent functions for Node.js and browsers.

It does not store, stream, hash, inspect or scan files, keep records or grant access.

## Installation and integration

[CONTRACT.md](CONTRACT.md) is the only integration document: see *Install* for the package and its one peer dependency, *Operations* for the functions, *Source owner obligations* for what a consumer must still do, and *Test substitutes* for developing before the implementation exists.

## Dependencies

The public catalogue type of Error Normalisation. No runtime dependency, infrastructure or settings.

## Documents

| Document | Holds |
|---|---|
| [CONTRACT.md](CONTRACT.md) | Public contract |
| [AGENTS.md](AGENTS.md) | Instructions for implementers and agents |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute |
| [RESOURCES.md](RESOURCES.md) | External authorities |
| [CHANGELOG.md](CHANGELOG.md) | Major changes |
| [LICENSE](LICENSE) | Licence |
