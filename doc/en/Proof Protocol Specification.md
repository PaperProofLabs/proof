# `did:proof` Method Specification

Version 1.0.0

## Status of This Document

This document specifies the `did:proof` DID method. It is designed for the PaperProof publication and verification ecosystem and is intended to be read together with the [W3C DID Core Recommendation](https://www.w3.org/TR/did-core/).

This specification defines PROOF as a DID **method** for the PaperProof ecosystem. It preserves the `did:proof` identifier namespace, encoding choices, and prefix structure, and defines the method around PaperProof's primary use case: verifiable publication artifacts and their governed version lifecycle.

The latest version of this document is available from the [PaperProofLabs/proof repository](https://github.com/PaperProofLabs/proof/blob/main/doc/en/Proof%20Protocol%20Specification.md).

## 1. Introduction

`did:proof` is a decentralized identifier method for **verifiable publication artifacts**, especially academic and documentary artifacts whose final released form must remain independently identifiable, retrievable, and verifiable over time.

Unlike generic DID methods that primarily identify controllers such as people, organizations, wallets, or devices, `did:proof` is optimized for **artifact-centric identity**. In the PaperProof system, the DID subject is frequently:

- a publication record,
- a canonical released artifact,
- a governed publication entity,
- or a versioned scholarly object.

The method is therefore designed to support not only subject control, but also:

- canonical artifact binding,
- governed publication states,
- append-only version lineage,
- decentralized storage references,
- and later third-party verification of retrieved artifacts.

These requirements are first-class method requirements in `did:proof`, not merely optional application conventions.

## 2. Design Goals

The `did:proof` method is designed to satisfy the following goals:

1. Identify publication artifacts in a decentralized and globally unique way.
2. Bind a DID to the **final released artifact**, not merely to an unpublished local source file.
3. Express publication lifecycle states such as reservation, publication, supersession, and deactivation.
4. Preserve append-only version lineage and keep earlier releases auditable.
5. Allow resolvers and relying parties to recover artifact verification inputs directly from DID resolution results.
6. Support governed operation in which the authority to publish, supersede, recover, or deactivate may be constrained by protocol or governance policy.

## 3. Why a New DID Method Is Necessary

`did:proof` is introduced because existing general-purpose DID methods do not, by themselves, require or standardize the following semantics that are central to PaperProof:

1. **Canonical artifact binding**
   `did:proof` requires a DID to be capable of binding to the final released artifact hash and storage locator.

2. **Publication-state semantics**
   `did:proof` requires a publication-oriented state model, not merely generic create/update/deactivate operations.

3. **Append-only version lineage**
   `did:proof` requires support for later version publication while preserving the verifiability of earlier versions.

4. **Artifact retrieval and verification inputs**
   `did:proof` requires publication and storage metadata sufficient for independent artifact verification workflows.

5. **Governed publication authority**
   `did:proof` is intended to express not only controller keys, but also operational and governance semantics relevant to publication systems.

If these properties were left entirely to application-specific extensions, different implementations would not be guaranteed to interpret them consistently. `did:proof` therefore defines them at the method level.

## 4. Conformance

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **NOT RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174).

This specification conforms to the W3C DID Core data model and terminology. Where this method introduces additional properties, those properties are method-specific extensions and MUST NOT invalidate DID Core processing expectations.

## 5. Representations

The primary DID Document representation defined by this specification is JSON-LD.

When a `did:proof` DID Document is represented as JSON-LD:

- it MUST include `@context`,
- it MUST include `id`,
- and the `@context` value MUST include `https://www.w3.org/ns/did/v1`.

Implementations MAY support additional compatible representations as long as DID Core processing expectations remain satisfied.

## 6. Method Name

The name string that identifies this DID method is:

```text
proof
```

A DID produced by this method MUST begin with the lowercase prefix:

```text
did:proof
```

## 7. System Applicability

`did:proof` is intended for blockchain-integrated publication ecosystems, especially where:

- a decentralized ledger records compact publication truth,
- decentralized or distributed storage retains the canonical released artifact,
- the artifact may evolve through later versions,
- and relying parties need to verify retrieved content against authoritative publication records.

The method is particularly suitable for the PaperProof protocol and adjacent systems involving scholarly documents, public records, documentary evidence, reports, or other digitally released artifacts.

## 8. `did:proof` Identifier Syntax

### 8.1 General Structure

The `did:proof` identifier structure follows the established PROOF identifier design and is adopted by this specification as the method syntax.

<img src="../images/proof.png" alt="PROOF Structure" style="zoom: 67%;" />

### 8.2 ABNF

```abnf
proof-did = "did:proof:" proof-specific-identifier
proof-specific-identifier = suffix
suffix = crypto-prefix encoding-prefix encoded-key
crypto-prefix = "z" / "e" / "s"
encoding-prefix = "f" / "s" / "t"
encoded-key = 20*40(ALPHA / DIGIT)
```

Interpretation:

- `suffix` is the primary method-specific identifier suffix.
- `crypto-prefix` identifies the cryptographic algorithm and MUST appear first.
- `encoding-prefix` identifies the encoding profile and MUST appear immediately after the cryptographic algorithm prefix.
- `encoded-key` is the alphanumeric encoding of stable record-commitment material.

### 8.3 Identifier Generation

`did:proof` identifiers are derived from stable publication-record commitment material rather than directly from a controller public key.

1. Select a cryptographic algorithm suite, such as SM2, Ed25519, or Secp256k1, for record establishment and verification.
2. Generate stable record-establishment material for the publication record, such as a record seed, reservation seed, or other method-governed commitment input. This material MUST be intended to remain stable for the lifetime of the governed publication record.
3. Derive stable record-commitment material from the record-establishment input. The record-commitment material, not the controller public key alone, is the basis for DID generation.
4. Determine the corresponding cryptographic algorithm prefix:
   - `z` for SM2,
   - `e` for Ed25519,
   - `s` for Secp256k1.
5. Encode the record-commitment material using Base58, Base32, or another PROOF-compatible alphanumeric encoding profile, and determine the corresponding encoding prefix:
   - `f` for Base58,
   - `s` for a PROOF-compatible alphanumeric encoding profile,
   - `t` for Base32.
   Any encoding used for the suffix MUST produce only letters and digits so that it conforms to the ABNF defined above.
6. Construct the method-specific suffix as:
   - `<cryptographic-algorithm-prefix><encoding-prefix><encoded-key>`
   where the cryptographic algorithm prefix MUST appear first and the encoding prefix MUST appear second.
7. Concatenate the prefix `did:proof:` with the constructed suffix to form the DID.

The controller key set, recovery keys, or later governance-authorized verification methods MAY evolve over time without changing the DID, provided that the underlying record-commitment material remains the same.

<img src="../images/generateProof.png" alt="PROOF Generation" />

Cryptographic algorithm prefixes:

| Cryptographic Algorithm | Cryptographic Prefix |
| --- | --- |
| SM2 | `z` |
| ED25519 | `e` |
| Secp256k1 | `s` |

Encoding prefixes:

| Encoding Algorithm | Encoding Prefix |
| --- | --- |
| Base58 | `f` |
| PROOF-compatible alphanumeric encoding profile | `s` |
| Base32 | `t` |

### 8.4 Identifier Semantics

The `did:proof` identifier is method-specific and globally scoped within the `proof` namespace. The DID itself is immutable. Lifecycle changes affect the DID Document and associated metadata, not the DID string.

`did:proof` is artifact-centric in both its identifier semantics and its method semantics.

In the `did:proof` method, the DID does not claim to be a direct encoding of the artifact bytes themselves. Instead, the DID identifies a governed publication record or artifact identity anchor, to which the canonical released artifact is bound through method-defined metadata such as the canonical artifact hash, canonical artifact locator, publication state, and version lineage.

The DID is therefore derived from stable publication-record commitment material rather than directly from a controller public key. This distinction is intentional. It allows `did:proof` to support reservation, governed publication, append-only versioning, recovery, controlled handoff of authority, and later independent verification without requiring the DID string itself to be regenerated whenever control keys or authorized verification relationships evolve.

Accordingly, `did:proof` is artifact-centric not because the DID string is derived from artifact content alone, but because the primary semantics of the method are centered on the identification, publication, binding, retrieval, and verification of released artifacts over time.

## 9. Method-Specific Characteristics

The distinctive characteristics of `did:proof` are:

1. **Artifact-centric identity**
   The DID subject commonly represents a publication artifact or governed artifact record.

2. **Canonical final-artifact binding**
   The DID method is intended to bind to the final released artifact, not merely a pre-release source file.

3. **Publication-state awareness**
   DID resolution may expose whether a subject is only reserved, fully published, superseded, or deactivated.

4. **Append-only version lineage**
   Published versions remain auditable and SHOULD remain independently resolvable by version-aware resolution.

5. **Storage-aware verification**
   DID Documents and DID document metadata may expose storage references and retention-related data relevant to later retrieval and verification.

## 10. DID Document Requirements

### 10.1 Core DID Requirements

A conforming `did:proof` DID Document MUST satisfy DID Core requirements. In particular, a valid representation MUST include:

- `@context`
- `id`

The document MAY also include standard DID Core properties such as:

- `controller`
- `verificationMethod`
- `authentication`
- `assertionMethod`
- `keyAgreement`
- `capabilityInvocation`
- `capabilityDelegation`
- `service`
- `alsoKnownAs`

Only `@context` and `id` are universally required for the JSON-LD DID Document representation described here. Other DID Core properties remain optional unless additionally constrained by a particular `did:proof` deployment profile or application policy.

### 10.2 Method-Specific Requirements

For `did:proof`, a conforming DID Document SHOULD additionally include a method-specific object named `proofMetadata` when the DID identifies a publication artifact or publication record.

The `proofMetadata` object is the primary place for method-specific publication semantics.

### 10.3 Method-Specific `proofMetadata`

The `proofMetadata` object MAY contain the following properties:

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `subjectType` | string | Recommended | Type of subject, such as `artifact`, `publication`, `organization`, or `controller`. |
| `publicationState` | string | Recommended | Publication lifecycle state. See Section 12. |
| `artifactType` | string | Optional | Artifact media class such as `application/pdf`. |
| `canonicalArtifactHash` | string | Recommended for published artifacts | Digest of the final released artifact. |
| `canonicalArtifactHashAlgorithm` | string | Recommended for published artifacts | Hash algorithm identifier, such as `sha-256`. |
| `canonicalArtifactLocator` | string | Recommended for published artifacts | Primary retrieval locator for the canonical artifact. |
| `storageProvider` | string | Optional | Storage backend name, such as `walrus`. |
| `storageObjectId` | string | Optional | Provider-specific storage object identifier. |
| `storageEndEpoch` | integer | Optional | Storage retention end epoch, if applicable. |
| `versionId` | string | Recommended for versioned artifacts | Current version identifier. |
| `previousVersion` | string | Optional | Previous version reference. |
| `latestVersion` | string | Optional | Latest known version reference. |
| `reservedAt` | string | Optional | Reservation timestamp in RFC 3339 format. |
| `publishedAt` | string | Optional | Publication timestamp in RFC 3339 format. |
| `governanceAuthority` | string | Optional | DID or URI identifying the governance or operator authority. |
| `verificationPolicy` | string | Optional | Policy label describing how relying parties should verify the artifact. |

### 10.4 Method-Specific `attributes`

`did:proof` MAY include an `attributes` array for application-facing descriptive metadata. This field is especially relevant when the DID identifies a publication artifact.

Each attribute object MAY include:

| Property | Type | Description |
| --- | --- | --- |
| `key` | string | Attribute key. |
| `desc` | string | Human-readable description. |
| `encrypt` | integer | `0` for plaintext, `1` for encrypted or protected. |
| `format` | string | Data type such as `text`, `image`, `video`, `mixture`, or another application-defined type. |
| `value` | string | Attribute value. |

`attributes` are method extensions for descriptive interoperability. They MUST NOT be treated as a substitute for canonical artifact binding fields such as `canonicalArtifactHash`.

### 10.5 Verification Methods

The DID Document SHOULD use DID Core `verificationMethod` rather than the legacy `publicKey` property.

Supported verification suites MAY include method-specific support for:

- `Ed25519VerificationKey2020`
- `EcdsaSecp256k1VerificationKey2019`
- an implementation-defined SM2 verification suite

At least one verification method referenced from `authentication` or `assertionMethod` SHOULD be present unless the DID is permanently deactivated.

### 10.6 Services

The DID Document MAY include service endpoints. For PaperProof deployments, services commonly include:

- artifact retrieval endpoints,
- publication registry endpoints,
- version lookup endpoints,
- or ecosystem-specific resolver services.

If a service is intended to represent a resolution or retrieval service, it SHOULD include:

| Property | Type | Description |
| --- | --- | --- |
| `id` | string | Service identifier. |
| `type` | string | Service type label. |
| `serviceEndpoint` | string or object | Resolution or retrieval endpoint. |
| `version` | string | Optional service version. |
| `protocol` | string or integer | Optional transport or protocol indicator. |
| `serverType` | string or integer | Optional deployment/server type indicator. |
| `port` | integer | Optional port value. |

## 11. DID Document Metadata and DID Resolution Metadata

In DID Core, some information belongs in DID document metadata or DID resolution metadata rather than in the DID Document body itself.

Accordingly, for `did:proof`:

- `created` SHOULD normally be expressed as DID document metadata;
- `updated` SHOULD normally be expressed as DID document metadata;
- `deactivated` MUST be expressed in DID document metadata when relevant;
- and resolver status, processing status, or representation-level diagnostics SHOULD be expressed in DID resolution metadata.

This specification therefore does not require `created`, `updated`, or a top-level `proof` object as universal in-document properties, even though deployments MAY include timestamps or proof material where appropriate.

## 12. Publication State Model

`did:proof` introduces a method-specific publication state model.

Recognized states are:

- `reserved`
- `published`
- `superseded`
- `deactivated`

State semantics:

1. **reserved**
   The identifier exists and has been reserved, but a canonical final artifact may not yet be bound.

2. **published**
   The DID is bound to a canonical released artifact and has sufficient metadata for independent verification.

3. **superseded**
   A newer version has been published, but the current version remains historically valid and auditable.

4. **deactivated**
   The DID has been deactivated according to the method rules. Deactivation does not imply historical erasure.

## 13. Method Operations

`did:proof` supports the standard DID lifecycle concepts of creation, update, and deactivation, but specializes them for publication artifacts.

For this method, the standard DID Method operations are:

- Create
- Read
- Update
- Deactivate

In `did:proof`, the Read operation is realized through DID resolution. In addition to these standard operations, the method also defines method-specific operations such as `Append Version` and `Recovery`.

### 13.1 Create

Creation establishes a new DID record.

For artifact-centric use cases, creation MAY produce either:

- a `reserved` DID record, or
- a directly `published` DID record if the canonical artifact binding already exists.

At creation time:

- the DID MUST be unique,
- the stable record-commitment material used for DID generation MUST be established,
- the DID Document MUST contain the DID subject in `id`,
- and any required signatures or controller authorizations MUST validate.

### 13.2 Read (Resolve)

For the `did:proof` method, the DID Method Read operation is realized through DID resolution.

Resolution returns a DID Document and DID document metadata.

Resolvers for `did:proof` SHOULD be capable of returning enough information for a relying party to:

- determine the current publication state,
- determine whether the DID refers to a published artifact,
- identify the current or requested version,
- and retrieve verification inputs such as canonical artifact hash and storage locator.

### 13.3 Update

Update modifies a DID record while preserving DID identity.

For `did:proof`, updates MUST follow stricter rules than generic DID updates:

- If `publicationState` is `published`, `canonicalArtifactHash` and `canonicalArtifactHashAlgorithm` SHOULD be treated as immutable for that version.
- Implementations MUST NOT silently overwrite a published version's canonical artifact binding.
- Operational fields such as service endpoints, governance references, or recovery keys MAY be updated subject to method governance rules.

### 13.4 Append Version

`Append Version` is a method-specific operation of `did:proof`.

It is used when a new publication release must be added without invalidating the earlier release.

When a new version is appended:

- the earlier version MUST remain historically auditable,
- the lineage relation SHOULD be represented through `versionId`, `previousVersion`, and `latestVersion`,
- and the earlier version MAY move into a `superseded` state while remaining resolvable.

This operation is a primary reason `did:proof` is introduced as a distinct method.

### 13.5 Recovery

Recovery replaces or restores control according to method governance or recovery policy.

Recovery is especially relevant when:

- controller keys are lost,
- operational authority changes,
- or publication governance requires a controlled handoff.

Recovery MAY replace or supplement controller keys, authentication keys, or other authorized verification relationships without changing the DID itself, provided that the underlying record-commitment material remains unchanged.

Recovery MUST NOT rewrite historical artifact-binding facts that were already published for prior versions.

### 13.6 Deactivate

Deactivation marks the DID as no longer active.

For `did:proof`, deactivation:

- MUST NOT require historical erasure,
- SHOULD preserve verifiability of past publication facts where legally and technically possible,
- and SHOULD be reflected in DID document metadata using `deactivated: true`.

## 14. DID Resolution

### 14.1 Resolution Output

Resolvers for `did:proof` MUST return outputs consistent with DID Core.

A conforming resolution result SHOULD include:

- `didDocument`
- `didDocumentMetadata`
- `didResolutionMetadata`

### 14.2 DID Document Metadata

For `did:proof`, DID document metadata MAY include:

| Property | Type | Description |
| --- | --- | --- |
| `created` | string | DID creation time. |
| `updated` | string | Last update time. |
| `deactivated` | boolean | Whether the DID is deactivated. |
| `publicationState` | string | Current publication state. |
| `versionId` | string | Resolved version identifier. |
| `previousVersion` | string | Optional previous version reference. |
| `latestVersion` | string | Optional latest known version reference. |
| `canonicalArtifactHash` | string | Resolved artifact hash. |
| `canonicalArtifactHashAlgorithm` | string | Hash algorithm. |
| `canonicalArtifactLocator` | string | Artifact retrieval locator. |
| `storageProvider` | string | Storage provider. |
| `storageEndEpoch` | integer | Storage retention end epoch. |

### 14.3 Resolution Semantics

If the DID identifies a publication artifact and `publicationState` is `published` or `superseded`, the resolver SHOULD return enough information for an external verifier to:

1. retrieve the artifact,
2. compute the artifact digest,
3. compare it against the canonical artifact digest,
4. and determine whether the retrieved artifact matches the authoritative published record.

## 15. DID Document Example

The following example illustrates an artifact-centric `did:proof` DID Document.

```json
{
  "@context": [
    "https://www.w3.org/ns/did/v1",
    "https://w3id.org/proof/v1"
  ],
  "id": "did:proof:efnVUgqQFfYeu97ABf6sGm3WFtVXHZB2",
  "verificationMethod": [
    {
      "id": "did:proof:efnVUgqQFfYeu97ABf6sGm3WFtVXHZB2#key-1",
      "type": "Ed25519VerificationKey2020",
      "controller": "did:proof:efnVUgqQFfYeu97ABf6sGm3WFtVXHZB2",
      "publicKeyMultibase": "z6Mkexample"
    }
  ],
  "authentication": [
    "did:proof:efnVUgqQFfYeu97ABf6sGm3WFtVXHZB2#key-1"
  ],
  "assertionMethod": [
    "did:proof:efnVUgqQFfYeu97ABf6sGm3WFtVXHZB2#key-1"
  ],
  "service": [
    {
      "id": "did:proof:efnVUgqQFfYeu97ABf6sGm3WFtVXHZB2#artifact",
      "type": "ArtifactRetrievalService",
      "serviceEndpoint": "https://aggregator.example.org/v1/blobs/example"
    }
  ],
  "proofMetadata": {
    "subjectType": "artifact",
    "publicationState": "published",
    "artifactType": "application/pdf",
    "canonicalArtifactHash": "9b7a1b8d9d4cc2f2d6d2d24cbe5cbf8a8fa2c6f4b69f7e7275e02e4cdb6f1b11",
    "canonicalArtifactHashAlgorithm": "sha-256",
    "canonicalArtifactLocator": "https://aggregator.example.org/v1/blobs/example",
    "storageProvider": "walrus",
    "storageObjectId": "0xexample",
    "storageEndEpoch": 123456,
    "versionId": "v1",
    "publishedAt": "2026-04-29T10:00:00Z",
    "governanceAuthority": "https://paperproof.example/governance"
  },
  "attributes": [
    {
      "key": "title",
      "format": "text",
      "value": "PaperProof Whitepaper"
    }
  ]
}
```

## 16. DID Method Compliance Notes

This specification is intentionally aligned with DID Core and keeps the `did:proof` method focused on method-level semantics.

In particular:

- DID Core `verificationMethod` is used instead of legacy key-description conventions,
- transport-specific HTTP request and response payloads are not standardized because DID Core does not require a DID method to define a single transport API,
- repeated object schema descriptions are minimized where DID Core already defines the base semantics,
- and fields are classified as required, optional, metadata-level, or deployment-specific according to DID Core processing expectations.

This structure is intentional and does not remove the minimum DID Core properties required for a conforming DID Document.

## 17. Security Considerations

### 17.1 Controller Compromise

If a controller key is compromised, an attacker may attempt unauthorized updates or service redirection. Implementations SHOULD support recovery, SHOULD separate day-to-day authentication from longer-term recovery authority where appropriate, and SHOULD allow compromised controller keys to be replaced without changing the DID as long as the stable record-commitment material remains the same.

### 17.2 Artifact Substitution

The central security objective of `did:proof` is to prevent ambiguous artifact substitution. Published versions SHOULD therefore expose canonical artifact digests and retrieval locators sufficient for independent verification.

### 17.3 Resolver Trust

Resolvers SHOULD NOT be treated as the sole source of truth. Relying parties SHOULD verify artifact digests and, where possible, cross-check underlying ledger and storage facts.

### 17.4 Version Integrity

Version updates MUST preserve lineage integrity. A resolver or operator MUST NOT represent a newly published version as if it were the original release without preserving the prior version reference.

## 18. Privacy Considerations

### 18.1 Data Minimization

Artifact-related metadata SHOULD be minimized to what is needed for interoperability and verification. Sensitive personal information SHOULD NOT be embedded into a DID Document unless strictly necessary.

### 18.2 Public Metadata Awareness

Because DID Documents are often publicly resolvable, method-specific properties such as `attributes`, `service`, and `governanceAuthority` SHOULD be populated with care.

### 18.3 Encrypted or Protected Attributes

Where application-specific metadata is sensitive, implementations MAY use protected references or encrypted payload strategies and indicate their use through the `attributes.encrypt` field or service-mediated access control patterns.

## 19. IANA and Registry Considerations

If `did:proof` is submitted to the W3C DID Method Registry, the registration SHOULD emphasize that the method is intended for publication-artifact identity, final-artifact binding, governed publication state, and append-only version lineage.

## 20. Conclusion

`did:proof` is a DID method for verifiable publication artifacts, not merely a general blockchain identity label. Its distinctiveness lies in method-level support for:

- canonical final-artifact binding,
- publication-state semantics,
- append-only version lineage,
- decentralized retrieval and verification inputs,
- and governed publication control.

These properties make the method particularly suitable for the PaperProof ecosystem and for similar systems in which a released digital artifact must remain independently identifiable, retrievable, and verifiable over time.
