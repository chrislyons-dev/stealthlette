[<- Docs](../stealthlette.md)

# System Architecture

Stealthlette is built on one non-negotiable rule: security and encryption are core platform layers from day one, not features added later.

Read this alongside [Security Architecture](../security/security-architecture.md), [Security Requirements](../security/security-requirements.md), and [Stealthlette Core Spec](../stealthlette.md).

---

## Architecture Principles

**Security is a base layer.** Authentication, authorization, key handling, and encryption boundaries are part of every request path.

**Server is untrusted by design.** Backend components store and route ciphertext plus minimal metadata required for operation.

**Identity in transit, minimized at rest.** Identity claims authorize requests in Workers, but stable identifiers are not stored in plaintext records.

**Crypto agility is required.** Algorithms and parameter sets are selected by versioned crypto profiles, not hard-coded throughout application logic.

**Operational trust is explicit.** Invites, recovery, and high-risk trust changes are verified out-of-band over Signal.

---

## Layered Model

Stealthlette uses a layered model where cryptography and security controls are foundational:

1. **Trust and Identity Layer**
   - Passkeys (WebAuthn), self-hosted OIDC, short-lived service JWTs
   - Membership authorization and revocation checks
2. **Cryptography Layer**
   - `flarelette-crypto` as the only crypto boundary used by app code
   - Envelope/version handling, signing, verification, key wrapping, ratchet/session primitives
3. **Application Layer**
   - Docs and messaging product flows
   - Policy decisions (retention, sealed delete, duress behavior)
4. **Storage and Relay Layer**
   - R2, D1/KV, Durable Objects
   - Ciphertext storage, ordering, and delivery only
5. **Infrastructure Layer**
   - Cloudflare Pages + Workers + Service Bindings
   - No public direct access to downstream app workers

The key point: layers 1 and 2 are always in-path for sensitive operations.

---

## Core Components

| Component | Role |
|---|---|
| Pages SPA | Client runtime for encryption/decryption and user workflows |
| OIDC Worker | Passkey-authenticated identity issuance (external JWT) |
| Gateway Worker | Verifies external JWT, mints internal scoped JWT, routes to private workers |
| App Workers | Docs and messaging APIs; enforce policy and authorization |
| Durable Objects | Messaging ordering + websocket fanout with ciphertext envelopes |
| R2 | Encrypted blobs (docs, attachments) |
| D1 / KV | Minimal indices, membership checks, encrypted key bundles |

---

## Security-Critical Data Flow

1. Client authenticates with passkey and receives auth context.
2. Client obtains encrypted key material and unwraps locally.
3. Client encrypts payload before upload.
4. Workers authorize and route encrypted payloads.
5. Storage persists ciphertext and minimal routing/index metadata.
6. Authorized clients fetch and decrypt locally.

At no step is plaintext content required on the server.

---

## Crypto Agility in Architecture

Stealthlette must support algorithm evolution without protocol redesign:

- Application code calls stable `flarelette-crypto` interfaces.
- Crypto profile IDs/version fields are carried in envelopes and key bundles.
- Verification code must accept compatible prior profile versions during migrations.
- Profile upgrades are rollout events, not rewrites.

If a new profile emerges (for example, updated PQ KEM/signature guidance), the system updates profile configuration and migration policy, not every app flow.

---

## Boundaries That Must Stay Stable

The following architectural boundaries are intentionally stable across crypto profile changes:

- app code does not import crypto primitives directly
- storage remains ciphertext + minimal metadata
- passkey/OIDC auth path remains independent from content encryption path
- docs and messaging both consume the same crypto boundary library

These boundaries are what make algorithm swaps tractable and safe.
