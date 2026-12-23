# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch; no revision or release is pinned. Reviewed 2026-12-23.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| File Library conceptual design | Ownership, behaviour, interfaces and acceptance | [stateless-library-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/libraries/file-library/stateless-library-record.md) |
| File Library descriptor | Interface identifiers and relationships | [artefact.json](https://github.com/nuxt-layers/architecture/blob/master/docs/libraries/file-library/artefact.json) |
| Error Normalisation design | Error catalogue semantics | [stateless-library-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/libraries/error-normalisation/stateless-library-record.md) |
| Architecture Standard | Applicable requirements | [architecture-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/architecture-standard.md) |
| Capability Standard | Applicable requirements | [capability-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/capability-standard.md) |
| Composition Standard | Applicable requirements | [composition-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/composition-standard.md) |
| Engineering Standard | Applicable requirements | [engineering-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/engineering-standard.md) |
| Identity and Access Standard | Applicable requirements | [identity-and-access-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/identity-and-access-standard.md) |
| Privacy Standard | Applicable requirements | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/privacy-standard.md) |
| Security Standard | Applicable requirements | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/security-standard.md) |
| TypeScript Package Standard | Applicable requirements | [typescript-package-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/typescript-package-standard.md) |
| Presentation Standard | Applicable requirements | [presentation-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/presentation-standard.md) |
| Information architecture | Shared values and error exchange | [information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/information.md) |
| Installation architecture | Installation-local identity and sharing | [installation-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/installation-architecture.md) |
| ADR-0001 | Capability Repositories and Thin Composition Shells | [ADR-0001-capability-repositories-and-composition-shells.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0001-capability-repositories-and-composition-shells.md) |
| ADR-0004 | Documentation Placement | [ADR-0004-documentation-placement.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0004-documentation-placement.md) |
| ADR-0008 | Continuous Development and Layer Integration | [ADR-0008-independent-layer-delivery.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0008-independent-layer-delivery.md) |
| ADR-0009 | Headless Capability Layers | [ADR-0009-headless-capability-layers.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0009-headless-capability-layers.md) |
| ADR-0010 | Documentation Style | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0011 | Content, Rich Text, Help and Internationalisation | [ADR-0011-content-rich-text-help-and-internationalisation.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) |
| ADR-0012 | Trivial Composition | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Development Toolchain Baseline | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| ADR-0016 | Controlled Layer Specialisation and Composition | [ADR-0016-controlled-layer-specialisation-and-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0016-controlled-layer-specialisation-and-composition.md) |
| ADR-0019 | Framework-independent software architecture | [ADR-0019-framework-independent-software-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0019-framework-independent-software-architecture.md) |
| ADR-0022 | Cohesive domain architecture and shared information | [ADR-0022-cohesive-domain-architecture-and-shared-information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md) |

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |

## Technical specifications

Rows marked *Not re-read* are relied on by edition; the publisher's page was not retrieved when this contract was written.

| Entry | Kind | Relied on for | Reference |
|---|---|---|---|
| Unicode normalisation | Normative. Not re-read | NFC names | [UAX #15](https://www.unicode.org/reports/tr15/) |
| Unicode properties | Normative. Page not re-read; the White_Space and Bidi_Control lists in the contract were checked against Unicode 17.0 data | White_Space, control and bidirectional characters | [UAX #44](https://www.unicode.org/reports/tr44/) |
| Media type names | Informative. Not re-read | Background on type and subtype names; the contract's grammar governs | [RFC 6838](https://www.rfc-editor.org/info/rfc6838/) |
| SHA-256 | Normative. Not re-read | Digest representation | [FIPS 180-4](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) |
| JSON Schema | Normative. Verified 2026-12-23 | The machine-readable definition | [Draft 2020-12](https://json-schema.org/draft/2020-12) |
| ECMAScript 2022 | Normative. Not re-read | Language level | [ECMA-262 13th edition](https://262.ecma-international.org/13.0/) |
| WCAG 2.2 | Informative. Not re-read | Consumer presentation | [WCAG 2.2](https://www.w3.org/TR/WCAG22/) |

## Related public contracts

Informative. Published contracts consumed or checked for compatibility. They do not add to this contract.

| Entry | Used for | Verified reference |
|---|---|---|
| Error Normalisation contract | `Catalogue` type, projection and limits | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| Location contract | Its File Library receiving port | [CONTRACT.md](https://github.com/nuxt-layers/location/blob/master/CONTRACT.md) |
| Storage contract | Byte facts a source owner translates | [CONTRACT.md](https://github.com/nuxt-layers/storage/blob/master/CONTRACT.md) |
