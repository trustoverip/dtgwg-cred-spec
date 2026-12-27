## DTG Credential Taxonomy

*This section is informative.*

This section shows the formal type hierarchy of the DTG Core Credential types. Every concrete type is a direct subtype of `DTGCredential`; there is no other abstract parent. The endorsement and witness credentials of Working Draft 02 are [predicate profiles](#predicate-profiles) of the [[ref: VSC]], not types. The [[ref: VRC]], [[ref: VMC]], and [[ref: VDC]] are [[ref: DTG edge credentials]] — see [Edge Credentials](#edge-credentials) for what that class requires — and that grouping is not reflected in the type hierarchy.

```text
VerifiableCredential
└── DTGCredential
    ├── RelationshipCredential (VRC)
    ├── MembershipCredential (VMC)
    ├── DelegationCredential (VDC)
    ├── InvitationCredential (VIC)
    ├── PersonaCredential (VPC)
    ├── StatementCredential (VSC)
    │     ├── profile dtg:endorses (VEC)
    │     └── profile dtg:witnessed (VWC)
    └── AuthorityCredential (VAC)
```

> **Note:** The [[ref: r-card]] (relationship card) that appeared in earlier drafts of this specification is a [[ref: verifiable data structure]] (VDS), not a `DTGCredential` subtype. It will be defined in the planned **DTG Verifiable Data Structures** specification (see [Related Specifications](#related-specifications)).

## W3C Verifiable Credentials Version Support

This section is normative.

### Primary Standard: v2.0

This specification is written using **W3C Verifiable Credentials Data Model v2.0** syntax.

- Verifiers MUST accept and verify v2.0 credentials
- Issuers SHOULD issue v2.0 credentials

### Legacy System Compatibility: v1.1

Many existing [[ref: identity verification providers]] (IDVPs), [trust registries](https://glossary.trustoverip.org/#term:trust-registry), and community infrastructures may only support W3C VC Data Model v1.1. To support broad interoperability and to avoid costly system migrations:

- Verifiers SHOULD accept and verify v1.1 credentials
- Issuers MAY issue v1.1 credentials

> **Design Note:** This dual-version support enables:
>
> - Legacy IDVPs to issue [[ref: IDVCs]] (identity verification credentials) without system upgrades
> - Existing [[ref: VTCs]] to serve as [[ref: DTG nodes]] using their current infrastructure
> - Gradual ecosystem migration from v1.1 to v2.0 without breaking trust relationships

### Property Mapping

The only differences between v1.1 and v2.0 DTG credentials are the property mappings below, plus the additional Data Integrity context a v1.1 credential lists (see the Implementation Note below):

| Property | v1.1 | v2.0 |
| ---------- | ------ | ------ |
| **Context** | `https://www.w3.org/2018/credentials/v1` | `https://www.w3.org/ns/credentials/v2` |
| **Issuance** | `issuanceDate` | `validFrom` |
| **Expiration** | `expirationDate` | `validUntil` |

All DTG-specific schemas (types, issuer requirements, credentialSubject structure) are identical.

> **Implementation Note:** A DTG credential's `proof` is a `DataIntegrityProof` under either version (see [Base Structure](#base-structure)); a v1.1 credential additionally lists the Data Integrity context `https://w3id.org/security/data-integrity/v2` (see the v1.1 example in [Dual-Version Examples](#dual-version-examples)). Verifiers supporting both v1.1 and v2.0 credentials MUST be able to verify that proof under each version for every cryptosuite they accept. Issuers SHOULD use well-supported cryptosuites and include all necessary contexts.

### Dual-Version Examples

For improved readability, the examples throughout this specification reuse a single member identifier across a community's credentials. Every example declares its issuer's [[ref: correlation scope]] in `issuerScope`, and the value follows from who is issuing: a community open to outsiders, a witness service or another party that must be findable by anyone declares `public`; the reused member identifier declares `directed`, since it is used with the community and with other members; and the peers of a [[ref: VRC]] declare `pairwise`. A credential declares only its own issuer's scope, so the member's `directed` appears on the credentials the member issues, never on the community's grant to them — see [Correlation Scope](#correlation-scope).

**v2.0 (Primary):**

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://registry.trustoverip.org/dtg/context/v1"
  ],
  "type": ["VerifiableCredential", "DTGCredential", "MembershipCredential"],
  "issuer": "did:webvh:QmSbCcXWDDJmqE8m1nZ...:chess-club.example",
  "issuerScope": "public",
  "validFrom": "2026-01-06T10:00:00Z",
  "validUntil": "2027-01-06T10:00:00Z",
  "credentialSubject": {
    "id": "did:key:z6MkpTHR8VNs..."
  },
  "proof": {
    "type": "DataIntegrityProof",
    "cryptosuite": "eddsa-jcs-2022",
    "created": "2026-01-06T10:00:00Z",
    "proofPurpose": "assertionMethod",
    "verificationMethod": "did:webvh:QmSbCcXWDDJmqE8m1nZ...:chess-club.example#key-1",
    "proofValue": "z3FXQjecWJKT..."
  }
}
```

**v1.1 (Legacy Compatibility):**

```json
{
  "@context": [
    "https://www.w3.org/2018/credentials/v1",
    "https://registry.trustoverip.org/dtg/context/v1",
    "https://w3id.org/security/data-integrity/v2"
  ],
  "type": ["VerifiableCredential", "DTGCredential", "MembershipCredential"],
  "issuer": "did:webvh:QmSbCcXWDDJmqE8m1nZ...:chess-club.example",
  "issuerScope": "public",
  "issuanceDate": "2026-01-06T10:00:00Z",
  "expirationDate": "2027-01-06T10:00:00Z",
  "credentialSubject": {
    "id": "did:key:z6MkpTHR8VNs..."
  },
  "proof": {
    "type": "DataIntegrityProof",
    "cryptosuite": "eddsa-jcs-2022",
    "created": "2026-01-06T10:00:00Z",
    "proofPurpose": "assertionMethod",
    "verificationMethod": "did:webvh:QmSbCcXWDDJmqE8m1nZ...:chess-club.example#key-1",
    "proofValue": "z3FXQjecWJKT..."
  }
}
```

> **Note:** All examples in this specification use v2.0 syntax unless explicitly labeled otherwise. When implementing v1.1 support, use the property mappings above.

## Correlation Scope

This section is normative, except where a subsection is marked informative.

A **[[ref: correlation scope]]** is how widely the issuer of a DTG credential intends the [[ref: DTG verifiable identifier]] it controls to be correlated. Whereas in a conventional [[ref: VC]] the issuer is a third party attesting to claims *about* a subject, a DTG credential's `issuerScope` is not a claim about the subject: the issuer declares the scope of its **own** identifier, a first-party declaration. For every DTG credential, the scope of the **issuer's** identifier is declared by the issuer in the REQUIRED `issuerScope` property (see [Declaring a scope](#declaring-a-scope) and [Base Structure](#base-structure)). The requirements of this section apply to that declaration.

> **Note:** Because a scope is a declared property of the identifier, it is the identifier's **controller** who declares it, by issuing under that identifier. The controller is ordinarily the issuer itself, but need not be: a guardian may control a ward's identifier, for instance. Nor is the controller necessarily the holder of a credential the identifier appears in — in a community's membership grant, the community declares its own scope while the member holds the credential. In the remainder of this section, *the identifier* is the identifier whose scope is being declared, and *the controller* is the party that controls it.

A declared correlation scope is independent of the role the controller plays — a role such as member or persona, established by the credentials the identifier appears in (see [Roles are conferred by credentials](#roles-are-conferred-by-credentials)). What constrains a scope is instead what is required of the identifier: a [[ref: VTC]]'s identifier must be resolvable by every party that verifies its members' credentials, so it is `directed` at minimum and never `pairwise` (see [VMC](#vmc-verifiable-membership-credential)); a [[ref: VWC]] witness's identifier must be recognizable to the community weighing the statement, so it is `directed` at minimum. A constraint never sets the scope; it only rules some declarations out.

The three values bound correlation differently:

| Scope Value | Scope | Controller's Intent |
|---|---|---|
| `pairwise` | exactly one counterparty | correlation confined to this one relationship |
| `directed` | a set of counterparties the controller chooses | deliberate correlation across that set and no further |
| `public` | unbounded | correlation unbounded; ordinarily published so that it can be found |

A *counterparty* is a party to the relationship the identifier is used in, and only counterparties count toward the scope. A [[ref: VWC]] witness, an [[ref: IDVP]] performing identity proofing for a membership, or the resolution infrastructure the identifier relies on is not a counterparty, so disclosing the identifier to one of them does not change the declared scope. But it does mean the controller no longer controls who else sees the identifier; see [Privacy Considerations](#privacy-considerations).

The three scope values are **ordered** from narrowest to widest. Where a minimum scope applies, a declaration narrower than that minimum does not satisfy the requirement, and a verifier MUST NOT treat it as if it did. Everywhere else, a controller MAY declare any of the three. A verifier MUST NOT infer the scope from the identifier's value, its DID method, or where it was encountered; the scope comes from the declaration alone.

> **Example:** a [[ref: VWC]] witness's identifier is `directed` at minimum — the witness must be recognizable to the community weighing its statement. A witness that declares `pairwise` has declared narrower than the minimum, so under the rule above a verifier does not accept it.

Each scope value answers one question — *how widely may this identifier be correlated?* — by the controller's own choice: `pairwise` confines correlation to one counterparty, `directed` to a set the controller chooses, `public` to no limit. A scope value bounded by a community is deliberately absent. It would add no value — an identifier a member uses only with their community is already `pairwise`, and one the member uses with other members too is `directed`. It would also take its scope from a credential rather than from the controller, and it would give a verifier two middle values it has no way to tell apart: both would bound correlation to a set wider than one counterparty and narrower than everyone. What such a value seemed to capture is a property of the community, not of the identifier; see [A scope the controller cannot declare alone](#a-scope-the-controller-cannot-declare-alone).

> **Example:** Alice joins the Chess Club; her [[ref: VMC]] names the club as her community. Alice *declares* her identifier's scope herself — `pairwise` (only the club), `directed` (club plus other members), or `public`. A "community" value would mean the scope is automatically "the Chess Club," because that's what the [[ref: VMC]] says — the scope would be *taken from the credential* rather than *chosen by Alice*.

### Roles are conferred by credentials

An identifier is not "a membership identifier"; it is an identifier that appears in a [[ref: VMC]]. It is not "a persona identifier"; it is one that appears in a [[ref: VPC]]. Membership is still established by the VMC pair, and a [[ref: persona]] is still asserted by a VPC; a scope declaration is orthogonal to, and as such independent of, both.

The R-DID (relationship), M-DID (membership), C-DID (community) and P-DID (persona) identifier types used in drafts before Working Draft 02 are retired. Each named a role and a correlation width in one token, and the role and the width can disagree — an identifier that is a [[ref: VMC]]'s subject and a [[ref: VRC]]'s issuer would fit two of the four names at once.

### Choosing a scope

*This subsection is informative.*

Because a scope is the controller's choice, it is a choice a person can be asked to make — at the moment of joining a community, and again for each relationship. Three values are few enough to put in front of a human being:

1. **`pairwise` — a single-counterparty pseudonym.** Known to this counterparty in a given relationship and to no one else, and not necessarily short-lived: a `pairwise` identifier toward a [[ref: VTC]] lasts as long as the membership. Where the counterparty is a VTC, that means known to the [[ref: VTA]] and not to fellow members.
2. **`directed` — a private persona.** Known to this counterparty and to whoever else the controller chooses, which may include other members of the same community, or parties in other communities. This is the identifier under which a [[ref: persona]] is ordinarily asserted.
3. **`public` — a public persona.** Known to anyone.

The three values also determine when proving *intentional* correlation costs anything. Where a controller deliberately uses one `directed` or `public` identifier across several credentials, the correlation is evident on the face of them and needs no proof. A zero-knowledge proof of common control is needed only in the opposite case. That is where the controller has used `pairwise` identifiers, which are distinct by definition, or distinct `directed` or `public` identifiers, and wishes to demonstrate that a single party controls them all.

### A scope the controller cannot declare alone

A declared scope binds its controller's own disclosure. As such it constrains how widely the controller itself discloses the identifier. It does not bind what a counterparty does with the identifier once disclosed, and for one counterparty — a community — that gap is wide enough to require governance.

For example, a member may declare the identifier they use with a [[ref: VTC]] `pairwise`, but that declaration stays truthful only if the VTC keeps it so. A VTC that publishes a member directory, or that presents a member-issued [[ref: VMC]] to a third party as permitted by [Privacy Considerations](#privacy-considerations), has widened the identifier's exposure without the member having chosen it.

A VTC that issues VMCs MUST therefore publish, in its governance framework or its trust registry, its **disclosure practice**: whether member identifiers are disclosed beyond the [[ref: VTA]], to whom, and whether that depends on the scope a member declared. The VTC MUST ensure that its disclosure practice is made available to a prospective member before that member chooses a scope for joining — ordinarily through its VTA — so that the choice is made knowing what the community will do with it. Each published version of a disclosure practice SHOULD be dated and SHOULD remain available after it is superseded, so that a member can later show which practice applied when they joined.

A published practice binds the VTC that published it. A VTC MUST NOT disclose a member's identifier beyond the practice it had published when that member joined. A changed practice applies only to members who join, or who re-acknowledge their membership, after the change, and the VTC MUST ensure that a member is told of the change before that member re-acknowledges.

A community can require re-acknowledgement — a short `validUntil` on its grant forces it (see [Membership Edge Completion](#membership-edge-completion)) — so a changed practice can in time reach every member who stays. A member who does not accept the change can decline to re-acknowledge, which ends the membership; this specification gives the member no narrower response. In particular, where a practice depends on declared scope, a member cannot change how it treats them by declaring a different scope for the same identifier, since all credentials issued under one identifier declare the same scope (see [Declaring a scope](#declaring-a-scope)); a different scope means rejoining under a new identifier.

A VTC MAY publish that it **respects declared scope**. Such a VTC MUST NOT disclose a member identifier declared `pairwise` or `directed` beyond the VTA — in a member directory, by presenting the member-issued VMC to a third party, or otherwise — and MAY disclose one declared `public`. A prospective member of such a community can rely on their own declaration rather than having to read and weigh a practice, and can tell such a community apart from others before joining.

None of this is something a verifier can check from the credentials. A verifier MUST NOT infer from a member's `pairwise` declaration that the community treats the identifier as such.

The same holds for any [[ref: DTG edge]] whose halves are held by different parties: a declaration constrains its own controller, and the disclosure an identifier actually experiences is the widest of the places either party puts it.

**Consequence for relationships inside a community.** Where a member uses one `pairwise` identifier with the VTC and a second `pairwise` identifier with another member, the two differ by construction, and a [Community-Anchored Zero-Knowledge Proof](#community-anchored-zero-knowledge-proof) must then establish common control across them rather than reading a single identifier out of both credentials. Members who expect to prove community-anchored relationships will in practice declare `directed` for intra-community use — the VTA together with the members they connect to — which is an accurate description of what that identifier is for.

### Declaring a scope

A declaration of a scope is only meaningful if a verifier can read it. It can be placed in one of two places — the credential or the DID document — but only the credential is viable:

1. **The credential:** The issuer declares the scope of its own identifier in the credential it issues. In a bidirectional [[ref: DTG edge]], each party issues one half and declares its own scope in it; in a [[ref: VMC]] pair, the community declares its own scope in the grant and the member declares theirs in the acknowledgement, so both halves are first-party declarations.
2. **The DID document:** The issuer cannot declare the scope in the DID document for `pairwise` and `directed` identifiers: [DID Method Considerations](#did-method-considerations) recommends `did:key` and `did:peer`, and a `did:key` document and a `did:peer` numalgo-0 document are derived from the identifier value, so there is nothing to write the scope into. A party cannot encode the scope in the identifier value itself because it would place the declaration where a verifier is forbidden to read it (see the rule above against inferring a scope from an identifier's value); and resolving the document to learn the scope has the observability cost that [Privacy Considerations](#privacy-considerations) records for the resolution layer.

A scope is therefore declared in the credential, as the top-level `issuerScope` property that [Base Structure](#base-structure) defines: exactly one of `pairwise`, `directed` or `public`, declaring the scope of the identifier named in `issuer`.

Two consequences follow:

- A declaration is a property of the identifier, not of a credential. All credentials issued under one identifier MUST declare the same scope; a contradiction between two of them falsifies the declaration, on the same footing as reuse of a `pairwise` identifier.
- A first-party declaration covers only an issuer's own identifier. A credential MUST NOT restate the scope of any other identifier it names, including its subject's; a verifier that needs the counterparty's scope reads it from a credential the counterparty issued, or does without. In a bidirectional [[ref: DTG edge]] the reciprocal credential supplies the other half, but until that half exists — a membership grant not yet acknowledged — the subject's scope is undeclared, and for [[ref: VICs]], [[ref: VPCs]], [[ref: VSCs]] and [[ref: VACs]] no credential declares the subject's scope at all.

Every DTG credential type upholds this first-party rule: in each, the issuer and the subject are ordinarily different parties, and the scope a credential declares is always the issuer's own.

| Credential type | Issuer — declares the scope of its **own** identifier | Subject — ordinarily a different party |
|---|---|---|
| [[ref: VRC]] | one peer | the other peer |
| [[ref: VMC]] | the community (grant) or the member (acknowledgement) | the other party |
| [[ref: VDC]] | the delegator (grant) or the delegate (acceptance) | the other party |
| [[ref: VIC]] | the community or member inviting | the prospective member |
| [[ref: VPC]] | the party asserting the persona | the counterparty |
| [[ref: VSC]] (incl. the [[ref: VEC]] and [[ref: VWC]] profiles) | the party making the statement | the party the statement is about |
| [[ref: VAC]] | the governing party, or a holder attenuating authority they hold | the party authorized to act |

VRC, VMC and VDC are [[ref: DTG edge]] credentials — each half is issued by one party and names the other as subject, so the two halves swap roles. No type has one party declare the scope of another's identifier; where the subject's scope is declared at all, the subject declares it in a credential it issues itself.

## Base Structure

This section is normative.

All DTG credentials share this W3C VC structure (v2.0 shown; see [Legacy System Compatibility](#legacy-system-compatibility-v11) for v1.1 compatibility):

**Schema:**

- `@context` (array, REQUIRED): MUST list `"https://www.w3.org/ns/credentials/v2"` first and a DTG context version that [Context Versions](#context-versions) admits — `"https://registry.trustoverip.org/dtg/context/v1"` or a later version — second, followed by any contexts a proof type, a predicate profile or a community vocabulary requires. The DTG context IRI is compared as an exact string, in exactly those bytes: scheme `https`, host `registry.trustoverip.org` with no `www.`, no trailing slash. See [Context Versions](#context-versions) below
- `type` (array, REQUIRED): MUST include `"VerifiableCredential"`, `"DTGCredential"`, and exactly one concrete subtype
- `issuer` (string, REQUIRED): DID of the issuing entity. Its [[ref: correlation scope]] is declared in `issuerScope` rather than encoded in the identifier — see [Correlation Scope](#correlation-scope)
- `issuerScope` (string, REQUIRED): the [[ref: correlation scope]] its controller declares for the identifier in `issuer`, exactly one of `pairwise`, `directed` or `public`, compared case-sensitively. A credential declares only its own issuer's scope, never that of its subject or counterparty ([Declaring a scope](#declaring-a-scope)). A verifier MUST reject a credential whose `issuerScope` is absent or is not one of the three values. The context defines `issuerScope` as a plain string; the constraint on its value is this specification's, and the schema of every concrete type carries it
- `validFrom` (string, REQUIRED): ISO 8601 datetime (`issuanceDate` in v1.1)
- `validUntil` (string, OPTIONAL): ISO 8601 datetime (`expirationDate` in v1.1)
- `credentialSubject` (object, REQUIRED):
  - `id` (string, REQUIRED): DID of the subject
  - Additional type-specific properties
- `salt` (string, REQUIRED under context `v3` and later; MUST NOT be present under `v1` or `v2`, which do not define it — see [Context Versions](#context-versions)): a blinding value inside what the proof and every digest of this credential cover, so that a digest referencing the credential cannot be tested against guessed content (see [Digest Encoding](#digest-encoding)). An issuer MUST generate it as exactly 32 bytes from a cryptographically secure random number generator, fresh for each credential, never reused and never derived from any other member of the credential, and MUST encode it as Multibase base-58-btc (prefix `z`). Re-proofing a credential with identical claims keeps its salt; re-issuing it draws a new one, and with it a new digest. A verifier MUST reject a credential that lists a context version defining `salt` and either carries none or carries one that does not decode to 32 bytes. Where a selective-disclosure suite is used, `salt` MUST be a mandatory-disclosure member: a derived credential without it cannot be matched to any digest that references it. Disclosing the salt is necessary for that match rather than sufficient: a digest covers the whole credential apart from `proof`, so a derived credential that withholds any other member cannot be matched either
- `taskContext` (string, OPTIONAL unless a credential type or profile requires it): the `id` of the document that initiated the innermost [trust task](https://glossary.trustoverip.org/#term:trust-tasks) exchange attesting what this credential states. See [Trust Task Context Binding](#trust-task-context-binding).
- `taskDigestMultibase` (string, REQUIRED wherever `taskContext` is REQUIRED, OPTIONAL otherwise): the task digest of the document `taskContext` names. `taskContext` locates the exchange; `taskDigestMultibase` binds the credential to it. See [The `taskDigestMultibase` Property](#the-taskdigestmultibase-property).
- `proof` (object, REQUIRED): a [W3C Data Integrity](https://www.w3.org/TR/vc-data-integrity/) proof. `proof.type` MUST be `DataIntegrityProof`, with the cryptographic suite named in `proof.cryptosuite`, so that changing suite changes a value rather than the schema. The RECOMMENDED suite is [`eddsa-jcs-2022`](https://www.w3.org/TR/vc-di-eddsa/): its JSON Canonicalization Scheme ([RFC 8785](https://datatracker.ietf.org/doc/html/rfc8785)) transformation needs no `@context` resolution at verification time, so a credential stays verifiable offline — including one formed in person and synchronized later — and it is the canonicalization this specification already uses for digests ([Digest Encoding](#digest-encoding)). A governing [[ref: VTC]] or [[ref: VTN]] MAY require another registered suite. Selective-disclosure and zero-knowledge presentation mechanisms are not carried by this property; see [Zero-Knowledge and Selective Disclosure](#zero-knowledge-and-selective-disclosure)

**Example:**

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://registry.trustoverip.org/dtg/context/v1"
  ],
  "type": ["VerifiableCredential", "DTGCredential", "MembershipCredential"],
  "issuer": "did:example:vtcCommunityDid",
  "issuerScope": "public",
  "validFrom": "2026-01-06T10:00:00Z",
  "validUntil": "2027-01-06T10:00:00Z",
  "credentialSubject": {
    "id": "did:example:memberMdid"
  },
  "proof": {
    "type": "DataIntegrityProof",
    "cryptosuite": "eddsa-jcs-2022",
    "created": "2026-01-06T10:00:00Z",
    "proofPurpose": "assertionMethod",
    "verificationMethod": "did:example:vtcCommunityDid#key-1",
    "proofValue": "z3FXQjecWJKT..."
  }
}
```

### Context Versions

The credential context is published by the [DTG VSC Predicate Registry](#related-specifications) as one frozen document per version. `https://registry.trustoverip.org/dtg/context/v1` is the version this Working Draft requires, except that a [[ref: VAC]] stating `purposes` (see [Purposes of Use](#purposes-of-use)) requires the context version that defines it, `https://registry.trustoverip.org/dtg/context/v2`; a credential that carries no member `v2` added MAY continue to list `v1`. Both statements hold only until `v3` is recorded below; from then on every credential lists `v3` or a later version. Once published, a context version is never edited, not even editorially, and every version ever published stays served at its IRI; a change to what credentials carry — a term added, renamed or retyped, including an additional member of a predicate profile such as `witnessContext` — is a new version, listed in a new revision of this section. Every term the context defines is `@protected`, and every type and property IRI it defines is minted under the unversioned `https://registry.trustoverip.org/dtg/credentials#`, so a term keeps its IRI across context versions.

Each published version is byte-frozen. Their SHA-256 digests, as a Multihash encoded in Multibase base-58-btc as [Digest Encoding](#digest-encoding) specifies, are:

| Version | Digest | Hexadecimal |
|---|---|---|
| `v1` | `zQmSWyCagdx8oPfXn3piSUx6yqVy5MZ7ZG7nW1TC64QvKZh` | `3e1376acf401016a0162c1cdb31e44a85a7dd56749caed94a1dc0a0be6cbb448` |
| `v2` | `zQmcoSakfDBfPW2DiLWH3eAAm6uJWDuLyifKQ9tCs8NuiH7` | `d6e096472559b01d199af52260d76863bd2be7580bc2398bcd18fc3a2b9f533a` |

`v2` is `v1` with one term added, `purposes`, carrying its own protected context in which `scope` and `purposes` are defined, so that neither redefines the protected `scope` of `authority`. `v3` is `v2` with one term added, the top-level `salt` that [Base Structure](#base-structure) defines. Once `v3`'s digest is recorded above, every DTG credential MUST list `v3` or a later version, and so carries a salt; `v1` and `v2` remain served and are not reissued. Verifiers SHOULD use a local copy of each context matching its digest and SHOULD NOT dereference the IRI at verification time; the RECOMMENDED proof suite needs no context resolution to verify a credential, and a copy checked once against the digest is a copy that cannot change underneath a verifier.

A credential that lists `v1` or `v2` carries no salt, so every digest that references it stays enumerable, and what is exposed is the content of the referenced credential to anyone who sees a credential referencing it — a cost that falls on the party who issues the reference as well as on the issuer who omitted the salt. Once `v3`'s digest is recorded above, a party asked to issue a credential that references an unsalted one — to acknowledge a grant, accept a delegation, witness an edge, or extend a chain — SHOULD decline, and a verifier SHOULD NOT accept a credential with a `validFrom` after that revision that lists `v1` or `v2`.

> **Editor's note — `v3` is not yet published.** Its digest is recorded here when the registry publishes it. Until then no published context defines `salt`, so issuers MUST NOT emit it, the requirement to list `v3` has no effect, and the examples in this specification list `v1` or `v2` without a salt — except the salted pair in [Digest Encoding](#digest-encoding), which shows the form `v3` makes REQUIRED. The examples are updated when the digest is recorded.

> **Editor's note:** A [[ref: VDC]]'s `delegation.redelegable` (see [VDC](#vdc-verifiable-delegation-credential)) is not defined by `v1`, `v2` or `v3`. It is to be added, as a protected term of `delegation` alongside `maxDepth`, in the first context version the registry publishes after `v3`. Until that version's digest is recorded in the table above, issuers MUST NOT emit `redelegable`, and the rules that refer to it apply to no credential.

The order of `@context` matters. Every term the DTG context defines is protected, including generic names — `predicate` and `object` at the top level, and `scope`, `parent`, `event` and `method` inside the objects that define them — and JSON-LD rejects a document in which a later context redefines a protected term at the level where it is protected. A proof suite, predicate profile or community context listed after the DTG context therefore MUST NOT redefine a term the DTG context defines at the same level; a profile or community that needs a term of its own chooses a name the DTG context does not define, or scopes it under a property the DTG context does not define.

Credentials issued before the Implementers Draft of this specification are not conformant to it, whatever context IRI they list. Contexts published before `v1` under other IRIs are not recognized, and a verifier is not required to process a credential that lists one.

### DID Method Considerations

*This subsection is informative.*

This specification does not mandate a [decentralized identifier](https://glossary.trustoverip.org/#term:decentralized-identifier) method. What a method must supply depends on what the identifier is required to do — chiefly how long it must remain verifiable and how widely its controller intends it to be correlated (its [[ref: correlation scope]]) — and a deployment may use different methods for different purposes. What follows states those properties in terms of the identifier's job, so implementers can judge whether a candidate method is suitable for any identifier in a deployment, including ones this specification does not otherwise name.

**Durable identifiers.** A [[ref: VTC]]'s identifier — declared `directed` or `public` — issues [[ref: VMCs]] and is expected to outlive any particular key, operator, or hosting arrangement, and a member's identifier must stay verifiable across the lifetime of that membership. The determining property is how long the identifier must remain verifiable: a [[ref: VTA]] issuing [[ref: VWCs]] on behalf of a VTC, which the [`dtg:witnessed` profile](#the-dtgwitnessed-profile-vwc) permits in place of the member's own identifier, must be verifiable for as long as the attestations it issued are relied upon, and so belongs here too. A method used for these purposes should provide:

- **Verifiable key history**, so that a verifier can establish which key was authoritative when a credential was signed rather than only which key is authoritative now. This matters because a DTG credential may be presented long after issuance, and [Security Considerations](#security-considerations) requires verifiers to validate the verification method.
- **Key rotation without changing the identifier**, so that an edge of the graph survives key compromise. An identifier that cannot rotate makes every credential issued under it unrecoverable on compromise.
- **Pre-rotation or an equivalent commitment to successor keys**, limiting what an attacker holding a current key can do.
- **Independence from a single operator or hosting location**, so that loss of a domain does not sever the identifier from the graph built on it.
- **Discoverable service endpoints**, since the [[ref: VTA]] endpoints, `credentialStatus` mechanism, and [trust registry](https://glossary.trustoverip.org/#term:trust-registry) references relied on elsewhere in this specification are resolved through them.

Methods that publish a verifiable, append-only history of DID document versions — such as [did:webvh](https://identity.foundation/didwebvh/v1.0/), whose log entries commit to successor keys and may be countersigned by *DID log witnesses* — satisfy the first three properties. A DID log witness countersigns versions of a DID document and is a distinct role from the witness of a [[ref: VWC]], which attests to an edge; the two share only a name, and this subsection uses the qualified term wherever the DID log sense is meant.

Independence from a hosting location needs to be confirmed separately, because some methods make it a decision that can only be taken when the identifier is created. A `did:webvh` identifier resolves its log at a web origin and can be relocated only where the `portable` parameter was set in the first log entry; it defaults to off, and a later entry cannot enable it. Methods that separate the identifier from the location of its verification metadata — such as `did:scid`, under development at [ToIP](https://lf-toip.atlassian.net/wiki/spaces/HOME/pages/88572360/DID+SCID+Method+Specification), whose identifier is a self-certifying value that carries no location — do not present this choice at all. Implementers selecting a method for an identifier expected to outlive its current hosting arrangement should confirm both that the method supports relocation and that any capability which must be enabled at inception has been.

Methods that resolve to a document with no verifiable history, such as `did:web`, satisfy rotation and endpoint discovery but provide neither verifiable history nor any commitment to successor keys. Such a document is rotated by republishing it, which leaves a verifier unable to distinguish a legitimate rotation from a key substituted by an attacker, and unable to establish which key was authoritative at issuance.

**Narrow-scope identifiers (`pairwise` and `directed`).** A `pairwise` identifier is known to one counterparty; a `directed` identifier — a [[ref: persona]], for instance — is known to a set its controller chooses. Both exist to limit correlation, and both are expected to be created in quantity. A method used for these should provide:

- **Cheap creation with no registration step**, since a deployment may mint one identifier per relationship or per persona.
- **No shared resolution origin**, so that resolving one identifier does not reveal the existence of, or a common controller for, the others. See [Privacy Considerations](#privacy-considerations).
- **No dependency on infrastructure that observes identifier use**, since a party that resolves, or acts as a DID log witness for, many of a person's pairwise identifiers is positioned to correlate them regardless of the identifiers themselves.

Peer and key-based methods such as `did:peer` and `did:key` satisfy these properties. A method requiring each identifier to be published at a web origin is a poor fit for these roles even where it is the right choice for a `public` identifier, because the origin is common to every identifier published under it.

**Durability and scope are chosen independently.** The two groups above are not two ends of one dial, and an implementation that reads "narrow scope" as a synonym for "disposable" will get this wrong. An identifier a member uses only with their community is `pairwise`, and it must nevertheless remain verifiable for as long as the membership does — so it needs verifiable key history and rotation while still avoiding a shared resolution origin. Durability follows the lifetime of the credentials issued under an identifier; [[ref: correlation scope]] follows the controller's disclosure choice. A method has to be judged against both.

**Mixing methods.** Because the properties above pull in opposite directions — durability and recoverability against disposability and non-correlation — implementations should expect to use more than one method, rather than seeking a single method that serves every role. Nothing in this specification requires the `issuer` and `credentialSubject.id` of a credential to use the same method, and the examples throughout reflect this: durable issuers are shown with `did:webvh` and member and peer subjects with `did:key` or `did:peer`.
### Digest Encoding

Four credential types reference another credential by cryptographic digest rather than by identifier: the member-issued [[ref: VMC]]'s `digestMultibase` (the grant it acknowledges), a [[ref: VSC]]'s `object.digestMultibase` (the credential a statement is about — for a [[ref: VWC]], the edge credential it witnesses), the [[ref: VDC]]'s `delegation.parent` and `delegation.accepts` (the delegation it derives from, or the grant it accepts), and the [[ref: VAC]]'s `authority.parent` (the VAC it was attenuated from). A credential citing a trust task carries a sixth, `taskDigestMultibase`, which references a Trust Task document rather than a credential: the initiating document of the exchange its `taskContext` names (see [The `taskDigestMultibase` Property](#the-taskdigestmultibase-property)). All six members MUST be encoded identically, as specified here. The property name `digestMultibase` is the one [VC Data Model 2.0](https://www.w3.org/TR/vc-data-model-2.0/) defines for a value of this form; `parent` and `accepts` carry the same encoding under names that state their role.

These references are digests rather than identifiers for two different reasons, and it is worth keeping them apart. Three of them — the acknowledgement's `digestMultibase`, the acceptance's `accepts`, and a statement's `object.digestMultibase` — are statements *about the exact content* of the credential they name: the member consents to that grant, the delegate to that appointment, the statement's issuer attests to that credential (a witness, to the edge it observed), and a verifier re-derives nothing from the referenced credential but takes it as what was consented to or attested. An identifier would not do here, because the referenced credential could be re-issued with different claims under the same identifier and carry the consent or attestation with it. The two chain references — a VDC's and a VAC's `parent` — do not need the digest to keep a chain from widening: a verifier re-checks every link against the parent it is presented, so a substituted parent could never confer more than the chain's root did. They take the same form so that every cross-credential reference in this specification is produced and matched in one way, so that a reference never names anything a verifier could be induced to fetch, and so that no credential has to carry a top-level `id` merely in order to be referenced. But the digest is doing more than uniformity here, and withdrawal is where it becomes load-bearing: it is what binds a child to the exact parent it was derived from, so that a child cannot be re-parented onto a later issue of that parent. This is what makes the cascade of [Withdrawal](#withdrawal) hold without a register — an issuer that revoked a VAC and re-issued it under the same `id` would, under an identifier reference, silently revive every attenuation beneath it. The cost of the same property is that a re-issued parent does not carry its existing children with it; each must be re-derived, which for a chain of narrowing authority or representation is the intended behaviour.

A digest value MUST be produced as follows:

1. Take the referenced credential's JSON representation **excluding its top-level `proof` member**, and canonicalize it with the JSON Canonicalization Scheme ([JCS, RFC 8785](https://datatracker.ietf.org/doc/html/rfc8785)). Excluding the proof means a digest binds to the credential's claims rather than to one signature over them, so a re-proofed credential carrying identical claims still satisfies an existing reference.
2. Compute the SHA-256 hash of the resulting UTF-8 bytes.
3. Form a Multihash value by prefixing the digest with the `sha2-256` algorithm header (`0x12`) and the digest length in bytes (`0x20`), each encoded as a varint, per [CID v1.0 §2.5](https://www.w3.org/TR/cid-1.0/#multihash).
4. Encode the resulting 34 bytes with the base-58-btc alphabet and prefix the Multibase header `z`, per [CID v1.0 §2.4](https://www.w3.org/TR/cid-1.0/#multibase-0).

This is the encoding defined for the `digestMultibase` property in [VC Data Integrity §2.6](https://www.w3.org/TR/vc-data-integrity/#resource-integrity). For `taskDigestMultibase` the input to step 1 is the cited Trust Task document instead of a credential, and the four steps are then the task digest the Trust Tasks specification defines in [Binding a Citation to the Document It Names](https://trustoverip.github.io/dtgwg-trust-tasks-spec/#binding-a-citation-to-the-document-it-names). That specification recommends SHA-256 and admits any Multibase alphabet; an issuer of a DTG credential uses SHA-256 and base-58-btc, as for the other five members, so that `taskDigestMultibase` has the same single canonical form. A digest of the empty string, for example, is expressed as:

```
zQmdfTbBqBPQ7VNxZEYEj14VmRuZBkqFbiwReogJgS1zR1n
```

Issuers MUST use base-58-btc so that a single canonical form exists for any given digest. Verifiers MUST NOT rely on string comparison to determine whether two digest values refer to the same credential: a conforming verifier decodes the Multibase value, decodes the Multihash to recover the algorithm identifier and the raw digest, and compares those. This requirement applies wherever the specification calls for digest values to match — notably when an acceptance VDC's `accepts` is matched against a grant, when a derived VDC's `parent` is matched against the credential it derives from (see [Delegation Chains](#delegation-chains)), when an attenuated VAC's `parent` is matched against the VAC it was attenuated from (see [Attenuation](#attenuation)), and when `taskDigestMultibase` is matched against the document `taskContext` names (see [Outcome Interpretability](#outcome-interpretability)).

Where a governing [[ref: VTC]] or [[ref: VTN]] requires a stronger hash, it MAY permit additional Multihash algorithm identifiers registered in [CID v1.0 §2.5](https://www.w3.org/TR/cid-1.0/#multihash). Because the algorithm is carried in the value itself, such a change does not alter the format of the property. Verifiers MUST reject a digest whose Multihash identifies an algorithm they do not accept, rather than treating it as a mismatch.

#### Salting

A digest over low-entropy content can be reversed by enumeration where the referenced credential is not disclosed: an observer who knows the schema, the identifiers involved and the governing vocabulary can try plausible values until one reproduces the digest. Every DTG credential therefore carries a `salt` (see [Base Structure](#base-structure)), and because the salt is part of what step 1 canonicalizes, every digest of that credential covers it. One salt protects every reference to the credential at once — an acknowledgement, an acceptance, a statement about it, or a child in a chain — and changes nothing in how a reference is produced or matched: a party holding the referenced credential recomputes the digest exactly as above.

**Example (a salted membership grant, and the acknowledgement that references it):**

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://registry.trustoverip.org/dtg/context/v3"
  ],
  "type": ["VerifiableCredential", "DTGCredential", "MembershipCredential"],
  "issuer": "did:webvh:QmSbCcXWDDJmqE8m1nZ...:chess-club.example",
  "issuerScope": "public",
  "validFrom": "2026-01-06T10:00:00Z",
  "salt": "zAtpL11vzB5mR79xkVZvZB8uhmX12KCU8xhZMiktywt6Q",
  "credentialSubject": {
    "id": "did:key:z6MkpTHR8VNs..."
  },
  "proof": { "//": "..." }
}
```

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://registry.trustoverip.org/dtg/context/v3"
  ],
  "type": ["VerifiableCredential", "DTGCredential", "MembershipCredential"],
  "issuer": "did:key:z6MkpTHR8VNs...",
  "issuerScope": "directed",
  "validFrom": "2026-01-06T10:05:00Z",
  "salt": "zCR9PkEvaSzJsy8sCVzx8xSYTmz1RGRuHHgKQSWdgbqJh",
  "credentialSubject": {
    "id": "did:webvh:QmSbCcXWDDJmqE8m1nZ...:chess-club.example",
    "digestMultibase": "zQmbkPY32fN33xPXWjn4z2jCyXojqjCeQfdS3J7WTwgN4nM"
  },
  "proof": { "//": "..." }
}
```

The acknowledgement's `digestMultibase` is the digest of the grant exactly as printed, truncated identifiers included and `proof` removed, so it reproduces. Without its `salt` the same grant digests to `zQmQMdYmuEYKbqp8rd56AysDLTamaUu41Me1Ew2huGkLPPF`, a value anyone who knows the community's identifier, the member's identifier and a plausible `validFrom` can reach by trying candidates — and so learn from the acknowledgement alone who joined what. With the salt, no candidate can be tested without the grant itself. The acknowledgement carries a salt of its own, so a credential that later references it is protected in the same way.

What a salt does not do is equally part of the design:

- **It does not make presentations unlinkable.** A salted digest is still the same value every time the referencing credential is shown, so two presentations of that credential are linked by it as by its signature and identifiers. Unlinkable presentation is zero-knowledge work; see [Zero-Knowledge and Selective Disclosure](#zero-knowledge-and-selective-disclosure).
- **It is itself a linking value.** A salt is unique to its credential and is always disclosed, so every presentation derived from that credential carries the same salt and is linked by it — including under a selective-disclosure suite whose derived proofs would otherwise be unlinkable.
- **It does not protect `taskDigestMultibase`.** That member references a Trust Task document, not a DTG credential, and the document carries no DTG salt.
- **It does not blind a [[ref: VSC]]'s `predicate`.** A term drawn from a small vocabulary is enumerable whatever is hashed elsewhere, and blinding it is work for the ZKP task force.

A predicate profile that defines a digest of its own over another object SHOULD either reference an object that carries a salt of at least the strength required here, or state why enumerating that digest's preimage is not a concern.

## Edge Credentials

This section is normative.

Edge credentials establish relationships between existing entities (nodes) in the DTG: [[ref: VRCs]] attest to relationships between two entities, [[ref: VMCs]] attest to community membership, and [[ref: VDCs]] attest that one entity has appointed another to act in its name. In each case, a bi-directional pair of credentials forms a complete [[ref: DTG edge]].

What makes a credential an edge credential is that it is one half of such a pair: the relationship it attests to is only established when the counterparty issues the other half. Every other credential in this specification is complete on its issuer's signature alone. The requirements of this section apply to the class — a pair is required, and [Edge Verifiability](#edge-verifiability) determines when a verifier treats a pair as an edge of a particular graph — and a statement that would need the counterparty's agreement to be true is an edge credential, not a [[ref: VSC]] predicate profile (see [Statements and Establishment](#statements-and-establishment)).

### VRC (Verifiable Relationship Credential)

**Purpose:** Attests to a relationship between two entities; two VRCs (one each direction) form a complete [[ref: DTG edge]].

**Schema:**

- `type` (array, REQUIRED): MUST include `"RelationshipCredential"`
- `issuer` (string, REQUIRED): DID of the source party
- `issuerScope` (string, REQUIRED): `pairwise`, `directed` or `public`, per [Base Structure](#base-structure). This specification places no constraint on the value, which is the source party's own declaration; `pairwise` is RECOMMENDED (see the note below)
- `credentialSubject` (object, REQUIRED):
  - `id` (string, REQUIRED): DID of the target party as used in this relationship

**Example:**

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://registry.trustoverip.org/dtg/context/v1"
  ],
  "type": ["VerifiableCredential", "DTGCredential", "RelationshipCredential"],
  "issuer": "did:peer:2.Ez6LSbysKZ...",
  "issuerScope": "pairwise",
  "validFrom": "2026-01-06T10:00:00Z",
  "credentialSubject": {
    "id": "did:peer:2.Ez6LSpSrLxn..."
  },
  "proof": { "//": "..." }
}
```

**Note:** a `pairwise` [[ref: correlation scope]] is RECOMMENDED for privacy. A wider declaration is permitted — `directed`, for a relationship the issuer intends to be correlated with others they choose, including relationships inside a shared [[ref: VTC]] — but it is a disclosure the issuer makes deliberately (see [Choosing a scope](#choosing-a-scope) and [Privacy Considerations](#privacy-considerations)).

#### Unilateral Relationship Identification

An identifier generated by a controller for the explicit purpose of establishing a VRC, and declared `pairwise`, serves as a globally unique identifier for that relationship edge from the perspective of the controller.

Therefore, a relationship within the DTG can be canonically identified by two independent identifiers:

- The source identifier (controlled by the Issuer)
- The target identifier (controlled by the Subject)

Semantic statements, metadata, or private context regarding the relationship MAY be anchored solely to the controller's own identifier, without requiring the resolution or inclusion of the counterparty's identifier.

An identifier declared `pairwise` MUST NOT be used with more than one counterparty. A verifier that observes a `pairwise` identifier with a second counterparty MUST treat the declaration as false and MUST NOT rely on it. Implementations SHOULD default to minting a distinct identifier for each new relationship.

#### Pairwise Zero-Knowledge Proof

The holder of a VRC MAY construct a zero-knowledge proof that demonstrates possession of a valid VRC and selectively discloses chosen attributes, subject DIDs, or predicates over them. A common application is to disclose the parties' `directed` persona identifiers while hiding the underlying `pairwise` ones, enabling a public, verifiable claim that two known [[ref: personas]] have a relationship without exposing the private pairwise channel between them or enabling correlation across the holder's other presentations. This construction is available to any two parties who hold a VRC between them, regardless of whether they share membership in a [[ref: VTC]]. It supports selective disclosure and minimal correlation across contexts. It does not by itself confer any community-level assurance (e.g., personhood); whatever assurance it carries derives from the parties' own out-of-band context, the public reputation attached to any disclosed persona DIDs, and the cryptographic integrity of the VRC.

### VMC (Verifiable Membership Credential)

**Purpose:** Attests to the membership of an entity in a [[ref: VTC]] or [[ref: VTN]]; two VMCs (one each direction) form a complete [[ref: DTG edge]].

> **Editor's note — membership requires something that has members.** This specification now records that the [[ref: DTG node]] types are illustrative rather than closed, which invites the question of whether a VMC may bind to any of them. It may not, and the constraint is worth stating before the question is asked in a form that assumes otherwise: **a VMC binds a member to a node that *has members*.** A [[ref: VTC]] has members. A [[ref: VTN]] has members. A service has registered clients, and a device has authorized identities — both are collectives, whatever else they are.
>
> A **person is not a collective**, and a VMC MUST NOT be read as attesting membership *in* one. That relationship already has two credentials that fit it: a [[ref: VRC]] where the parties are peers, and a [[ref: VDC]] where one acts in the other's name. Reading membership onto a person would re-collapse a distinction the catalog spends effort keeping — the same collapse the [Authority](#vac-verifiable-authority-credential) section describes between asserting something about a party and conferring something on them.
>
> This note states a **constraint**, not a broadening: it does not extend what a VMC may bind to beyond the VTC and VTN the schema below names. It records the boundary that any future broadening should respect, so that the question the node-type change raises has a bounded answer rather than an open one.

**Schema:**

A VMC is issued in each direction of a membership edge. The two directions are distinguished by the issuer and subject rules below together with the presence of `digestMultibase`, not by separate type strings. Where both endpoints are communities, as in VTN membership, the issuer and subject rules do not distinguish the directions and `digestMultibase` is the discriminator: a VMC carrying it is a member-issued acknowledgement, and a VMC without it is a community-issued grant.

- `type` (array, REQUIRED): MUST include `"MembershipCredential"`
- `issuer` (string, REQUIRED):
  - For the community-issued VMC (the membership grant): DID of the VTC or VTN
  - For the member-issued VMC (the membership acknowledgement): DID of the member — the same identifier the grant names as its subject
- `issuerScope` (string, REQUIRED): `pairwise`, `directed` or `public`, per [Base Structure](#base-structure):
  - For the community-issued VMC: `directed` at minimum, and `public` where the community is open to outsiders (see below)
  - For the member-issued VMC: whatever the member declared for the identifier the grant names
- `credentialSubject` (object, REQUIRED):
  - `id` (string, REQUIRED):
    - For the community-issued VMC: DID of the member (a person, device, agent, service, or, for VTN-to-VTC or VTN-to-VTN membership, a member VTC or a member VTN)
    - For the member-issued VMC: DID of the VTC or VTN
  - `digestMultibase` (string, REQUIRED on the member-issued VMC, MUST be omitted on the community-issued VMC): A cryptographic hash of the community-issued VMC being acknowledged, computed over the credential excluding its top-level `proof` member and encoded as specified in [Digest Encoding](#digest-encoding).

A community's own identifier is `directed` at minimum, and `public` where the community chooses to be discoverable by anyone; it can never truthfully be `pairwise`, since a community has more than one member. What the community's identifier must be is *resolvable* by every party that verifies its members' credentials, and every such verifier is a party the community's identifier is directed at — which is what `directed` means. Resolvability and correlation scope are distinct properties: scope says how widely the identifier may be correlated, not whether it can be fetched. Nor does joining require the community to be found by anyone: a prospective member is ordinarily invited, and the [[ref: VIC]] that invites them carries the community's identifier.

Whether to declare `public` is therefore the community's choice. An open community — a public project, a company, a nation state — will ordinarily declare `public` so that third parties can find and verify it. A restricted community, such as a family or a support group, is ordinarily better served by `directed`: the community's identifier is disclosed in every proof of membership in it, so a `public` identifier lets any observer correlate that membership across a member's presentations.

The member's identifier carries whatever [[ref: correlation scope]] the member declared for it, and this specification does not constrain that choice — see [Choosing a scope](#choosing-a-scope) and [A scope the controller cannot declare alone](#a-scope-the-controller-cannot-declare-alone).

**Example (community-issued VMC — membership grant):**

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://registry.trustoverip.org/dtg/context/v1"
  ],
  "type": ["VerifiableCredential", "DTGCredential", "MembershipCredential"],
  "issuer": "did:webvh:QmSbCcXWDDJmqE8m1nZ...:chess-club.example",
  "issuerScope": "public",
  "validFrom": "2026-01-06T10:00:00Z",
  "credentialSubject": {
    "id": "did:key:z6MkpTHR8VNs..."
  },
  "proof": { "//": "..." }
}
```

**Example (member-issued VMC — membership acknowledgement):**

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://registry.trustoverip.org/dtg/context/v1"
  ],
  "type": ["VerifiableCredential", "DTGCredential", "MembershipCredential"],
  "issuer": "did:key:z6MkpTHR8VNs...",
  "issuerScope": "directed",
  "validFrom": "2026-01-06T10:05:00Z",
  "credentialSubject": {
    "id": "did:webvh:QmSbCcXWDDJmqE8m1nZ...:chess-club.example",
    "digestMultibase": "zQmVravSbajT8mJSuiqzbfkHdHpzsb95eJCXNMeK4Qmkboc"
  },
  "proof": { "//": "..." }
}
```

**Example (VTN-to-VTN membership — a national network's grant to a state network, and its acknowledgement):**

Both ends are communities, so only `digestMultibase` tells the halves apart: the grant omits it, the acknowledgement carries the digest of the grant.

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://registry.trustoverip.org/dtg/context/v1"
  ],
  "type": ["VerifiableCredential", "DTGCredential", "MembershipCredential"],
  "issuer": "did:webvh:QmNat...:health-au.example",
  "issuerScope": "public",
  "validFrom": "2026-11-01T09:00:00Z",
  "validUntil": "2027-11-01T09:00:00Z",
  "credentialSubject": {
    "id": "did:webvh:QmNsw...:health-nsw.example"
  },
  "proof": { "//": "..." }
}
```

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://registry.trustoverip.org/dtg/context/v1"
  ],
  "type": ["VerifiableCredential", "DTGCredential", "MembershipCredential"],
  "issuer": "did:webvh:QmNsw...:health-nsw.example",
  "issuerScope": "public",
  "validFrom": "2026-11-01T09:05:00Z",
  "validUntil": "2027-11-01T09:00:00Z",
  "credentialSubject": {
    "id": "did:webvh:QmNat...:health-au.example",
    "digestMultibase": "zQmQ2m37PpKMUqNJ8YJm4KopdjbniCy3ckR2AWqPLFSrfz3"
  },
  "proof": { "//": "..." }
}
```

The state network's membership of the national network says nothing about its membership of any network the national network belongs to (see [Membership Edge Completion](#membership-edge-completion)).

#### Membership Edge Completion

A membership edge is complete only when both VMCs of the pair exist and are valid: the community-issued VMC that grants membership, and the member-issued VMC that acknowledges it.

The community-issued VMC MUST be issued first, and the member-issued VMC MUST carry a `digestMultibase` of it. A member-issued VMC whose `digestMultibase` does not match a valid community-issued VMC MUST NOT be treated as completing a membership edge.

Because the `digestMultibase` is computed over the credential's claims and not over its `proof`, an acknowledgement survives a re-proofing of the community-issued VMC it references: a re-signed grant carrying identical claims satisfies an existing acknowledgement. The member's consent binds to the membership granted, not to a particular signature over it.

Where the subject of a community-issued VMC demonstrates possession of that credential as evidence of its own membership, together with proof of control of the subject DID, a verifier MAY accept it alone. The demonstration is itself the member's participation, and it is available only to a party holding the subject's key — which is precisely what a community asserting someone's membership does not have. This holds whether the demonstration is a direct presentation or a possession statement carried inside a zero-knowledge proof. These are the cases that the [Community-Anchored Zero-Knowledge Proof](#community-anchored-zero-knowledge-proof) and [Personhood Credentials](#personhood-credentials-phc) rely on.

Where a [[ref: VTC]], [[ref: VTN]], or any party other than the member asserts that an entity is a member, the verifier MUST require the member-issued VMC. A community-issued VMC alone MUST NOT be accepted as evidence that the named entity is a member. A community asserting an entity's membership MUST be able to produce the member-issued VMC that completes the edge. The third statement of a [Community-Anchored Zero-Knowledge Proof](#community-anchored-zero-knowledge-proof) is a claim of this kind; that section states what a verifier may conclude from it.

A completed VMC pair establishes membership only between its two parties. Where the member is itself a [[ref: VTN]], as when networks are nested, a verifier MUST NOT infer from a chain of VMC pairs that a party is a member of any network other than the one that issued its own grant. Each pair in such a chain is evaluated on its own under this section. A verifier MAY follow a chain of completed pairs only as its own policy directs (see [Edge Verifiability](#edge-verifiability)); such traversal is a verifier decision and is not an inference that the credentials license.

> **Note — a listing is not a grant.** *Informative.* A [[ref: VTN]] may put a community or another network in its published set without that party's agreement. Such a listing is a statement about the listed party, not an offer of membership, and is expressed as a [[ref: VSC]] under the [`https://registry.trustoverip.org/dtg/vsc/lists/1`](https://registry.trustoverip.org/dtg/vsc/lists/1) predicate rather than as an unacknowledged community-issued VMC. A listing alone establishes no membership: the listed party becomes a member only through a completed VMC pair, and may reject the listing with a [`https://registry.trustoverip.org/dtg/vsc/repudiates/1`](https://registry.trustoverip.org/dtg/vsc/repudiates/1) statement naming its digest.

The member-issued VMC is the member's consent artifact, and this is why the pair is required rather than a single directed credential. A community can always issue a credential naming someone as a member, but it cannot produce the acknowledgement without that party's signature. Requiring the acknowledgement therefore makes unconsented membership claims unprovable — and a community that cannot show one is visibly asserting a membership that was never agreed to.

> **Editor's note — membership lifecycle:** Withdrawal, revocation, and re-issuance of either VMC, and the protocol by which the pair is exchanged, are deferred to the planned DTG Core Trust Task Protocols specification (see [Related Specifications](#related-specifications)). Because the member is the issuer of the member-issued VMC, withdrawal of consent is in the member's hands and requires no cooperation from the community. It is also all-or-nothing — it withdraws the membership — and it does not of itself stop a community disclosing an identifier it already holds; what bounds that is the community's published disclosure practice (see [A scope the controller cannot declare alone](#a-scope-the-controller-cannot-declare-alone)). The open question left to that specification is where a verifier discovers the status of a member-issued VMC, which must be under the member's control rather than the community's trust registry, so that a member never depends on the community to invalidate their own credential. Until that mechanism exists, a verifier can confirm that an acknowledgement matches its grant but cannot learn that it has since been withdrawn. Two interim controls follow from `digestMultibase` binding the acknowledgement to the grant's claims: a short `validUntil` on the community-issued VMC forces periodic re-acknowledgement, because a re-issued grant carries different claims and therefore a different digest that the earlier acknowledgement no longer matches; and a short `validUntil` on the member-issued VMC bounds how long the community holds a presentable proof of the member's consent (see [Privacy Considerations](#privacy-considerations)).

Where the member is itself a [[ref: VTC]] or [[ref: VTN]], the member-issued VMC MAY carry a `credentialStatus`. The status list MUST be one operated by the member, not by the community that issued the grant, so that withdrawing consent never depends on the community. A verifier checks it as [Security Considerations](#security-considerations) requires.

#### Community-Anchored Zero-Knowledge Proof

A VRC is a signed verifiable credential. It MAY be presented and verified using standard W3C VC presentation methods when privacy preservation is not required, and it SHOULD be presented using a zero-knowledge proof whenever privacy preservation is desired. Community membership is **not** a precondition for issuing, holding, or presenting a VRC; two entities that do not share (or do not hold) a [[ref: VMC]] can still exchange VRCs, and the resulting edges are valid trust attestations standing on their cryptographic signatures and on whatever real-world context the parties bring to them.

When both parties to a VRC hold VMCs from the same community, the holder MAY construct a community-anchored ZKP of the relationship. In such a proof, the holder demonstrates:

1. Possession of the VRC
2. Possession of the underlying community-issued VMC (proving membership in the community)
3. The VRC issuer possesses a community-issued VMC from the *same* community identifier

Statement 2 is a demonstration by the holder of a credential whose subject is the holder, and is the case the presentation rule in [Membership Edge Completion](#membership-edge-completion) covers. Statement 3 is not: it rests on a community-issued VMC whose subject is the VRC issuer rather than the holder, and under that rule a community-issued VMC alone does not establish that its subject is a member. The evidence that would establish it is the VRC issuer's own member-issued VMC — the acknowledgement of the grant that statement 3 refers to — which is signed by the issuer and names the community. Whether the holder obtains that acknowledgement in the course of exchanging VRCs, and how statement 3 is then proven in zero knowledge, are deferred to the trust task and ZK protocol work respectively (see the editor's note above and [Zero-Knowledge and Selective Disclosure](#zero-knowledge-and-selective-disclosure)). Until those are specified, a verifier of a community-anchored proof SHOULD treat statement 3 as establishing that the community attested the VRC issuer's membership, and SHOULD NOT treat it as establishing that the issuer acknowledged that membership.

Statements 2 and 3 concern the identifiers named in the VMCs, which need not be the identifiers the same parties used in the VRC. Where a party declared one `directed` identifier and used it both with the community and with its counterparty, a single identifier appears in both credentials and the proof reads it directly. Where a party used a `pairwise` identifier with each, the two identifiers differ by construction and the proof must additionally establish common control of them. This is the member's choice to make rather than the specification's; see [A scope the controller cannot declare alone](#a-scope-the-controller-cannot-declare-alone).

This allows the relationship's existence to be proven within a shared community's governance context without revealing the specific DIDs or other credential details. Whatever assurances the community's trust registry attaches to its VMCs (e.g., personhood, when the VMCs qualify as [[ref: PHCs]]) carry forward into the proof.

This is one proof construction available to relationships within a shared community. Detailed ZK protocols and registry-ZK interactions are out of scope for this specification (see [Zero-Knowledge and Selective Disclosure](#zero-knowledge-and-selective-disclosure)).

**Note:** Implementations SHOULD make ZKP presentation the default behavior so that users obtain privacy preservation without having to opt in. See [Privacy Considerations](#privacy-considerations).

### VDC (Verifiable Delegation Credential)

**Purpose:** Attests that one entity (the delegator) has appointed another entity (the delegate) to act in the delegator's name, for a bounded set of acts, for a limited period, revocably. Within the appointed `scope`, what the delegate does is attributable to the delegator. Two VDCs — a grant and a matching acceptance — form a complete [[ref: DTG edge]].

A VDC differs from every other credential in this specification in kind, not only in payload. The [[ref: VRC]], [[ref: VMC]], [[ref: VIC]], [[ref: VPC]], and [[ref: VSC]] all *attest* that something is true about the graph; a verifier evaluates each as a claim and asks whether it is true. A VDC establishes *representation*; a verifier asks a different question — whether this party may stand in for that one, for this act, at this moment — and answering it requires steps that evaluating a claim does not: scope containment, chain resolution, invocation binding, and timely revocation. That is why delegation is defined as its own concrete subtype rather than expressed through the payload of an existing type. The general form of this test is stated in [Statements and Establishment](#statements-and-establishment).

#### Grant and Invocation

*This subsection is informative.*

Delegation divides cleanly along the test in [Credentials versus Trust Task Artifacts](#credentials-versus-trust-task-artifacts):

- **The grant** — "this delegator has appointed this delegate to act in its name, for this scope, until this time" — is true standing alone and outlives the exchange in which it was issued. It is a **credential**, defined here.
- **The invocation** — "the delegate is acting in the delegator's name, now, to do this particular thing" — is meaningful only inside the exchange in which it occurs. It is a **trust task artifact**, correlated by `threadId` and defined in the planned DTG Core Trust Task Protocols specification.

This specification therefore defines what a delegation *is* and how a verifier establishes that it is valid and in force. It does not define how a delegation is exercised.

#### Delegation and Authority

*This subsection is informative.*

Delegation and authority are distinct, and a VDC expresses only delegation. Keeping the two apart is what tells an implementer which credential to reach for.

- **Authority** answers *may this party do this thing?* The party acts **as itself**. What it does is attributed to it, and it may do it because it has been permitted to.
- **Delegation** answers *may this party act in another's name?* The delegate acts **as the delegator**. What it does within `scope` is attributed to the delegator, and is bounded by what the delegator could have done itself.

| Question | Answered by | The act is attributed to |
| ---------- | ------------- | -------------------------- |
| May this party do this thing, as itself? | authority — the [[ref: VAC]] | the party itself |
| May this party act in another's name? | delegation — the VDC | the entity in whose name it acts |

Neither implies the other. A service granted access to a person's mailbox may read that mail as itself; it has not thereby been appointed to send mail in that person's name. Conversely, a delegate appointed to correspond in a person's name holds that appointment whether or not it has been given access to any particular mailbox — and where it has not, the appointment gets it nowhere. The first is authority without delegation; the second is delegation without authority. A credential that conflated them would leave a verifier unable to tell which of the two it had been shown.

A VDC establishes delegation and nothing else. Guardianship, succession, estate administration, custodianship, and other representative authority that arises from an external mandate are conferred by whatever governed process confers them, and are not expressed by a VDC. A representative so appointed may in turn delegate, by issuing a VDC bounded by the authority it actually holds; the originating authority stays separate.

**When to use a VDC.** Ask whose name the act is performed in.

- **The actor's own name** — the actor is doing something it has been permitted to do, and the act is attributed to it. This is a question of authority, and a VDC is the wrong credential; the [[ref: VAC]] is the right one (see [VAC (Verifiable Authority Credential)](#vac-verifiable-authority-credential)).
- **Another entity's name** — the actor is standing in for that entity, and the act is attributed to that entity. This is delegation, and a VDC is the credential that establishes it.

An AI agent acting for a person can be equipped either way, and the same test decides which; see [Relationship to the VDC](#relationship-to-the-vdc).

#### How a Delegation Composes with Authority

*This subsection is informative.*

A VDC neither carries authority nor confers it on the delegate. When a delegate presents a VDC and asks to perform an act, the verifier does not ask what the *delegate* is permitted to do, and it does not treat the VDC as a permission the delegator has handed over. It substitutes the delegator for the delegate and then asks the question it would have asked of the delegator directly. **A VDC moves the question; it does not answer it.**

Three checks, each independent of the others:

1. **Is this the delegate, and may it act in the delegator's name for this act?** Established by the VDC, together with [Delegation Chains](#delegation-chains) and [Invocation Binding](#invocation-binding). This specification defines this check.
2. **May the delegator perform this act?** Established by whatever the act requires of the delegator — community membership, a governance framework, an [[ref: IDVC]], a [[ref: VAC]], or the verifier's own policy. This specification does not define this check, and a VDC does not influence its outcome.
3. **Must the delegate independently qualify?** A governance determination. Some communities will require a delegate to hold a [[ref: VMC]] of its own, or to satisfy the same requirements as any other actor, before it may act for anyone; others will not.

The reach of a delegation is the **intersection** of what the delegator may do and what the VDC chain appoints the delegate for — never the union, and never more than either.

Three consequences follow, and they answer the question of what, exactly, has been handed over:

- **Nothing the delegator holds is copied to the delegate.** A credential issued to the delegator remains the delegator's. The issuer's assurance about the delegator does not extend to the delegate, and a delegator cannot re-issue to a delegate what it was itself issued. A delegation is a statement by the delegator about who may speak in its name; it is not a transfer of anything the delegator was given.
- **Withdrawing the delegator's own permission ends the delegate's ability to act immediately**, without revoking the VDC, because check 2 is evaluated at the time of the act rather than at the time of the appointment. Revoking the VDC and withdrawing the underlying permission are different remedies with different reach, and a delegator may need either.
- **A `scope` may exceed what the delegator itself may do.** This is not an error: a delegator's own permissions change over the life of a durable appointment. A verifier MUST NOT treat such a `scope` as conferring anything beyond what check 2 allows, and issuers SHOULD NOT issue one as a matter of hygiene.

Credentials expressing authority are defined separately: the [[ref: VAC]] is one of the things that can satisfy check 2, and a VDC never stands in for it. Confining the VDC to delegation is what lets the two coexist without either reinterpreting the other or contending with it for the same semantic ground; see [Relationship to the VDC](#relationship-to-the-vdc).

**Schema:**

- `type` (array, REQUIRED): MUST include `"DelegationCredential"`
- `issuer` (string, REQUIRED): DID of the delegator — a person, device, or agent; a [[ref: VTC]] where a community delegates to a [[ref: VTA]] or other service; or an identifier under which a [[ref: persona]] is asserted, where the delegation is made under that persona. The delegator chooses the identifier and the [[ref: correlation scope]] it declares for it; see [Privacy Considerations](#privacy-considerations) item 10
- `issuerScope` (string, REQUIRED): `pairwise`, `directed` or `public`, per [Base Structure](#base-structure). A VDC is presented to every verifier the delegate acts toward, each of whom sees the delegator's identifier, so a grant's issuer can seldom truthfully declare `pairwise`; `directed` is the ordinary declaration (see [Privacy Considerations](#privacy-considerations) item 10)
- `validUntil` (string, REQUIRED): ISO 8601 datetime (`expirationDate` in v1.1). Unlike the base structure, `validUntil` is REQUIRED for a VDC: an appointment with no expiry cannot be reasoned about by a verifier that cannot reach the delegator.
- `credentialStatus` (object, CONDITIONAL): a W3C VC status mechanism through which a verifier can determine whether the delegation has been revoked. A verifier MUST be able to establish that an appointment is currently in force without contacting the delegator. Two things satisfy that: a `validUntil` short enough that expiry alone bounds the exposure, with the delegator withdrawing the appointment by declining to re-issue; or a `credentialStatus` the verifier can check. A VDC MUST carry `credentialStatus` where its validity period exceeds the freshness window the governing [[ref: VTC]] or [[ref: VTN]] defines for delegations, and MAY omit it otherwise. Issuers SHOULD prefer short validity and re-issuance wherever the delegator is reachable, because a status check is a live lookup that reveals the verification event to whoever hosts the status list (see [Privacy Considerations](#privacy-considerations) item 12); a long-lived appointment made in advance of a delegator's unavailability is the case `credentialStatus` exists for. The status mechanism used is determined by the governing VTC or VTN.
- `credentialSubject` (object, REQUIRED):
  - `id` (string, REQUIRED): DID of the delegate
  - `delegation` (object, REQUIRED):
    - `scope` (array of strings, REQUIRED on a grant, MUST be omitted on an acceptance): the acts the delegate may perform in the delegator's name. MUST contain at least one entry; the vocabulary is defined by the governing VTC or VTN, as for the `endorsement` structure of a [[ref: VEC]]. A VDC MUST NOT express an unbounded appointment by omitting or emptying `scope`. Scope entries are opaque strings compared for exact equality: this specification defines no wildcard, prefix, or hierarchical semantics, so that the subset test in [Delegation Chains](#delegation-chains) is set inclusion over exact matches and a governing vocabulary that wants structure must define it in the terms themselves.
    - `parent` (string, OPTIONAL): the digest of the VDC from which this delegation was derived, when the delegator is itself acting under a delegation, encoded as specified in [Digest Encoding](#digest-encoding). A VDC with no `parent` is a **root delegation**.
    - `maxDepth` (integer, OPTIONAL): the number of further re-delegations permitted below this one. A value of `0` prohibits re-delegation. When absent, re-delegation is prohibited. Setting `maxDepth` above `0` is the delegator's explicit authorisation to re-delegate; there is no other. Each delegator in a chain sets its own value for the link it issues, within the bound of rule 6 in [Delegation Chains](#delegation-chains), so a delegate permitted to re-delegate may still forbid its own delegate from doing so.
    - `redelegable` (array of strings, OPTIONAL on a grant, MUST be omitted on an acceptance): the entries of `scope` the delegate may pass on when it re-delegates. Every entry MUST also appear in `scope`, and the array MUST contain at least one entry when present. When absent, any subset of `scope` may be passed on. MUST be omitted where `maxDepth` is absent or `0`, since there is then nothing to pass on. It separates what a delegate may do in the delegator's name from what it may ask others to do — an agent appointed to `["travel:search", "travel:book"]` with `redelegable` `["travel:search"]` may hand searching to a sub-agent but must book itself. Entries are compared as `scope` entries are, by exact equality. `redelegable` is not defined by context `v1`, `v2` or `v3`; see the editor's note in [Context Versions](#context-versions).
    - `accepts` (string, REQUIRED on an acceptance, MUST be omitted on a grant): the digest of the grant being accepted, encoded as specified in [Digest Encoding](#digest-encoding). See [Delegation Edges](#delegation-edges).

**Example (grant):**

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://registry.trustoverip.org/dtg/context/v1"
  ],
  "type": ["VerifiableCredential", "DTGCredential", "DelegationCredential"],
  "issuer": "did:peer:2.Ez6LSbysKZ...",
  "issuerScope": "directed",
  "validFrom": "2026-01-06T10:00:00Z",
  "validUntil": "2026-04-06T10:00:00Z",
  "credentialStatus": {
    "id": "https://chess-club.example/status/3#94567",
    "type": "BitstringStatusListEntry",
    "statusPurpose": "revocation",
    "statusListIndex": "94567",
    "statusListCredential": "https://chess-club.example/status/3"
  },
  "credentialSubject": {
    "id": "did:key:z6MkpTHR8VNs...",
    "delegation": {
      "scope": ["schedule:read", "schedule:propose"],
      "maxDepth": 0
    }
  },
  "proof": { "//": "..." }
}
```

**Example (acceptance):**

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://registry.trustoverip.org/dtg/context/v1"
  ],
  "type": ["VerifiableCredential", "DTGCredential", "DelegationCredential"],
  "issuer": "did:key:z6MkpTHR8VNs...",
  "issuerScope": "directed",
  "validFrom": "2026-01-06T10:05:00Z",
  "validUntil": "2026-04-06T10:00:00Z",
  "credentialSubject": {
    "id": "did:peer:2.Ez6LSbysKZ...",
    "delegation": {
      "accepts": "zQmayYjXD6kAGoo7JkNJQZ85XpSn3S1QpKHGvuFC5iJYEDB"
    }
  },
  "proof": { "//": "..." }
}
```

#### Delegation Edges

A VDC whose `delegation` object has no `accepts` property is a **grant**: the delegator states the appointment it has made. A VDC whose `delegation` object has an `accepts` property is an **acceptance**: the delegate acknowledges the appointment it has taken on, and thereby the accountability that attaches to acting in another's name. Together they form a complete [[ref: DTG edge]], consistent with the bidirectional pairing of [[ref: VRCs]] and [[ref: VMCs]].

- In an acceptance, `issuer` MUST be the `credentialSubject.id` of the grant, and `credentialSubject.id` MUST be the `issuer` of the grant.
- An acceptance carries no `scope` of its own. What the delegate consented to is the `scope` of the grant identified by `accepts`; a verifier reads it from the grant, which it must hold in any case. Restating the scope in the acceptance would require an equality check across the two credentials, which cannot be satisfied under selective disclosure of either.
- The acceptance is REQUIRED. A verifier MUST obtain and verify the acceptance before accepting any party as acting under the delegation; a grant alone establishes what the delegator appointed, not what the delegate agreed to, and MUST NOT be accepted as evidence that the delegate took on the appointment. This is the same consent rule as [Membership Edge Completion](#membership-edge-completion), for the same reason: a delegator can always issue a credential naming someone as its delegate, but cannot produce the acceptance without that party's signature. It also means that a party holding only the delegate's key cannot manufacture new appointments — creating one requires the delegator to issue and the delegate to countersign.
- The edge is in force only while both halves are. Its effective validity period ends at the earlier of the two halves' `validUntil`, and revoking either half withdraws the edge. An acceptance MAY therefore carry a `validUntil` earlier than the grant's, and MAY carry `credentialStatus` under the same conditions as a grant; a delegate withdraws from an appointment it no longer wants to hold by letting its acceptance expire or by revoking it, without the delegator's involvement. A verifier MUST reject an act performed under a delegation whose acceptance has expired or been revoked, however long the grant has left to run.
- The edge is directional. A delegation runs from delegator to delegate; the acceptance makes the appointment mutually acknowledged, it does not make it symmetric. Nothing in an acceptance appoints the delegator to act in the delegate's name.
- A VDC neither requires nor implies a [[ref: VRC]] between the parties. A VRC is relationship evidence and a VDC is delegation evidence, and a verifier learns nothing about one from the other. A governing [[ref: VTC]] or [[ref: VTN]] MAY require both for a particular use.

#### Delegation Chains

A delegate MAY appoint a further delegate only where the VDC it holds explicitly permits this through `maxDepth`, and only for a subset of the acts it was itself appointed for. The default is a single hop: a delegate whose VDC does not permit re-delegation, and that needs a further delegate, asks the principal, who issues a fresh root delegation directly — so that the principal always holds the complete register of who may act in its name and can withdraw any of them. Re-delegation exists for the case where that round trip is unavailable, and a governing [[ref: VTC]] or [[ref: VTN]] MAY forbid it for particular acts. Where a VDC carries a `parent`, verifiers MUST evaluate the whole chain:

1. Every VDC in the chain MUST independently satisfy the verification requirements of this specification, including proof verification, validity period, and revocation status.
2. Every grant in the chain MUST be accompanied by its acceptance, verified as specified in [Delegation Edges](#delegation-edges). A verifier MUST reject a chain in which any link lacks a valid acceptance, not only the one presented: each intermediate delegate took on an appointment, and the consent rule applies to each of them.
3. The `issuer` of each derived VDC MUST be the `credentialSubject.id` of the VDC identified by its `parent`. Only the party a delegation was made to may delegate further under it. A verifier MUST reject a chain in which any link is issued by another party; without this check, anyone holding a copy of a grant that permits re-delegation could derive an appointment from it.
4. The `scope` of each VDC MUST be a subset of the `scope` of the VDC identified by its `parent`, and, where the parent carries `redelegable`, a subset of that parent's `redelegable`. A verifier MUST reject any chain in which a delegation broadens the appointment it derives from or passes on an act its parent did not make redelegable.
5. The `validUntil` of each VDC MUST NOT be later than the `validUntil` of its parent.
6. Depth is bounded by every ancestor. A VDC derived from a parent bearing `maxDepth` *n* MUST NOT itself bear a `maxDepth` greater than *n* − 1, and a verifier MUST reject a chain in which any VDC lies more than *n* steps below an ancestor bearing `maxDepth` *n*. A verifier MUST reject any re-delegation below a VDC that omits `maxDepth` or sets it to `0`. Any link MAY set a lower limit than its parent permits, including omitting `maxDepth` to end the chain at its own delegate; none may raise one.
7. The chain MUST terminate in a root delegation whose `issuer` is the principal — the entity in whose name the acts would ultimately be performed. A verifier MUST establish that this principal is the party it intends to deal with; a chain that cannot be resolved to such a root establishes no representation. A governing [[ref: VTC]] or [[ref: VTN]] MAY additionally restrict which entities may delegate which acts, published via the applicable [trust registry](https://glossary.trustoverip.org/#term:trust-registry).

**Chain depth is bounded.** A verifier MUST NOT accept a chain of more than **8** grants, including the root delegation, whatever the `maxDepth` values in it permit. This is the ceiling the [[ref: VAC]] applies in [Attenuation](#attenuation), for the same reason: chain verification runs on every presentation and is linear in depth, and `maxDepth` is set by an issuer, so it protects the issuer's intent but not the verifier. The two controls are independent and a chain MUST satisfy both.

**The holder presents the chain; the verifier does not fetch it.** A presentation carrying a derived VDC MUST include every grant from the presented one up to and including the root delegation, each with its acceptance, and a verifier MUST reject a chain it cannot complete from the presentation alone. `parent` is a digest so that this is structural: it names nothing a verifier could fetch (see [Digest Encoding](#digest-encoding)). Presenting the chain discloses the whole ancestry, including the identity of the principal, to the verifier — which is why a single hop is the default and why chain validity is a candidate for zero-knowledge presentation (see [Zero-Knowledge and Selective Disclosure](#zero-knowledge-and-selective-disclosure) and [Privacy Considerations](#privacy-considerations) item 13).

**Withdrawal cascades.** A derived VDC appoints no more than its parent did, so withdrawing any link — by expiry, by revocation of the grant, or by expiry or revocation of its acceptance — withdraws every delegation derived from it, transitively, whether or not the withdrawing party knows those derivations exist. Only the issuer of a grant can revoke that grant, and only the issuer of an acceptance can revoke that acceptance. A verifier presented with a chain whose links carry no `credentialStatus` cannot learn that an ancestor was revoked, and accepts the chain until the earliest `validUntil` in it; delegators permitting re-delegation SHOULD keep that period short for this reason.

#### Invocation Binding

A VDC is not a bearer token. A verifier MUST NOT accept a party as acting in the delegator's name unless that party demonstrates control of the verification method associated with `credentialSubject.id` at the time of the request. A VDC presented without such a demonstration is evidence that a delegation exists; it is not evidence that the party presenting it is the delegate. This section states only what a verifier must have established; how the demonstration is requested and carried is part of the trust task in which the delegation is exercised and is defined by the DTG Core Trust Task Protocols specification (see [Grant and Invocation](#grant-and-invocation)).

Whatever carries it, a demonstration of control satisfies this section only if it is bound to the request it authorizes. A verifier MUST NOT accept a demonstration unless it establishes all of the following:

1. **Freshness.** It was produced for this request: it signs over a challenge the verifier issued, or over a nonce together with a creation time that falls within a window the governing [[ref: VTC]] or [[ref: VTN]] defines. A verifier relying on nonces MUST reject one it has already accepted within that window.
2. **Audience.** It names the verifier it is made to, so that a demonstration captured by one verifier cannot be replayed to another.
3. **Act.** It names the act being requested, so that a demonstration made for one act cannot be presented for another act the same delegation covers.
4. **Credential.** It is bound to the digest, computed as specified in [Digest Encoding](#digest-encoding), of the VDC under which the party claims to act, so that it cannot be moved onto a different delegation held by the same key.

These are the properties a capability invocation carries in the models discussed in [Relationship to Capability Models](#relationship-to-capability-models). Stating them here, rather than leaving them to the trust task, means that a conforming trust task protocol can choose how to carry them but not whether to. The audience belongs in the demonstration rather than the credential: a VDC is presented to whichever verifiers its delegate acts toward, and a credential that named them would have to be re-issued for each.

#### Relationship to Capability Models

*This subsection is informative.*

Chaining, attenuation, and invocation are well-explored outside the W3C VC data model, notably in [ZCAP-LD](https://w3c-ccg.github.io/zcap-spec/) and [UCAN](https://github.com/ucan-wg/spec). The VDC reuses their mechanics — attenuation-only re-delegation, chains resolving to a recognized root, and binding to a demonstration of key control at invocation — rather than inventing a different set.

The semantics differ, and the distinction in [Delegation and Authority](#delegation-and-authority) is exactly the one at issue: those models chain *permissions*, whereas a VDC chains *representation*. Within this specification, chained permissions are the [[ref: VAC]]'s territory, and its [Attenuation](#attenuation) rules apply the same mechanics to authority. The mechanics are shared because both must answer how a grant narrows as it passes down a chain and how it is bound to the party invoking it, not because the thing being passed is the same.

The VDC expresses those mechanics as a DTG credential, rather than referencing an external capability token, for two reasons. First, a delegation is a durable edge of the graph and is expected to be reasoned about alongside the other DTG edges. Second, this specification's schemas are kept minimal so that holders can satisfy predicates in zero knowledge; an opaque embedded token would place the one payload a verifier most needs to reason about — the scope — outside the reach of that machinery.

For implementers moving between the models, the correspondence with ZCAP-LD is as follows. It is a correspondence of mechanics, not a conversion: a VAC is the closer analogue of a zcap, because both chain authority, and a VDC has no zcap counterpart for what it means.

| ZCAP-LD | [[ref: VAC]] | VDC |
| --- | --- | --- |
| root zcap (dereferenced locally by the target) | VAC issued by the party governing the scope | root delegation issued by the principal |
| `controller` | `credentialSubject.id` | `credentialSubject.id` (the delegate) |
| `invocationTarget` | `authority.scope` | no counterpart; a resource, if any, is named in the governing vocabulary |
| `allowedAction` | `authority.actions` | `delegation.scope` |
| `parentCapability` (identifier; parent embedded in the proof) | `authority.parent` (digest) | `delegation.parent` (digest) |
| `expires` | `validUntil` | `validUntil` |
| `caveat` | no counterpart; `purposes` narrows use | no counterpart |
| no counterpart | `maxAttenuation` | `maxDepth`, `redelegable` |
| no counterpart | no counterpart | the acceptance (`delegation.accepts`) |
| `capabilityInvocation` proof | the demonstration in [Invocation](#invocation) | the demonstration in [Invocation Binding](#invocation-binding) |

Where the models differ in default, the difference is deliberate: a zcap may be re-delegated unless something prevents it, as may a VAC, while a VDC may not be re-delegated unless its delegator permits it, for the reason given in [Delegation Chains](#delegation-chains).

### Edge Verifiability

This section is normative.

A [[ref: DTG edge credential]] whose `proof` verifies establishes that its issuer made the statement the credential carries. Whether a verifier additionally treats that statement as an edge of a particular graph is a separate determination, made against the set of [[ref: VTCs]] that verifier accepts as trust anchors. This section defines that determination.

An edge credential is **verifiable as a DTG edge by a given verifier** when both of the following hold:

1. The credential satisfies the verification requirements of [Security Considerations](#security-considerations).
2. The verifier can establish, per [Membership Edge Completion](#membership-edge-completion), that the credential's issuer's membership in a [[ref: VTC]] in the anchor set that verifier accepts is complete.

Edge verifiability is therefore a property of a credential *with respect to a verifier*, not of the credential alone. The same credential MAY be an edge to a verifier that accepts a given anchor set and not an edge to one that does not, and neither verifier is in error. A [[ref: VTN]] is the common case of such an anchor set, but this specification does not require a verifier to be reasoning within a VTN, nor require any VTN to exist. In particular, an edge whose two halves trace to VTCs anchored in different VTNs, or in none, is an edge to any verifier whose accepted anchor set includes the VTC each half traces to.

Condition 2 MAY be satisfied by either of two routes:

- **By disclosure**, where the credential's issuer identifier is the one its [[ref: VMC]] names as subject, and the verifier obtains the community-issued and member-issued VMC pair (or the issuer's own demonstration of its community-issued VMC, per [Membership Edge Completion](#membership-edge-completion)) and checks the issuing VTC against its anchor set.
- **By proof**, where the holder presents a [Community-Anchored Zero-Knowledge Proof](#community-anchored-zero-knowledge-proof), which establishes the same predicate without revealing the DIDs or the credentials.

Neither route is privileged in principle. A VRC whose issuer identifier is `pairwise` and distinct from the one its VMC names, presented with a valid community-anchored proof, is an edge on the same terms as one issued from the VMC's own subject identifier and presented by disclosure. Today's construction establishes the two memberships unevenly, however: for the holder's own membership (proof statement 2), the proof is equivalent to the holder disclosing their own completed VMC pair; for the counterparty's membership (proof statement 3), it currently establishes only that the community attested it, not that the counterparty acknowledged it — the same open status the note below records for the linkage between a `pairwise` identifier and its controller's VMC, and one that the trust task and ZK protocol work will need to close in the same pass (see [Community-Anchored Zero-Knowledge Proof](#community-anchored-zero-knowledge-proof)). Because the pairwise form is the one this specification RECOMMENDS on privacy grounds (see [Unilateral Relationship Identification](#unilateral-relationship-identification) and [Privacy Considerations](#privacy-considerations)), a definition of edge verifiability that admitted only the disclosure route would exclude the construction the specification recommends.

Where a verifier expresses its anchor set by naming a [[ref: VTN]], and that VTN's members include other VTNs, which [[ref: VTCs]] the anchor set contains is a policy decision of the verifier and MUST NOT be inferred from the VTN's membership alone. Such a policy MUST identify the VTN, the version of its governance framework relied on, and the depth of nesting it follows; at each step only members whose membership is complete per [Membership Edge Completion](#membership-edge-completion) are included.

Each half of an edge is issued and signed by its own issuer, and is evaluated independently under this section. Nothing here requires a single credential to carry signatures from both peers, requires both halves of an edge to satisfy this section, or requires them to satisfy it by the same route.

**Note:** The identity linkage on which the proof route depends — that the party controlling the identifier appearing in the credential is the party holding the VMC under a different identifier — is not yet encoded by this credential model. Until that encoding is specified, the proof route states an intended design goal rather than an implementable construction, and implementations SHOULD expect the encoding to constrain the proof's witness data. It does not affect whether an edge established by that route counts.

#### Relationship Admissibility

Whether a [[ref: VRC]] issued by a member is accepted by that member's community depends on the community's policy: which [[ref: correlation scopes]] it accepts for the subject identifier, and whether it admits a subject that is not itself a member. *Accepted* here means that the community recognizes the credential under its own governance — by recording it, for example, or by counting it as a relationship among its members; it is the community's determination, separate from the verifier's determination defined above. A credential does not declare its subject's scope (see [Declaring a scope](#declaring-a-scope)), so a community applies the first of these to the scope the counterparty declares in the reciprocal half, or says it will declare before that half exists. An edge between members of two communities needs both communities' policies to admit it, and neither party can tell from the other's credentials whether they will. Without more, the first sign that an edge is inadmissible is a rejection after one half has already been issued — by which point its issuer has named a party who cannot reciprocate.

A VTC whose members issue VRCs SHOULD therefore publish, in its governance framework or its trust registry, the correlation scopes it accepts for the subject of a VRC its members issue, and whether it admits subjects that are not members. These are properties of the community's policy rather than of any member, so publishing them discloses nothing about membership. A [[ref: VTA]] SHOULD make a counterparty community's published admissibility available to a member before the member issues its half of a cross-community edge. That is possible only where the counterparty has said which community it belongs to, since a published policy can be looked up only by someone who knows whose it is.

Where admissibility cannot be established in advance — including where a party does not wish to name its community — the intended ordering is that neither party issues its half until both halves are known to be admissible, for example by exchanging and checking a commitment to each half before either is issued. That exchange is a trust task, and its definition is left to the planned DTG Core Trust Task Protocols specification (see [Related Specifications](#related-specifications)). Proving mutual admissibility without either party revealing its policy is zero-knowledge work and is not specified here.

## VIC (Verifiable Invitation Credential)

This section is normative.

**Purpose:** Authorizes a prospective member to join a [[ref: VTC]] or [[ref: VTN]] when presented to the [[ref: VTA]]/[[ref: PEP]]. The [[ref: DTG invitation credential]] has two functional variants distinguished by issuer and subject rules (not by separate type strings): the [[ref: VTC invitation credential]] and the [[ref: VTN invitation credential]].

**Schema:**

- `type` (array, REQUIRED): MUST include `"InvitationCredential"`
- `issuer` (string, REQUIRED):
  - For VTC invitation: DID of the VTC, or of an authorized member (per policy)
  - For VTN invitation: DID of the VTN, or of a member VTC or member VTN (per policy)
- `issuerScope` (string, REQUIRED): `pairwise`, `directed` or `public`, per [Base Structure](#base-structure); where the issuer is the VTC or VTN itself, the scope that community declares for its own identifier — `directed` at minimum (see [VMC](#vmc-verifiable-membership-credential))
- `credentialSubject` (object, REQUIRED):
  - `id` (string, REQUIRED):
    - For VTC invitation: DID of the prospective member, or of a prospective member VTC
    - For VTN invitation: DID of the prospective member VTC or member VTN

**Example (VTC member invitation):**

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://registry.trustoverip.org/dtg/context/v1"
  ],
  "type": ["VerifiableCredential", "DTGCredential", "InvitationCredential"],
  "issuer": "did:key:z6MkhaXgBZD...",
  "issuerScope": "directed",
  "validFrom": "2026-01-06T10:00:00Z",
  "validUntil": "2026-02-06T10:00:00Z",
  "credentialSubject": {
    "id": "did:key:z6MkpTHR8VNs..."
  },
  "proof": { "//": "..." }
}
```

> **Editor's note — roles and access control:** Roles and access control policy details are primarily inferred from the issuer plus the [trust registry](https://glossary.trustoverip.org/#term:trust-registry). An earlier open question for this Working Draft was whether any of this information should be embedded in the VIC itself. It should not: what a party may *do* is conferred by a [[ref: VAC]] (see [VAC (Verifiable Authority Credential)](#vac-verifiable-authority-credential)), which can be reissued or attenuated without touching the invitation that admitted them.

## VPC (Verifiable Persona Credential)

This section is normative.

**Purpose:** Links a [[ref: persona]] to an existing relationship, enabling the holder to control intentional correlation across relationships.

**Schema:**

- `type` (array, REQUIRED): MUST include `"PersonaCredential"`
- `issuer` (string, REQUIRED): DID under which the persona is asserted
- `issuerScope` (string, REQUIRED): `pairwise`, `directed` or `public`, per [Base Structure](#base-structure); ordinarily `directed` — a persona exists to be recognized across a set of counterparties its controller chooses
- `credentialSubject` (object, REQUIRED):
  - `id` (string, REQUIRED): DID of the counterparty as used in the relationship

**Example:**

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://registry.trustoverip.org/dtg/context/v1"
  ],
  "type": ["VerifiableCredential", "DTGCredential", "PersonaCredential"],
  "issuer": "did:key:z6MkrKqT9pL...",
  "issuerScope": "directed",
  "validFrom": "2026-01-06T10:00:00Z",
  "credentialSubject": {
    "id": "did:peer:2.Ez6LSpSrLxn..."
  },
  "proof": { "//": "..." }
}
```

## VSC (Verifiable Statement Credential)

This section is normative.

**Purpose:** Carries a signed statement, by one [[ref: DTG node]] about another, whose meaning is fixed by a governed vocabulary. A VSC is the DTG's general-purpose claim: "I inspected this party's passport", "this party attended this event", "I witnessed this party issue this credential", "I endorse this party's skill". Each is a statement that a verifier reads and either believes or does not. Rather than give each such predicate a credential type of its own, this specification defines one type and lets a **predicate profile** fix the constraints of each predicate. The [[ref: VEC]] and the [[ref: VWC]] are the first two profiles.

> **Editor's note — this Working Draft.** The VSC replaces the concrete `EndorsementCredential` and `WitnessCredential` subtypes of Working Draft 02, which are now the [`dtg:endorses`](#the-dtgendorses-profile-vec) and [`dtg:witnessed`](#the-dtgwitnessed-profile-vwc) profiles below. The names VEC and VWC are retained for those profiles. The type strings `EndorsementCredential` and `WitnessCredential` are not retained: a VSC carries exactly one channel of meaning, its `predicate`, so that a type string and a predicate can never disagree.

> **Notation.** In this document `dtg:` abbreviates a predicate's current name in the DTG VSC Predicate Registry: `dtg:witnessed` denotes `https://registry.trustoverip.org/dtg/vsc/witnessed/1`. This is documentation notation only; on the wire a predicate is always the absolute IRI. The three DTG namespaces version differently: a **predicate** carries its own integer path segment (`.../witnessed/1`, `.../witnessed/2`, …), each `<name>/<n>` immutable and distinct; **vocabulary** — types and properties such as `DTGCredential` and `taskContext`, at the unversioned `https://registry.trustoverip.org/dtg/credentials#` — has no numbered-sibling convention, so a changed meaning would be a new term, not a new version; the **context**, `https://registry.trustoverip.org/dtg/context/v1`, versions as one frozen document per `vN`, with every prior version served forever.

### Statements and Establishment

*This subsection is informative.*

Every DTG credential is either a **statement** or an **establishment**, and the difference is in what a verifier has to do:

- If verifying a credential means checking the signature, checking the status, and reading the claim, it is a statement. It attests that something is so, and the verifier decides what to make of it. Statements share one type, the VSC, and differ only in their predicate.
- If the verifier must do more — complete an edge from two halves, match a consent digest, resolve a chain, contain a scope, or hand the credential to a [[ref: policy enforcement point]] that acts on it — the credential establishes something, and it is a concrete subtype of its own. The [[ref: VRC]], [[ref: VMC]], [[ref: VDC]], [[ref: VAC]] and [[ref: VIC]] are establishments.

This is the test the [[ref: VDC]] section already applies (see [VDC](#vdc-verifiable-delegation-credential)), stated once so that a contributor proposing a new predicate knows whether it is a profile or a type. The [[ref: VPC]] is statement-shaped but carries [[ref: correlation scope]] semantics — its issuer *is* the persona identifier — and is left as a concrete subtype for that reason.

A statement is **evidence**. Governance turns evidence into establishment: a [[ref: VTC]] may weigh an observation statement when deciding to admit a member, an `isHuman` statement when deciding whether a membership qualifies as a [[ref: PHC]], or a role statement when deciding to issue a [[ref: VAC]]. The statement never establishes the membership, the personhood, or the authority itself; see [What Verification Establishes](#what-verification-establishes).

**Schema:**

- `type` (array, REQUIRED): MUST include `"StatementCredential"` and MUST NOT include any other concrete `DTGCredential` subtype. The predicate, not the type array, identifies the profile.
- `issuer` (string, REQUIRED): DID of the party making the statement
- `issuerScope` (string, REQUIRED): `pairwise`, `directed` or `public`, per [Base Structure](#base-structure). A profile MAY state the minimum scope its issuer can truthfully declare, and a verifier MUST NOT accept a statement under such a profile whose `issuerScope` is narrower than that minimum — see [Correlation Scope](#correlation-scope)
- `taskContext` (string, OPTIONAL unless the profile requires it): see [Trust Task Context Binding](#trust-task-context-binding)
- `taskDigestMultibase` (string, REQUIRED wherever the profile requires `taskContext`, OPTIONAL otherwise): see [The `taskDigestMultibase` Property](#the-taskdigestmultibase-property)
- `credentialSubject` (object, REQUIRED):
  - `id` (string, REQUIRED): DID of the [[ref: DTG node]] the statement is about
  - `predicate` (string, REQUIRED): the term that fixes the statement's meaning, expressed as an absolute IRI — see [Predicate Handling](#predicate-handling). Compact forms (CURIEs, JSON-LD terms) are not permitted on the wire, so that a predicate has exactly one representation and matching it never depends on context processing. Predicates defined by this specification live in the DTG namespace; predicates defined by a community live in a namespace the community controls
  - `object` (object, REQUIRED): what the statement says about the subject, carrying exactly one of:
    - `id` (string): a DID or other IRI, when the object is a party or a named thing
    - `digestMultibase` (string): when the object is another credential, computed and encoded as specified in [Digest Encoding](#digest-encoding)
    - `value` (any): a literal or structured payload, when the object is neither. A profile that permits `value` MUST state its schema
  - further members as the profile defines

A VSC is **unilateral**: its issuer alone signs it, and it is complete without any counterparty's participation. A predicate that is only true when the counterparty agrees — a relationship, a membership, an appointment — is an edge, and belongs in [Edge Credentials](#edge-credentials) with an acknowledgement half, not in a profile.

### Predicate Handling

This subsection is normative.

A predicate is an identifier, and it is matched as one. A verifier MUST process `predicate` as follows:

1. If the value is not an absolute IRI, the verifier MUST reject the credential. No expansion is performed: a compact form is malformed, not unknown.
2. If the IRI is not a term in a vocabulary the verifier accepts, the verifier MUST reject the credential. The set of accepted vocabularies is the verifier's configuration, informed by the governance frameworks and trust registries it relies on. It is never derived from the credential.
3. Otherwise, apply the constraints of the predicate's profile, which the verifier holds as part of the same configuration.

Because the value is matched as written, this procedure needs neither the credential's `@context` nor a JSON-LD processor, and gives the same result under every securing mechanism.

Rejection is the only conforming outcome for an unrecognized predicate. A verifier MUST NOT process such a credential as a generic statement, MUST NOT infer meaning from the predicate's spelling, and MUST NOT accept a predicate on the strength of an equivalence (`owl:sameAs`, `skos:exactMatch`, or any similar assertion) published by anyone. Whether two predicates are to be treated alike is a governance decision, applied through configuration.

Comparison is exact, on the IRI as written. Nothing in the pipeline normalizes an IRI, so the obligation to produce a canonical one lies with whoever defines it:

- A predicate IRI MUST be in Unicode Normalization Form C, as recommended for IRIs by [RFC 3987 §5](https://www.rfc-editor.org/rfc/rfc3987#section-5). Two predicates that render identically but differ as byte strings are two predicates.
- A predicate IRI is an identifier, not a word. Its human-readable spelling carries no meaning; a vocabulary SHOULD supply names through `rdfs:label` values with language tags, so that one identifier serves every language its community uses.
- A predicate IRI MUST resolve to its definition (see [Predicate Profiles](#predicate-profiles)). Resolution is for the parties configuring a verifier, not for the verifier at verification time: a verifier MUST NOT need to dereference a predicate in order to verify a credential, since doing so would disclose what is being verified to whoever hosts the vocabulary and would make verification depend on that host's availability. The same principle governs digests — see [Digest Encoding](#digest-encoding).
- A published predicate MUST NOT change meaning. A vocabulary is additive: a term, once published, is neither altered nor removed, only deprecated, and adding a term leaves every other term's IRI untouched, so the namespace carries no version segment. A JSON-LD `@context` that credentials list MUST NOT change once published; additions to it are made under a new context version IRI.

### What Verification Establishes

This subsection is normative.

Recognizing a predicate tells a verifier what a statement *means*. Verifying the credential establishes that its issuer made that statement, that the signature and status are good, and that the profile's constraints are met. Neither determines how far the statement may be carried as evidence. Two rules bound that:

1. **The type-level bound.** A VSC attests; it never establishes. Whatever its predicate says, a verifier MUST NOT treat a VSC as conferring representation, authority, membership, admission, or a governed status such as personhood, and MUST NOT treat it as proof that a trust task or ceremony completed. Those are established only by the credentials defined for them ([[ref: VDC]], [[ref: VAC]], [[ref: VMC]], [[ref: VIC]], [[ref: PHC]]) and by trust task outcome evidence ([Outcome Interpretability](#outcome-interpretability)). A predicate named `mayActFor` is a string.
2. **The profile's bound.** Every profile states what successful verification establishes and what it explicitly does not (see [Predicate Profiles](#predicate-profiles)). A verifier MUST NOT draw a conclusion from a VSC that its profile does not state.

A profile classifies a statement's shape. It does not narrow any obligation that applies to a DTG credential independently of its type: the `taskContext` and outcome-evidence requirements of [Trust Task Context Binding](#trust-task-context-binding), the [[ref: correlation scope]] requirements, and the status and validity checks of [Security Considerations](#security-considerations) all apply to a VSC exactly as they apply to a concrete subtype. That a VSC is verified by "signature, status, claim" describes its own content; it says nothing about the evidence its meaning may depend on.

### Predicate Profiles

This subsection is normative.

A **predicate profile** is the normative definition of one predicate. The [DTG VSC Predicate Registry](#related-specifications) defines the profiles for the predicates in the DTG namespace, including the two core profiles this specification names below. A [[ref: VTC]] or [[ref: VTN]] MAY define profiles for predicates in a namespace it controls, in its governance framework or in a vocabulary document that framework references. A profile MUST state:

1. the predicate IRI and its meaning, with `rdfs:label` values in the languages the defining community uses;
2. whether the statement is **evidence** — weighed by a governing body under its framework — or an **assertion of status** the issuer is entitled to make about the subject; for evidence, the profile SHOULD say who is expected to weigh it;
3. which `object` kind or kinds are permitted, and for `value` the schema of the payload;
4. any relationship required between subject, object and issuer (for example, that the subject is the issuer of the credential the object names);
5. any additional `credentialSubject` members, whether each is REQUIRED or OPTIONAL, and its schema. A verifier MUST ignore additional members a profile does not define, so that a profile can add optional members without invalidating credentials for older verifiers; strictness lives in the predicate, not in the payload;
6. whether `taskContext` is REQUIRED — and with it `taskDigestMultibase` (see [Trust Task Context Binding](#trust-task-context-binding));
7. the minimum [[ref: correlation scope]] the issuer can truthfully declare, if the predicate constrains it;
8. who may issue the statement — the subject itself, any member, or a [[ref: VTA]] acting under the community's policy;
9. **what successful verification establishes, and what it explicitly does not.** For every predicate an implementer must be able to answer: what does a pass mean, and what does it not mean? The type-level bound in [What Verification Establishes](#what-verification-establishes) applies to every profile and need not be restated, but a profile MUST state any further limit specific to it — that a witnessed credential is not thereby current, that an endorsement is not thereby true.

Two constraints on what may be a profile at all:

- A predicate that is only meaningful inside the exchange in which it was issued is a trust task artifact, not a statement; see [Credentials versus Trust Task Artifacts](#credentials-versus-trust-task-artifacts).
- A predicate whose truth depends on the completion of more than one trust task, where those tasks do not nest, MUST be expressed as one VSC per task, each carrying that task's `taskContext`, never as a single credential with more than one implicit referent. Which exchange a nested `taskContext` names is defined by the Trust Tasks specification's rule for [naming an exchange from outside the framework](https://trustoverip.github.io/dtgwg-trust-tasks-spec/#naming-an-exchange-from-outside-the-framework): the innermost exchange that attests the event.

> **Note — where profiles live.** *Informative.* This specification defines the statement mechanism: the VSC type, [Predicate Handling](#predicate-handling), [What Verification Establishes](#what-verification-establishes), and the nine members above that every profile states. The profiles themselves, including the two core profiles this specification names as the VEC and the VWC, are defined in the **DTG VSC Predicate Registry**, a repo-driven registry on the model of the ToIP glossary rather than a specification: one definition file per predicate in the format the nine points above describe, generated into a human-readable document served at the predicate namespace, and a machine-readable accept-list for verifiers; governed by pull request under stated admission criteria, on its own cadence (see [Related Specifications](#related-specifications)). This specification does not otherwise name a predicate; [Community-Defined Predicates](#community-defined-predicates) carries one illustrative example and no more. Convergence across communities is served by admitting a community predicate to the registry once it is in use by more than one community. Admission is a convenience, not a gate: because a predicate is an absolute IRI that a verifier accepts by configuration, a community that publishes a predicate under a namespace it controls can issue under it, and verifiers can accept it, without waiting on or ever seeking admission to the registry. The registry curates a shared default set; it does not decide who may make a statement.

### Statements in the Graph

This subsection is normative.

A VSC's issuer is part of the statement. An implementation that assembles VSCs into a graph — for display, for query, or as input to a governance decision — MUST keep each credential as the unit of attribution, so that no statement about a node is ever separated from the identifier that made it and the proof that supports it. Flattening statements into bare subject–predicate–object facts is not a conforming representation of the DTG.

> **Note — relationship to RDF.** *Informative.* A VSC has the shape of a reified RDF statement: `credentialSubject.id`, `predicate` and `object` play the roles of `rdf:subject`, `rdf:predicate` and `rdf:object`, and the credential's `issuer`, validity and `proof` are the annotations RDF reification never had a standard way to carry. In RDF 1.2 terms the credential is the *reifier* of the triple it quotes. The correspondence is informative: under the JSON-LD contexts this specification requires, a VSC does not expand to an `rdf:Statement`, because `id` names the `credentialSubject` node rather than a statement node. This is why the graph rule above is stated on credentials rather than on triples. Making the correspondence exact is possible later by moving the subject out of `id` into a dedicated member, and is deferred until there is a consumer for the expansion.

> **Note — context terms.** *Informative.* The DTG context ([Context Versions](#context-versions)) defines `predicate` with `"@type": "@id"`, so that JSON-LD processors treat the value as the IRI it already is; `object.value` with `"@type": "@json"`, so that a structured payload is an opaque `rdf:JSON` literal canonicalized by JCS rather than a nested graph; and `object.id` as the node identifier it is. The additional members of a core profile — a [[ref: VWC]]'s `witnessContext` and its `event`, `sessionId` and `method` — are defined in the same context, so adding a member to a profile is a new context version. None of this changes what a verifier does: [Predicate Handling](#predicate-handling) applies to the `predicate` value as written, without context processing.

### The `dtg:endorses` Profile (VEC)

A VSC whose predicate is `dtg:endorses` ([`https://registry.trustoverip.org/dtg/vsc/endorses/1`](https://registry.trustoverip.org/dtg/vsc/endorses/1)) is a **verifiable endorsement credential** ([[ref: VEC]]): the issuer asserts something favorable about the subject — a skill, a standing, a reputation — under an endorsement vocabulary the governing [[ref: VTC]] or [[ref: VTN]] defines.

The profile is defined by the registry entry at that IRI: its classification, the object kind it permits, whether `taskContext` is required, the minimum scope its issuer can truthfully declare, who may issue, and what verification establishes and does not establish. This specification does not restate those members. A verifier that accepts the predicate configures against the entry, as [Predicate Handling](#predicate-handling) requires, and the bound of [What Verification Establishes](#what-verification-establishes) applies in full: an endorsement is evidence, and its verifiability is the issuer's signature, not the truth of the assertion.

**Example:**

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://registry.trustoverip.org/dtg/context/v1"
  ],
  "type": ["VerifiableCredential", "DTGCredential", "StatementCredential"],
  "issuer": "did:key:z6MkhaXgBZD...",
  "issuerScope": "directed",
  "validFrom": "2026-01-06T10:00:00Z",
  "credentialSubject": {
    "id": "did:key:z6MkpTHR8VNs...",
    "predicate": "https://registry.trustoverip.org/dtg/vsc/endorses/1",
    "object": {
      "value": {
        "type": "SkillEndorsement",
        "name": "Software Development",
        "competencyLevel": "expert"
      }
    }
  },
  "proof": { "//": "..." }
}
```

### The `dtg:witnessed` Profile (VWC)

A VSC whose predicate is `dtg:witnessed` ([`https://registry.trustoverip.org/dtg/vsc/witnessed/1`](https://registry.trustoverip.org/dtg/vsc/witnessed/1)) is a **verifiable witness credential** ([[ref: VWC]]): the issuer attests that it observed the subject issue the credential `object.digestMultibase` names, under the conditions of a specific trust task exchange. The witness may be a person or a [[ref: VTA]] applying the witnessing policies of a [[ref: VTC]] — for example, verifying that both parties were present at the same event, or provided proof of biometric liveness at the time of relationship formation.

The profile is defined by the registry entry at that IRI, including its optional `witnessContext` member and its subject–object rule, which binds each VWC to one direction of the edge it attests. A witnessed exchange of a complete [[ref: DTG edge]] is bidirectional — two VRCs, or the two VMCs of a membership edge, formed in one witnessing event — and for such an exchange the witness SHOULD issue one VWC per direction. Two of its requirements engage mechanisms of this specification. The profile requires `taskContext` and `taskDigestMultibase`, so [Trust Task Context Binding](#trust-task-context-binding) and [Outcome Interpretability](#outcome-interpretability) apply to every VWC. And its object is a digest computed as [Digest Encoding](#digest-encoding) specifies, so a verifier identifies the witnessed edge only with the referenced edge credential to hand; a digest alone is an opaque hash, and issuers and holders presenting a VWC as evidence of a specific edge SHOULD make that credential available alongside it.

**Example:**

*Illustrative values: identifiers are truncated, and neither digest is computed from a printed document — [`witness/session/0.1`](https://trusttasks.org/spec/witness/session/0.1) prints no session document to compute `taskDigestMultibase` from. For a statement whose `taskDigestMultibase` reproduces from the documents as printed, see the Vetting Statement in [`vetting/session/0.1`](https://trusttasks.org/spec/vetting/session/0.1).*

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://registry.trustoverip.org/dtg/context/v1"
  ],
  "type": ["VerifiableCredential", "DTGCredential", "StatementCredential"],
  "issuer": "did:webvh:QmVzTd9hRkPqLu4WgXyN...:witness-service.example",
  "issuerScope": "public",
  "validFrom": "2026-01-06T10:00:00Z",
  "taskContext": "urn:uuid:2c7f5d19-6e0b-4c3d-8a41-9b2e6f0d4c88",
  "taskDigestMultibase": "zQmWhCFfStzUE4HGseiQ1XWi2eEp1GTQEKnt2jyBe7uqzXD",
  "credentialSubject": {
    "id": "did:key:z6MkpTHR8VNs...",
    "predicate": "https://registry.trustoverip.org/dtg/vsc/witnessed/1",
    "object": {
      "digestMultibase": "zQmdfTbBqBPQ7VNxZEYEj14VmRuZBkqFbiwReogJgS1zR1n"
    },
    "witnessContext": {
      "event": "EthDenver 2024",
      "sessionId": "session-abc-123",
      "method": "in-person-proximity"
    }
  },
  "proof": { "//": "..." }
}
```

### Community-Defined Predicates

*This subsection is informative.*

A community defines a predicate by publishing, under a namespace it controls, the profile members listed in [Predicate Profiles](#predicate-profiles), and referencing that vocabulary from its governance framework. An observation statement under such a predicate:

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://registry.trustoverip.org/dtg/context/v1"
  ],
  "type": ["VerifiableCredential", "DTGCredential", "StatementCredential"],
  "issuer": "did:key:z6Mk...observer",
  "issuerScope": "directed",
  "validFrom": "2026-09-08T10:00:00Z",
  "credentialSubject": {
    "id": "did:key:z6Mk...subject",
    "predicate": "https://vtc.example/vocab#observedDocument",
    "object": {
      "value": { "documentType": "passport", "issuingCountry": "NL" }
    }
  },
  "proof": { "//": "..." }
}
```

A verifier that has not been configured to accept `https://vtc.example/vocab#` rejects this credential under [Predicate Handling](#predicate-handling), however well-formed it is and however good its signature. That is the intended behaviour: which vocabularies count is decided by the governance a verifier relies on, not by an issuer.

#### Worked Example: An Identity Vetting Predicate

*This subsection is informative.*

A longer example, because it exercises every member of [Predicate Profiles](#predicate-profiles) and shows why a use case of this kind is a predicate of its own rather than a payload smuggled into an existing one.

The use is peer identity vetting. An existing member of a community — the *vetter* — checks in person or on video that an *applicant* is who they claim to be and controls the identifier they will join with. The vetter records that check as a statement. The community collects several such statements and decides admission on them. The identifiers below are illustrative, and the predicate is defined in a namespace the community controls, to show how a community defines a predicate of its own. The same profile is also published in the [DTG VSC Predicate Registry](#related-specifications) as `dtg:vetted` (`https://registry.trustoverip.org/dtg/vsc/vetted/1`), whose entry is its normative definition; this example is informative. A community running peer vetting can use that IRI when it wants its statements to interoperate with other communities'.

**Why its own predicate.** A vetting statement is a record of a procedure: a named member carried out a check, by a stated method, against stated classes of document, on a stated date. `dtg:endorses` says something favorable about the subject and leaves the vocabulary to the community — it would carry the payload, but it would also say that the vetter *endorses* the applicant, which is not what the vetter did and not what the community weighs. `dtg:witnessed` is about observing a credential being issued, not about checking a person. Giving the check its own predicate keeps the three meanings apart in the graph, so a community that recognizes one need not recognize the others, and a verifier reading a statement learns which question was actually answered.

It also removes a difficulty. A vetting statement is made before any edge exists: the vetter and the applicant may share no relationship, and the applicant is not yet a member. A statement annotates a node, so nothing has to be invented to explain what edge the statement presumes.

**The profile.** As required by [Predicate Profiles](#predicate-profiles):

- **Predicate:** `https://vtc.example/vocab/vetting/v1#vetted` — the issuer attests that it checked the subject's claimed identity in a vetting session, by the method and against the document classes the object states.
- **Classification:** evidence, weighed by the community named in the object when it decides admission. A statement is not a decision, and a community may require several from distinct vetters.
- **Object:** `value`, whose members are:
  - `community`: the identifier of the one community the statement was made for.
  - `method`: how the check was made — for example `inPerson`, `video` or `priorAcquaintance`.
  - `documentClasses`: the classes of identity document the vetter relied on, for example `passport`. Empty where the vetter relied on prior acquaintance alone. It never carries a document number, image or portrait.
  - `claimsVerified`: the claim *types* the vetter checked against the person, for example `name.legal`. Claim values do not appear.
  - `livenessConfirmed`: whether the vetter confirmed during the session that the person in front of them controlled `credentialSubject.id`, for example by both parties reading aloud a code derived from the session.
  - `identityCommitment`: a salted commitment to the identity claims the applicant presented. See *The identity commitment* below.
  - `cardDigestMultibase`: the digest of the signed card the applicant presented, computed as specified in [Digest Encoding](#digest-encoding) over the card exactly as the vetter received it. It lets a dispute or audit identify the exact card relied on, without the community ever receiving the card.
  - `declaredRelationship`: the vetter's declared prior relationship to the applicant — for example `none`, `communityColleague`, `sameEmployer` or `family` — so a community can limit how many statements from related vetters it counts.
  - `attestationTextDigest`: the digest of the governance text the vetter was shown before signing, so the version they attested under can be proven. Optional: a community that shows no attestation text has nothing to digest.

  Enumerated values are camelCase, the convention the W3C Verifiable Credentials Data Model v2.0 and Data Integrity use for their own values (for example `assertionMethod`).
- **Subject–object relationship:** none required. The subject is the identifier the applicant will join with, and the object describes the check rather than naming another credential.
- **Additional members:** none beyond those [VSC (Verifiable Statement Credential)](#vsc-verifiable-statement-credential) defines.
- **`taskContext`:** REQUIRED by this profile — the vetting exchange in which the check happened. The statement remains true afterwards, so it is a credential rather than a trust task artifact by the test in [Credentials versus Trust Task Artifacts](#credentials-versus-trust-task-artifacts), but the exchange is what a dispute would examine.
- **Issuer scope:** `directed` at minimum. The issuer must be recognizable to the community weighing the statement, so a `pairwise` declaration could not describe it truthfully.
- **Issuer:** a member the community has made eligible to vet, issuing under the member identifier its [[ref: VMC]] names. Eligibility is the community's to confer and to withdraw, and a verifier checks it under community policy rather than inferring it from this statement.
- **Verification establishes:** that the named member states it carried out the described check on the subject's claimed identity, in the exchange `taskContext` names.
- **Verification does not establish:** that the applicant's claimed identity is true; that the vetter was eligible to vet, which is a fact about the community and is checked separately; that the check was competent; or that the applicant has been admitted anywhere. Admission is a decision the community records, and this statement is one input to it.

**Example:**

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://registry.trustoverip.org/dtg/context/v1",
    "https://w3id.org/security/suites/ed25519-2020/v1"
  ],
  "type": ["VerifiableCredential", "DTGCredential", "StatementCredential"],
  "issuer": "did:key:z6MkpTHR8VNs...",
  "issuerScope": "directed",
  "validFrom": "2026-09-20T10:14:00Z",
  "validUntil": "2027-01-18T10:14:00Z",
  "taskContext": "urn:uuid:5b0c7e0e-3f7a-4c52-9d0e-2a7c1f6b9e41",
  "taskDigestMultibase": "zQm...",
  "credentialSubject": {
    "id": "did:key:z6MkjRagNiMu...",
    "predicate": "https://vtc.example/vocab/vetting/v1#vetted",
    "object": {
      "value": {
        "community": "did:webvh:QmSbCcXWDDJmqE8m1nZ...:chess-club.example",
        "method": "video",
        "documentClasses": ["passport"],
        "claimsVerified": ["name.legal"],
        "livenessConfirmed": true,
        "identityCommitment": "zQm...",
        "cardDigestMultibase": "zQm...",
        "declaredRelationship": "communityColleague",
        "attestationTextDigest": "zQm..."
      }
    }
  },
  "proof": { "//": "..." }
}
```

**Validity and status.** `validUntil` is bounded by the community's policy on how old vetting evidence may be when admission is decided; the statement is evidence for one decision, not a lifelong claim, and its expiry does not undo a decision already recorded. `credentialStatus` may be absent where the community is the only party relying on the statement and a vetter withdraws by notifying the community directly — a status list holding one vetter's few statements would offer little herd privacy.

**Scoped to one community.** `object.value.community` names the community whose vocabulary gives the statement its meaning. Another community reading the same statement has no defined meaning for it, and would count it only under a recognition policy of its own; one community's recognition does not carry to a third. The same applies to eligibility: that the issuer was eligible to vet is a fact about the named community.

**The identity commitment.** [Salting](#salting) records that a digest over low-entropy content can be reversed by enumeration, and a digest of a legal name is exactly that. The credential's own `salt` protects digests *of* the statement, not a digest the statement carries over something else, so this profile salts its own member.

- The applicant's software generates a random 32-byte salt once per application, and puts the same salt on every card of that application.
- `identityCommitment` is the digest, encoded as in [Digest Encoding](#digest-encoding), of the JCS canonical form of an object holding the salt and the identity claims.
- The salt travels to vetters inside the card and never to the community. Vetters already see the claims, so it reveals nothing new to them.

That gives three properties. Every vetter recomputes the same commitment, so the community can check that all statements concern the same claimed identity without learning it. A party without the salt cannot test candidate values against the commitment. And a fresh salt per application leaves commitments from separate applications unrelated, even for the same person. It does not stop a vetter who keeps a card from recognizing the commitment later; that is a question of governance and retention rather than of the construction.

## VAC (Verifiable Authority Credential)

This section is normative.

A VAC confers permission. It differs from every other credential here in what it does to the graph: an edge credential establishes that two nodes are connected, a statement or persona credential attaches a claim to a node already in the graph, and an invitation credential bootstraps a node into a community. A VAC does none of those. It states what a party **may do** within a scope that some node governs.

The distinction that matters most is between a VAC and a [[ref: VSC]] — an endorsement ([[ref: VEC]]), say. An endorsement is a statement *about* a party — that they are skilled, trusted, or of good standing — and a verifier decides for itself what to do with that statement. A VAC is a statement *to* a verifier: the issuer, who governs the scope, has decided. Conflating the two puts a decision that belongs to the governing party into a claim that reads as reputation, and leaves verifiers to infer permission from adjectives.

**Purpose:** Confers authority on a party to perform specified actions within a named scope governed by the issuer.

**Schema:**

- `type` (array, REQUIRED): MUST include `"AuthorityCredential"`
- `issuer` (string, REQUIRED): DID of the party that governs the scope — a [[ref: VTC]] or [[ref: VTN]], another [[ref: DTG node]] such as a shared resource or service, or a holder attenuating authority they themselves hold (see *Attenuation* below). As for every DTG credential, the issuer's [[ref: correlation scope]] is declared rather than encoded in the identifier; see [Correlation Scope](#correlation-scope)
- `issuerScope` (string, REQUIRED): `pairwise`, `directed` or `public`, per [Base Structure](#base-structure); `public` where the issuer is the governing party, and the holder's own declaration on an attenuated VAC
- `credentialSubject` (object, REQUIRED):
  - `id` (string, REQUIRED): DID of the party receiving the authority
  - `authority` (object, REQUIRED):
    - `scope` (string, REQUIRED): the DID or URI the authority applies to. A verifier MUST reject a VAC whose `scope` does not match the resource being accessed; scope matching is exact unless the governing party publishes a containment rule.
    - `actions` (array of strings, REQUIRED): the permitted actions, drawn from a vocabulary the governing party defines. MUST NOT be empty — an empty array is not a wildcard, and a verifier MUST treat it as conferring nothing. Action strings are compared as exact, case-sensitive strings; a verifier MUST NOT infer that one action implies another (`"admin"` does not grant `"write"` unless the governing party's VAC says both).
    - `parent` (string, OPTIONAL): the digest of the VAC this one was attenuated from, encoded as specified in [Digest Encoding](#digest-encoding). Absent means this VAC was issued directly by the governing party.
    - `maxAttenuation` (integer, OPTIONAL): the number of further attenuations permitted below this VAC. `0` prohibits attenuating it at all. When absent, attenuation is permitted as far as the maximum chain depth allows. This is the opposite default from the [[ref: VDC]]'s `maxDepth`, which prohibits re-delegation unless it is set; the field is named differently for that reason. See [Attenuation](#attenuation).
  - `purposes` (object, OPTIONAL): what the subject may use content it obtains under this authority **for** — its purposes of use. Exactly one of `{"scope": "any"}` or `{"scope": "listed", "purposes": [...]}`, the list non-empty and naming each purpose once. Absent means `any`. See [Purposes of Use](#purposes-of-use).
- `validUntil` (string, REQUIRED): ISO 8601 datetime (`expirationDate` in v1.1). Unlike the base structure, `validUntil` is REQUIRED for a VAC, as it is for a [[ref: VDC]] and for a reason the VAC feels more sharply: nothing about the subject's current standing is consulted when a VAC is verified, so authority that does not expire is authority nobody can withdraw by waiting. Expiry is also the one withdrawal mechanism that costs a verifier no network access; see [Withdrawal](#withdrawal).
- `credentialStatus` (object, CONDITIONAL): a W3C VC status mechanism through which a verifier can determine whether this VAC has been revoked. A VAC MUST carry `credentialStatus` where its validity period exceeds the freshness window the party governing the scope defines for authority at that scope, and MAY omit it otherwise. The status mechanism is determined by that governing party. See [Withdrawal](#withdrawal).

**Example (a member granted write access to a shared resource):**

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://registry.trustoverip.org/dtg/context/v1"
  ],
  "type": ["VerifiableCredential", "DTGCredential", "AuthorityCredential"],
  "issuer": "did:webvh:z6Mkw...:example.com:rooms:7f3a",
  "issuerScope": "public",
  "validFrom": "2026-01-06T10:00:00Z",
  "validUntil": "2026-07-06T10:00:00Z",
  "credentialStatus": {
    "id": "https://example.com/rooms/7f3a/status/1#284",
    "type": "BitstringStatusListEntry",
    "statusPurpose": "revocation",
    "statusListIndex": "284",
    "statusListCredential": "https://example.com/rooms/7f3a/status/1"
  },
  "credentialSubject": {
    "id": "did:key:z6MkpTHR8VNs...",
    "authority": {
      "scope": "did:webvh:z6Mkw...:example.com:rooms:7f3a",
      "actions": ["read", "write", "curate"]
    }
  },
  "proof": { "//": "..." }
}
```

### Attenuation

A VAC holder MAY issue a further VAC conferring a **subset** of the authority they hold, without involving the governing party. This is what allows a party to equip an agent, a device, or a short-lived session with only the authority that task requires, rather than lending it their own.

**Attenuation is permitted by default; re-delegation is not.** A [[ref: VDC]] forbids re-delegation unless its `maxDepth` explicitly authorises it, and this section takes the opposite default deliberately. Extending the two chains does different things. A further delegation adds a party who may act **in the principal's name**, so the principal must keep the register of who can speak for it, and a delegate that needs help can ask the principal for a fresh root delegation; failing closed costs little. A further attenuation only narrows, and its subject acts **as itself**, so nothing new is attributed to the governing party or to the attenuating holder. More to the point, forbidding attenuation does not stop a holder equipping an agent. It makes them lend their own key instead — which confers everything they hold rather than a subset, lasts as long as their own authority does, and is indistinguishable to a verifier from the holder acting in person. Attenuation is the safer of the two things a holder will actually do, and a default that pushed holders toward the other would buy nothing.

**A governing party can still forbid it.** `authority.maxAttenuation` bounds how far a chain may extend below the VAC that carries it, and `0` forbids attenuation outright — for an action sensitive enough that the governing party wants to decide personally who holds it. A VAC attenuated from a parent bearing `maxAttenuation` *n* MUST NOT itself bear a `maxAttenuation` greater than *n* − 1, and a verifier MUST reject a chain in which any VAC lies more than *n* steps below an ancestor bearing `maxAttenuation` *n*. Any link MAY set a limit lower than its parent's, or set one where its parent set none; none may raise one. The effective limit on a chain is therefore the strictest that any of its links imposes, in keeping with attenuation never widening what it derives from.

An attenuated VAC:

- MUST set `issuer` to the `credentialSubject.id` of the VAC being attenuated — the attenuating holder's own DID. Only the party a VAC was issued to may attenuate it.
- MUST set `authority.parent` to the digest of the VAC being attenuated, encoded as specified in [Digest Encoding](#digest-encoding).
- MUST NOT confer any action absent from the parent's `actions`.
- MUST NOT specify a `validUntil` later than the parent's.
- MUST NOT widen `scope`.
- MUST NOT bear a `maxAttenuation` greater than one less than its parent's, where the parent carries one; and MUST NOT exist at all where the parent bears `0`.
- MUST NOT state `purposes` its parent does not grant; see [Purposes of Use](#purposes-of-use).
- SHOULD carry a `validUntil` short enough that expiry alone bounds the exposure. An attenuating holder is often a person, a device, or an agent rather than an operator of a status list, and may be unreachable at the moment its grant needs taking back; see [Withdrawal](#withdrawal).

**Verification.** A verifier presented with a VAC that carries `parent` MUST verify the entire chain to a VAC issued by the governing party, and MUST reject the chain if any link widens what its parent conferred, in actions, scope, or validity period, if any link's `issuer` is not the `credentialSubject.id` of its parent, if any link lies further below an ancestor than that ancestor's `maxAttenuation` permits, if any link states `purposes` wider than those of its parent (see [Purposes of Use](#purposes-of-use)), or if any link that carries `credentialStatus` has been revoked (see [Withdrawal](#withdrawal)). The second check is what gives the first its meaning: without it, a chain could cite a VAC its issuer never held, and "narrowing" would be satisfiable by anyone holding a copy of a governing party's VAC. A verifier that checks only the presented credential has verified nothing: attenuation is only a narrowing if somebody walks the chain.

**The holder presents the chain; the verifier does not fetch it.** A presentation carrying an attenuated VAC MUST include every VAC from the presented one up to and including the one issued by the governing party, and a verifier MUST reject a chain it cannot complete from the presentation alone.

`parent` is a digest rather than an identifier so that this is structural rather than merely required. A digest names nothing that can be fetched: verification cannot come to depend on network availability, a verifier cannot be induced to make a request against an address of the holder's choosing, and nobody who hosts an identifier learns when or how often a credential is used. Bearer-side presentation keeps verification offline, constant in its network behaviour, and free of that correlation channel. A digest also binds an attenuated VAC to the exact claims its issuer narrowed from: re-issuing a parent with different claims does not re-parent the VACs attenuated from the old one, while re-proofing it with identical claims leaves them undisturbed, because the digest excludes `proof` (see [Digest Encoding](#digest-encoding)).

**Chain depth is bounded.** A verifier MUST enforce a maximum chain depth and MUST NOT accept a chain of more than **8** VACs including the one issued by the governing party. Chain verification is linear in depth and runs on every presentation, so an unbounded chain is a denial-of-service vector against the verifier. The known uses need far less — a person attenuating to an agent is depth 2, and an agent attenuating to a sub-agent is depth 3 — so issuers SHOULD stay well below the ceiling, and a party finding itself near it should treat that as a signal the authority is being re-delegated further than intended.

This ceiling and `maxAttenuation` are different controls and a chain MUST satisfy both. The ceiling is a resource bound that every verifier enforces whether or not any issuer asked for it; `maxAttenuation` is a policy an issuer sets for its own grant. A chain of five under a root bearing `maxAttenuation` `2` is within the ceiling and still invalid.

**Who may hold derived authority.** A valid chain establishes that authority was narrowed by parties entitled to narrow it. It does not establish that the party now holding it is one the scope is willing to deal with: an attenuated VAC may name a subject the governing party has never encountered, and that subject acts as itself rather than in its attenuator's name. A governing party MAY require that the subject of an attenuated VAC independently qualify — hold a [[ref: VMC]] at the scope, or satisfy whatever the scope asks of any other actor — and a verifier enforcing such a policy MUST reject a chain whose subject does not, however well formed the chain is. This is the authority-side counterpart of the third check in [How a Delegation Composes with Authority](#how-a-delegation-composes-with-authority), and the reason a VAC and a [[ref: VMC]] stay separate credentials.

**Example (a member attenuating read-only, short-lived authority to their AI agent):**

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://registry.trustoverip.org/dtg/context/v2"
  ],
  "type": ["VerifiableCredential", "DTGCredential", "AuthorityCredential"],
  "issuer": "did:key:z6MkpTHR8VNs...",
  "issuerScope": "directed",
  "validFrom": "2026-01-06T10:00:00Z",
  "validUntil": "2026-01-06T14:00:00Z",
  "credentialSubject": {
    "id": "did:key:z6MkfR2aQ9Xv...",
    "authority": {
      "scope": "did:webvh:z6Mkw...:example.com:rooms:7f3a",
      "actions": ["read"],
      "parent": "zQmTmZDsQv1koUkjQe4BRskbks9dEt9wJ9sJmkrfREz5BQA",
      "maxAttenuation": 0
    },
    "purposes": { "scope": "listed", "purposes": ["taskExecution"] }
  },
  "proof": { "//": "..." }
}
```

The `parent` value above is the digest of the preceding example, computed as specified in [Digest Encoding](#digest-encoding). The preceding example states no `purposes`, so it grants `any`; this one narrows its agent to `taskExecution`, which `any` grants. A VAC stating `purposes` lists the context version that defines the member; see [Context Versions](#context-versions).

### Purposes of Use

`authority` says what the subject may do, and where. `purposes` says what for: the purposes for which the subject may use content it obtains by exercising that authority — a record it reads, a file it opens. A grant of `read` to an agent equipping it to complete a task has not thereby granted the same content for analytics, or for training a model on it. The member has the meaning the [VTI specification](https://trustoverip.github.io/dtgwg-vti-spec/) gives an access control entry's purposes (VTI-ACL-100 – VTI-ACL-110), so authority carried by a VAC and authority carried by an entry are narrowed the same way.

**Shape.** `purposes` is `{"scope": "any"}` or `{"scope": "listed", "purposes": [...]}`. The list MUST NOT be empty, and an empty list is not `any`: a VAC carrying one, or a `purposes` of any other shape, MUST be rejected. Each purpose is either a name registered in the VTI specification's purpose registry — `personalisation`, `taskExecution`, `analytics` and `modelTraining` at the time of writing — or an absolute IRI naming a purpose defined elsewhere, such as a purpose of the W3C Data Privacy Vocabulary. Purposes are compared as exact, case-sensitive strings, and a verifier MUST NOT treat a purpose it does not recognise as equal to any other: it grants only a request naming exactly that purpose.

**`any` never includes `modelTraining`.** Training, fine-tuning or evaluating a machine-learning model on content changes what the content can do after the authority ends: it outlives expiry, revocation and deletion in a form nobody can withdraw. That purpose is granted only by a VAC whose effective purposes name it. A VAC that states no `purposes` grants `any`, and so does not grant it.

**Purposes along a chain.** A link that states no `purposes` takes its parent's, and the root, where it states none, grants `any`. A link MUST NOT state purposes its parent does not grant: it MUST NOT state `any` beneath a parent whose effective purposes are a list, MUST NOT list a purpose its parent's list does not name, and MUST NOT list `modelTraining` unless its parent's effective purposes name it. A verifier MUST reject a chain in which any link violates this, as it rejects one that widens `actions`. The **effective purposes** of a chain are those of its presented VAC, so determined; a verifier reports them with the authority the chain confers.

**Verification.** Every operation a VAC authorizes that discloses content to its presenter is held to the chain's effective purposes, whether or not the chain states any: a chain stating none grants `any`, and `any` does not grant `modelTraining`. A verifier MUST refuse such an operation where the request names a purpose the effective purposes do not grant, and where the request names none and the effective purposes list more than one. Where they list exactly one, a request naming none is read as naming it; where they are `any`, a request naming none is served, its purpose unstated. The refusal discloses no content, and is distinguishable from a refusal of the authority itself. Which operations disclose content, how a request names its purpose, and what the verifier records are defined where the authority is exercised — for the VTI, in VTI-ACL-102 – VTI-ACL-106 and VTI-ACL-110 — rather than here.

A purpose is a declaration, not a proof: no verifier can see what a subject does with content once it has it. What the member makes possible is holding the subject to what was declared, and recording it at the moment it was declared. A governing party that wants an agent's use of content bounded states the purposes on the VAC it issues, or its holder states them on the link it attenuates to the agent; an agent's link that states none inherits its attenuator's.

### Invocation

**A VAC is not a bearer credential.** A verifier MUST NOT accept a party as holding the authority a VAC confers unless that party demonstrates control of the verification method associated with the `credentialSubject.id` of the presented VAC, at the time of the request. A VAC presented without such a demonstration is evidence that authority was conferred on somebody; it is not evidence that the party presenting it is that somebody.

This matters more here than for a [[ref: VDC]], because a VAC chain is presented in full on every use. A captured presentation is a captured chain, so a specification that let a holder be identified by possession alone would make every verifier a distribution point for the authority it was shown. It is also what [Relationship to Capability Models](#relationship-to-capability-models) already claims of this section: the mechanics the VDC borrows are attenuation-only derivation, chains resolving to a recognized root, **and binding to a demonstration of key control at invocation**. The VAC applied the first two and left the third unsaid.

**There is no second party check, and no field naming one.** An earlier draft of the VAC carried an OPTIONAL `audience` naming the DID that must present the credential. The rule above makes it redundant: the presenter must be the subject, so an `audience` either names that same subject and adds nothing, or names someone else and no presentation can ever satisfy both. It is removed rather than kept as a weaker second check. A VAC is bound to the party it was issued to by `credentialSubject.id`, and to the resource it may be used against by `scope`; naming an intended verifier as well would restrict where a presentation may be made, which is a question for the trust task rather than the credential. The verifier is still named, but in the demonstration of control rather than the VAC, as the next paragraph requires.

**The demonstration is bound to the request.** A verifier MUST NOT accept a demonstration of control under this section unless it satisfies the four properties stated for a VDC in [Invocation Binding](#invocation-binding) — freshness, audience, act, and credential — with the act being the action requested at the scope, and the credential digest being that of the presented VAC. A captured presentation is a captured chain, so a demonstration that could be replayed, or presented to a second verifier, would give whoever captured it the whole of what the chain confers.

**Only the presented VAC's subject demonstrates anything.** The parties named in the links above it are not present and are not asked for anything. Requiring otherwise would defeat attenuation, whose whole purpose is that the party who attenuated is not in the loop when its agent acts.

This section states only what a verifier MUST have established. How the demonstration is requested and carried is part of the trust task in which the authority is exercised, and is defined by the planned DTG Core Trust Task Protocols specification, as it is for a VDC (see [Invocation Binding](#invocation-binding)).

### Withdrawal

A VAC is withdrawn in one of two ways: it expires, or its issuer revokes it. There is no third. A [[ref: VDC]] has a remedy a VAC does not — its verifier re-asks the permission question of the delegator at the time of the act, so withdrawing the delegator's own authority stops every delegate at once without touching a single credential. A VAC *is* that answer rather than a pointer to it: nothing about the subject's current standing is consulted at verification, and an authority that can neither expire nor be revoked cannot be taken back at all.

**Expiry is the primary mechanism.** `validUntil` is REQUIRED on every VAC, and issuers SHOULD set it no later than the purpose requires. Expiry costs a verifier no network access, discloses nothing to anyone, and cannot fail open or closed, so it is the only withdrawal mechanism that survives the offline verification this section is built around. A governing party that wants authority it can take back quickly issues it for a short period and re-issues it, rather than issuing it for a year and relying on a status list to undo it.

**Revocation covers what expiry cannot.** Where authority must be withdrawn before it expires — a member leaves, a device is lost, an agent misbehaves — the issuer revokes the VAC through the `credentialStatus` it carries. Only the issuer of a VAC can revoke it: an attenuating holder revokes what it issued, the party governing the scope revokes what it issued, and neither can revoke the other's directly.

**Verification.** A verifier MUST check the status of every VAC in a chain that carries `credentialStatus`, and MUST reject the chain if any of them has been revoked. A VAC that carries none is evaluated on its validity period alone, and its absence is not a defect; a governing party MAY require `credentialStatus` for a class of authority at its scope, in which case a verifier enforcing that policy MUST reject a VAC that omits it. This keeps the network cost of verification proportional to what a chain actually claims: short-lived attenuations under a long-lived root cost one status check between them, and a chain whose every link is short-lived costs none.

**Revocation cascades.** A VAC confers no more than the VAC it was attenuated from, so revoking a VAC withdraws every VAC attenuated from it, transitively, whether or not the revoking issuer knows those derivations exist. This is what makes attenuation safe to permit without the governing party's involvement: a governing party that revokes its own grant withdraws the whole tree beneath it in a single act, and needs no register of what its holder went on to issue. It also means an attenuator's grants die with its own — a holder whose authority is revoked cannot leave a working agent behind it.

**A revoked parent is not always visible, and that is the trade.** A verifier presented with a chain whose root carries `credentialStatus` learns that the root was revoked and rejects the chain. A verifier presented with a chain whose links carry none learns nothing beyond their validity periods, and will accept an attenuation whose parent was revoked an hour ago. Offline verification bounds that exposure rather than removing it, and what bounds it is the shortest `validUntil` in the chain. Holders attenuating authority SHOULD keep that value as short as the task allows for this reason, and a governing party that cannot tolerate the gap SHOULD require `credentialStatus` on the VACs it issues, together with a freshness window short enough to close it.

### Authority is not delegation

A VAC authorizes its subject to act **in their own name**, within a scope. It does not authorize acting *on behalf of* another party, and a verifier MUST NOT read it as doing so. The two are separate questions — *may this party do this here?* and *may this party stand in for that one?* — and answering both with one credential means a verifier cannot tell which it has been shown.

> **Editor's note — the `actions` vocabulary is deliberately open, and that has a cost.** Each governing party defines its own action strings, which is what lets a room, a community and a service each grant what makes sense for it without a registry negotiating between them. The cost is that `"write"` issued by one governing party carries no defined relationship to `"write"` issued by another: the strings are only meaningful within the scope that issued them, and a verifier that generalises across scopes is reading something the specification does not say. That is tolerable while authority is checked by the party governing the scope, which is the case this specification describes. It would need revisiting if VACs are ever expected to be interpreted across governance boundaries — a shared core vocabulary with room for extension is the obvious answer, and is deliberately not attempted here.

### Relationship to the VDC

The [[ref: VDC]] and the VAC draw the same line from opposite sides. A VDC establishes that one party may act *in another's name*; it never supplies authority, and the verifier re-asks the permission question of the delegator, live, at the time of the act (see [How a Delegation Composes with Authority](#how-a-delegation-composes-with-authority)). A VAC answers that question: it is the credential a delegator can hold that check 2 of that section looks for. The two compose — the reach of a delegated act is the intersection of what the VDC appoints the delegate for and what the delegator's own authority covers — and neither substitutes for the other. A verifier MUST NOT read an attenuated VAC as an appointment to act in the attenuator's name, nor a VDC as conferring any of the delegator's authority on the delegate.

They also differ in what they ask of a verifier. A VAC chain is precommitted: every link only narrows what its parent fixed, the holder presents the whole chain, and a verifier reaches the network only for those links that carry `credentialStatus` (see [Withdrawal](#withdrawal)). A VDC is live by design: the permission question is answered at invocation against the delegator's current standing, so withdrawing the delegator's own authority stops every delegate at once without touching a single VDC. Folding one into the other would give up whichever of those properties the merged credential lacked.

**Which one an agent's grant is.** A person equipping an AI agent could, on the face of it, do either, and the test in [Delegation and Authority](#delegation-and-authority) — whose name is the act in? — decides it. The agent example above is a VAC because the agent is to act **as itself**: the room records the agent as the actor, the agent answers for its acts, and the chain records only who equipped it — that is provenance of its authority, not attribution of its acts. The person's own VAC is the ceiling the chain narrows from, and nothing else of the person's travels with it: authority is not membership, and an agent acting under a VAC is credited with nothing a [[ref: PHC]] or a [[ref: VMC]] attests about its principal. If instead the room needs the act attributed to the person — the person is answerable for it, and the record should say the person acted, through an agent — the person issues a VDC, the agent presents it, and the agent's reach is whatever the person may itself do. Which of the two a governing party admits for agents is a governance determination; that a verifier can always tell which it has been shown is what keeping them as separate credentials buys.

### Authority and membership are separate credentials

A VAC does not attest membership and MUST NOT be accepted as evidence of it; a [[ref: VMC]] does not confer authority and MUST NOT be accepted as evidence of that. Keeping them separate lets a governing party change what a member may do without touching the membership edge, and lets a holder prove authority without proving which member they are.

Where a verifier requires **both** — that the presenter is a member *and* holds authority — and the presentation is a zero-knowledge proof that withholds the subject identifier, the presentation MUST include a proof that both credentials share the same subject. Without it, two parties may pool credentials: one contributes membership, the other contributes authority, and the combination verifies as a single party holding both. See [Zero-Knowledge and Selective Disclosure](#zero-knowledge-and-selective-disclosure).

## Trust Task Context Binding

This section is normative.

DTG credentials are frequently issued during broader multi-step exchanges — [trust tasks](https://glossary.trustoverip.org/#term:trust-tasks) carried out through ceremonies governed by a [[ref: VTC]] or [[ref: VTN]]. A credential exchanged inside such a ceremony can be cryptographically valid as an artifact while still being insufficient evidence that the ceremony reached its intended terminal state. This section defines the mechanism that prevents such credentials from escaping their task context and being misinterpreted.

### Credentials versus Trust Task Artifacts

*This subsection is informative.*

The boundary between this specification and the [Trust Tasks specification](https://trustoverip.github.io/dtgwg-trust-tasks-spec/) is drawn by the following test:

- A **credential** is a durable claim about the graph that is true standing alone (e.g., VRC, VMC, VPC). It lives on after the exchange in which it was issued.
- An **artifact** is a work-product of a trust task (intermediate or completion), only meaningful within its exchange. It is carried as a Trust Task document, correlated by a shared `threadId`, with its terminal state expressed at the trust task layer — not as a new credential type.

**Test for any new thing:** true outside the exchange? → credential. Only meaningful inside? → artifact.

Every credential type in this specification passes the credential side of this test, and a [[ref: VSC]] predicate profile is admitted only if its predicate does too: a statement meaningful only inside an exchange is an artifact, not a profile (see [Predicate Profiles](#predicate-profiles)). The [[ref: VDC]] is the boundary case that most clearly illustrates it: the delegation grant is durable and passes, while the invocation of a delegation does not and is left to the trust task layer (see [Grant and Invocation](#grant-and-invocation)). Outcome evidence — the Trust Task documents that show a cited exchange completed — and the checks that pair it with a credential are defined by the Trust Tasks specification in [Evidence That a Cited Exchange Completed](https://trustoverip.github.io/dtgwg-trust-tasks-spec/#evidence-that-a-cited-exchange-completed), not by this specification.

> **Minimum compatible version:** Per [Specification Versioning](#specification-versioning), this section states the minimum Document Status of the companion trust task specification required for conformance with the `taskContext` binding mechanism defined below. As of this release, that is Document Status `0.4.0` of the [Trust Tasks specification](https://github.com/trustoverip/dtgwg-trust-tasks-spec), currently a Working Draft — the version at which that specification defined how an external citation, such as this one, names and binds the document it cites — for [The `taskContext` Property](#the-taskcontext-property) and [The `taskDigestMultibase` Property](#the-taskdigestmultibase-property); and, for [Outcome Interpretability](#outcome-interpretability), the first Document Status of that specification that defines outcome evidence for a cited exchange.
>
> **Editor's note:** the second minimum is pending. The definition of outcome evidence is proposed for the Trust Tasks specification and not yet released; this note records its Document Status once it is.

### The `taskContext` Property

A credential whose meaning depends on a trust task completing MUST carry a `taskContext` property naming the exchange that attests it. Its value is the `id` of that exchange's initiating document; where exchanges nest, it names the innermost exchange that attests the event. Both rules are the Trust Tasks specification's, stated in [Naming an Exchange from Outside the Framework](https://trustoverip.github.io/dtgwg-trust-tasks-spec/#naming-an-exchange-from-outside-the-framework). The value is not the exchange's `threadId`: that specification permits an initiator to mint a `threadId` unrelated to its `id`, and does not require a `threadId` to be unique, whereas a document's `id` is. This requirement is a property of the credential type, not a per-issuer choice:

- For credential types where this specification marks `taskContext` as REQUIRED, and for [[ref: VSC]] predicate profiles that require it, issuers MUST include it.
- For all other DTG credential types, `taskContext` is OPTIONAL.
- A DTG credential without a `taskContext` property MUST be interpretable standing alone, independent of any exchange.

> **Editor's note:** `taskContext` and `taskDigestMultibase` have the same values on every presentation of a credential, so they link those presentations even where everything else about the credential is proven in zero knowledge. A committed form of the citation, which the holder opens in proof against the exchange a verifier already holds, is under consideration. It would be carried beside these two properties, or by a profile replacing them; nothing here depends on it.

### The `taskDigestMultibase` Property

An `id` names a document without binding anything to it: anyone can write a different document carrying the same `id`, and a verifier pairing a credential with that document by `id` alone would accept evidence of a different event. A credential that carries `taskContext` because its credential type or profile requires it therefore MUST also carry `taskDigestMultibase`, whose value is the task digest of the document `taskContext` names, computed as the Trust Tasks specification defines in [Binding a Citation to the Document It Names](https://trustoverip.github.io/dtgwg-trust-tasks-spec/#binding-a-citation-to-the-document-it-names). Where `taskContext` is OPTIONAL and present, `taskDigestMultibase` SHOULD be present with it. The digest is taken over that document with its top-level `proof` removed, so it has one value whether or not the document was signed.

### Outcome Interpretability

A verifier MUST NOT interpret a `taskContext`-bearing credential as proof that the associated trust task or ceremony completed unless it also holds matching outcome evidence and has verified it. Outcome evidence, and the checks that pair it with the exchange a credential cites, are defined by the Trust Tasks specification in [Evidence That a Cited Exchange Completed](https://trustoverip.github.io/dtgwg-trust-tasks-spec/#evidence-that-a-cited-exchange-completed); a verifier MUST apply those checks, taking `taskContext` and `taskDigestMultibase` as the citation.

A holder presenting a `taskContext`-bearing credential as evidence that the task completed MUST include that outcome evidence with the presentation. A verifier that does not receive matching outcome evidence MUST treat the credential as not evidencing completion, whether or not such evidence exists elsewhere; the credential is otherwise unaffected. What a relying party may conclude from the credential and its outcome evidence together, across the rest of an interaction, is governed by the composition requirements of the [Verifiable Trust Infrastructure specification](https://trustoverip.github.io/dtgwg-vti-spec/).

## Supporting Concepts

*This section is informative.*

### Personhood Credentials (PHC)

A [[ref: PHC]] is the community-issued [[ref: VMC]] (the membership grant) issued by a [[ref: VTC]] whose governance enforces:

- Real human personhood
- Exactly one membership per person

No additional schema fields are required. PHC status is determined by governance and trust registries, not by credential structure. Issuers may optionally add `"PersonhoodCredential"` to the `type` array as a non-authoritative hint.

A grant is a PHC whether or not the member has acknowledged it. The member may present an unacknowledged grant as evidence of their own membership under the presentation rule in [Membership Edge Completion](#membership-edge-completion); the acknowledgement gates only the community's ability to assert that membership to others. "Exactly one membership per person" is counted over grants, and is enforced by governance rather than by credential structure.

**Example:**

```json
{
  "type": [
    "VerifiableCredential",
    "DTGCredential",
    "MembershipCredential",
    "PersonhoodCredential"
  ],
  "issuer": "did:webvh:QmRfN7pKwEbTs2LcMqDh...:government-idv.example",
  "credentialSubject": {
    "id": "did:key:z6MkpTHR8VNs..."
  }
}
```

### Trust Registries

- **Authoritative source** for roles ([[ref: initiator]], [trust anchor](https://glossary.trustoverip.org/#term:trust-anchor), member, [[ref: IDVP]], etc.)
- Map DIDs to roles and policies
- Determine acceptable issuers
- Schema and APIs out of scope for this specification
- Handle revocations, etc.

### Identity Verification Credentials (IDVC)

- [[ref: IDVCs]] are **not** `DTGCredential` subtypes
- Any W3C VC satisfying a VTC/VTN's identity-proofing requirements
- Issuers, assurance levels, and requirements governed by VTC/VTN policy and trust registries

### Zero-Knowledge and Selective Disclosure

- The zero-knowledge constructions below are not bound to a particular presentation mechanism (BBS+, SD-JWT-VC, etc.). A credential's `proof` secures the credential itself ([Base Structure](#base-structure)); a credential that must also support selective disclosure carries the mechanism that provides it in addition to that proof, as its governing framework determines
- Two ZKP constructions are defined for proving relationships: the [Pairwise Zero-Knowledge Proof](#pairwise-zero-knowledge-proof) (available to any two VRC holders) and the [Community-Anchored Zero-Knowledge Proof](#community-anchored-zero-knowledge-proof) (available when both parties hold VMCs from the same community)
- Schemas are kept simple to enable common predicates:
  - "Holder has valid community-issued VMC from recognized VTC"
  - "Issuer is authorized member"
  - "Two distinct VRCs exist"
  - "Holder has a valid, unrevoked delegation to act in the name of a member of a recognized VTC, covering act X"
  - "This delegation chain is valid: each scope nests in its parent's, depth is bounded, expiry is monotone, and the root is issued by a member of a recognized VTC" — without disclosing the chain
  - "Holder holds a VAC conferring action X at scope S, and its chain is valid and unrevoked: each link is issued by its parent's subject, narrows its parent, no link is revoked, depth is within every limit its links set, and the root is issued by the party governing S" — without disclosing the chain
  - "Two credentials presented together share a subject" — required by [Authority and membership are separate credentials](#authority-and-membership-are-separate-credentials) whenever membership and authority are both proven with the subject withheld
  - "Holder holds a statement credential from an issuer in set S, under predicate P, about the holder" — one construction covers every [[ref: VSC]] predicate profile, since all share one shape
- Detailed ZK protocols and registry-ZK interactions are left to the ZKP task force; what that work is blocked on, and what holds until it lands, is set out below

> **Editor's note — what is waiting on the ZKP task force.** The predicates above are requirements on the schemas rather than constructions. This specification fixes what must be *provable* and leaves *how* to the ZK protocol work, so the list should not be read as describing machinery that exists today.
>
> Four of those predicates rest on one primitive no DTG specification yet defines: a proof that two credentials, or two identifiers, are under **common control**, without disclosing either. It carries:
>
> - the [Community-Anchored Zero-Knowledge Proof](#community-anchored-zero-knowledge-proof), wherever a party's VMC identifier and its VRC identifier differ;
> - the shared-subject requirement of [Authority and membership are separate credentials](#authority-and-membership-are-separate-credentials), which exists precisely to stop two parties pooling one's membership with the other's authority;
> - proving a [[ref: VDC]] chain valid without disclosing it, per [Delegation Chains](#delegation-chains);
> - proving a [[ref: VAC]] chain valid without disclosing it, per [Attenuation](#attenuation).
>
> [Correlation Scope](#correlation-scope) makes the first of these the ordinary case rather than an edge case. A member who declares `pairwise` toward their community and `pairwise` toward a counterparty holds two identifiers that differ by construction, so a community-anchored proof must cross them rather than read one identifier out of both credentials.
>
> Separately, the `salt` every credential carries (see [Salting](#salting)) stops a digest-valued member being reversed by enumeration, but a salted digest is still a stable value that links presentations of the credential carrying it, and a [[ref: VSC]]'s `predicate` stays enumerable. Hiding either is cross-cutting work with the same task force.
>
> The [ZKP task force](https://github.com/trustoverip/dtgwg-zkp-spec)'s work on these is visible in its working draft and construction catalogue, where records for common control, community-anchored composition, delegation chains and blinded binders bear on the dependencies above. That work is proposed rather than merged, and a catalogue record is a statement, its witness requirements, and the open questions around it, not a completed proof; the shared-subject and VAC-chain cases in particular still need their own mapping and evidence rather than inheriting one because common control appears in the catalogue. Glossary cross-references will follow once that specification is merged and its terms are published.
>
> **What holds until this work lands.** Nothing in this specification is unverifiable in the meantime: every requirement here can be checked by presenting the credentials themselves, which is what a holder must do today to satisfy any predicate above. The cost is privacy rather than correctness, and it falls hardest where a chain is involved, because the disclosure boundary is the whole chain rather than the credential presented (see [Privacy Considerations](#privacy-considerations) item 13). Implementations should not defer shipping a rule of this specification on the grounds that its zero-knowledge form is unspecified.

## Security Considerations

*This section is informative.*

### Every credential

1. **Proof verification.** Verifiers must cryptographically verify the `proof` of every DTG credential, including resolution of the issuer's DID and validation of the verification method, before relying on any claim in the credential.
2. **Validity period and revocation enforcement.** Verifiers must reject credentials outside their `validFrom`/`validUntil` window (or v1.1 equivalents). Where a credential carries `credentialStatus`, verifiers must check it within the freshness window the governing party defines, and should consult the governing trust registry or governance framework for that window and for whether status is required at all: the registry is where the policy lives, and the credential is where the status lives. See [Withdrawal](#withdrawal) for VACs and the `credentialStatus` rule of [VDC (Verifiable Delegation Credential)](#vdc-verifiable-delegation-credential) for VDCs.
3. **Issuer authorization.** A cryptographically valid credential is not necessarily an authorized one. Verifiers must evaluate whether the issuer is authorized for the claimed role (e.g., a community-issued VMC's issuer being a recognized VTC, a member-issued VMC's issuer being the subject of the grant it acknowledges, a VIC issuer being permitted to invite) using the applicable trust registry or governance framework.
4. **Key compromise.** Compromise of the private key controlling any DID used in a DTG credential (issuer or subject) undermines all credentials anchored to it. Key rotation and revocation procedures are governed by the applicable DID methods and trust registries.
5. **Context collapse.** A credential presented outside the trust task exchange in which it was issued may be misinterpreted as evidence of a completed ceremony. The requirements of [Trust Task Context Binding](#trust-task-context-binding) exist to prevent this class of attack and must be enforced by verifiers.
6. **Digest integrity.** A verifier relying on a [[ref: VSC]]'s `object.digestMultibase` — a VWC's binding to a specific edge, for instance — must have the referenced credential available, recompute the digest over its JCS (RFC 8785) canonical form with the top-level `proof` member removed, and confirm it matches — comparing decoded digest bytes rather than encoded strings, as set out in [Digest Encoding](#digest-encoding). A mismatch invalidates the statement. Without the referenced credential in hand, the digest cannot be resolved to a credential, and a VWC should not be treated as evidence of which edge was witnessed. The same requirement applies to the `digestMultibase` that a member-issued VMC carries of the community-issued VMC it acknowledges, to a VDC's `parent` and `accepts`, and to a VAC's `authority.parent`: a mismatch invalidates the acknowledgement, the derivation, or the attenuation. The same discipline applies to `taskDigestMultibase`, recomputed over the document `taskContext` names as [The `taskDigestMultibase` Property](#the-taskdigestmultibase-property) sets out.
7. **Predicate acceptance.** A [[ref: VSC]] whose signature and status verify is not thereby meaningful. A verifier must apply [Predicate Handling](#predicate-handling): reject any predicate it has not been configured to accept, never infer meaning from a predicate's spelling or from a published equivalence, and never draw a conclusion a profile does not state ([What Verification Establishes](#what-verification-establishes)). A well-formed statement under an unrecognized predicate is the intended shape of an attack that names authority, membership, or personhood in a string.
8. **Context integrity.** The DTG context feeds canonicalization under any proof suite that expands JSON-LD, so a verifier holding different context bytes from the issuer computes a different signature input. Verifiers should bundle the context and check it against the digest in [Context Versions](#context-versions) rather than fetching it, and should treat a credential listing an unrecognized DTG context version as one they cannot verify.

### Membership and invitation

8. **Unconsented membership assertion.** A community-issued VMC alone does not establish that the named entity agreed to be a member, since a community can issue one without that party's involvement. Verifiers evaluating a membership claim made by anyone other than the member should require the member-issued VMC of the pair, per [Membership Edge Completion](#membership-edge-completion).
9. **Replay of invitation credentials.** VICs should be issued with short validity periods and should be treated as single-use by the accepting [[ref: VTA]]/[[ref: PEP]], to prevent replay of an intercepted invitation.

### Delegation (VDC)

10. **Misreading a VDC as a claim (VDC).** A [[ref: VDC]] establishes representation rather than asserting a fact, so a verifier that evaluates it with the logic it applies to the other DTG credentials will accept a party as standing in for another without having bounded what that party may then do. Verifiers must apply the scope, chain, and invocation requirements of [VDC (Verifiable Delegation Credential)](#vdc-verifiable-delegation-credential) in full, and must not accept a syntactically valid VDC as representation for anything outside its `scope`.
11. **Treating a delegation as a permission (VDC).** A VDC establishes that the delegate may act in the delegator's name; it says nothing about whether the act requested is one the delegator could perform. A verifier that treats a valid VDC as sufficient grounds to proceed lets a delegate do in the delegator's name what the delegator could not do itself, and a verifier that evaluates the delegate's own permissions instead of the delegator's answers the wrong question entirely. The checks are independent and must each be made, as set out in [How a Delegation Composes with Authority](#how-a-delegation-composes-with-authority).
12. **Delegation chain escalation (VDC).** Re-delegation that broadens scope, extends validity beyond the parent, or exceeds the permitted depth converts a narrow appointment into a wide one. Verifiers must evaluate every VDC in a chain, not only the one presented, and must reject any chain that does not resolve to a root delegation issued by the principal in whose name the acts would be performed. Two further checks close the remaining routes. A link must be issued by its parent's delegate: otherwise anyone holding a copy of a grant that permits re-delegation can derive an appointment from it, needing only a willing party — possibly itself — to accept. And the chain must not exceed the ceiling in [Delegation Chains](#delegation-chains) whatever its `maxDepth` values say, because those are chosen by issuers and a hostile root can choose a large one to make verification expensive.
13. **Delegation revocation latency (VDC).** An appointment already made is withdrawn either by letting it expire or by revoking it, and the usefulness of revocation is bounded by how recently the verifier checked: a verifier holding a cached status accepts an act performed after revocation, and a verifier that fails hard on an unreachable status endpoint turns the issuer's outage into its own. Delegators should keep `validUntil` as short as the delegated purpose allows, so that expiry gives a bounded and stated exposure window; where a VDC carries `credentialStatus`, verifiers should check it within the freshness window defined by the governing VTC or VTN.
14. **Bearer use of a VDC.** A VDC that is presented without a demonstration of key control by the delegate proves only that a delegation exists. Verifiers must enforce [Invocation Binding](#invocation-binding); otherwise a captured VDC is usable by whoever holds a copy of it. A demonstration of key control is itself capturable: one that is not fresh can be replayed, one that does not name its verifier can be forwarded to another, and one that does not name its act or its credential can be reused for a different act or a different delegation held by the same key. The four properties in that section are each needed to close one of these.
15. **Personhood laundering via delegation.** A [[ref: PHC]] asserts that its holder is a real person with exactly one membership. Because a delegate's acts are attributable to the delegator, a verifier that cannot distinguish the two may credit an agent with its principal's personhood, and may credit several agents of one person as several people. Verifiers must treat an act performed under a VDC as an act by the delegate in the delegator's name — never as an act by the delegator in person — and communities whose governance depends on personhood should state whether delegated acts are recognized at all.

### Authority (VAC)

16. **Authority chain verification.** A [[ref: VAC]] carrying `authority.parent` confers nothing on its own. Verifiers must verify every link to a VAC issued by the party governing the scope, and reject the chain if any link widens the actions, scope, or validity period its parent conferred, is issued by a party other than its parent's subject, or lies further below an ancestor than that ancestor's `maxAttenuation` permits. Verifying only the presented credential accepts a self-issued grant of arbitrary authority.
17. **Chain resolution is bearer-side by design.** `authority.parent` is a digest, so it names nothing a verifier could fetch: every link comes from the presentation, and a chain that cannot be completed from it is rejected. A resolvable reference in its place would make verification depend on network availability, expose the verifier to server-side request forgery against an address the holder chooses, and signal credential use to whoever hosts the identifier.
18. **Chain depth is a denial-of-service surface.** Verification is linear in depth and runs on every presentation, so the maximum-depth rule is a resource bound, not a stylistic one.
19. **Credential pooling under zero-knowledge presentation.** Where membership and authority are proven together with the subject identifier withheld, a verifier must require proof that both credentials share a subject. Otherwise two parties can combine one's membership with the other's authority and present as a single party holding both.
20. **Authority revocation latency (VAC).** A VAC is the answer to the permission question rather than a pointer to it, so nothing about the subject's current standing is consulted at verification and expiry or revocation are the only ways authority is taken back. The usefulness of revocation is bounded by how recently the verifier checked: a verifier holding a cached status accepts an act performed after revocation, and one that fails hard on an unreachable status endpoint turns the issuer's outage into a denial of the scope it governs. Issuers should keep `validUntil` as short as the purpose allows, so that expiry gives a bounded and stated exposure window even where status is unavailable, and governing parties should state the freshness window within which a status check must have been made.
21. **Bearer use of a VAC.** A VAC presented without a demonstration of key control by its subject proves only that authority was conferred on someone. Because a chain is presented in full on every use, a captured presentation is a captured chain, and a verifier that accepts possession as identification lets whoever captured it exercise the whole of what the chain confers. Verifiers must enforce [Invocation](#invocation); a VAC names no second party whose presentation would be accepted instead, so a verifier that skips the key-control demonstration has no weaker check to fall back on. The demonstration must also be bound to its request, as item 14 sets out for a VDC: a replayable or forwardable demonstration attached to a captured chain is as good as no demonstration.
22. **Revocation cascades down a chain, and is invisible where status is absent (VAC).** Revoking a VAC withdraws everything attenuated from it, which is what lets a governing party withdraw derivations it never saw. The reverse is the exposure: a verifier presented with a chain whose links carry no `credentialStatus` cannot learn that an ancestor was revoked, and will accept an attenuation until the shortest `validUntil` in the chain expires. Holders attenuating authority should keep that period short, and a governing party that cannot tolerate the gap should require status on the VACs it issues.
23. **Purposes widened along a chain, or read as wider than stated (VAC).** A verifier that does not walk `purposes` down a chain accepts an agent's link stating `any` beneath a principal narrowed to a list, and one that reads an absent `purposes` as more than `any`, or `any` as including `modelTraining`, grants the one purpose whose consequences outlive the authority. Verifiers must apply [Purposes of Use](#purposes-of-use) to every link, and must not treat an unrecognised purpose as equal to a recognised one.
## Privacy Considerations

*This section is informative.*

### Identifiers and correlation

1. **Pairwise really means pairwise.** Reusing one identifier across counterparties creates exactly the correlation a `pairwise` declaration promises to avoid. As required in [Unilateral Relationship Identification](#unilateral-relationship-identification), such reuse is prohibited, and it also falsifies a declaration the controller made — which is the more useful thing for a verifier to be able to say. A controller who wants an identifier to reach more than one counterparty should declare `directed` and say so, rather than declare `pairwise` and reuse it.
2. **Intentional correlation via personas.** Correlation across relationships should occur only through a controller's deliberate assertion of a [[ref: persona]] (via a [[ref: VPC]]) or through an identifier its controller has deliberately declared `directed` or `public` — never as a side effect of credential structure.
3. **What a community does with a member's identifier.** A member's declared scope constrains the member's own disclosure and nothing else. A community that publishes a member directory, or that presents a member-issued [[ref: VMC]] to a third party, widens the exposure of an identifier the member may have declared `pairwise`. This is why a VTC is required to state its disclosure practice and to keep to it, and why a member's scope choice at join time is only as meaningful as that statement; see [A scope the controller cannot declare alone](#a-scope-the-controller-cannot-declare-alone).
4. **Correlation through the resolution layer.** Correlation does not require the credentials themselves. Where several of a party's narrow-scope identifiers resolve through common infrastructure — a shared web origin, a shared registry, or a shared set of DID log witnesses countersigning their updates — that infrastructure can associate identifiers that the credential structure was designed to keep apart, and can observe when each is used. Choosing a DID method for these is therefore a privacy decision as much as a key management one; see [DID Method Considerations](#did-method-considerations).

### Disclosure

5. **Minimal disclosure.** DTG credential schemas are intentionally minimal so that holders can satisfy common predicates (membership, relationship existence) using zero-knowledge or selective disclosure mechanisms without revealing underlying DIDs or credential contents.
6. **ZKPs by default.** Implementations should use ZKP presentation by default so that privacy preservation does not require any extra effort on behalf of users.
7. **Witness data.** The optional `witnessContext` of a [[ref: VWC]] may reveal information about where and when parties met. Issuers should include only what the witnessing purpose requires, and holders should be able to withhold `witnessContext` details when proving the attestation.
8. **The acknowledgement as a disclosure artifact.** A member-issued VMC is a signed, transferable credential naming both the member and the community, and it is held by the community. It exists so that a community cannot assert a membership it is unable to prove — but the same property lets the community prove that membership to a third party without the member's involvement, which a community-issued VMC alone did not allow. Whether it may is bounded by the disclosure practice the community published when the member joined, and a community that respects declared scope does not present the acknowledgement of a `pairwise` or `directed` member at all (see [A scope the controller cannot declare alone](#a-scope-the-controller-cannot-declare-alone)). Members should treat issuing an acknowledgement as a durable and delegable disclosure of the membership. The acknowledgement is issued from the same identifier the grant names as its subject, so the exposure it carries is the exposure of whatever scope the member chose for joining — a `pairwise` identifier confines it to this community, and a `directed` or `public` one carries the membership into every context that identifier reaches (see items 1 and 3). A member may also bound the disclosure with a short `validUntil` (see the editor's note in [Membership Edge Completion](#membership-edge-completion)). This specification defines no selective-disclosure or zero-knowledge form for the acknowledgement, so a community proving membership to a third party currently discloses the whole credential.
9. **Effective disclosure of an edge.** A declared scope constrains only the disclosure of the party who declared it. Each half of an edge is issued by its own party, under an identifier whose scope that party chose; neither party controls, and neither can necessarily discover, what the other does with its own half. An edge's effective disclosure is therefore the wider of its two halves' scopes, not the narrower: a correctly `pairwise` half is still correlated to a named party if the counterparty published the opposing half under a `directed` or `public` identifier. Implementations should compute the privacy of an edge over both halves, not from the half they issued, and should not represent a `pairwise` half as making the edge pairwise. The same reasoning applies to any joint presentation: what a set of credentials discloses together may exceed what any of them discloses alone.

### Delegation and authority chains

10. **Delegation correlation.** A [[ref: VDC]] links a delegator and a delegate, and every invocation of it exposes that link to the verifier. A VDC is presented to arbitrary verifiers, each of whom sees the delegator's identifier, so that identifier is known to a holder-chosen set by construction: delegators should issue VDCs from an identifier declared `directed` and scoped to the context in which the appointment will be exercised, rather than from a `public` identifier or from a `directed` one already used across contexts, so that a delegate's activity in one context does not correlate its principal's activity in another. The same applies on the delegate's side: a delegate holding appointments from several principals should accept each under a distinct identifier, since presenting two appointments under one `credentialSubject.id` links the two principals to the verifier without either having chosen it.
11. **Scope terms as identifiers.** The `scope` of a VDC is community-defined text that may be narrow enough to identify the delegator, the delegate, or the underlying arrangement. Issuers should choose scope vocabularies that are no more specific than the appointment requires, and holders should be able to prove scope containment in zero knowledge rather than disclosing the full `scope` array.
12. **Status lookups as a correlation surface.** A `credentialStatus` check is a live lookup: whoever hosts the status list learns which verifier checked which credential, and when. Herd privacy over the list's contents does not touch the fetch itself. This is why the VDC prefers short validity and re-issuance to status where the delegator is reachable, and why a governing VTC or VTN that requires status for a class of delegations should state the correlation it accepts in doing so.
13. **Chain disclosure.** Establishing representation under a derived VDC requires the verifier to see the whole chain up to the root, whose issuer is the principal. Selective disclosure over the leaf credential does not help, because the disclosure boundary is the chain, not the credential. Holders should expect a derived VDC to reveal its ancestry, and delegators should prefer single-hop appointments where the round trip to the principal is available. The same holds for an attenuated [[ref: VAC]], whose chain the holder presents in full: an agent presenting one discloses to every verifier the identifier of the party that equipped it.
14. **Status on a root gives back part of what bearer-side presentation bought.** A VAC chain is presented rather than fetched, so verifying one ordinarily tells its issuers nothing. Where the root carries `credentialStatus`, that changes for the root alone: whoever hosts its status list learns that a verifier checked it, and when, which for a chain of attenuations means the governing party observes the timing of activity by agents and devices it never issued to and cannot see. The exposure is one lookup for the whole chain rather than one per link, and it discloses timing rather than content — but it is the reason [Withdrawal](#withdrawal) prefers short validity to status wherever re-issuance is available, and a governing party that requires status should state the correlation it accepts in doing so, as item 12 requires of delegations.
## Governance Considerations

*This section is informative.*

This specification deliberately delegates most policy decisions to the governance frameworks of individual [[ref: VTCs]] and [[ref: VTNs]], consistent with the [ToIP Governance Metamodel](https://trustoverip.org/wp-content/uploads/ToIP-Governance-Metamodel-Specification-V1.0-2021-12-21.pdf):

1. Membership criteria, invitation policies, and identity-proofing requirements (including acceptable [[ref: IDVPs]] and [[ref: IDVCs]]) are defined by each community's governance framework and published via trust registries.
2. Whether a [[ref: VMC]] qualifies as a [[ref: PHC]] is a governance determination, not a schema property.
3. *Whether* member identifiers are disclosed beyond the [[ref: VTA]] is a governance determination; that a VTC **state** its answer, show it to a prospective member before they choose a scope, and **keep to it** for members who joined under it are normative requirements on the VTC as issuer, not governance options, because they decide whether a member's `pairwise` declaration remains truthful once the membership exists. A VTC may instead commit to respecting each member's declared scope. See [A scope the controller cannot declare alone](#a-scope-the-controller-cannot-declare-alone).
4. Predicate vocabularies beyond the profiles this specification defines, the endorsement vocabulary used under `dtg:endorses`, and the witnessing policies under which `dtg:witnessed` statements are issued, are defined by the governing VTC or VTN (see [Predicate Profiles](#predicate-profiles)). Which vocabularies a verifier accepts is likewise a governance decision, applied through the verifier's configuration.
5. Delegation scope vocabularies for [[ref: VDCs]], the status mechanism used for their revocation, the freshness window that determines when a VDC must carry `credentialStatus`, whether re-delegation is permitted for particular acts, and whether delegated acts are recognized at all where personhood is required, are defined by the governing VTC or VTN.
6. Whether a delegate must independently qualify — hold a [[ref: VMC]] of its own, or meet the same requirements as any other actor — before it may act in another's name is a governance determination, not a property of the VDC. A VDC establishes only that the appointment was made; see [How a Delegation Composes with Authority](#how-a-delegation-composes-with-authority).
7. Action vocabularies for [[ref: VACs]] at a scope, the status mechanism used for their revocation, the freshness window that determines when a VAC must carry `credentialStatus` and how recently a verifier must have checked it, and whether status is required outright for a class of authority, are defined by the party governing that scope — a VTC or VTN through its governance framework, or another [[ref: DTG node]] through whatever it publishes for the scope it governs. See [Withdrawal](#withdrawal).
8. Whether the subject of an attenuated [[ref: VAC]] must independently qualify — hold a [[ref: VMC]] at the scope, or meet whatever the scope asks of any other actor — before authority derived from another party's grant is honoured, is a governance determination rather than a property of the VAC. Attenuation establishes only that the authority was narrowed by someone entitled to narrow it; whether the party now holding it is one the scope will deal with is a separate question, and the counterpart of the same determination for delegates in item 6. See [Attenuation](#attenuation).
9. New credential types proposed by higher-layer trust task protocol specifications are expected to be coordinated between the DTGWG task forces responsible for credentials and trust tasks.
10. Which correlation scopes a VTC accepts for the subject of a member-issued [[ref: VRC]], and whether it admits subjects that are not members, are governance determinations; that a VTC publish them is what lets a counterparty determine admissibility before issuing its own half of an edge. See [Relationship Admissibility](#relationship-admissibility).

## Internationalization Considerations

*This section is informative.*

Human-readable values in DTG credentials (e.g., endorsement names, witness event names) are community-defined and may appear in any language. Predicate IRIs are identifiers rather than words: a vocabulary supplies human-readable names through `rdfs:label` values with language tags, and the IRI itself is required to be in Unicode Normalization Form C (see [Predicate Handling](#predicate-handling)). Detailed internationalization guidance will be completed before this specification advances beyond Working Draft status.

## Accessibility Considerations

*This section is informative.*

This specification defines data structures rather than user interfaces. Accessibility guidance for implementations presenting DTG credentials to users will be completed before this specification advances beyond Working Draft status.

## Conformance

This section is normative.

This specification defines normative requirements, using the keywords defined in [Requirements Language](#requirements-language), for the following conformance targets:

### Conformance Targets

1. **Issuers** — entities that issue DTG credentials. A conforming issuer MUST produce credentials that satisfy the [Base Structure](#base-structure) and the schema of the concrete credential type — for a [[ref: VSC]], including the constraints of its predicate's profile — including the `taskContext` requirements of [Trust Task Context Binding](#trust-task-context-binding). A conforming issuer MUST declare the [[ref: correlation scope]] of its identifier in `issuerScope` on every credential it issues and MUST satisfy the declaration requirements of [Correlation Scope](#correlation-scope); a conforming issuer that is a [[ref: VTC]] issuing [[ref: VMCs]] MUST also publish its member-identifier disclosure practice, ensure it is made available to prospective members, and keep to it, as [A scope the controller cannot declare alone](#a-scope-the-controller-cannot-declare-alone) requires.
2. **Holders** — entities that store and present DTG credentials. A conforming holder MUST present credentials without altering their contents and, when presenting a `taskContext`-bearing credential as evidence of task completion, MUST include matching outcome evidence with the presentation, as [Outcome Interpretability](#outcome-interpretability) requires.
3. **Verifiers** — entities that verify DTG credentials and presentations. A conforming verifier MUST implement the verification requirements of the [Security Considerations](#security-considerations) and the outcome interpretability rule of [Trust Task Context Binding](#trust-task-context-binding), and per [W3C Verifiable Credentials Version Support](#w3c-verifiable-credentials-version-support) MUST support W3C VC Data Model v2.0 verification and SHOULD accept and verify v1.1 credentials. A conforming verifier MUST reject a credential whose `issuerScope` is absent or invalid, as [Base Structure](#base-structure) requires, and MUST apply the verifier requirements of [Correlation Scope](#correlation-scope) to the declared scope. A verifier that accepts [[ref: VACs]] MUST additionally implement the chain verification rule of [Attenuation](#attenuation), the status-checking rule of [Withdrawal](#withdrawal), and the key-control rule of [Invocation](#invocation). A verifier that accepts [[ref: VSCs]] MUST additionally implement [Predicate Handling](#predicate-handling) and the bounds of [What Verification Establishes](#what-verification-establishes).

### Conformance Tests

Conformance test suites for this specification have not yet been defined and are expected to be developed as the specification matures toward Working Group Approved Deliverable status.

## References

### Normative References

- [W3C Verifiable Credentials Data Model v2.0](https://www.w3.org/TR/vc-data-model-2.0/)
- [W3C Verifiable Credentials Data Model v1.1](https://www.w3.org/TR/vc-data-model/)
- [W3C Decentralized Identifiers (DIDs) v1.0](https://www.w3.org/TR/did-1.0/)
- [IETF RFC 2119: Key words for use in RFCs to Indicate Requirement Levels](https://datatracker.ietf.org/doc/html/rfc2119)
- [IETF RFC 8785: JSON Canonicalization Scheme (JCS)](https://datatracker.ietf.org/doc/html/rfc8785)
- [W3C Verifiable Credential Data Integrity v1.0](https://www.w3.org/TR/vc-data-integrity/)
- [W3C Data Integrity EdDSA Cryptosuites v1.0](https://www.w3.org/TR/vc-di-eddsa/) — `eddsa-jcs-2022`
- [Trust Tasks](https://github.com/trustoverip/dtgwg-trust-tasks-spec) — the DTGWG Trust Tasks specification, Working Draft; see [Trust Task Context Binding](#trust-task-context-binding) for the minimum Document Status required
- [DTG VSC Predicate Registry](https://registry.trustoverip.org/dtg) — the registry that defines the two core profiles, [`https://registry.trustoverip.org/dtg/vsc/endorses/1`](https://registry.trustoverip.org/dtg/vsc/endorses/1) and [`https://registry.trustoverip.org/dtg/vsc/witnessed/1`](https://registry.trustoverip.org/dtg/vsc/witnessed/1), and publishes the credential contexts [`https://registry.trustoverip.org/dtg/context/v1`](https://registry.trustoverip.org/dtg/context/v1) and [`https://registry.trustoverip.org/dtg/context/v2`](https://registry.trustoverip.org/dtg/context/v2) that [Base Structure](#base-structure) and [Context Versions](#context-versions) require; its immutability and versioning rules are in its GOVERNANCE.md
- [W3C Controlled Identifiers (CIDs) v1.0](https://www.w3.org/TR/cid-1.0/)
- [W3C JSON-LD 1.1](https://www.w3.org/TR/json-ld11/)
- [IETF RFC 3987: Internationalized Resource Identifiers (IRIs)](https://www.rfc-editor.org/rfc/rfc3987)
- [ISO 8601: Date and time format](https://www.iso.org/iso-8601-date-and-time-format.html)

### Informative References

- [ToIP Trust Registry Query Protocol](https://trustoverip.github.io/tswg-trust-registry-protocol/)
- [ToIP Governance Metamodel Specification V1.0](https://trustoverip.org/wp-content/uploads/ToIP-Governance-Metamodel-Specification-V1.0-2021-12-21.pdf)
- [Trust Tasks (ToIP Glossary)](https://glossary.trustoverip.org/#term:trust-tasks) and the community proposals at [trusttasks.org](https://trusttasks.org/)
- [IETF RFC 7095: jCard: The JSON Format for vCard](https://datatracker.ietf.org/doc/html/rfc7095)
- [Agent2Agent (A2A) Protocol: AgentCard](https://agent2agent.info/docs/concepts/agentcard/)
- [Personhood Credentials (arXiv:2408.07892)](https://arxiv.org/abs/2408.07892)
- [Authorization Capabilities for Linked Data (ZCAP-LD)](https://w3c-ccg.github.io/zcap-spec/)
- [User Controlled Authorization Networks (UCAN)](https://github.com/ucan-wg/spec)
- [W3C RDF 1.2 Concepts and Abstract Syntax](https://www.w3.org/TR/rdf12-concepts/)
- [W3C RDF Schema 1.1](https://www.w3.org/TR/rdf-schema/)
- [W3C Bitstring Status List v1.0](https://www.w3.org/TR/vc-bitstring-status-list/)
- [Verifiable Trust Infrastructure (VTI)](https://github.com/trustoverip/dtgwg-vti-spec) — the DTGWG system specification composing this specification with Trust Tasks, Working Draft
- [DTG Credentials v0.3 proposal draft](https://github.com/trustoverip/dtgwg-cred-tf/blob/200acbaa47a422b173652ed2c3dc961c4fbc9e7a/dtg.md) (superseded by this specification)
