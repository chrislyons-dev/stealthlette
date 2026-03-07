# Stealthlette: private by design

This is the core architecture spec for implementing Stealthlette. It is intentionally code-light, but it is implementation-specific: it defines the system boundaries, the storage contracts, the auth boundaries, and the crypto envelopes that must exist for the system to match the threat model.

Companion docs:

- `docs/architecture/system-architecture.md` (layer model)
- `docs/security/security-architecture.md` (security architecture and crypto agility)
- `docs/security/security-requirements.md` (testable requirements)

---

## Pitch

Stealthlette is a secure docs + messaging workspace for small, trusted groups who assume the cloud might get subject to compelled access, a device might get seized, or infrastructure might get compelled. The server is treated as untrusted: it stores and routes encrypted blobs and minimal metadata, but it can't read your content. Keys live on member devices, protected by passkeys, and all content is end-to-end encrypted in the client (hybrid post-quantum + classical) before it ever hits storage. Invites, recovery, and key rotations are verified out-of-band over Signal so trust stays human and explicit. The goal is simple: if someone "takes the server," they still don't get the work.

---

## Architecture Overview

Stealthlette follows one rule: the server is untrusted. Documents and messages are encrypted in the browser before any request reaches the backend. "Take the cloud" events (legal demands, compromised infrastructure, compelled providers) yield ciphertext and little else.

Authentication is passkey-first (WebAuthn). Passkeys gate access to each user's encrypted key bundles, so the keys needed to decrypt content live on member devices, not on the server.

The backend is a zero-ops Cloudflare stack:

- a static SPA on Pages
- a per-app Gateway Worker that validates a short-lived OIDC JWT and routes via Service Bindings to private Workers
- encrypted blob storage in R2 with minimal indexing in D1/KV
- Durable Objects for messaging (conversation actor + WebSocket hub)

Identity is used only in transit for authorization. Nothing identifiable is written to storage in plaintext. For messaging, each conversation is a Durable Object that assigns sequence numbers and relays ciphertext. Sender identity, timestamps, and message bodies stay inside encrypted payloads.

Trust bootstrapping is intentionally out-of-band. Signal is "credential zero." Invites, approvals, recovery, and key rotation ceremonies happen over Signal so users can verify humans, not just server events.

---

# Platform Architecture

Shared foundation for the secure document and messaging apps.

## Why This Exists

Stealthlette assumes the same adversary across apps: legal demands, seized devices, and compelled infrastructure. The platform is designed so those events do not expose content.

The server is explicitly untrusted. A legal demand gets encrypted blobs and minimal metadata. Reading content requires compromising member devices.

---

## Infrastructure

Everything runs on Cloudflare's free/low-cost tier. No VPS, no persistent server process, minimal ops.

| Component | Role |
|---|---|
| Pages | React/TypeScript SPA  -  static |
| Workers | API layer, auth, key bundle management |
| R2 | Encrypted blob storage |
| D1 / KV | Minimal indices, encrypted key bundles, membership |
| Durable Objects (messaging) | Per-conversation state + WebSocket hub |
| Zero Trust (optional) | Coarse network access control |

---

## Trust Model

### Signal as Credential Zero

Every secure system has a bootstrap problem. Stealthlette does not solve it in-band. Signal is the root of trust.

All out-of-band trust actions happen over Signal:

- invites
- membership changes / manual approval confirmation
- key rotation after someone leaves
- recovery ceremonies

Document this rule and teach it to users.

### Manual Approval Is a Feature

Admin-controlled membership with explicit approval keeps the trust boundary clear. Don't automate this away.

### Threat Model Scope

Stealthlette is designed for small, trusted groups facing well-resourced adversaries (legal demands, device seizure, cloud provider compulsion). It is not designed for:

- anonymous communication (Cloudflare sees connection IPs)
- large, untrusted groups
- users unwilling to do a one-time Signal verification step

---

## Authentication

### Passkeys (WebAuthn)

Passkeys gate access to the user's encrypted key bundles. One biometric or PIN gesture. Phishing-resistant. No passwords. The private key never leaves the device.

Operational guidance (not legal advice): for high-sensitivity use, prefer passcodes over biometrics in contexts where biometrics can be more easily compelled.

#### PRF Extension for Storage Key Derivation

Where supported, WebAuthn PRF (`prf`) derives a stable local wrapping key without server involvement. When PRF is unavailable, Stealthlette falls back to a wrapped storage key enrolled at registration and stored server-side (same pattern as channel key bundles). `flarelette-crypto` exposes `deriveStorageKey(assertion)` so application code always gets a stable wrapping key without caring which path was used.

### OIDC (Self-Hosted)

OIDC is self-hosted on Cloudflare Workers + D1. There is no third-party identity provider to target through legal demand.

Minimum OIDC surface:

- `GET /.well-known/openid-configuration`
- `GET /jwks`
- `GET /authorize` (passkey challenge, issues auth code)
- `POST /token` (PKCE exchange, returns ES512-signed JWT)
- `GET /userinfo`

Authentication is passkey-only. No passwords exist in the system.

---

## Gateway Pattern

Each app has its own Gateway Worker and public entry point. Downstream Workers have no public URLs.

### Two JWT Layers

Two JWT layers serve different purposes:

| Layer | Algorithm | TTL | Purpose |
|---|---|---:|---|
| External JWT (OIDC) | ES512 (ECDSA P-521) | 15 min | User identity + authorization claims |
| Internal JWT (Gateway) | EdDSA (Ed25519) | 60 sec | Gateway-to-service routing + request scoping |

The Gateway validates the external JWT, mints a short-lived internal JWT, and routes requests over Service Bindings. Downstream Workers verify the internal JWT using a JWKS resolved via Service Binding (no public fetch).

### Service Binding Topology

```

Browser
-> HTTPS -> Gateway Worker
validates external OIDC JWT (ES512)
mints internal JWT (EdDSA, 60s TTL)
-> Service Binding -> App Worker
verifies internal JWT via Gateway JWKS (Service Binding)
-> Service Binding -> Storage (R2, D1/KV, Durable Objects)

```

### Key Rotation

The internal Ed25519 signing keypair is regenerated on every deploy. The private key is injected as a Worker Secret and never committed. After deploy, any internal JWT signed with the previous key becomes invalid.

### JTI Revocation KV (Required)

Every Worker using `authGuard` from `flarelette-hono` must be provisioned with a KV namespace for JTI revocation. This gates both sign-out revocation and isDuress auto-revocation (decoy response, then silent JTI revoke). One shared KV namespace across the Gateway and all app Workers.

Required wrangler configuration per Worker:

```toml
[[kv_namespaces]]
binding = "JWT_REVOKE_STORE"
id = "<shared-namespace-id>"  # same KV namespace ID across all Workers

[vars]
JWT_JTI_REVOCATION = "true"
JWT_JTI_KV_BINDING = "JWT_REVOKE_STORE"
```

The 60-second internal JWT TTL is the upper bound on revocation propagation lag  -  acceptable given the short lifetime and the threat model.

### Known Gaps (Explicit)

- Internal JWTs are classical-only (Ed25519). This is acceptable because they are short-lived and content encryption is independent.
- Internal JWTs are not request-bound. Short TTL limits blast radius. Track as a future hardening item.

---

## Encryption Architecture

### Separation of Concerns

Encryption happens in the browser before requests reach the backend. Auth (OIDC/Gateway) controls who can call APIs. Encryption controls who can read content. Breaking auth does not reveal content.

| Compromise | Attacker capability |
|---|---|
| OIDC/Gateway compromise | Can route requests  -  cannot read content |
| Internal JWT compromise | Can route requests  -  cannot read content |
| Content exposure | Requires compromise of member devices and their key bundles |

### Post-Quantum Hybrid Encryption

Content uses a hybrid classical + post-quantum scheme. This defends against both current adversaries and "harvest now, decrypt later."

All crypto choices are encapsulated in `flarelette-crypto`. App code calls high-level functions (`encryptDoc`, `decryptDoc`, `signPrekey`, `verifyPrekeyBundle`, etc.) and does not touch primitives directly.

### Guarantees (Provided by flarelette-crypto)

**Currently implemented:**
- hybrid KEM (classical + PQ)
- authenticated encryption (tamper detection before plaintext exposure)
- channel binding (keys for channel A can't decrypt channel B)

**Required, not yet implemented (tracked in `docs/reqs/`):**
- Double Ratchet for 1:1 session forward secrecy
- Sender Keys infrastructure for group sessions
- PQ signatures for prekey bundle integrity (`signBundle`, `verifyBundle`, canonical encoding, `safetyNumber`)
- `deriveStorageKey(assertion)` for WebAuthn PRF-based storage key derivation

---

## Access Control & Membership

### Onboarding Flow

```

Admin creates channel
-> generates channel key
-> stores encrypted key bundle for self

New member joins
-> admin generates a single-use invite token (short TTL, KV)
-> app creates invite link
-> admin sends link over Signal
-> user clicks link, registers passkey
-> invite token consumed, key bundle created, auto-approved
-> Signal message confirms access is live

````

Signal confirmation is load-bearing security: it proves membership changes were authorized by a trusted human.

### Revocation

Admin removes the user's key bundle. Re-key the channel if sensitivity warrants it, redistribute to remaining members, notify the group over Signal.

### Recovery

Recovery requires either a pre-enrolled backup passkey or an out-of-band recovery ceremony over Signal. There is no "email reset."

---

## Storage Contract: Membership + Key Bundles (Required)

This is the most common place to accidentally leak metadata. The rules below are requirements.

### What may be stored in plaintext

Only the minimum required for authorization and storage routing:

- `channelId` (opaque identifier)
- `docId` / `messageId` (opaque identifiers)
- `seqNo` (messaging ordering)
- membership boolean: "is `sub` allowed in channel `channelId`?" (yes/no)

Nothing else.

### What must never be stored in plaintext

- document titles, types, timestamps
- message sender identity, timestamps, recipients
- any stable user identifiers (`sub`) in D1/KV/R2/DO records, except transiently in request handling

### Membership index design

Authorization requires checking whether the requesting `sub` is a member of `channelId`. That check can exist in plaintext, but it must not expose the membership graph to anyone who obtains the database without runtime secrets.

Requirement: membership keys are unlinkable without a server secret. Use an HMAC-based key:

- `memberKey = HMAC(serverSecret, channelId || ":" || sub)`
- Store `{ memberKey -> true }` in KV or D1.
- The server computes `memberKey` at request time from `channelId` + `sub`.
- Anyone holding storage but not `serverSecret` cannot enumerate memberships.

You may also store a minimal channel-level record (e.g., channel existence + policy flags) keyed by `channelId`. Do not store member lists in plaintext.

### Key bundle storage keys

Key bundles are per-device-per-channel encrypted blobs. Their storage keys must also be unlinkable without runtime secrets:

- `bundleKey = HMAC(serverSecret, "bundle:" || channelId || ":" || sub || ":" || deviceId)`
- Store `{ bundleKey -> encryptedBundleBlob }` in KV/D1.

This prevents offline reconstruction of "who is in which channel" from key bundle rows alone. The `deviceId` is opaque (random UUID, client-generated) and must not appear in plaintext elsewhere in storage.

---

## Device Theft & Unauthorized Access

### Core Rule: Keys Never Touch Disk

Channel keys live in memory only. They are derived/unwrapped after passkey authentication and are zeroed on idle timeout, backgrounding, sign-out, or tab close.

Encrypted blobs can be cached in IndexedDB (they are useless without the key). The key itself must never be written to IndexedDB or localStorage.

### Always Re-Verify on Launch

On every open, require a fresh passkey assertion before touching local caches. Session cookies are not sufficient.

### Retry + Lockout

Avoid predictable "wipe after N attempts" policies. Use exponential backoff with lockout state persisted in IndexedDB so refreshes don't reset it.

| Attempt | Lockout |
|---:|---|
| 1 - 2 | immediate |
| 3 | 30 seconds |
| 4 | 5 minutes |
| 5 | 1 hour |
| 6 | purge local cache, require re-onboard |

Purging the local cache is not data loss: encrypted blobs remain on the server.

---

## Duress Credential (Panic / Honeypot)

Stealthlette supports a duress credential: a second valid passkey that authenticates successfully but triggers a silent safety path.

When used:

- app succeeds normally (no visible failure)
- real keys are zeroed and local decrypted cache is purged
- a decoy workspace renders (timing parity matters)
- a server-side duress event is recorded or alerts an admin

This is a mitigation, not a guarantee. Physical coercion with unlimited time defeats almost any system. Document that reality.

### Duress Plumbing (Required)

Duress must be a first-class auth claim that propagates end-to-end:

- OIDC issues external JWT with `isDuress: boolean`
- Gateway copies `isDuress` into the internal JWT
- App Workers branch on `isDuress` but must not deny access or "fail closed" (duress must look like success)

How the OIDC Worker sets `isDuress`:

- At passkey enrollment, a user registers two credentials: normal + duress.
- The server stores `credentialId -> isDuress` (this mapping is server-side only).
- During `/authorize` / passkey verification, the OIDC Worker knows which `credentialId` asserted and sets `isDuress` accordingly.
- The Worker must not expose which credential is duress in any response visible to the client beyond the claim itself.

---

## Identity in Transit, Nothing Identifiable at Rest

JWT identity is used in transit to authorize requests. After authorization, storage contains only:

- opaque identifiers (doc IDs, channel IDs, sequence numbers)
- encrypted payloads for everything else (titles, timestamps, sender identity, recipients)

Do not store `sub` in plaintext at rest. It is stable and linkable and enables behavioral graphs even without content access.

### What Cloudflare Sees

Cloudflare can see connection IPs and request timing plus opaque storage keys. It cannot see content, titles, sender identity, or timestamps if those remain encrypted. If users require IP privacy, this architecture needs additional routing (Tor/mixnet) and should state that clearly.

---

## Known Limits & Mitigations

This architecture reduces risk; it does not erase it. Key limits:

1. Coerced passkey gesture: mitigate with duress credential + user training; cannot fully prevent.
2. Compelled infrastructure (NSL/MLAT): client-side encryption limits content exposure. Traffic analysis remains hard.
3. Compromised client or supply chain: pin deps, review updates, SRI for CDN assets. A compromised device defeats everything.
4. OIDC + storage on same provider: content encryption is independent; forged tokens still can't decrypt content. Infrastructure separation is a paid-tier upgrade path.
5. Signal bootstrap risks (SIM swap): require safety number verification for sensitive trust establishment.
6. Traffic analysis: batch requests, consistent polling intervals; full mitigation requires mixnet-style routing.
7. Membership graph leakage: use unlinkable storage keys for membership + key bundles (HMAC with server secret).
8. PQ library audit status: hybrid design reduces KEM risk; signature risk must be monitored. Abstraction makes swaps contained.
9. Durable Object region concentration: EU jurisdiction (paid) + short retention window reduce value of compelled storage.
10. Recovery ceremonies: write step-by-step protocols and surface them in-app when needed.

---

## Future Direction: Native Client (V2)

A native client can improve:

- hardware-backed key storage (secure enclave)
- reduced browser extension/script attack surface

It does not fix:

- keys must exist in memory while in use
- coerced gestures
- compromised OS

Treat this as a V2 decision once real usage validates needs.

---

# Secure Messaging App

Messaging-specific architecture: Double Ratchet, Durable Objects, and group messaging. Shared platform concerns are inherited from Platform Architecture.

## Overview

Messages are end-to-end encrypted before they reach the server. The backend stores and forwards ciphertext. A legal demand gets encrypted blobs and minimal delivery metadata.

Messaging shares authentication (passkeys + OIDC), crypto primitives (`flarelette-crypto`), and trust bootstrap (Signal). Message storage is separate: messages live in a per-conversation Durable Object. Attachments live in R2.

---

## What Differs From Docs

| Concern | Docs | Messaging |
|---|---|---|
| Storage | R2 blobs | Durable Objects (conversation log) |
| Delivery | pull on open | push via WebSockets + backfill |
| Confidentiality model | long-lived channel key | Double Ratchet for forward secrecy |
| Retention | until deleted | hard 14-day window (+ sealed delete) |

---

## Encryption Architecture

### Encryption Model: 1:1 vs. Group

**1:1 conversations** use a full Hybrid Double Ratchet (Signal-style with PQ KEM at the ratchet step). Each message ratchets the key forward, providing per-message forward secrecy. The hybrid step defends against "harvest now, decrypt later."

**Group conversations** use Sender Keys: each sender maintains a symmetric ratchet chain for outbound messages. Key distribution and membership changes use PQ-X3DH to wrap the sender key to each member individually. See `docs/reqs/group-messaging.md` for the full protocol requirements.

App code calls high-level exports (`initSession`, `initRatchet`, `ratchetEncrypt`, `ratchetDecrypt`) and does not touch primitives. These functions are required but not yet implemented in `flarelette-crypto`.

### Session Setup: PQ-X3DH

Prekey bundles are published to the server for session establishment. Each bundle is per-device and PQ-signed so clients can detect server-side substitution. See `docs/reqs/per-device-trust-model.md` for the full data model, storage requirements, and client verification rules.

```ts
interface PrekeyBundle {
  deviceId:          string                                            // random UUID, client-generated, opaque
  bundleVersion:     number
  kemIdentityPublic: { classicalPub: Uint8Array; postQuantumPub: Uint8Array }  // long-term
  sigIdentityPublic: { pqSigPub: Uint8Array }
  signedPrekey: {
    prekeyId:    string
    kemPublic:   { classicalPub: Uint8Array; postQuantumPub: Uint8Array }
    expiresAt?:  number                                                // coarse-grained optional
  }
  oneTimePrekeys?: { prekeyId: string; kemPublic: { classicalPub: Uint8Array; postQuantumPub: Uint8Array } }[]
  capabilities?:   { supportsPqSig: boolean; supportsSenderKeys: boolean }
  signatureAlg:    string                                              // e.g. 'ML-DSA-87'
  bundleSig:       Uint8Array                                         // PQ sig over canonical encoding of bundle
}
```

Bundle signing uses deterministic canonical encoding (JCS/RFC 8785 or canonical CBOR)  -  JSON stringification is not acceptable. `flarelette-crypto` owns the canonicalization. Safety numbers are derived as `HASH(kemIdentityPublic || pqSigPub)` and displayed for out-of-band Signal verification.

Prekey substitution is mitigated by bundle signatures plus safety-number verification. New devices require explicit Signal verification before being trusted; identity key changes block and require re-verification.

### Overhead

PQ ratchet headers are larger than classical Signal headers. Expect KB-scale overhead per message. Acceptable for the threat model; document for constrained networks.

---

## Storage & Delivery

### Durable Object Model

Each conversation maps to one Durable Object (DO). The DO:

* assigns monotonic `seqNo` for ordering
* stores ciphertext envelopes
* broadcasts to connected WebSockets
* backfills on reconnect using `lastSeq`

The DO never sees plaintext. Sender identity and timestamps are encrypted inside the payload.

### Envelope Shape

Plaintext outer shell includes only what the DO needs:

```ts
interface MessageShell {
  seqNo: number  // assigned by DO, monotonic  -  ordering only
}

interface MessagePayload {
  id: string
  conversationId: string
  senderId: string  // encrypted
  sentAt: string    // encrypted
  body: unknown     // encrypted
}

interface EncryptedMessage {
  seqNo: number
  ratchetHeader: string
  nonce: string
  mac: string
  ciphertext: string
}
```

### Delivery Contract (Required)

The system must support:

* real-time delivery when online (WebSocket broadcast)
* deterministic catch-up when offline (backfill from `lastSeq`)

Contract:

```
Client connect
  -> WebSocket handshake via Worker (JWT validated before upgrade)
  -> Client sends: { type: 'sync', lastSeq: <number> }
  -> DO replies:  { type: 'backfill', messages: [ ...seqNo > lastSeq ] }
  -> DO adds client socket to broadcast set

Message send
  -> Client POST /api/conversations/:id/messages (ciphertext envelope)
  -> Worker forwards ciphertext to DO
  -> DO assigns seqNo, persists, broadcasts { seqNo, envelope }
  -> Sender receives its own broadcast as delivery confirmation
```

This is intentionally minimal: the DO does not need sender identity, timestamps, or recipients. Those stay encrypted.

### Receipt Semantics (Required)

Stealthlette supports only these receipt states by default:

* **accepted:** the DO assigned a `seqNo` and persisted the ciphertext
* **delivered:** the DO broadcasted to currently connected sockets

Stealthlette does **not** support "read" receipts in the core threat model because they create pressure to store per-recipient timing metadata. If "read" receipts are ever added, they must be end-to-end encrypted and designed so the server stores no per-recipient plaintext metadata.

### Retention (Hard 14 Days) + Enforcement

Messages are hard-deleted after 14 days (server and client). This is non-configurable.

Server-side enforcement:

* the DO schedules an alarm on message write (or first message)
* on alarm, the DO deletes messages older than 14 days from its storage
* the alarm is rescheduled based on remaining messages

Client-side enforcement:

* on app open, the client purges its local cache using decrypted `sentAt`
* a device that reconnects after >14 days will purge even if the server already deleted ciphertext

Attachments:

* R2 attachments use a 14-day lifecycle rule keyed to the same retention window

---

## Sealed Delete (Messaging) (Required)

Sealed delete is an admin action that immediately destroys a conversation's server-side ciphertext and prevents further use of that conversation ID.

Required behavior:

* DO deletes all message records for the conversation immediately
* DO closes all active WebSockets for that conversation
* Attachment objects in R2 referenced by messages in that conversation are deleted (best-effort; lifecycle rules remain as a backstop)
* A tombstone marker is written for the conversation ID (e.g., `sealed:true`) so the DO refuses future writes and the Worker refuses new connections
* The sealed state must not include plaintext member lists, sender identities, or timestamps

Sealed delete does not delete content from already-compromised member devices; it reduces server-side exposure and shuts off future delivery.

---

## Group Messaging

Two-party chats use full Double Ratchet.

Groups use a Sender Keys-style approach (PQ-wrapped distribution):

* each sender maintains a sending chain key for outbound messages
* sender key distribution messages wrap that chain key to each member using PQ-X3DH

### Group Key Distribution Flow (Required)

```
Member A sends to group (first send, after membership change, or after rotation)
  1) Generate or advance sender chain key
  2) For each member B:
     - fetch B's prekey bundle
     - derive session secret via PQ-X3DH
     - wrap sender chain key under that session secret
  3) Post distribution message: { type: 'key_dist', wrapped_keys: { memberId -> wrappedKey }[] }
  4) Post encrypted message using current sending chain
```

This scales O(n) per distribution event. Treat >20 members as "reconsider the threat model."

### Membership Changes (Required)

When a member is removed:

* re-key the group (remaining members rotate sender keys)
* distribute sender keys only to remaining members
* invalidate removed member's prekeys server-side
* notify the group over Signal

Removed members retain access to messages they received before removal.

---

## Auth & Duress

* WebSocket upgrades are authenticated by the Worker before passing to the DO.
* Duress sessions behave normally at the auth layer; the application layer chooses the decoy conversation and triggers duress procedures.

---

# Secure Collaborative Document Platform

Docs-specific architecture: R2 storage, end-to-end encryption, constrained collaboration. Shared platform concerns are inherited from Platform Architecture.

## Overview

Documents are encrypted in the browser before upload. The server stores and serves opaque blobs. Only approved channel members can decrypt.

A legal demand gets ciphertext and minimal indexing metadata. Reading documents requires compromise of member devices.

---

## Encryption Model

### Channel Key + Per-User Key Bundles

Each channel has a symmetric channel key:

* generated at channel creation
* wrapped per-member using passkey-derived protection
* stored server-side only as encrypted bundles

Runtime:

```
authenticate (OIDC + passkey)
  -> fetch encrypted key bundle
  -> unwrap channel key locally
  -> encrypt/decrypt docs in browser
  -> store ciphertext in R2
```

### Key Management Options (Alternatives Considered)

| Approach                      | Notes                                                                                    |
| ----------------------------- | ---------------------------------------------------------------------------------------- |
| PBKDF2 / passphrase           | Simple. Key derived locally from a strong passphrase shared over Signal. Hard to rotate. |
| URL fragment (CryptPad model) | Key lives in `#` fragment. Easy sharing; revocation is hard.                             |
| Passkey-wrapped bundle        | Best UX + server can't read keys. Recommended.                                           |
| Age / PGP keypairs            | Clean model, rough UX for non-technical users.                                           |
| Vault-style KMS               | Undermines E2E story (keys become legal demand targets).                                     |

Stealthlette chooses passkey-wrapped bundles. Credential zero remains a human problem: bootstrap and rotate over Signal.

### Post-Quantum Hybrid Document Encryption (Required Shape)

Documents use a hybrid KEM-derived master key per document encryption operation, with channel binding via `channelId`.

Key agreement flow (conceptual):

* generate per-member channel keypairs (stored in the key bundle)
* encapsulate to derive `{ encapsulation, masterKey }` when encrypting
* decapsulate encapsulation to recover `masterKey` when decrypting
* bind key derivation to `channelId` so keys cannot cross-decrypt

Document encryption (conceptual):

* `encryptDoc(plaintext, masterKey) -> { nonce, mac, ciphertext }`
* `decryptDoc(ciphertext, nonce, mac, masterKey) -> plaintext` (fail fast on MAC error)

### Storage Contracts (Required)

The server stores a minimal plaintext index, and an opaque encrypted blob in R2.

```ts
// Plaintext index: stored in D1/KV
interface DocIndex {
  id: string
  channelId: string
  permanent: boolean
}

// Opaque encrypted blob: stored in R2
interface EncryptedDoc {
  id: string
  channelId: string        // bound in key derivation
  encapsulation: string    // base64: KEM output
  nonce: string            // base64
  mac: string              // base64
  ciphertext: string       // base64: encrypted DocPayload
}

// Encrypted payload: only members can read this
interface DocPayload {
  type: "richtext" | "spreadsheet" | "checklist"
  title: string
  content: unknown
  owner: string
  updatedAt: string
  updatedBy: string
}
```

`DocPayload` is encrypted end-to-end. Titles, timestamps, and user identifiers never appear in plaintext at rest.

---

## Retention (Docs) (Required)

Default retention is 90 days, enforced by R2 lifecycle rules. "Permanent" is an explicit opt-in flag.

Implementation requirement:

* expiring docs are tagged at upload with a lifecycle tag derived from channel policy
* "permanent" removes the lifecycle tag
* flipping from permanent -> expiring re-applies the tag (does not backdate)

Channel dissolution behavior:

* delete non-permanent docs immediately
* permanent docs require an explicit admin decision (archive to a new channel or delete)

---

## Sealed Delete (Docs) (Required)

Sealed delete for docs is an admin action that destroys server-side ciphertext immediately.

Required behavior:

* delete the R2 object for the doc
* delete the DocIndex row
* write a tombstone marker for `docId` so stale clients cannot recreate the doc ID
* do not store plaintext titles, owners, or timestamps as part of the tombstone

---

## Collaboration Model (Intentionally Constrained)

Docs use explicit save with a lightweight checkout/checkin lock:

* KV lock with TTL when editing
* others see read-only with "X is editing"
* lock clears on save or TTL expiry

Real-time CRDT collaboration is out of scope because it either forces plaintext on the server or introduces significant crypto/sync complexity that undermines the core guarantee.

---

## UX Without Trust Leaks

* cache encrypted blobs in IndexedDB; decrypt after passkey auth for fast opens
* client-side search by decrypting and indexing locally
* notifications can store event shells (doc ID + encrypted details) without storing content in plaintext





