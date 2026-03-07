[<- Docs](../stealthlette.md)

# Security Architecture

This document defines Stealthlette's security architecture: security and encryption are core system layers, and cryptographic algorithms must be replaceable through versioned profiles as standards evolve.

Read this alongside [System Architecture](../architecture/system-architecture.md), [Security Requirements](./security-requirements.md), and [Stealthlette Core Spec](../stealthlette.md).

---

## Security Principles

**Security from first commit.** Auth, authorization, key handling, and encryption are built into the core architecture, not bolted on later.

**Untrusted server model.** Backend services are assumed subject to legal compulsion and must not require plaintext content access.

**Defense is system-level.** Algorithm strength matters, but metadata minimization, operational controls, and trust ceremonies are equally load-bearing.

**Crypto agility is mandatory.** No single algorithm is permanent; all cryptographic choices are profile-driven and versioned.

**Human trust remains explicit.** Signal remains credential zero for high-risk trust events.

---

## Trust Boundaries

Stealthlette enforces explicit trust boundaries:

1. Browser client -> OIDC worker (identity/auth)
2. Browser client -> Gateway worker (access control)
3. Gateway worker -> app workers (internal scoped auth)
4. App workers -> storage planes (ciphertext persistence and retrieval)
5. Member -> member trust actions (out-of-band via Signal)

Each boundary has independent controls; compromise in one boundary must not directly expose plaintext content.

---

## Encryption in Transit

All network and service-boundary hops carrying auth or content-related traffic must use authenticated transport/session protection. Exact algorithm choices come from versioned crypto profiles in [Algorithm Direction](#algorithm-direction).

| Path | Requirement |
|---|---|
| Browser -> OIDC Worker | Protected transport for auth/token endpoints |
| Browser -> Gateway Worker | Protected transport for API and websocket entry points |
| Gateway Worker -> App Workers | Authenticated service-to-service calls with scoped internal JWT |
| Messaging Worker -> Conversation DO | Authenticated in-platform invocation |
| Worker -> storage APIs | Protected provider transport + authenticated request context |

Design rule: transport/session protection is mandatory even though content is also encrypted end-to-end.

---

## Encryption at Rest

At-rest controls protect server-side persistence and local client state while preserving the untrusted-server model. Exact envelope and key-wrapping techniques are profile-driven in [Algorithm Direction](#algorithm-direction).

| Location | Requirement |
|---|---|
| R2 blobs (docs/attachments) | Ciphertext only; no plaintext content |
| Durable Object message log | Ciphertext envelopes only; minimal ordering metadata |
| D1/KV indices and bundles | Minimal metadata; unlinkable keyed indices; encrypted key bundles |
| Client local cache | Encrypted payload/state only; no raw channel/session keys persisted |

Design rule: storage components are persistence and routing layers, not plaintext trust boundaries.

---

## Cryptography as a Core Layer

All app cryptography must flow through `flarelette-crypto` interfaces:

- encryption/decryption envelopes
- key wrapping/unwrapping
- signature creation/verification
- session/ratchet state transitions
- canonical encoding for signed structures

Application code must not implement ad hoc crypto glue, primitive selection, or custom serialization for signed payloads.

---

## Algorithm Direction

This section is the source of truth for algorithm policy direction. Exact algorithm sets are selected by versioned profiles.

### Current direction

- Hybrid classical + PQ key establishment where required by threat model
- Authenticated encryption for all content payloads
- Signature verification for integrity-critical artifacts (bundles, high-risk control objects)
- Strong KDF/domain separation with explicit context binding (channel/conversation scoped)

### Profile-based selection

Algorithms are selected by profile (example names):

- `core-v1`
- `core-v2`
- `pq-forward-v1`

Profile contents can evolve without changing app-level APIs.

### What must never be hard-coded

- specific KEM choice in app code
- signature scheme names embedded in product logic
- fixed envelope assumptions without version fields
- one-way migrations that cannot verify previous versions

---

## Crypto Agility Model

Stealthlette treats crypto upgrades as controlled compatibility events:

1. Introduce new profile with explicit version ID.
2. Add dual-read/dual-verify compatibility window.
3. Migrate active materials (keys, bundles, envelopes) to new profile.
4. Remove legacy profile after policy cutoff.

Required mechanics:

- every encrypted/signed envelope includes a profile/version marker
- every verifier dispatches by version/profile
- migration state is observable and auditable

---

## Metadata and Leakage Controls

Crypto alone is insufficient. Architecture must also limit leakage:

- minimal plaintext storage fields only
- unlinkable membership and bundle index keys
- no plaintext stable user identifiers in stored records
- no sensitive values in logs

This is part of the security architecture, not an optional optimization.

---

## Operational Security Workflows

Security-critical workflows must be real and documented:

- key rotation and redistribution
- membership revocation and re-key
- duress handling path
- recovery ceremony
- algorithm/profile migration rollout

If a workflow cannot be operated repeatably, it is not a completed security control.

Companion operational docs:

- [Operational Playbooks](./operational-playbooks.md)
- [Metadata Resilience](./metadata-resilience.md)
- [Trust Ceremonies](./trust-ceremonies.md)




