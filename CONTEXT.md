# DTG Core Credentials

The specification defining the W3C Verifiable Credential types that create and annotate the Decentralized Trust Graph (DTG). Published with Spec-Up-T under the ToIP DTG Working Group.

## Language

### Graph structure

**DTG (Decentralized Trust Graph)**:
The graph whose nodes are entities (persons, devices, AI agents, services, VTCs, VTNs) and whose edges are trust relationships (membership or peer-to-peer), established entirely through verifiable credentials.

**Edge Credential**:
A credential that is one half of a bi-directional pair forming a DTG edge — membership (VMC), peer-to-peer (VRC), or the appointment of one entity to act in another's name (VDC). A defined class with normative consequences (pairing, Edge Verifiability), not a taxonomy: it never appears in schemas. The other four types are each complete on the issuer's signature alone. There is no "annotation" category.

**VRC (verifiable relationship credential)**:
Attests to a relationship between two entities; two VRCs (one per direction) form a complete DTG edge.

**VMC (verifiable membership credential)**:
Attests to the membership of an entity in a VTC or VTN; two VMCs (one per direction) form a complete DTG edge. One W3C type (`MembershipCredential`); the two directions are expressed via issuer/subject rules, not separate type strings. The community-issued VMC (the grant) is issued from the VTC/VTN's own DID to the member; the member-issued VMC (the acknowledgement) reverses those roles and carries a `digestMultibase` of the grant. The acknowledgement is the member's consent artifact — a community asserting someone's membership must be able to produce it. The community's own identifier is `directed` at minimum (every verifier of its members' credentials must resolve it) and `public` where the community is open to outsiders; never `pairwise`.

**VDC (verifiable delegation credential)**:
Attests that one entity (delegator) has appointed another (delegate) to act **in the delegator's name**, for a bounded set of acts, for a limited period, revocably. Acts within `scope` are attributed to the delegator. An edge credential: a grant plus a matching acceptance forms the edge, and the acceptance is required. `validUntil` is REQUIRED; `credentialStatus` is required only where validity exceeds the governing freshness window — short validity and re-issuance is the default. Single-hop by default; re-delegation only where `maxDepth` explicitly permits it, with each link setting its own lower limit and an optional `redelegable` subset of `scope` saying what may be passed on. Each derived link MUST be issued by its parent's delegate and carry its own acceptance; the holder presents the whole chain; depth is capped at 8 as for the VAC; withdrawing any link (grant or acceptance) cascades. The edge lasts only while both halves are valid, so a delegate can resign by letting its acceptance lapse or revoking it. Invocation, for VDC and VAC alike, MUST be fresh, name its verifier, name its act, and bind the credential's digest. Digest-valued members (`parent`, `accepts`, and `digestMultibase` elsewhere) are Multibase/Multihash per Digest Encoding. The grant is a credential; the invocation is a Trust Task artifact.
_Avoid_: authority, permission, capability, token, ZCAP (for what a VDC confers — see below)

**Delegation vs authority**:
Deliberately distinct, and the reason the VDC is its own type. **Authority** = may this party do this thing, *as itself*; the act is attributed to the party. **Delegation** = may this party act *in another's name*; the act is attributed to that other. Neither implies the other (access to a mailbox ≠ appointment to send mail as its owner), and a VDC never supplies missing authority. The VAC is the credential for authority; a VDC never confers any, so do not use "authority" to describe what a VDC does.
_Avoid_: using "authority" for anything a VDC confers

**Delegation composes with authority; it does not carry it**:
A VDC moves the question, it does not answer it. The verifier substitutes the delegator for the delegate and asks whether *the delegator* may do the act. Three independent checks: (1) may this party act in that name — the VDC; (2) may the delegator do this — a VAC, or whatever else the act requires; (3) must the delegate independently qualify — governance. Reach = intersection of (1) and (2), never the union. Nothing the delegator holds is copied to the delegate, so a delegator cannot re-issue what it was itself issued; withdrawing the delegator's own permission stops the delegate immediately without revoking the VDC.
_Avoid_: "delegating a credential", transfer, copy, hand over (for what a VDC does)

**VAC (verifiable authority credential)**:
Confers **authority**: states what its subject may *do*, as itself, within a named `scope` governed by the issuer, as an explicit list of `actions` (empty confers nothing; no action implies another). May be **attenuated** by its holder without the governing party: a child VAC's `issuer` MUST be its parent's `credentialSubject.id`, its `authority.parent` is a **digest** of the parent per Digest Encoding rather than an `id`, and it may only narrow actions, scope and validity. The holder presents the whole chain, which a digest `parent` makes structural — there is nothing a verifier could fetch; depth is capped at 8. Attenuation is permitted **by default**, the opposite of the VDC's opt-in `maxDepth`, because forbidding it makes a holder lend its key instead, which is strictly worse; `maxAttenuation` is the opt-out and `0` forbids it outright. A valid chain does not make its subject someone the scope will deal with: requiring a derived subject to independently qualify is a governance call. **Not a bearer credential**: the presented VAC's subject MUST demonstrate key control at invocation. There is no `audience` field — it was removed as redundant once key control was required, since the presenter must be the subject. Only the leaf demonstrates anything; the links above it are not in the loop. `validUntil` is REQUIRED and `credentialStatus` CONDITIONAL on the governing party's freshness window: a VAC is withdrawn by expiry or by revocation by its issuer, and by nothing else, since no live check of the subject's standing happens at verification. Revoking a VAC cascades to everything attenuated from it, so a governing party withdraws derivations it never saw; the converse is that a chain carrying no status cannot show that an ancestor was revoked, which is what makes short validity the default. Authority is not membership: proving both in zero knowledge requires a shared-subject proof. An agent equipped to act as itself gets an attenuated VAC; an agent that is to act as its principal gets a VDC. A VAC MAY state **`purposes`** — `any` or a non-empty list of registered purposes or IRIs, absent meaning `any`, `any` never including `modelTraining` — for what its subject may use what it obtains for; a link without `purposes` inherits its parent's, and one stating wider purposes than its parent makes the chain invalid.
_Avoid_: delegation, acting on behalf of, appointment (for what a VAC confers); endorsement or VEC (for permission)

**VIC (verifiable invitation credential / DTG invitation credential)**:
Authorizes onboarding of a prospective member into a VTC or VTN: it bootstraps a node into a community rather than forming an edge. One W3C type (`InvitationCredential`); the glossary's VTC/VTN invitation subtypes are prose distinctions expressed via issuer/subject rules, not separate type strings.

**VPC (verifiable persona credential)**:
Links a persona to an existing relationship, enabling intentional correlation that the persona's controller chooses. The persona is asserted under an identifier its controller ordinarily declares `directed`.

**VSC (verifiable statement credential)**:
One `StatementCredential` type carrying a signed statement by one node about another: `credentialSubject.id` (subject), `predicate` (an absolute IRI from a governed vocabulary), `object` (`id` | `digestMultibase` | `value`). A VSC attests and never establishes; each predicate's constraints are a **predicate profile**, not a type. Verifiers fail closed on any predicate not in a configured vocabulary. `dtg:` is documentation notation for a predicate's current name in the DTG VSC Predicate Registry (`https://registry.trustoverip.org/dtg/vsc/<name>/<n>`, integer-versioned per predicate), never a wire form; non-predicate vocabulary lives at the separate, unversioned `https://registry.trustoverip.org/dtg/credentials#`. Predicates beyond the two core profiles live in the same registry (`dtgwg-vsc-registry`), which also hosts the frozen credential `@context` (`https://registry.trustoverip.org/dtg/context/v1`; the spec pins its digest in *Context Versions*).
_Avoid_: attestation credential, assertion credential (collide with VAC); predicate credential (collides with VPC); the type strings `EndorsementCredential` and `WitnessCredential` (removed in WD03)

**VEC (verifiable endorsement credential)**:
A VSC under the `dtg:endorses` profile (`https://registry.trustoverip.org/dtg/vsc/endorses/1`, whose normative definition is the registry entry), attaching community-governed reputation/skill assertions to a party. Name retained for the profile; no longer a W3C type string.

**VWC (verifiable witness credential)**:
A VSC under the `dtg:witnessed` profile (`https://registry.trustoverip.org/dtg/vsc/witnessed/1`, whose normative definition is the registry entry): third-party attestation that the subject issued the credential named by `object.digestMultibase`, under the conditions of a specific trust task exchange. `taskContext` is REQUIRED by the profile. Its issuer is the witness's own DID (a member's, or a VTA's per VTC policy), which is `directed` at minimum. Name retained for the profile; no longer a W3C type string.
_Avoid_: W-DID (not a DTG identifier type)

### Identifiers

**DTG verifiable identifier (VID)**:
A verifiable identifier for a DTG node; this spec version uses DIDs. A VID is not typed by the role the identified party plays — roles are conferred by credentials. What a VID carries is a declared **correlation scope**, one of three monotonic values: `pairwise` (one counterparty), `directed` (a set its controller chooses) or `public` (unbounded). The declaration is the top-level `issuerScope` property, REQUIRED on every DTG credential from 0.6.0, declaring the scope of that credential's `issuer` and nobody else's; a verifier rejects a credential whose `issuerScope` is missing or not one of the three values.
_Avoid_: R-DID, M-DID, C-DID, P-DID (retired identifier types), W-DID

### Proofs

**Salt**:
A top-level `salt` on every DTG credential from context `v3`: 32 fresh CSPRNG bytes, base-58-btc multibase, covered by the proof and by every digest of the credential, so a digest reference cannot be reversed by enumerating plausible content. Mandatory-disclosure under selective-disclosure suites. It stops enumeration only: a salted digest still links presentations, as does the salt itself, and a VSC `predicate` stays enumerable (ZKP work). Not emitted under `v1`/`v2`, which do not define it.

**Pairwise ZKP**:
A ZKP construction available to any two VRC holders, regardless of shared community membership. Selectively discloses attributes (e.g., `directed` persona identifiers) while hiding the `pairwise` ones; confers no community-level assurance by itself.

**Community-anchored ZKP**:
A ZKP construction available when both VRC parties hold VMCs from the same community. Three-part proof (VRC + VMC + the same community identifier); carries forward whatever assurances the community attaches to its VMCs (e.g., personhood).

**ZKPs by default**:
DTG credentials MAY be presented via standard W3C VC methods, but implementations SHOULD default to ZKP presentation so privacy requires no user opt-in. Community membership is never a precondition for issuing, holding, or presenting a VRC.

### Trust-task boundary

**Credential**:
A durable claim about the graph that is true standing alone, outside any exchange. Test: "true outside the exchange? → credential."
_Avoid_: artifact (for durable claims)

**Artifact**:
A work-product of a Trust Task (intermediate or completion), meaningful only within its exchange; carried as a Trust Task document correlated by `threadId`, never as a new credential type.
_Avoid_: credential (for in-exchange work products), VXC

**taskContext**:
A credential field holding the originating Trust Task `threadId`, binding the credential to its task context. OPTIONAL on all DTG credentials, REQUIRED where a credential type or a VSC predicate profile says so (the `dtg:witnessed` profile does). Defined in this spec; the completion-artifact envelope is defined in the Trust Task protocol spec.

**Outcome interpretability**:
The verifier rule that a `taskContext`-bearing credential MUST NOT be read as proof of task completion unless the matching outcome artifact is reachable.

**Trust Task**:
The governed unit of work (defined outside this spec; ToIP-level concept, transport-agnostic, not DTG-specific).

**Ceremony**:
The socio-technical pattern through which a Trust Task is carried out. Adopted as a named layer above Trust Tasks.

### Data structures

**VDS (Verifiable Data Structure)**:
A structured data object implemented as a W3C VC but not a DTGCredential subtype — used for data exchange, not graph claims. RCard is the first; specified in a future Verifiable Data Structures spec, not in DTG Core Credentials.

**RCard (Relationship Card)**:
A VDS carrying human-readable identity/contact data (JCard-formatted), analogous to a business card.

**Agent Card**:
A planned VDS describing an agent's identity and capabilities, analogous to the A2A protocol's AgentCard discovery document; to be defined alongside RCard in the Verifiable Data Structures spec.
