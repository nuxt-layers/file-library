# File Library contract

> **Summary:** the complete public contract of `@nuxt-layers/file-library`: what a consumer installs and supplies, every export, type, rule, limit and failure, and the behaviour a conforming implementation or test double must show. A consumer needs no other document.

## Status

| | |
|---|---|
| **Lifecycle** | **Target contract:** the interface to build |
| **Artefact** | `file-library`: stateless technical library, framework-independent |
| **Package** | `@nuxt-layers/file-library` |
| **Contract** | `FileLibrary`, version `1.0.0-target`; value schema `1`; error catalogue schema `1`, revision `'1'` |
| **Implemented** | No |
| **Released** | No |
| **Verified** | No |
| **Canonical records** | The approved File Library conceptual design and this contract. The implementation is built from them |
| **Discovery interfaces** | `attachment-validation`, `attachment-reference` |

Words follow their RFC 2119 meaning: **must** is mandatory, **should** recommended, **may** optional.

**Contents:** [Purpose](#purpose-and-boundary) · [Install](#install) · [Settings](#settings) · [Host passes](#host-passes) · [Functions](#client-and-server-functions) · [Types](#types) · [Value rules](#value-rules) · [Operations](#operations) · [Errors](#errors) · [Permissions](#permissions) · [Screens](#screens) · [Headless surface](#headless-surface) · [Source owner obligations](#source-owner-obligations) · [You will hit this](#you-will-hit-this) · [Security and information ownership](#security-and-information-ownership) · [Relationships](#relationships-with-other-artefacts) · [Compatibility](#compatibility-and-versioning) · [Test substitutes](#test-substitutes) · [Acceptance](#acceptance)

## Purpose and boundary

An **attachment** is a source-owned association between a resource and file bytes. File Library gives every artefact that attaches files the same value shapes, file rules, metadata normalisation, reference checks and upload consistency checks.

The **source owner** is the artefact that owns the parent resource, for example a place, an asset or a project. An attachment is not a stored object and never grants access.

**File Library owns:** the attachment value schemas, name and metadata normalisation, technical eligibility against caller-supplied rules, reference and delivery description validation, upload and transfer consistency checks and its error catalogue.

**File Library never:** stores, streams, hashes, parses, decodes or detects anything from bytes; keeps records or a file catalogue; decides permission, quota, retention, scanning or acceptance; calls a provider; reads a clock; creates identifiers; schedules work; emits events or logs; or has routes or screens.

| Responsibility outside this library | Owner |
|---|---|
| Byte custody, streaming, verified size and SHA-256, object placement, scoped transfer, delivery and technical deletion | Storage |
| Attachment identity, parent association, revisions, permissions, classification, upload acceptance, quota, retention, holds, reconciliation, disposal and outbox | The source owner |
| Threat detection, format inspection and assessment evidence | Content Security; the source owner enforces the result |
| Editorial documents; media assets and renditions | Publisher; Media |
| Upload controls, file lists, previews and download interaction | The presenting owner |

## Install

```json
"@nuxt-layers/error-normalisation": "github:nuxt-layers/error-normalisation#master",
"@nuxt-layers/file-library": "github:nuxt-layers/file-library#master"
```

```ts
import { validateAttachment, type FileRules } from '@nuxt-layers/file-library'
```

The package does not exist yet; the lines above are how it is consumed once built.

| Item | Requirement |
|---|---|
| Entry points | One: the package root. No other import path is public |
| Format | Native ECMAScript modules with TypeScript declarations; no CommonJS build |
| Runtimes | Node.js 26 or later, and browsers that support ECMAScript 2022 |
| Peer dependency | `@nuxt-layers/error-normalisation` `>=0.1.0 <2.0.0`, for the `Catalogue` type only. The consumer declares it directly |
| Other dependencies | No runtime dependencies, install scripts or consumer compilation; no Nuxt, Nitro or Vue |
| Distribution | Source in `shared/`; generated `runtime/index.js` and `runtime/index.d.ts` committed with it, so a repository install is ready to run; `CONTRACT.md`, `README.md` and `LICENSE` included |

The emitted JavaScript must import nothing from another package. There is no composition call, plugin, registration, initialisation or shutdown.

## Settings

None. No environment variables, files, global registry or ambient state affect a result. File rules are an argument of each call. There is no default rule set, size quota or allow-list.

```ts
export declare const FILE_LIMITS: Readonly<{   // deeply frozen
  opaqueIdBytes: 128; tokenCharacters: 64; nameBytes: 255; contentTypeCharacters: 127
  checksumCharacters: 64; suffixCharacters: 16; suffixesPerRule: 16; rulesPerSet: 128
}>
```

## Host passes

Nothing to compose. Each caller supplies per call:

| Input | Caller's obligation |
|---|---|
| File rules and revision | Obtain the effective technical limits for the scope and purpose, through Configuration and the applicable policy authority, and pass them unchanged |
| Identifiers, scope and parent | Take them from trusted server context and the source's own records, never from unchecked request data |
| Candidate metadata | May come from a client; it is untrusted and only describes what is expected |
| Transfer facts and format evidence | Verify provenance, integrity and binding first. The digest must be calculated independently over the exact bytes, never copied from metadata |
| Delivery constraint | Build it from the source's authoritative record, never from the candidate description |

**Trust boundary.** Arguments must be plain data constructed by trusted code after bounded transport decoding. Decode within a size limit, reject duplicate JSON member names, and never pass a proxy or executable object: no function can detect every proxy or bound the work its traps do. This library is not a transport parser.

## Client and server functions

Every function is synchronous, pure and identical in browsers and on servers.

```ts
export declare const SCHEMA_VERSION: 1
export declare const ATTACHMENT_SCHEMA: Readonly<Record<string, unknown>>   // see Types

export declare function validateFileRules(rules: FileRules): FileResult<FileRules>
export declare function normaliseMetadata(candidate: FileMetadata): FileResult<FileMetadata>
export declare function validateAttachment(candidate: FileMetadata, rules: FileRules): FileResult<FileMetadata>
export declare function validateAttachmentReference(reference: AttachmentRef,
  constraint?: ReferenceConstraint): FileResult<AttachmentRef>
export declare function validateUploadIntent(intent: UploadIntent, rules: FileRules): FileResult<UploadIntent>
export declare function validateTransferObservation(intent: UploadIntent,
  observation: TransferObservation, rules: FileRules): FileResult<TransferObservation>
export declare function checkTransferTransition(intent: UploadIntent, previous: TransferObservation,
  next: TransferObservation, rules: FileRules, reconciled?: boolean): FileResult<TransferObservation>
export declare function revalidateVerifiedUpload(intent: UploadIntent, observation: TransferObservation,
  originalRules: FileRules, currentRules: FileRules, evidence?: FormatEvidence): FileResult<RevalidationReceipt>
export declare function validateDeliveryDescription(description: DeliveryDescription,
  constraint: DeliveryConstraint): FileResult<DeliveryDescription>
export declare function fileErrorCatalogue(): Catalogue
```

### Guarantees common to every function

- **No side effects.** No input mutation, retained state, I/O, clock, randomness, logging, events or caller code.
- **No exceptions.** Every outcome is a `FileResult`; an unexpected local fault returns `file-library.internal`.
- **Deterministic.** Equal admissible inputs give equal results, whatever the locale, time zone, environment, concurrency or rule order, except that the first invalid rule entry in supplied order is the one reported. Name normalisation is stable for characters assigned in the runtime's Unicode version.
- **Independent results.** Successful values are new objects sharing nothing with inputs or earlier results. A failure carries no partial value.
- **Bounded.** Work and memory depend only on the limits above, never on file size or the number of stored attachments.
- **Canonical output.** Returned values are normalised (see [Value rules](#value-rules)); absent optional fields are omitted, never `null` or `undefined`.
- **Optional arguments.** Omitted and `undefined` are the same. `null` is not omission. Extra arguments are ignored.

There are no timeouts, cancellation, retries, dependency failures, degraded modes, persistence or recovery: a call is complete when it returns.

## Types

```ts
export type OpaqueId = string

export type Scope =
  | { readonly kind: 'tenant'; readonly tenantId: OpaqueId; readonly groupId: OpaqueId }
  | { readonly kind: 'installation'; readonly installationId: OpaqueId }

export interface ResourceRef {
  readonly owner: string          // artefact ID of the source owner
  readonly resourceType: string
  readonly resourceId: OpaqueId
  readonly scope: Scope
}

export interface FileMetadata {
  readonly name: string           // display name, never a path or object key
  readonly contentType: string    // bare MIME type
  readonly size: number           // bytes
  readonly sha256: string         // 64 hexadecimal characters
}

export interface FileRule {
  readonly contentType: string
  readonly suffixes: readonly (string | null)[]   // null permits an extensionless name
  readonly minBytes: number
  readonly maxBytes: number
  readonly requireDetectedType: boolean
}

export interface FileRules {
  readonly revision: OpaqueId     // identifies these exact rules within the source's context
  readonly rules: readonly FileRule[]
}

export interface AttachmentRef {
  readonly schemaVersion: 1
  readonly parent: ResourceRef    // parent.owner issued the attachment
  readonly attachmentId: OpaqueId // unique within the issuing owner's scope
  readonly revision?: OpaqueId
  readonly metadata?: FileMetadata
}

export interface ReferenceConstraint {
  readonly parent: ResourceRef
  readonly attachmentId?: OpaqueId
  readonly revision?: OpaqueId
}

export interface UploadIntent {
  readonly schemaVersion: 1
  readonly operationId: OpaqueId
  readonly parent: ResourceRef
  readonly policyRevision: OpaqueId   // FileRules.revision in force when the intent was made
  readonly expected: FileMetadata
}

export interface TechnicalFacts {
  readonly size: number
  readonly sha256: string
  readonly contentType: string    // declared to the transfer; not inspection of the bytes
  readonly detectedType?: string  // only from independent format evidence
}

export type TransferState = 'pending' | 'uncertain' | 'verified' | 'failed' | 'cancelled' | 'expired'

export interface TransferObservation {
  readonly schemaVersion: 1
  readonly operationId: OpaqueId
  readonly parent: ResourceRef
  readonly policyRevision: OpaqueId
  readonly state: TransferState
  readonly facts?: TechnicalFacts     // required when verified, forbidden otherwise
}

export interface FormatEvidence {
  readonly operationId: OpaqueId
  readonly parent: ResourceRef
  readonly size: number
  readonly sha256: string
  readonly detectedType: string
}

export interface RevalidationReceipt {
  readonly schemaVersion: 1
  readonly operationId: OpaqueId
  readonly parent: ResourceRef
  readonly originalPolicyRevision: OpaqueId
  readonly evaluatedPolicyRevision: OpaqueId
  readonly metadata: FileMetadata
  readonly facts: TechnicalFacts
}

export type DeliveryMode = 'preview' | 'download'

export interface DeliveryDescription {
  readonly schemaVersion: 1
  readonly attachment: AttachmentRef
  readonly mode: DeliveryMode
  readonly metadata: FileMetadata     // of exactly the bytes to be delivered
}

export interface DeliveryConstraint {
  readonly parent: ResourceRef
  readonly attachmentId: OpaqueId
  readonly revisionMode:
    | { readonly kind: 'pinned'; readonly revision: OpaqueId }
    | { readonly kind: 'unversioned' }
  readonly mode: DeliveryMode
  readonly expectedMetadata: FileMetadata
}

export type FileErrorCode = `file-library.${
  'invalid-input' | 'unsupported-version' | 'limit-exceeded' | 'invalid-rules' | 'invalid-name'
  | 'invalid-type' | 'invalid-size' | 'invalid-checksum' | 'type-not-allowed' | 'suffix-not-allowed'
  | 'size-not-allowed' | 'invalid-reference' | 'reference-mismatch' | 'policy-mismatch'
  | 'invalid-observation' | 'byte-mismatch' | 'format-unverified' | 'format-mismatch'
  | 'observation-not-verified' | 'invalid-transition' | 'invalid-delivery' | 'internal'}`

export interface FileFailure {
  readonly source: 'file-library'
  readonly revision: '1'
  readonly inputCode: FileErrorCode
  readonly outcome: 'rejected' | 'failed'   // failed only for internal
}

export type FileResult<T> =
  | { readonly ok: true; readonly value: T }
  | { readonly ok: false; readonly error: FileFailure }
```

`Catalogue` is the type exported by `@nuxt-layers/error-normalisation`; do not copy it.

### Machine-readable definition

`ATTACHMENT_SCHEMA` is the deeply frozen JSON Schema (draft 2020-12) below, describing canonical serialised values at value schema `1`. It is structural only: it cannot express UTF-8 byte limits, name rules, Unicode normalisation or comparisons between fields. The functions are authoritative.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:nuxt-layers:file-library:attachment:1",
  "$defs": {
    "opaqueId": { "type": "string", "minLength": 1, "maxLength": 128 },
    "token": { "type": "string", "maxLength": 64, "pattern": "^[a-z][a-z0-9]*(-[a-z0-9]+)*$" },
    "mime": { "type": "string", "maxLength": 127, "pattern": "^[a-z0-9!#$&^_.+-]+/[a-z0-9!#$&^_.+-]+$" },
    "sha256": { "type": "string", "pattern": "^[0-9a-f]{64}$" },
    "bytes": { "type": "integer", "minimum": 0, "maximum": 9007199254740991 },
    "mode": { "enum": ["preview", "download"] },
    "scope": { "oneOf": [
      { "type": "object", "additionalProperties": false, "required": ["kind", "tenantId", "groupId"],
        "properties": { "kind": { "const": "tenant" }, "tenantId": { "$ref": "#/$defs/opaqueId" }, "groupId": { "$ref": "#/$defs/opaqueId" } } },
      { "type": "object", "additionalProperties": false, "required": ["kind", "installationId"],
        "properties": { "kind": { "const": "installation" }, "installationId": { "$ref": "#/$defs/opaqueId" } } } ] },
    "resourceRef": { "type": "object", "additionalProperties": false, "required": ["owner", "resourceType", "resourceId", "scope"],
      "properties": { "owner": { "$ref": "#/$defs/token" }, "resourceType": { "$ref": "#/$defs/token" }, "resourceId": { "$ref": "#/$defs/opaqueId" }, "scope": { "$ref": "#/$defs/scope" } } },
    "fileMetadata": { "type": "object", "additionalProperties": false, "required": ["name", "contentType", "size", "sha256"],
      "properties": { "name": { "type": "string", "minLength": 1, "maxLength": 255 }, "contentType": { "$ref": "#/$defs/mime" }, "size": { "$ref": "#/$defs/bytes" }, "sha256": { "$ref": "#/$defs/sha256" } } },
    "fileRule": { "type": "object", "additionalProperties": false, "required": ["contentType", "suffixes", "minBytes", "maxBytes", "requireDetectedType"],
      "properties": { "contentType": { "$ref": "#/$defs/mime" },
        "suffixes": { "type": "array", "minItems": 1, "maxItems": 16, "uniqueItems": true, "items": { "type": ["string", "null"], "pattern": "^[a-z0-9]{1,16}$" } },
        "minBytes": { "$ref": "#/$defs/bytes" }, "maxBytes": { "$ref": "#/$defs/bytes" }, "requireDetectedType": { "type": "boolean" } } },
    "fileRules": { "type": "object", "additionalProperties": false, "required": ["revision", "rules"],
      "properties": { "revision": { "$ref": "#/$defs/opaqueId" }, "rules": { "type": "array", "minItems": 1, "maxItems": 128, "items": { "$ref": "#/$defs/fileRule" } } } },
    "attachmentRef": { "type": "object", "additionalProperties": false, "required": ["schemaVersion", "parent", "attachmentId"],
      "properties": { "schemaVersion": { "const": 1 }, "parent": { "$ref": "#/$defs/resourceRef" }, "attachmentId": { "$ref": "#/$defs/opaqueId" }, "revision": { "$ref": "#/$defs/opaqueId" }, "metadata": { "$ref": "#/$defs/fileMetadata" } } },
    "referenceConstraint": { "type": "object", "additionalProperties": false, "required": ["parent"],
      "properties": { "parent": { "$ref": "#/$defs/resourceRef" }, "attachmentId": { "$ref": "#/$defs/opaqueId" }, "revision": { "$ref": "#/$defs/opaqueId" } } },
    "uploadIntent": { "type": "object", "additionalProperties": false, "required": ["schemaVersion", "operationId", "parent", "policyRevision", "expected"],
      "properties": { "schemaVersion": { "const": 1 }, "operationId": { "$ref": "#/$defs/opaqueId" }, "parent": { "$ref": "#/$defs/resourceRef" }, "policyRevision": { "$ref": "#/$defs/opaqueId" }, "expected": { "$ref": "#/$defs/fileMetadata" } } },
    "technicalFacts": { "type": "object", "additionalProperties": false, "required": ["size", "sha256", "contentType"],
      "properties": { "size": { "$ref": "#/$defs/bytes" }, "sha256": { "$ref": "#/$defs/sha256" }, "contentType": { "$ref": "#/$defs/mime" }, "detectedType": { "$ref": "#/$defs/mime" } } },
    "transferObservation": { "type": "object", "additionalProperties": false, "required": ["schemaVersion", "operationId", "parent", "policyRevision", "state"],
      "properties": { "schemaVersion": { "const": 1 }, "operationId": { "$ref": "#/$defs/opaqueId" }, "parent": { "$ref": "#/$defs/resourceRef" }, "policyRevision": { "$ref": "#/$defs/opaqueId" },
        "state": { "enum": ["pending", "uncertain", "verified", "failed", "cancelled", "expired"] }, "facts": { "$ref": "#/$defs/technicalFacts" } },
      "if": { "properties": { "state": { "const": "verified" } } }, "then": { "required": ["facts"] }, "else": { "not": { "required": ["facts"] } } },
    "formatEvidence": { "type": "object", "additionalProperties": false, "required": ["operationId", "parent", "size", "sha256", "detectedType"],
      "properties": { "operationId": { "$ref": "#/$defs/opaqueId" }, "parent": { "$ref": "#/$defs/resourceRef" }, "size": { "$ref": "#/$defs/bytes" }, "sha256": { "$ref": "#/$defs/sha256" }, "detectedType": { "$ref": "#/$defs/mime" } } },
    "revalidationReceipt": { "type": "object", "additionalProperties": false, "required": ["schemaVersion", "operationId", "parent", "originalPolicyRevision", "evaluatedPolicyRevision", "metadata", "facts"],
      "properties": { "schemaVersion": { "const": 1 }, "operationId": { "$ref": "#/$defs/opaqueId" }, "parent": { "$ref": "#/$defs/resourceRef" }, "originalPolicyRevision": { "$ref": "#/$defs/opaqueId" }, "evaluatedPolicyRevision": { "$ref": "#/$defs/opaqueId" }, "metadata": { "$ref": "#/$defs/fileMetadata" }, "facts": { "$ref": "#/$defs/technicalFacts" } } },
    "deliveryDescription": { "type": "object", "additionalProperties": false, "required": ["schemaVersion", "attachment", "mode", "metadata"],
      "properties": { "schemaVersion": { "const": 1 }, "attachment": { "$ref": "#/$defs/attachmentRef" }, "mode": { "$ref": "#/$defs/mode" }, "metadata": { "$ref": "#/$defs/fileMetadata" } } },
    "deliveryConstraint": { "type": "object", "additionalProperties": false, "required": ["parent", "attachmentId", "revisionMode", "mode", "expectedMetadata"],
      "properties": { "parent": { "$ref": "#/$defs/resourceRef" }, "attachmentId": { "$ref": "#/$defs/opaqueId" },
        "revisionMode": { "oneOf": [
          { "type": "object", "additionalProperties": false, "required": ["kind", "revision"], "properties": { "kind": { "const": "pinned" }, "revision": { "$ref": "#/$defs/opaqueId" } } },
          { "type": "object", "additionalProperties": false, "required": ["kind"], "properties": { "kind": { "const": "unversioned" } } } ] },
        "mode": { "$ref": "#/$defs/mode" }, "expectedMetadata": { "$ref": "#/$defs/fileMetadata" } } },
    "fileFailure": { "type": "object", "additionalProperties": false, "required": ["source", "revision", "inputCode", "outcome"],
      "properties": { "source": { "const": "file-library" }, "revision": { "const": "1" }, "inputCode": { "type": "string", "pattern": "^file-library\\.[a-z-]+$" }, "outcome": { "enum": ["rejected", "failed"] } } }
  }
}
```

## Value rules

### Plain data

A **record** is an object whose prototype is `null` or an `Object.prototype` of any realm. A **list** is a dense array. Both may hold only enumerable own data properties (a list also has `length`), with no symbol keys and no keys beyond those its type defines; a list's keys are its indices.

Accessors, iterators, conversion hooks and user functions are never invoked. Values are never coerced. An optional field holding `undefined` is absent; `null` is a value and is invalid wherever a field is not typed to accept it.

### Identifiers

| Value | Rule | Failure |
|---|---|---|
| `OpaqueId` | Non-empty string, at most 128 UTF-8 bytes; no unpaired surrogates, White_Space, control characters (general category Cc) or bidirectional formatting characters. Compared exactly and case-sensitively; never normalised or parsed | `invalid-reference`; a rule revision `invalid-rules` |
| `owner`, `resourceType` | 1–64 characters matching `[a-z][a-z0-9]*(-[a-z0-9]+)*`; not lowercased for the caller | `invalid-reference` |
| `scope` | Exactly the fields of its `kind` | `invalid-reference` |

**White_Space** is the Unicode property: U+0009–U+000D, U+0020, U+0085, U+00A0, U+1680, U+2000–U+200A, U+2028, U+2029, U+202F, U+205F, U+3000. It does not include U+FEFF or U+200B, so do not substitute a language's `trim` or `\s`. **Bidirectional formatting characters** are U+061C, U+200E, U+200F, U+202A–U+202E and U+2066–U+2069.

IDs are local to the issuing installation. Equal IDs from different installations are not the same resource.

### Metadata

**Name.** A string without unpaired surrogates, normalised to NFC with case preserved; at most 255 UTF-8 bytes both before and after normalisation. The normalised name is `invalid-name` if it:

- is empty;
- begins or ends with `.` or White_Space;
- contains a Cc character (C0, DEL, C1), U+2028, U+2029 or a bidirectional formatting character;
- contains any of `< > : " / \ | ? *`;
- has a basename (the part before the first `.`, with trailing spaces removed) equal, comparing ASCII letters without case, to `CON`, `PRN`, `AUX`, `NUL`, `CONIN$`, `CONOUT$`, or `COM` or `LPT` followed by one of `1`–`9`, `¹`, `²`, `³`.

Names are never repaired, percent-decoded or compatibility-folded, and look-alike characters are not treated as separators.

**Suffix.** The part after the final `.`, with ASCII letters lowercased. A name without `.` is extensionless (`null`). A suffix that is non-ASCII or matches no permitted value is refused at eligibility.

**Content type.** `type/subtype`, each one or more of ASCII letters, digits and `! # $ & ^ _ . + -`; at most 127 characters; canonically lowercase. Parameters, wildcards and white space are `invalid-type`. Nothing is inferred from a name, and structured suffixes such as `+xml` are not aliases.

**Size.** A non-negative safe integer number of bytes; `-0` becomes `0`.

**Checksum.** Exactly 64 hexadecimal characters; canonically lowercase. It is never computed.

A valid name, type and digest do not show the file's real type, integrity or safety.

### File rules

A rule set is valid when `revision` is an `OpaqueId`, `rules` holds 1–128 rules, and each rule has:

- a valid `contentType`, unique in the set after lowercasing;
- 1–16 `suffixes`, each `null` or 1–16 ASCII letters and digits, unique after lowercasing;
- `minBytes` and `maxBytes`, non-negative safe integers with `minBytes <= maxBytes`;
- a boolean `requireDetectedType`.

The canonical form lowercases types and suffixes and orders rules by type and each suffix list by ASCII code order, with `null` first. Two rule sets **mean the same** when their canonical `rules` are equal.

A name is **eligible** when, in this order: a rule exists for its content type (`type-not-allowed`); that rule permits its suffix (`suffix-not-allowed`); and its size is within the inclusive range (`size-not-allowed`). An empty file needs `minBytes: 0`. A rule set permits nothing it does not list.

## Operations

### Evaluation order

Each function returns the first failure. It works through the **stages** listed for it below; each stage first **admits** the arguments it names, then applies its own checks.

Admission checks, for all named arguments before moving to the next check:

1. **Shape.** Each supplied argument is a record; every record or list inside it satisfies [Plain data](#plain-data), including having no unknown keys. Otherwise `invalid-input`. An omitted required argument is also `invalid-input`, except that omitted file rules are `invalid-rules`. An object where a text, number or boolean is expected is not inspected; it fails the field's own check.
2. **Version.** For `UploadIntent`, `TransferObservation`, `AttachmentRef` (also when nested) and `DeliveryDescription`, `schemaVersion` must be an integer (`invalid-input` if missing or not) equal to `1` (`unsupported-version`).
3. **Bounds.** A text or list over its [limit](#settings) is `limit-exceeded`. An over-long list's entries are not read.

A discriminator is checked with shape: an unknown `revisionMode.kind`, or a `revisionMode` field that its kind does not define, is `invalid-input`. A `scope` field belonging to the other variant is `invalid-reference`.

A missing or wrongly typed field gives the code of its own check:

| Field | Code |
|---|---|
| Rule revision, rules list, rule entry and its fields | `invalid-rules` |
| `parent`, `scope`, `operationId`, `policyRevision`, `attachmentId`, `revision` and other identity fields | `invalid-reference` |
| `name`, `contentType`, `size`, `sha256` of metadata | `invalid-name`, `invalid-type`, `invalid-size`, `invalid-checksum`, checked in that order |
| `state`, `facts` and its fields; `size`, `sha256`, `detectedType` of evidence | `invalid-observation` |
| `mode` | `invalid-delivery` |
| Any other required field or nested value (`expected`, `metadata`, `expectedMetadata`, `attachment`, `revisionMode`) | `invalid-input` |

### The functions

Codes below omit the `file-library.` prefix. Every function may also return `internal`.

**`validateFileRules(rules)`** — Stage: admit `rules`; check the rule set in supplied order. Returns the canonical rules.
Codes: `invalid-input`, `limit-exceeded`, `invalid-rules`.

**`normaliseMetadata(candidate)`** — Stage: admit; check name, type, size, checksum. Returns canonical metadata. No eligibility.
Codes: `invalid-input`, `limit-exceeded`, `invalid-name`, `invalid-type`, `invalid-size`, `invalid-checksum`.

**`validateAttachment(candidate, rules)`** — Stages: (1) rules; (2) metadata; (3) eligibility. Returns canonical metadata.
Codes: those above and `invalid-rules`, `type-not-allowed`, `suffix-not-allowed`, `size-not-allowed`.

**`validateAttachmentReference(reference, constraint?)`** — Stages: (1) admit both; (2) identities of the reference, then of the constraint; (3) each supplied constraint field equals the reference exactly, including the whole parent and scope; a required revision that the reference lacks is a mismatch; (4) optional metadata. Returns the canonical reference.
Codes: `invalid-input`, `unsupported-version`, `limit-exceeded`, `invalid-reference`, `reference-mismatch`, `invalid-name`, `invalid-type`, `invalid-size`, `invalid-checksum`.

**`validateUploadIntent(intent, rules)`** — Stages: (1) rules; (2) admit intent and check identities; (3) `rules.revision === intent.policyRevision`, else `policy-mismatch`; (4) expected metadata; (5) eligibility. Returns the canonical intent.
Codes: those of `validateAttachment` and `unsupported-version`, `invalid-reference`, `policy-mismatch`.

**`validateTransferObservation(intent, observation, rules)`** — Stages: (1) all of `validateUploadIntent(intent, rules)`; (2) admit the observation and check identities; (3) operation and parent equal the intent's (`reference-mismatch`), then policy revision (`policy-mismatch`); (4) `state` is known, `facts` present exactly when `verified`, and every fact well formed (`invalid-observation`); (5) when verified: size and digest equal those expected (`byte-mismatch`); content type equals the expected one (`format-mismatch`); if the rule requires detection and `detectedType` is absent, `format-unverified`; a supplied `detectedType`, required or not, equals the expected type (`format-mismatch`). Returns the canonical observation with its state unchanged.
Codes: those of `validateUploadIntent` and `reference-mismatch`, `invalid-observation`, `byte-mismatch`, `format-unverified`, `format-mismatch`.

A `pending`, `uncertain`, `failed`, `cancelled` or `expired` result is a successful validation of a non-verifying observation, never proof of an upload.

**`checkTransferTransition(intent, previous, next, rules, reconciled = false)`** — Stages: (1) `reconciled` is a boolean or `undefined`, else `invalid-input`; (2) `validateTransferObservation` of `previous`; (3) the same for `next`; (4) the transition:

| `previous` | `next` allowed |
|---|---|
| `pending` | Any state |
| `uncertain` | `uncertain`; any other state only with `reconciled` true, after authoritative reconciliation |
| `verified` | `verified` with identical facts, including presence and value of `detectedType` |
| `failed`, `cancelled`, `expired` | The same state |

Anything else is `invalid-transition`. Returns the canonical `next`. `reconciled` has no other effect and grants nothing.
Codes: those of `validateTransferObservation` and `invalid-transition`.

**`revalidateVerifiedUpload(intent, observation, originalRules, currentRules, evidence?)`** — Rechecks a verified upload against current rules before commitment. Stages:

1. all of `validateTransferObservation(intent, observation, originalRules)`; then a state other than `verified` is `observation-not-verified`;
2. admit and check `currentRules`;
3. equal revisions that do not mean the same are `policy-mismatch`;
4. the expected metadata is eligible under `currentRules`;
5. if `evidence` is supplied: admit it; check identities; operation and parent equal the intent's (`reference-mismatch`); facts well formed (`invalid-observation`); size and digest equal those expected (`byte-mismatch`); detected type equals the expected type (`format-mismatch`);
6. if the current rule requires detection and neither observation nor evidence supplies it, `format-unverified`.

Returns a new receipt: both policy revisions, the canonical expected metadata, and the observation's facts with `detectedType` taken from the observation or else the evidence. The inputs, and the original policy revision, are never rewritten. Evidence cannot repair an observation that failed the original rules.
Codes: those of `validateTransferObservation` and `observation-not-verified`.

**`validateDeliveryDescription(description, constraint)`** — Stages: (1) admit both, the constraint first; (2) identities of the constraint, then of the description's reference; (3) parent and attachment ID equal; `pinned` requires the reference revision to be present and equal, `unversioned` requires it to be absent (`reference-mismatch`); (4) metadata: expected, then description, then the reference's optional metadata; (5) both modes are valid and equal (`invalid-delivery`); (6) description metadata, and reference metadata if present, equal the canonical expected metadata in name, type, size and digest (`invalid-delivery`). Returns the canonical description.
Codes: `invalid-input`, `unsupported-version`, `limit-exceeded`, `invalid-reference`, `reference-mismatch`, `invalid-name`, `invalid-type`, `invalid-size`, `invalid-checksum`, `invalid-delivery`.

A description is an intent to present, not permission, an address or a grant.

**`fileErrorCatalogue()`** — Returns the deeply frozen catalogue below. It does not fail.

### Example

```ts
const rules: FileRules = {
  revision: 'place-photos-7',
  rules: [{ contentType: 'application/pdf', suffixes: ['pdf'],
    minBytes: 1, maxBytes: 10_485_760, requireDetectedType: true }]
}

// Request upload: after the source has authorised scope, parent and admission.
const intent = validateUploadIntent({ schemaVersion: 1, operationId, parent,
  policyRevision: rules.revision, expected: candidate }, rules)
if (!intent.ok) return intent.error

// Confirm upload: facts come from a verified Storage outcome and independent inspection.
const receipt = revalidateVerifiedUpload(intent.value, observation, rules, currentRules, evidence)

// Delivery: the constraint comes from the source's record, not from the request.
const delivery = validateDeliveryDescription(description, {
  parent, attachmentId, revisionMode: { kind: 'pinned', revision }, mode: 'download',
  expectedMetadata: record.metadata })
```

Check `ok` before reading `value`. For an unversioned source use `revisionMode: { kind: 'unversioned' }` and references without `revision`.

## Errors

`fileErrorCatalogue()` returns `{ schemaVersion: 1, source: 'file-library', revision: '1', definitions }`. Each definition has exactly `inputCode`, `code`, `category`, `messageKey`, `retry` and `severity`; for each row, `inputCode`, `code` and `messageKey` are all `file-library.<suffix>`.

| Suffix | Meaning | Category | Retry | Severity |
|---|---|---|---|---|
| `invalid-input` | Malformed argument or unsupported value shape | `invalid` | `no` | `warning` |
| `unsupported-version` | Unsupported value schema version | `invalid` | `no` | `warning` |
| `limit-exceeded` | A value or list exceeds a library bound | `invalid` | `no` | `warning` |
| `invalid-rules` | Absent, inconsistent or ambiguous rules | `invalid` | `no` | `warning` |
| `invalid-name` | Unsafe or malformed display name | `invalid` | `no` | `warning` |
| `invalid-type` | Malformed MIME type | `invalid` | `no` | `warning` |
| `invalid-size` | Size is not a non-negative safe integer | `invalid` | `no` | `warning` |
| `invalid-checksum` | Malformed SHA-256 | `invalid` | `no` | `warning` |
| `type-not-allowed` | MIME type not permitted | `invalid` | `no` | `warning` |
| `suffix-not-allowed` | Suffix not permitted for the type | `invalid` | `no` | `warning` |
| `size-not-allowed` | Size outside the rule's range | `invalid` | `no` | `warning` |
| `invalid-reference` | Malformed owner, identity, scope or parent | `invalid` | `no` | `warning` |
| `reference-mismatch` | A valid reference or binding differs | `conflict` | `no` | `warning` |
| `policy-mismatch` | Rule or observation revision differs, or one revision has two meanings | `conflict` | `no` | `warning` |
| `invalid-observation` | Invalid state or evidence, or missing or contradictory facts | `invalid` | `no` | `warning` |
| `byte-mismatch` | Size or digest differs from the expectation | `conflict` | `no` | `warning` |
| `format-unverified` | Required independent type evidence is absent | `conflict` | `conditional` | `warning` |
| `format-mismatch` | Transfer or detected type differs | `conflict` | `no` | `warning` |
| `observation-not-verified` | A valid observation is not verified | `conflict` | `conditional` | `warning` |
| `invalid-transition` | The proposed transition conflicts with the rules | `conflict` | `no` | `warning` |
| `invalid-delivery` | Wrong mode, or metadata differs from the source's | `invalid` | `no` | `warning` |
| `internal` | Unexpected local failure | `internal` | `conditional` | `error` |

Project a failure through Error Normalisation:

```ts
normaliseError(undefined, result.error.inputCode, fileErrorCatalogue(),
  { outcome: result.error.outcome }, { publicCode: true })
// send only .public
```

Without approval the projection is generic. A failure never carries names, identifiers, digests, rules, exceptions or provider text. A success or failure says nothing about a remote write, a commitment or permission to retry. The library does not log.

## Permissions

The library has no principal, session, permission, role, tenancy or entitlement model, and asks about none. A syntactically valid reference, digest, description, successful check or existing URL grants nothing.

At the source boundary the owner must:

- bind installation, tenant, owning group, parent and action to trusted server context; personal ownership uses the Identity-owned personal group;
- keep a public resource's actual owner and require explicit current authority for public disclosure; an anonymous viewer gains no membership;
- give no implicit access from organisation or group hierarchy, creator, membership, tenant parentage, payment, subscription or administrative standing;
- require explicit source authority and independent destination authority for cross-group, cross-tenant or cross-installation sharing, never substituting the recipient's scope;
- apply assurance and authentication recency where its policy requires them, and recheck access on every preview and download;
- refuse when trusted context or a required decision is missing. Browser checks are advisory; server controls cannot be bypassed by direct calls.

## Screens

Not applicable: no pages, components, composables, slots, routes, HTTP APIs, events, subscriptions, message catalogues, help or settings screen.

## Headless surface

A screen built on these values belongs to its presenting owner and **must**:

- meet WCAG 2.2 AA for upload, validation, progress, pending, uncertain, held, refused and download states;
- translate the failure's message key from its own resources, in the host's BCP 47 locale with its fallback, never showing a raw key, identifier or exception;
- show file names as escaped text, never as markup, paths, commands, header values or message keys;
- treat an unavailable preview as no permission to download; offer download only when separately authorised;
- never present a `verified` observation as scanned, safe, accepted or saved.

## Source owner obligations

Every attachment-owning artefact offers these operations **through its own contract**; File Library exports none of them.

| Operation | Required behaviour | Library support |
|---|---|---|
| Request upload | Authorise scope, parent, purpose and admission; reserve quota where required; obtain a scoped staged transfer from Storage; record operation, attempt, grant expiry and request fingerprint. An identical repeat returns the existing outcome; a changed request with the same operation ID conflicts. No grant without established authority, limits and isolated staging | `validateUploadIntent` |
| Confirm upload | Verify facts, revalidate current rules and scan coverage for the exact bytes, and recheck authority, quota, parent state and procedure at commitment. Bytes stay in isolated non-public staging until every check passes. One attachment per confirmed intent; ensure the evaluated revision is still effective when committing | `validateTransferObservation`, `checkTransferTransition`, `revalidateVerifiedUpload` |
| List and get | Authorised, bounded, parent-scoped retrieval with current eligibility; reveal nothing about other scopes through counts, errors or digests | `validateAttachmentReference` |
| Preview and download | Check current access, safety and identity; resolve the exact eligible revision (also for an unpinned reference), or require none; issue an authorised short-lived delivery or an explicit refusal | `validateDeliveryDescription` |
| Detach and delete | Distinguish removing an association from erasing bytes; respect other references, holds, retention, privacy and rights; refuse deletion of held content; never claim erasure from a detached reference or expired grant | None |
| Replace and list revisions, where offered | Immutable revision history, current revision, eligibility and concurrency; revalidate changed content | All of the above |

**Lifecycle and recovery.** Size and digest must be known before an intent: unknown-length or unknown-digest transfer is unsupported, so obtain them through the owner's own bounded ingress first. A timeout, URL, ETag, client assertion or provider acknowledgement is not a terminal outcome. Reconcile an uncertain attempt before replacing it or releasing its reservation; a new attempt after `failed`, `cancelled` or `expired` has a new operation ID. The owner provides idempotency, concurrency control, expiry, cleanup, outbox, accountable evidence and reconciliation, using its Clock and Scheduler contracts.

**References.** A reference without `revision` means the current eligible revision of a versioned source, or the record of an unversioned one; a pinned reference never resolves to another revision. Recheck source authority before using optional metadata. A foreign, federated or imported reference is resolved through its owner and given local identities on import; permissions, scan clearance and object grants are never imported. A derivative such as a thumbnail or redaction has its own identity and byte facts.

**Unavailability.** If a provider the owner needs is unavailable, keep a pending or uncertain state, restrict exposure and reconcile through that provider's contract.

## You will hit this

- A transfer `contentType` of `application/pdf; charset=binary` fails; pass the bare type.
- `report.PDF` matches suffix `pdf`; `report` needs `null` in the rule.
- A name is refused, not cleaned: offer the person a chance to rename it.
- Rules that change need a new `revision`, or revalidation returns `policy-mismatch`.
- Evidence supplied later does not rescue an observation that lacked a type its **original** rules required.
- `verified` means matching bytes, not a safe or committed attachment.
- `uncertain` cannot move on without `reconciled: true`; a terminal state never changes.
- Adding your own field to a value makes it `invalid-input`. Keep owner data beside the value, not inside it.
- Storage accepts narrower scope identifiers than `OpaqueId`. Refuse what a provider cannot hold; never truncate, fold case or hash to fit, and never treat an installation scope as a tenant.

## Security and information ownership

All values are transient and caller-owned. The library keeps no data, cache or telemetry, so it has no storage register, retention, migration or recovery.

Names, references and digests can be personal or sensitive; a digest can reveal possession of a known file. Keep optional metadata to the minimum; run no cross-scope digest comparison or global deduplication; expose no private identifiers, coordinates, rights or grants unnecessarily. The source owner carries purpose, lawful processing, retention, holds, erasure, licences and evidence.

Treat names, declared types, bytes, EXIF and imported location data as untrusted. Source owners and Content Security apply format and active-content inspection, malware checks, bounded decoding, archive limits, quarantine and safe rendering before exposure. No technical result shows legal compliance.

## Relationships with other artefacts

| Provider → consumer | Interface and information | Owner of the information | Failure and unavailability |
|---|---|---|---|
| Error Normalisation → File Library | `Catalogue` type; design-time only, no call or initialisation | File Library owns its definitions | A missing package is a type or install failure, not a runtime state |
| File Library → attachment-owning artefacts (for example Location, Media, Employment, Enrolment) | Package root; values in, canonical values or failures out | The source owner owns every value and decision | Failure refuses the source operation. A missing package disables the owner's attachment operations; no local substitute |
| File Library → presenting owners | Message keys and canonical values | Presenting owner owns wording and interaction | As above |

No other artefact is a File Library dependency, so there is no cycle and it can be built and used first. There is no ordering requirement and no context beyond the scope carried in the values.

**Translating provider facts.** The source owner, not this library, maps provider information:

| From | To |
|---|---|
| Storage object information `size`, `sha256`, `contentType`, obtained after Storage has verified the bytes | `TechnicalFacts` |
| Storage upload, claim and uncertain outcomes | `TransferState` |
| Content Security type findings for the exact bytes | `detectedType`, `FormatEvidence` |

A consumer that defines its own receiving port maps it onto these functions. A port must pass at least the name, content type, size, digest and effective rules, and supplies its own validation reference and expiry: this library produces neither, having no identifiers or clock.

## Compatibility and versioning

The package follows semantic versioning; `schemaVersion`, the catalogue `revision` and the contract version change independently.

- Compatible releases preserve accepted values, their meaning and canonical form, evaluation order, error codes and existing exports.
- Breaking, needing a new contract version and coordinated consumers: removing or renaming an export, field or code; accepting less or more than these rules; adding an enumerated value or error code; changing a limit, an ordering or a default.
- Serialised values reject unknown fields, so any new field needs a new `schemaVersion`. A release supporting a new version must keep reading version `1` until an agreed migration.
- A change to catalogue definitions changes the catalogue `revision`.
- Deprecation names the replacement and keeps the old behaviour until the next major version.

## Test substitutes

The functions are pure, so consumers use the real package once it exists. Until then a consumer may write a **test-only double** that:

- declares the exports and types above exactly;
- reproduces at least the vectors below;
- returns a failure, never a success, for any case it does not model;
- lives only in test or development code and is never shipped or aliased into a production build.

A double is not a second contract; where it differs from this document, this document holds. Owner permissions, isolation and lifecycle are behaviour of the owner's double, not of this library's.

### Conformance vectors

```ts
const H = '0123456789abcdef'.repeat(4)
const P = { owner: 'location', resourceType: 'place', resourceId: 'p1',
  scope: { kind: 'tenant', tenantId: 't1', groupId: 'g1' } }
const M = { name: 'report.pdf', contentType: 'application/pdf', size: 100, sha256: H }
const rule = { contentType: 'application/pdf', suffixes: ['pdf'], minBytes: 1,
  maxBytes: 1048576, requireDetectedType: false }
const R  = { revision: 'r1', rules: [rule] }
const R2 = { revision: 'r2', rules: [{ ...rule, requireDetectedType: true }] }
const I = { schemaVersion: 1, operationId: 'op1', parent: P, policyRevision: 'r1', expected: M }
const F = { size: 100, sha256: H, contentType: 'application/pdf' }
const O = (state, more) => ({ schemaVersion: 1, operationId: 'op1', parent: P,
  policyRevision: 'r1', state, ...more })
const V = O('verified', { facts: F })
const E = { operationId: 'op1', parent: P, size: 100, sha256: H, detectedType: 'application/pdf' }
const A = { schemaVersion: 1, parent: P, attachmentId: 'a1' }
const D = { schemaVersion: 1, attachment: A, mode: 'download', metadata: M }
const C = { parent: P, attachmentId: 'a1', revisionMode: { kind: 'unversioned' },
  mode: 'download', expectedMetadata: M }
```

"`ok`" means success with the stated value; a code means failure with `file-library.<code>`.

| ID | Call | Expected |
|---|---|---|
| V01 | `validateAttachment(M, R)` | `ok`, equal to `M` |
| V02 | `validateAttachment({ ...M, name: 'Report.PDF', contentType: 'Application/PDF', sha256: H.toUpperCase() }, R)` | `ok`: name unchanged, type and digest lowercase |
| V03 | `validateAttachment(M, { revision: 'r1', rules: [] })` | `invalid-rules` |
| V04 | `normaliseMetadata({ ...M, name: 'con .pdf' })` | `invalid-name` |
| V05 | `normaliseMetadata({ ...M, name: 'a/b.pdf' })` | `invalid-name` |
| V06 | `normaliseMetadata({ ...M, name: 'e\u0301.pdf' })` | `ok`, name `'\u00e9.pdf'` |
| V07 | `normaliseMetadata({ ...M, name: '\u00e9'.repeat(128) })` | `limit-exceeded` |
| V08 | `normaliseMetadata({ ...M, contentType: 'application/pdf; q=1' })` | `invalid-type` |
| V09 | `normaliseMetadata({ ...M, size: -1 })` | `invalid-size` |
| V10 | `normaliseMetadata({ ...M, sha256: 'abc' })` | `invalid-checksum` |
| V11 | `normaliseMetadata({ ...M, extra: 1 })` | `invalid-input` |
| V12 | `validateAttachment({ ...M, contentType: 'text/plain' }, R)` | `type-not-allowed` |
| V13 | `validateAttachment({ ...M, name: 'report' }, R)` | `suffix-not-allowed` |
| V14 | `validateAttachment({ ...M, size: 0 }, R)` | `size-not-allowed` |
| V15 | `validateAttachmentReference({ ...A, schemaVersion: 2 })` | `unsupported-version` |
| V16 | `validateAttachmentReference({ ...A, parent: { ...P, owner: 'Location' } })` | `invalid-reference` |
| V17 | `validateAttachmentReference(A, { parent: { ...P, scope: { ...P.scope, groupId: 'g2' } } })` | `reference-mismatch` |
| V18 | `validateUploadIntent({ ...I, policyRevision: 'r9' }, R)` | `policy-mismatch` |
| V19 | `validateTransferObservation(I, O('pending'), R)` | `ok`, state `pending` |
| V20 | `validateTransferObservation(I, O('pending', { facts: F }), R)` | `invalid-observation` |
| V21 | `validateTransferObservation(I, O('verified', { facts: { ...F, size: 101 } }), R)` | `byte-mismatch` |
| V22 | `validateTransferObservation(I, O('verified', { facts: { ...F, contentType: 'text/plain' } }), R)` | `format-mismatch` |
| V23 | `validateTransferObservation({ ...I, policyRevision: 'r2' }, { ...V, policyRevision: 'r2' }, R2)` | `format-unverified` |
| V24 | `checkTransferTransition(I, O('uncertain'), V, R)` | `invalid-transition` |
| V25 | `checkTransferTransition(I, O('uncertain'), V, R, true)` | `ok`, equal to `V` |
| V26 | `checkTransferTransition(I, O('failed'), O('pending'), R, true)` | `invalid-transition` |
| V27 | `checkTransferTransition(I, O('uncertain'), O('pending'), R, 'yes')` | `invalid-input` |
| V28 | `revalidateVerifiedUpload(I, O('pending'), R, R)` | `observation-not-verified` |
| V29 | `revalidateVerifiedUpload(I, V, R, R2)` | `format-unverified` |
| V30 | `revalidateVerifiedUpload(I, V, R, R2, E)` | `ok`: `r1`, `r2`, `M`, facts `F` plus `detectedType` |
| V31 | `revalidateVerifiedUpload(I, V, R, { revision: 'r1', rules: [{ ...rule, maxBytes: 50 }] })` | `policy-mismatch` |
| V32 | `revalidateVerifiedUpload(I, V, R, { revision: 'r3', rules: [{ ...rule, maxBytes: 50 }] })` | `size-not-allowed` |
| V33 | `validateDeliveryDescription(D, C)` | `ok`, equal to `D` |
| V34 | `validateDeliveryDescription(D, { ...C, revisionMode: { kind: 'pinned', revision: 'v1' } })` | `reference-mismatch` |
| V35 | `validateDeliveryDescription({ ...D, mode: 'preview' }, C)` | `invalid-delivery` |
| V36 | `validateDeliveryDescription({ ...D, metadata: { ...M, size: 101 } }, C)` | `invalid-delivery` |

## Acceptance

An implementation conforms when all of the following are demonstrated through the package root alone:

1. Every export, type, rule, stage and code above, including all vectors, evaluation precedence with several invalid inputs, and the catalogue through Error Normalisation with default and approved projections.
2. Valid PDF, XLSX, media, extensionless and zero-byte examples pass only under explicit rules; Unicode, path, device-name, suffix, size, digest, duplicate-rule and version boundaries fail with the stated codes.
3. Every state and transition; revalidation under unchanged, narrowed, widened and conflicting rules; every delivery mismatch.
4. Exact scope equality for personal, public tenant, organisational and installation-owned examples.
5. Accessors never invoked, inputs never mutated, sparse lists and unsafe shapes refused, values round-trip through JSON unchanged in meaning.
6. Clean Node and browser consumers install and run it with this document, without a framework or provider.
7. At maximum bounds, after warm-up, on each supported runtime with at least two logical CPUs and 2 GiB RAM: 10 000 sequential calls of the largest two-policy revalidation, with 95th-percentile latency at most 25 ms, total at most 120 s and added peak memory at most 128 MiB; and 32 independent concurrent calls on distinct scopes without cross-contamination. Record runtime, hardware, payload, timing and memory method. Time does not depend on declared file size.
8. A compatible upgrade needs no consumer source change.

Integrated acceptance additionally needs at least two real attachment owners (Location and one other) with real Storage and applicable scan evidence: authorised upload and retrieval, stale, duplicate and uncertain confirmation, policy changed before commit, versioned and unversioned delivery, isolation across tenants and installations, inaccessible unverified staging, preview refusal, revocation, detach against deletion, legal hold, orphan cleanup and recovery. Library tests or doubles do not substitute for it.
