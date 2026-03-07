# Stealthlette: private by design

## Pitch

Stealthlette is a secure docs + messaging workspace for small, trusted groups who assume the cloud might get subject to compelled access, a device might get seized, or infrastructure might get compelled. The server is treated as untrusted: it stores and routes encrypted blobs and minimal metadata, but it can't read your content. Keys live on member devices, protected by passkeys, and all content is end-to-end encrypted in the client (hybrid post-quantum + classical) before it ever hits storage. Invites, recovery, and key rotations are verified out-of-band over Signal so trust stays human and explicit. The goal is simple: if someone "takes the server," they still don't get the work.

## Detailed Description

This application exists to let a small, trusted group share documents and messages in a way that stays private even if the cloud gets subject to compelled access, the server gets compromised, or a device gets seized: the server is treated as untrusted "dumb storage and routing," holding only encrypted blobs and the bare minimum metadata needed to function, while all real secrecy lives on member devices via passkeys and client-side end-to-end (hybrid post-quantum + classical) encryption; Signal is used as the out-of-band "credential zero" channel for invites, key rotation, and recovery so trust bootstrapping is explicit and human-verified, and the whole stack is designed to be zero-ops on Cloudflare while still making "hand me everything" legal/process pressure mostly result in ciphertext and not readable content.

## Architecture Overview

Stealthlette is built on a simple rule: the server is untrusted. All document and message content is encrypted in the browser before it ever reaches the network, using a hybrid post-quantum + classical scheme, so "take the cloud" attacks (legal demands, compromised infrastructure, compelled providers) yield ciphertext and little else. Authentication is passkey-first (WebAuthn), and passkeys gate access to each user's encrypted key bundles - so the keys needed to decrypt content live on member devices, not on the server.

On the backend, Stealthlette runs as a zero-ops Cloudflare stack: a static SPA on Pages, a Gateway Worker that validates a short-lived OIDC JWT and routes requests via Service Bindings to private Workers, and encrypted blob storage in R2 with minimal indexing in D1/KV. Identity is used only in transit for authorization; nothing identifiable is written to storage in plaintext. For messaging, conversations live in Durable Objects that assign sequence numbers and relay ciphertext over WebSockets, while sender identity, timestamps, and message bodies stay inside the encrypted payload.

Trust bootstrapping is intentionally out-of-band: Signal is "credential zero." Invites, approvals, recovery, and key rotation ceremonies happen over Signal so users can verify real humans - not just server events. The tradeoff is explicit: Stealthlette targets small groups who will do that one-time verification step, in exchange for a system where the provider can't meaningfully comply with "turn over the contents," because it never had them.


# Platform Architecture

Shared foundation for the secure document and messaging apps. Both apps build on this. Read this before the app-specific docs.

## Why This Exists

Both apps face the same adversary: a federal legal demand, a seized device, or a compromised cloud provider. The platform is designed so that none of those events expose content.

The server is explicitly untrusted. A legal demand gets encrypted blobs and metadata. Content requires compromising member devices.

---

## Infrastructure

Everything runs on Cloudflare's free/low-cost tier. No VPS, no persistent server process, no ops overhead.

| Component | Role |
|---|---|
| Pages | React/TypeScript SPA  -  static, no server |
| Workers | API layer, JWT validation, key bundle management |
| R2 | Encrypted blob storage |
| D1 / KV | Index metadata, encrypted key bundles, membership |
| Zero Trust (optional) | Coarse-grained network access control |

---

## Trust Model

### Signal as Credential Zero

Every trust chain has a bootstrap problem. We don't solve it in-band  -  we don't try. Signal is the root of the trust chain. It solves credential zero via phone number verification and key transparency. Anything bootstrapped through Signal inherits that trust.

The rule: all out-of-band trust actions happen over Signal. New member invites, key rotation after someone leaves, device recovery codes  -  all go through Signal. Document this explicitly and tell users.

### Manual Approval Is a Feature

Admin-controlled membership with manual approval keeps the trust boundary explicit and understood. Don't automate this away.

### Threat Model Scope

These apps are designed for small trusted groups facing surveillance from well-resourced adversaries (law enforcement legal demands, device seizure, cloud provider compulsion). They are not designed for:

- Anonymous communication (Cloudflare sees connection IPs)
- Large untrusted groups
- Users who won't do a one-time Signal verification step

---

## Authentication

### Passkeys (WebAuthn)

Passkeys gate access to the user's encrypted key bundle. One biometric or PIN gesture  -  phishing-resistant, no passwords. The private key never leaves the device.

**Important:** disable biometric unlock on devices used for sensitive access. Passcodes have stronger Fourth Amendment protections than fingerprint or face unlock. A compromised biometric can hand law enforcement access to a linked app session without a warrant.

#### PRF Extension for Storage Key Derivation

The WebAuthn PRF extension (`prf`) allows the authenticator to evaluate a pseudo-random function using a caller-provided salt. The output is deterministic per credential per salt  -  the same input always produces the same output. This is used to derive a stable local storage wrapping key without any server involvement.

```
// At authentication  -  derive local storage key
const assertion = await navigator.credentials.get({
  publicKey: {
    ...challenge,
    extensions: {
      prf: { eval: { first: STORAGE_KEY_SALT } }
    }
  }
})
const prf = assertion.getClientExtensionResults().prf
if (prf?.results?.first) {
  storageKey = await hkdf(prf.results.first, userId, 'local-storage-v1')
}
```

PRF browser support is incomplete  -  Chrome supports it; Safari and Firefox have partial or no support. Where PRF is unavailable, fall back to a dedicated wrapped storage key enrolled at registration and stored in KV (same pattern as the channel key bundle). flarelette-crypto abstracts this choice behind `deriveStorageKey(assertion)`  -  callers get a stable key regardless of which path was taken.

**TODO:** remove the wrapped key fallback path once PRF support is universal across major browsers. Track browser support at [caniuse.com/webauthn-prf](https://caniuse.com/webauthn-prf).

### OIDC

Any OIDC provider works  -  JWT validated on every Worker request, scoped to the user's `sub` claim. The OIDC provider is self-hosted on Cloudflare Workers with D1  -  no third party, no external entity to target through legal demand for user data.

For sensitive use cases, avoid Google or Okta. Both will comply with legal demands.

The provider implements the minimum required OIDC surface:

- `GET /.well-known/openid-configuration`
- `GET /jwks`  -  public ES512 key set
- `GET /authorize`  -  passkey challenge, issues auth code
- `POST /token`  -  exchanges PKCE code for ES512-signed JWT
- `GET /userinfo`  -  returns claims for a valid token

Authentication is passkey-only. No passwords exist in the system.

---

## Application Gateway Pattern

Every app has its own Gateway Worker  -  the single public entry point. There is no generic configurable gateway package. Each app owns and wires its own, following the flarelette-demo reference implementation.

### Two-JWT Boundary

Two JWT layers serve different purposes and use different algorithms.

| Layer | Algorithm | TTL | Purpose |
|---|---|---|---|
| External JWT (OIDC) | ES512 (ECDSA P-521) | 15 min | User identity, issued by self-hosted OIDC Worker |
| Internal JWT (Gateway) | EdDSA Ed25519 | 60 sec | Per-request routing, ephemeral key rotated per deploy |

The Gateway is the only Worker with a public surface. It validates the external OIDC JWT, mints a short-lived internal JWT, and routes the request via Service Binding to a downstream Worker. Downstream Workers have no public URL.

### Service Binding Topology

Downstream Workers are reached via Cloudflare Service Bindings, not HTTPS  -  no network hop, no public URL, no TLS overhead, no egress cost.

```
Browser
  -> HTTPS -> Gateway Worker
      validates external OIDC JWT (ES512)
      mints internal JWT (EdDSA, 60s TTL, ephemeral key)
  -> Service Binding -> App Worker
      verifies internal JWT via Gateway JWKS (Service Binding)
  -> Service Binding -> Storage (R2, D1/KV, Durable Objects)
```

The JWKS endpoint used by downstream Workers to verify internal JWTs must be resolved via Service Binding, not a public HTTPS fetch. See [flarelette-extensions.md  -  Issue 8](./flarelette-extensions.md#issue-8).

### Ephemeral Key Rotation

The internal Ed25519 signing keypair is generated fresh on every deploy by the GitHub Actions pipeline. The private key is injected as a Worker Secret and never stored or committed. After a deploy, any internal JWT signed with the previous key is invalid.

### Algorithm: ES512

All external tokens are signed and verified using ES512  -  ECDSA with the P-521 curve and SHA-512. This is the strongest asymmetric JWT algorithm available.

- Asymmetric  -  the OIDC Worker signs with a private key; all other Workers verify with the public JWKS. No shared secret.
- A subject to compelled access provider hands over the public key, which is already public.
- Algorithm is pinned at the Worker level  -  tokens signed with any other algorithm are rejected, preventing downgrade attacks.

### Known Gap: Internal JWTs Are Classical-Only

Internal JWTs use EdDSA (Ed25519), which is broken by Shor's algorithm on a capable quantum computer. This is lower priority than content encryption because the JWTs are short-lived, keys rotate per deploy, and content is protected by the PQ layer regardless. Tracked in [flarelette-extensions.md  -  Issue 7](./flarelette-extensions.md#issue-7).

### Known Gap: Internal JWT Is Not Request-Bound

The internal JWT authenticates the gateway to the downstream Worker but does not bind to the specific request payload. Short TTL limits the blast radius. Tracked in [flarelette-extensions.md  -  Issue 9](./flarelette-extensions.md#issue-9).

---

## Encryption Architecture

### Two Independent Layers

The PQ encryption layer operates in the browser, on content, before any request reaches the Gateway. It is independent of both JWT layers.

| Compromise | Attacker capability |
|---|---|
| OIDC | Can route requests  -  cannot read content |
| Gateway | Can route requests  -  cannot read content |
| Internal JWT forgery | Can route requests  -  cannot read content |
| Content breach | Requires compromising member devices and passkey-wrapped key bundles |

OIDC and the gateway fabric control who can send and receive requests. The PQ layer controls who can read the content. They are complementary and independent.

### Post-Quantum Hybrid Encryption

Content is encrypted with a hybrid classical + post-quantum scheme. Breaking it requires simultaneously defeating two independent cryptographic primitives. This provides defense against both present-day adversaries and future quantum computers.

This is not experimental. The hybrid KEM approach is the same deployed by Cloudflare, Chrome, Signal, and Apple iMessage in production today.

**Threat: Harvest Now, Decrypt Later.** A sufficiently advanced quantum computer running Shor's algorithm breaks elliptic curve cryptography. Content encrypted today with purely classical algorithms could be intercepted and stored, then decrypted years from now when quantum hardware matures. The post-quantum KEM half is designed to resist this.

**Why hybrid.** The scheme provides OR security: breaking it requires breaking both the classical KEM AND the post-quantum KEM simultaneously. If one falls, the other still holds. This also hedges against implementation risk in the post-quantum primitives  -  a bug in the PQ half still leaves classical security fully intact.

All algorithm choices are encapsulated in flarelette-crypto. Application code calls `encryptDoc()`, `decryptDoc()`, `signPrekey()`, `verifyPrekey()`  -  it never touches raw primitives or imports from underlying crypto libraries directly. When algorithms rotate, flarelette-crypto changes; nothing else does.

### Security Guarantees

These are the guarantees flarelette-crypto provides. The specific algorithms delivering them are implementation details owned by that package.

- **Hybrid KEM:** content encryption requires breaking two independent cryptographic primitives simultaneously  -  one classical, one post-quantum
- **Authenticated encryption:** ciphertext tampering is detected before decryption (Encrypt-then-MAC)
- **Forward secrecy (messaging):** compromise of long-term keys does not expose past messages
- **Quantum-resistant signatures (messaging):** prekey bundle integrity holds against quantum attackers
- **Channel binding:** keys derived for one channel cannot decrypt content from another

---

## Access Control & Membership

### Onboarding Flow

```
Admin creates channel
  -> generates channel key
  -> stores encrypted key bundle for self

New member joins:
  -> admin generates single-use invite token (short TTL, stored in KV)
  -> app produces short invite link
  -> admin pastes link into Signal
  -> user clicks link, registers passkey
  -> invite token consumed, key bundle created, auto-approved
  -> Signal message confirms access is live
```

The Signal notification step does real security work  -  it's the out-of-band proof that the server action was authorized by a human the recipient already trusts. Don't skip it.

The single-use token and short TTL mean a leaked invite link has a narrow attack window.

### Revocation

Admin removes the user's key bundle. Re-key the channel if the sensitivity warrants it, redistribute to remaining members, notify the group over Signal.

### Device Recovery

Enroll a backup passkey on a second device at registration. Alternatively, distribute a recovery code over Signal at onboarding. There is no recovery path without a pre-enrolled backup credential or an out-of-band recovery ceremony.

---

## Device Theft & Unauthorized Access

### The Core Rule: Channel Key Never Touches Disk

The channel key lives in memory only  -  derived fresh on each passkey authentication, zeroed out on idle timeout, app backgrounding, or sign-out. Encrypted blobs can be cached in IndexedDB freely (they're useless without the key). The key itself must never be written to IndexedDB, localStorage, or any persistent storage.

An attacker with physical access to a locked device gets nothing useful from the local cache.

### IndexedDB vs localStorage

localStorage is the wrong choice on both security and capability grounds  -  synchronous, string-only, no fine-grained control over deletion, more easily fingerprinted.

IndexedDB is the right call. It's async, supports binary data (ArrayBuffer) natively, and lets you be surgical about purges. Neither is encrypted at rest at the OS level, which is exactly why the channel key must never touch either of them.

### Identity Verification on Launch

On every app open, require passkey re-authentication before touching the local cache. Not a session cookie check  -  an active passkey challenge. A session token can be stolen; a passkey assertion requires the enrolled device and the user's biometric or PIN. There is no skip or bypass.

```
App launch
  -> passkey challenge (required, no skip)
  -> success -> unwrap channel key into memory only
  -> load encrypted blobs from IndexedDB
  -> decrypt in memory for display

Failure / timeout / background threshold exceeded
  -> zero out in-memory channel key
  -> purge decrypted cache from IndexedDB if threshold reached
  -> require full re-auth to continue
```

### Retry Policy & Lockout

A hard cutoff (e.g. 5 attempts then wipe) is predictable and exploitable  -  an attacker tries 4 attempts per session, resets, repeats. Use exponential backoff instead, with lockout state persisted in IndexedDB so it survives a page refresh.

| Attempt | Lockout |
|---|---|
| 1 - 2 | Immediate retry |
| 3 | 30 seconds |
| 4 | 5 minutes |
| 5 | 1 hour |
| 6 | Purge local cache, require re-onboard from server |

Purging the local cache is not data loss  -  encrypted blobs remain on the server. On next successful auth the cache rebuilds. The user loses convenience, not content.

### Idle & Background Timeout

Zero out the channel key on any of:

- Passkey challenge failure (per retry policy above)
- Idle timeout  -  configurable, default 15 minutes
- App backgrounded beyond threshold (e.g. 5 minutes)
- Tab close or page unload
- Explicit sign-out

Idle and background timeouts require re-authentication but do not purge the local cache. Only failed auth attempts trigger a purge.

---

## Duress Credential (Panic / Honeypot)

High-security physical access systems use two valid credentials: one that grants normal access, and one that grants access but silently triggers a secondary action. The same pattern applies here.

### How It Works

At enrollment, the user registers two passkeys: their real credential and a designated duress credential. Both are valid WebAuthn assertions  -  the Worker cannot distinguish between them. Only the client knows which was used.

When the duress credential is used:

- The app authenticates successfully  -  no visible failure that might escalate a confrontation
- The real channel key is zeroed from memory and the local cache is purged silently
- A decoy workspace renders  -  convincing UI, plausible-looking but empty or fabricated content
- A silent Worker-side event fires: logged to D1, webhook to an external endpoint, or admin notification

The admin notification must be entirely server-side. If it surfaces on the compromised device  -  a Signal message, a push notification  -  the attacker sees it.

### Timing Parity

The decoy workspace must match the real workspace in load time and behavior. If the real app takes 800ms to decrypt and render, and the decoy loads in 200ms, an attacker who has used the app before will notice. Fake the latency.

### Decoy Channel (Simpler Alternative)

If a second passkey enrollment adds too much onboarding friction: every user has a real channel and a decoy channel. Under duress, they authenticate normally and navigate to the decoy. The weakness is it relies on deliberate user action under pressure, which is unreliable. The duress passkey approach is more robust because it requires no decision-making in a stressful moment.

### Enrollment

Duress credential enrollment happens at the same time as the primary passkey, prompted explicitly during onboarding. Store a flag server-side (per credential ID) indicating which is the duress credential  -  this flag is only readable by the Worker, never exposed to the client in a way that could be inspected by an attacker holding the device.

### flarelette-hono Integration

`isDuress` is a standard JWT claim set by the OIDC Worker at token issuance. `authGuard` does not set it, interpret it, or act on it  -  authentication and authorization succeed normally for duress sessions. The application layer owns the branching behavior.

```typescript
app.post('/api/docs',
  authGuard(memberPolicy),
  async (c) => {
    const auth = c.get('auth')
    if (auth.isDuress) {
      await triggerDuressProcedure(auth.sub, c.env)
      return c.json({ docs: DECOY_DOCS })
    }
    // real handler
  }
)
```

See [flarelette-extensions.md  -  Issue 3](./flarelette-extensions.md#issue-3) for the `isDuress` AuthContext type change required in flarelette-hono.

---

## Authentication Stack

Three packages in a clean hierarchy. Each layer has a single responsibility.

| Layer | Package | Responsibility |
|---|---|---|
| Your application |  -  | App logic, routes, business rules, duress branching, crypto wiring |
| HTTP middleware | flarelette-hono | `authGuard()`, policy builder, context helpers, logging |
| JWT auth | flarelette-jwt | Signing, verification, JWKS, key management (via jose) |
| Data protection | flarelette-crypto | Hybrid KEM, content encryption, key bundles (via noble suite) |
| JWT crypto | jose | JWT-specific crypto  -  registered JWA algorithms only (RFC 7518) |
| Classical crypto | @noble/curves + @noble/hashes | Classical KEM, key derivation, MAC (audited) |
| Post-quantum crypto | @noble/post-quantum | PQ KEM, PQ signatures (algorithm choices internal to flarelette-crypto) |
| Symmetric | Web Crypto API | Authenticated encryption  -  native, hardware-accelerated |

`flarelette-jwt` and `flarelette-crypto` are parallel platform packages  -  neither depends on the other. `flarelette-hono` depends only on `flarelette-jwt`. Your application imports all three and wires them together.

### flarelette-hono Middleware Stack

```typescript
app.use('*', createLogger({ service: 'your-app' }))
app.use('/api/*', authGuard(memberPolicy))
```

Policies are defined once and reused:

```typescript
const memberPolicy = policy().rolesAny('member', 'admin')
const adminPolicy  = policy().rolesAny('admin')
const readPolicy   = policy().rolesAny('member', 'admin').needAll('read:docs')
```

Roles and permissions are claims in the JWT, set by the OIDC Worker based on channel membership in D1. An admin removing a member revokes their next token  -  the change takes effect within one TTL window (default 15 minutes).

### Input Validation

All endpoints that accept input use Zod schemas via `@hono/zod-validator`. Auth and validation are composed as separate middleware  -  neither depends on the other, both must pass.

---

## Identity in Transit, Nothing Identifiable at Rest

The guiding storage principle: the JWT carries identity in transit for authorization. Once the Worker has done its authz job, nothing identifiable is written to storage in plaintext.

### In Transit

The Worker sees the `sub` claim from the JWT on every request. It uses this to enforce membership policy, then routes the request. This is intentional and necessary  -  the Worker must know who is making the request to authorize it. The JWT is short-lived (15 min TTL) and ephemeral. Nothing about this needs to change.

### At Rest

Once the Worker has verified identity and authorized the request, its job is done. Everything written to D1, KV, R2, or Durable Objects must be either:

- **Opaque identifiers**  -  doc IDs, channel IDs, sequence numbers. No PII, no linkable metadata.
- **Encrypted with app keys**  -  anything that could identify a user, reveal behavior, or expose relationships. Only authenticated members can decrypt this; not Cloudflare, not the flarelette package owners, not app operators.

The minimum the server needs to function  -  and the only things stored in plaintext:

| Field | Why the server needs it |
|---|---|
| Doc / message ID | Storage key |
| Channel ID | Access control scoping |
| Sequence number (messaging) | Ordering  -  server assigns this, clients use it |
| Membership boolean | User X can access channel Y  -  yes/no, no details |

Everything else  -  timestamps, sender identity, document titles, display metadata, recipient details  -  is encrypted client-side before it reaches the server and stored as part of the encrypted blob.

### The `sub` Claim at Rest

The `sub` claim is an opaque identifier  -  no PII on its own  -  but it's stable and linkable across requests. Storing it in plaintext in message envelopes or document records allows Cloudflare to build a behavioral graph even without reading content.

Don't store `sub` in plaintext at rest. Use it in transit for authz, then encrypt it as part of the message or document payload. Members can read who sent what; the server cannot.

### What Cloudflare Sees

Cloudflare sees connection IPs, request timing, and the opaque identifiers used as storage keys. It does not see content, sender identity, timestamps, or membership details beyond the boolean access check.

This is a meaningful improvement over treating this as equivalent to Signal's metadata exposure. Signal is a privacy-focused organization with legal structures built around resisting metadata requests. Cloudflare is a US infrastructure company that complies with lawful process. Minimizing what Cloudflare can hand over  -  by ensuring there's nothing useful to hand over  -  is the correct response to that difference.

For users who require IP privacy, this architecture is not sufficient without additional routing (Tor, mixnet). Document this clearly in threat model communication to users.

---

## Known Limits & Mitigations

A honest accounting of what this architecture cannot fully solve, and what it does to reduce the risk.

### 1. Coerced Passkey Gesture

The entire trust chain collapses to a single biometric or PIN gesture. A sophisticated adversary with physical access doesn't need to break cryptography  -  they need to compel the gesture. No technical control fully prevents this.

**Mitigations:**
- The duress credential provides a silent escape path  -  but only if the user uses it. Make it as automatic as possible: train users at onboarding, suggest making the duress passkey a physically distinct gesture (e.g. non-dominant hand), and ensure the decoy workspace is convincing enough to hold up under inspection.
- Explicit onboarding documentation on when and how to use the duress credential.
- Pre-planned cover story for the decoy workspace contents.

**Residual:** physical coercion with unlimited time defeats this. Document that limit plainly to users.

---

### 2. Cloudflare Infrastructure Compulsion (NSL / MLAT)

Cloudflare is a US company subject to National Security Letters, which carry gag orders. A compelled Worker could be instrumented to log request metadata without your knowledge.

**Mitigations:**
- Client-side PQ encryption means a compromised Worker sees only ciphertext  -  content is protected regardless of infrastructure compromise.
- Nothing identifiable is stored in plaintext at rest  -  a legal demand gets opaque IDs and encrypted blobs.
- Self-hosted OIDC provider means there is no third-party auth provider to separately compel.
- Short JWT TTLs (15 min) and per-deploy ephemeral internal keys limit the value of any captured token.
- **EU jurisdiction:** when budget allows, designate Durable Objects and D1 to Cloudflare's EU jurisdiction. US law enforcement requesting EU-jurisdictioned data must go through MLAT  -  slower, more visible, more limited in scope than a domestic legal demand. This is a paid-plan feature; free tier does not support jurisdiction hints.

**Residual:** traffic analysis  -  Cloudflare sees `sub` values correlated with request timing and frequency even without content. Largely unsolvable without mixnet routing.

---

### 3. Compromised Client / Browser Supply Chain

The browser is a hostile environment. Extensions, compromised npm dependencies, and malicious scripts can read in-memory state. The channel key lives in memory  -  a sufficiently privileged process on the same machine can read it.

**Mitigations:**
- Pin dependency versions with lockfiles and verify checksums in CI  -  don't pull latest on every build.
- Subresource Integrity (SRI) for any CDN-loaded assets.
- The flarelette-crypto abstraction boundary makes supply chain monitoring easier  -  one audited package boundary rather than scattered `@noble/*` imports.
- Automate dependency update PRs (Dependabot / Renovate) with mandatory manual review before merge  -  fast but not fully automated.
- Regular security audits of the dependency tree.
- A compromised OS or hardware-level attack (keylogger, memory scrape) is out of scope and should be stated as such to users.

**Residual:** a compromised device defeats everything. This is the fundamental limit of any web app.

---

### 4. OIDC on Same Cloudflare Infrastructure

The OIDC provider  -  root of the auth chain  -  is a Cloudflare Worker. A single Cloudflare compromise gives an adversary both the auth layer and the storage layer.

**Mitigations:**
- Content encryption is independent of the auth layer. A compromised OIDC Worker can forge tokens and route requests  -  it cannot decrypt content.
- The Signal-based onboarding confirmation step catches silent membership injection  -  a forged token that adds a member would be visible if users verify invites over Signal. Don't skip the Signal confirmation step.
- Running OIDC on separate infrastructure is the stronger mitigation, but incompatible with free tier. Note this as a paid-tier upgrade path.

**Residual:** free tier constrains infrastructure separation. Accepted tradeoff; document explicitly.

---

### 5. Signal / SIM Swap Attack on Trust Bootstrap

Signal is the root of credential zero. Phone numbers are controlled by carriers, and carriers cooperate with law enforcement. A SIM swap before a Signal relationship is established breaks the trust chain at the root.

**Mitigations:**
- Safety number verification over Signal before sending anything sensitive. Make this a prompted, visible step in onboarding  -  not an optional buried feature.
- Surface the 'verify safety number' prompt prominently after first contact in the messaging app.
- Encourage users to verify safety numbers in person or via a secondary channel when possible.

**Residual:** if the SIM swap happens before the original Signal relationship was established, there is no safety number to compare against. No technical fix for this.

---

### 6. Traffic Analysis / `sub` Correlation

Every JWT in transit carries a stable `sub` claim. Cloudflare sees request timing, frequency, and source IP correlated against that identifier across sessions  -  a behavioral fingerprint even without content.

**Mitigations:**
- Batch requests where possible to reduce signal density.
- Use consistent polling intervals rather than purely event-driven requests, which leak behavioral patterns.
- Don't store `sub` in plaintext at rest anywhere  -  use it in transit only.
- EU jurisdiction (when available) adds legal friction to bulk metadata requests.

**Residual:** largely unsolvable without sealed sender / mixnet architecture. Out of scope.

---

### 7. Membership Graph Reconstruction

Even with encrypted metadata, the access control structure in D1 reveals that specific users share channels. Key bundle records are the tell  -  user A and user B both have bundles for channel X.

**Mitigation:**
- Use opaque, unlinkable storage keys for key bundles: `HMAC(channelId || sub, serverSecret)` rather than any derivation that directly encodes the relationship. Someone with the D1 database but not the server secret cannot reconstruct the membership graph.
- This should be a requirement in flarelette-crypto's key bundle storage design  -  see [flarelette-extensions.md  -  Issue 6](./flarelette-extensions.md#issue-6).

---

### 8. `@noble/post-quantum` Implementation Risk

`@noble/post-quantum` has not yet received an independent security audit. ML-KEM-1024 risk is mitigated by the hybrid design. ML-DSA-87 for prekey signatures has no classical fallback.

**Mitigations:**
- Interface abstraction in flarelette-crypto means the signature algorithm can be swapped without application code changes. Ships with the best audited option available at release time  -  Ed25519 if the audit hasn't landed, ML-DSA-87 when it has.
- Monitor `@noble/post-quantum` repository for audit announcements and security advisories.
- Automate dependency update PRs with mandatory manual review.

**Residual:** accepted and managed. The interface abstraction means exposure is bounded to flarelette-crypto internals.

---

### 9. Durable Object Region Concentration

Durable Objects have a home region. All WebSocket connections for a conversation route through that region  -  a concentrated, compellable location.

**Mitigations:**
- **EU jurisdiction** (paid tier): designates DO storage to EU jurisdiction, requiring MLAT for US law enforcement requests.
- **Short retention window:** 14-day hard message deletion minimizes what exists in the DO at any given time. A legal demand against a DO that retains 14 days of encrypted blobs is less valuable than one against indefinite retention.
- Sealed delete gives admins an immediate purge path for sensitive conversations.

**Residual:** single-region concentration is a Cloudflare architectural constraint. EU jurisdiction is the primary mitigation; free tier must accept this risk.

---

### 10. Undocumented Recovery Ceremonies

Device recovery, key rotation after a member leaves, and re-keying after a compromise all require out-of-band ceremonies over Signal. "Distribute over Signal" is currently the full specification. Ad-hoc ceremonies under pressure are where mistakes happen.

**Mitigation:**
- Before production, specify recovery ceremonies as step-by-step protocols, not prose descriptions. Who initiates, what out-of-band verification occurs, how new key material is distributed, what happens to historical content after a re-key.
- Surface recovery ceremony instructions inside the app at the point they're needed  -  not in external documentation that may not be consulted under pressure.
- Consider Signal's approach: document the ceremony, train users on it during onboarding, accept that it requires human judgment.

**Residual:** human process under pressure will always have failure modes. Minimize decisions required in the moment.

---

## Very Future Direction: Native Fat Client

The current architecture runs in the browser. A native app would meaningfully improve two specific things:

**Secure enclave key storage.** Native apps on iOS, Android, and macOS can store passkey private keys in hardware-backed secure enclaves (iOS Secure Enclave, Android StrongBox, macOS Secure Enclave). The private key is generated and used inside the enclave and cannot be extracted even with root access. WebAuthn in the browser approximates this but the path is longer and less direct.

**Process isolation.** The browser's shared execution environment  -  extensions, injected scripts, the browser's own code  -  all run in the same process with access to the same memory. A native app eliminates that attack surface class entirely. Sensitive key material lives in an isolated process with no extension ecosystem.

**What a native app doesn't fix:**

The channel key still has to live in memory while the app is in use. A compromised OS  -  keylogger, memory scraper, malicious kernel extension  -  can still read it. The threat model boundary moves from "browser process" to "OS process" but doesn't disappear. Coerced gesture, compromised OS, and supply chain attacks are unaffected.

**The cost:**

Separate codebases or a cross-platform framework per platform (iOS, Android, macOS, Windows, Linux). Each platform has its own secure enclave API, passkey implementation, and key storage model. Electron is essentially Chromium in a box and largely defeats the purpose. Tauri (Rust core, system webview for UI) is the least-bad cross-platform option if this direction is pursued  -  proper secure enclave integration per platform, auditable Rust crypto layer, flarelette-crypto abstraction still applies.

Zero-install, zero-update-friction advantages of the web app are lost. For small trusted groups with technically capable members this may be acceptable; for broader adoption it's a significant barrier.

**When to consider it:**

After the web app is shipped, stable, and the threat model has been validated against real usage. This is a V2 decision with much better information about who the users are and what they actually need. Not a near-term priority.

---
---

# Secure Messaging App

App-specific architecture for the messaging companion. This doc covers what's unique to this app  -  primarily the Double Ratchet, Durable Objects, and group messaging. For the shared trust model, authentication stack, gateway pattern, encryption primitives, and device security  -  read [platform.md](./platform.md) first. For the document platform  -  read [docs-app.md](./docs-app.md).

---

## Overview

A secure messaging companion to the document platform. Messages are end-to-end encrypted with the same X25519 + ML-KEM-1024 hybrid scheme used for documents. The server stores and forwards opaque ciphertext. A legal demand gets encrypted blobs, delivery metadata, and nothing useful.

The messaging app runs alongside the document platform on the same Cloudflare stack. It shares the authentication layer (passkeys + OIDC), the flarelette-crypto encryption primitives, and the trust bootstrap (Signal for credential zero). It does not share message storage  -  messages live in a separate Durable Object, not R2.

---

## What Changes vs. the Document Platform

| Concern | Document Platform | Messaging |
|---|---|---|
| Storage | R2 (blob store) | Durable Objects (per-conversation log) |
| Delivery | Pull on open | Real-time push via WebSocket |
| Encryption unit | Per-document key agreement | Per-message encryption, shared conversation key |
| Forward secrecy | None (channel key is long-lived) | Double Ratchet over the hybrid KEM |
| Collaboration model | Checkout/checkin lock | Concurrent delivery, ordering via logical clock |
| Message retention | Documents persist until deleted | Configurable retention + sealed delete |

---

## Infrastructure

Same Cloudflare stack. Messaging adds two primitives.

| Component | Role |
|---|---|
| Pages | React/TypeScript SPA  -  identical to document platform |
| Workers | API layer, JWT validation, message routing, invite management |
| Durable Objects | Per-conversation stateful actor  -  message log, WebSocket hub, delivery state |
| R2 | Encrypted media attachments |
| D1 / KV | Conversation index, encrypted key bundles, membership |
| Queues (optional) | Async delivery receipts and read-receipt fan-out for large groups |

Durable Objects are the right primitive here. Each conversation is a single DO instance  -  it holds the authoritative message log, manages WebSocket connections for all active members, and delivers messages in order.

---

## Why Not Reuse the Document Channel Key

The document platform uses a long-lived channel key  -  generated once, wrapped per-member, rotated manually on membership changes. That works for documents because document confidentiality is the threat.

For messaging, forward secrecy matters. If a device is seized or a long-term key is exposed, past messages should remain confidential. A long-lived channel key provides no forward secrecy  -  compromise of the key exposes the entire message history.

The solution is the Double Ratchet, the same algorithm used by Signal. It provides both forward secrecy and post-compromise security by continuously ratcheting the encryption keys as messages flow.

---

## Encryption Architecture

### Hybrid Double Ratchet

The standard Double Ratchet uses a classical Diffie-Hellman ratchet step. We replace the DH step with the hybrid KEM from flarelette-crypto. Everything else  -  the symmetric ratchet, chain keys, message keys  -  is identical to Signal's implementation.

Forward secrecy comes from the ratchet mechanism, not from the KEM itself. The hybrid KEM gives the ratchet step quantum resistance.

All algorithm choices are internal to flarelette-crypto. The messaging app calls `ratchetEncrypt()`, `ratchetDecrypt()`, `initSession()`  -  it never touches raw primitives.

| Component | Guarantee |
|---|---|
| DH Ratchet (KEM step) | Hybrid classical + PQ  -  quantum-resistant ratchet |
| Root KDF | Derives new root key + chain key from ratchet output |
| Chain KDF | Advances chain key, derives message key |
| Message encryption | Authenticated encryption with per-message nonce |
| MAC | Encrypt-then-MAC  -  same pattern as document platform |
| Initial key agreement | PQ-X3DH (see below) |

### Initial Key Agreement: PQ-X3DH

Before the Double Ratchet starts, sender and receiver need a shared secret to initialize it. Signal uses X3DH (Extended Triple Diffie-Hellman). We use a PQ variant  -  each DH operation is replaced with the hybrid KEM from flarelette-crypto.

Each user publishes a prekey bundle to the server (stored in KV):

```typescript
interface PrekeyBundle {
  identityKey:     { classical: Uint8Array, postQuantum: Uint8Array }  // long-term
  signedPrekey:    { classical: Uint8Array, postQuantum: Uint8Array }  // medium-term, rotated weekly
  prekeySignature: Uint8Array                                           // PQ signature over signedPrekey
  oneTimePrekeys:  { classical: Uint8Array, postQuantum: Uint8Array }[] // consumed per-session, optional
}
```

The prekey signature uses a post-quantum digital signature algorithm (internal to flarelette-crypto) to authenticate the signed prekey and prevent server-side prekey substitution attacks.

Session initialization (sender side):

```
1. Fetch recipient prekey bundle from Worker
2. flarelette-crypto.verifyPrekeyBundle(bundle)  -  verify PQ signature on signedPrekey
3. flarelette-crypto.initSession(myKeypairs, recipientBundle) -> rootKey
4. flarelette-crypto.initRatchet(rootKey) -> ratchetState
```

The one-time prekey is consumed server-side  -  the Worker marks it used on fetch. If exhausted, session initialization proceeds without it (weaker forward secrecy for that session; flarelette-crypto documents this as a degraded state).

### Prekey Signature Algorithm

Prekey bundles are stored server-side and fetched at session initialization  -  a long-term storage target. A harvest-now attack could enable a future quantum attacker to forge prekey signatures and mount a prekey substitution attack. flarelette-crypto uses a post-quantum signature scheme for prekey signing to close this threat.

The signature algorithm is an implementation detail of flarelette-crypto. The package will ship with the best audited option available at release time. The interface  -  `signPrekey()`, `verifyPrekeyBundle()`  -  stays stable as the underlying algorithm evolves.

Key verification UX: expose a safety number (hash of the concatenated identity public keys) that users can compare out-of-band over Signal, identical to Signal's safety numbers. Surface a 'verify safety number' prompt after the first message in a new conversation.

### Per-Message Overhead

Per-message overhead is approximately 1.7KB  -  dominated by the ratchet header carrying the ephemeral public keys for the hybrid KEM step. For text messages this overhead exceeds the payload. Worth accepting given the threat model, but document it for users on constrained connections.

Signal's overhead is ~160 bytes (classical only). The difference is the cost of quantum resistance at the ratchet step.

---

## Message Storage and Delivery

### Durable Object Architecture

Each conversation is a Durable Object. The DO holds the encrypted message log, manages WebSocket connections for online members, and enforces delivery ordering.

The DO never sees plaintext. It stores and forwards ciphertext blobs. Message ordering is enforced by a server-assigned monotonic sequence number. Sender identity, timestamps, and message content are all inside the encrypted payload  -  the DO only needs the sequence number to do its job.

```
ConversationDO:
  state.storage.put(`msg:${seqNo}`, encryptedEnvelope)
  broadcast to connected WebSockets: { seqNo, envelope }
  on client connect: send all msgs from client's last_seen_seq
```

### Message Envelope

The envelope has two parts: a plaintext outer shell with only what the DO needs for ordering and delivery, and an encrypted inner payload containing everything else.

```typescript
// Stored in DO  -  plaintext, server-readable
interface MessageShell {
  seqNo: number  // assigned by DO, monotonic  -  ordering only
}

// Encrypted  -  only members can read this
interface MessagePayload {
  id:             string  // UUID
  conversationId: string
  senderId:       string  // sub claim  -  encrypted, members only
  sentAt:         string  // ISO timestamp  -  encrypted, members only
  body:           unknown // message content
}

// Stored in DO  -  opaque to server
interface EncryptedMessage {
  seqNo:         number  // matches MessageShell.seqNo
  ratchetHeader: string  // base64: opaque KEM encapsulation from flarelette-crypto
  nonce:         string  // base64: encryption nonce
  mac:           string  // base64: authentication tag over ciphertext
  ciphertext:    string  // base64: encrypted MessagePayload
}
```

The server cannot correlate messages to senders, timestamps, or content. It assigns sequence numbers and routes blobs.

### Delivery Model

**Online:** WebSocket delivery. The DO maintains a WebSocket connection per active member and broadcasts envelopes immediately on receipt.

**Offline:** Polling on reconnect. The client sends its last seen sequence number; the DO replies with all messages from that point forward.

```
Client connect:
  -> WebSocket handshake to DO (JWT validated by Worker before upgrade)
  -> Client sends: { type: 'sync', lastSeq: 142 }
  -> DO replies: { type: 'backfill', messages: [...msgs from seq 143 onward] }
  -> DO adds client to broadcast set

Message send:
  -> Client POST /api/conversations/:id/messages (JWT validated by Worker)
  -> Worker forwards ciphertext to DO
  -> DO assigns seqNo, stores, broadcasts to all connected WebSockets
  -> Sender receives own message back as delivery confirmation
```

### Delivery Receipts

The DO tracks delivery state as `{ seqNo -> delivered: boolean }`  -  no sender, no recipient, no timestamp. Members can see whether a message was delivered; the server cannot identify who sent or received it.

### Message Retention

Messages are hard-deleted after 14 days. This is not configurable  -  it's a deliberate threat model decision that minimizes the legal demand window and limits the value of a seized device.

**Server-side enforcement via DO alarm:**

On the first message in a conversation, the DO sets an alarm 14 days out. Each new message resets the alarm. When the alarm fires, the DO deletes all messages older than 14 days from SQLite storage and reschedules itself if any messages remain.

```typescript
// On each incoming message
await this.ctx.storage.setAlarm(Date.now() + 14 * 24 * 60 * 60 * 1000)

// Alarm handler
async alarm() {
  const cutoff = Date.now() - 14 * 24 * 60 * 60 * 1000
  await this.ctx.storage.sql.exec(
    'DELETE FROM messages WHERE createdAt < ?', cutoff
  )
  // Reschedule if messages remain
  const oldest = await this.ctx.storage.sql.exec(
    'SELECT createdAt FROM messages ORDER BY createdAt ASC LIMIT 1'
  ).one()
  if (oldest) {
    await this.ctx.storage.setAlarm(oldest.createdAt + 14 * 24 * 60 * 60 * 1000)
  }
}
```

Each `setAlarm()` call is billed as a single row write  -  negligible cost, free tier compatible.

**Client-side enforcement:**

The local IndexedDB cache purges messages on the same 14-day schedule. Purge is triggered on app open, keyed off the message's `sentAt` timestamp from the decrypted payload. The server and client enforce the same window independently  -  a device that hasn't connected in 14 days will purge its local cache on next open even if the server already deleted the ciphertext.

**R2 media attachments:**

Media attachments stored in R2 use a native 14-day lifecycle rule  -  no code required. Set once in the R2 bucket configuration.

**Sealed delete** remains available for admins who need to destroy a conversation immediately regardless of retention window  -  see [platform.md](./platform.md).

---

## Group Messaging

### Key Distribution Problem

The Double Ratchet is designed for two-party sessions. For groups, Signal uses the Sender Keys protocol  -  each member maintains a chain key for their outbound messages and distributes it to group members when they join or when the group changes.

We use a PQ variant: the Sender Key distribution message is encrypted using the recipient's prekey bundle (PQ-X3DH), wrapping the Sender Key in the hybrid KEM.

| Group size | Approach |
|---|---|
| 2 members | Full Double Ratchet  -  per-message forward secrecy |
| 3 - 20 members | PQ Sender Keys  -  one encryption per member per key distribution |
| 20+ members | PQ Sender Keys + consider whether this threat model is appropriate for that group size |

### Group Key Distribution Flow

```
Member A sends to group (first message or after ratchet step):
  1. Generate or advance sender chain key
  2. For each member B in group:
     a. Fetch B's prekey bundle
     b. Encrypt sender chain key using PQ-X3DH -> session secret
     c. Wrap chain key: AES-256-GCM(session_secret, chain_key)
  3. Post distribution message: { type: 'key_dist', wrapped_keys: { memberId -> wrappedKey }[] }
  4. Post encrypted message using current sending chain
```

Distribution message overhead scales with group size. For a 10-person group, each key distribution message contains 10 wrapped keys (~16KB total). This happens once per ratchet step, not per message.

### Membership Changes

When a member is removed, re-key the group  -  remaining members generate new sender chain keys, distribute to remaining members only, removed member's prekey bundle invalidated server-side, notify over Signal. The removed member retains access to messages they received before removal.

---

## Authentication & Access Control

### What Is Inherited Unchanged

Authentication is identical to the document platform: passkeys + OIDC, ES512 JWT, flarelette-hono middleware stack, policy-based authorization. The duress credential pattern applies  -  a duress passkey triggers silent cache purge and renders a decoy conversation instead of a decoy document.

The WebSocket upgrade path requires JWT validation before the upgrade. The Worker validates the JWT, then passes the authenticated connection to the Durable Object. The DO trusts the Worker's authentication  -  it does not re-validate JWTs.

### Prekey Bundle Trust

Prekey bundles are published to the server and fetched by other members. The server can serve malicious bundles  -  this is the prekey substitution attack. ML-DSA-87 signatures on signed prekeys mitigate this if members verify the signature against an identity key they obtained through a trusted channel.

**Key verification UX:** expose a safety number (SHA-512 of the concatenated identity public keys) that users can compare out-of-band over Signal, identical to Signal's safety numbers. Surface a 'verify safety number' prompt after the first message in a new conversation.

### isDuress Propagation

The OIDC Worker sets `isDuress: true` in the external JWT. The Gateway must propagate this claim into the internal JWT so the Messaging Worker can route to the decoy conversation. Without this, the Messaging Worker always sees a normal session. Tracked in [flarelette-extensions.md  -  Issue 10](./flarelette-extensions.md#issue-10).

---

## Client-Side Implementation Notes

### Key Storage

Same rules as the document platform  -  the Double Ratchet root key never touches IndexedDB or localStorage. The ratchet state (chain keys, message keys, ratchet keypairs) is sensitive key material and must be encrypted at rest.

Use `flarelette-crypto.deriveStorageKey(assertion)` to get a stable wrapping key after passkey authentication. This abstracts the PRF-with-fallback logic  -  see [platform.md  -  PRF Extension for Storage Key Derivation](./platform.md#prf-extension-for-storage-key-derivation) for the full approach.

```typescript
// After passkey authentication
const storageKey = await flarelette-crypto.deriveStorageKey(assertion, userId)

// Wrap ratchet state before writing to IndexedDB
const wrapped = await flarelette-crypto.wrapRatchetState(ratchetState, storageKey)
await idb.put('ratchet', wrapped, conversationId)

// Unwrap on next authentication
const storageKey = await flarelette-crypto.deriveStorageKey(assertion, userId)
const ratchetState = await flarelette-crypto.unwrapRatchetState(wrapped, storageKey)
```

### Message Key Caching

The Double Ratchet skips ahead to deliver out-of-order messages by pre-computing message keys for future chain positions. Store these temporarily, encrypted in IndexedDB. Purge skipped keys older than 1000 messages or 7 days.

### Media Attachments

Encrypt media client-side before upload. Generate a random content encryption key (CEK) per attachment  -  do not reuse the message key. Include the CEK in the encrypted message body. The server sees an encrypted blob in R2 and a ciphertext message; it cannot link them without the message key.

```typescript
const cek           = crypto.getRandomValues(new Uint8Array(32))
const encryptedBlob = await encryptDoc(attachment, cek)  // flarelette-crypto
const r2Key         = crypto.randomUUID()
await r2.put(r2Key, encryptedBlob)  // Worker uploads to R2

// Include in message body (encrypted with ratchet message key)
const messageBody = { type: 'media', r2Key, cek: toBase64(cek), ... }
```

---

## New flarelette-crypto Exports Required

The messaging app needs the following additions beyond what the document platform requires. These are a meaningful implementation effort  -  plan as a separate milestone after the document platform primitives are stable.

| Export | Purpose |
|---|---|
| `generatePrekeyBundle()` | Generates identity keys, signed prekey, one-time prekeys; signs with ML-DSA-87 |
| `verifyPrekeyBundle()` | Verifies ML-DSA-87 signature on signed prekey |
| `initSession()` | PQ-X3DH session initialization  -  returns initial root key |
| `initRatchet()` | Initialize Double Ratchet state from root key |
| `ratchetEncrypt()` | Advance ratchet, derive message key, encrypt message body |
| `ratchetDecrypt()` | Advance ratchet, derive message key, decrypt message body |
| `wrapRatchetState()` | Encrypt ratchet state for IndexedDB storage |
| `unwrapRatchetState()` | Decrypt ratchet state from IndexedDB |

Tracked in [flarelette-extensions.md  -  Issue 11](./flarelette-extensions.md#issue-11).

---

## What the Server Sees

The server assigns sequence numbers and routes encrypted blobs. It does not see sender identity, timestamps, message content, or delivery recipients. See [platform.md  -  Identity in Transit, Nothing Identifiable at Rest](./platform.md#identity-in-transit-nothing-identifiable-at-rest) for the full storage principle.

Prekey bundle fetch events are not logged  -  session initialization is not visible to the server.

Cloudflare sees connection IPs and request timing. For users who require IP privacy, this is not sufficient without additional routing. Document this in threat model communication to users.

---

## Crypto Guarantees

All algorithm choices are internal to flarelette-crypto. These are the guarantees the messaging app depends on:

| Guarantee | Mechanism |
|---|---|
| Quantum-resistant key exchange | Hybrid classical + PQ KEM at every ratchet step |
| Forward secrecy | Double Ratchet  -  past messages safe if long-term keys are compromised |
| Post-compromise security | Double Ratchet  -  future messages safe after a compromise is healed |
| Prekey bundle integrity | PQ digital signatures  -  resistant to harvest-now forgery attacks |
| Authenticated encryption | Encrypt-then-MAC  -  ciphertext tampering detected before decryption |
| Channel isolation | Key derivation is channel-bound  -  keys from one conversation can't decrypt another |

---

## Tradeoffs

**What this gives up:**
- Synchronous delivery guarantees  -  WebSocket delivery is best-effort; seqNo sync on reconnect is the reliability mechanism
- IP privacy  -  Cloudflare sees connection IP; no Tor or mixnet routing
- One-time prekey exhaustion  -  if a user's one-time prekeys run out, session initialization proceeds without them (weaker forward secrecy for that session)
- Real-time read receipts for large groups  -  fan-out is O(n) per receipt; use Queues for groups > 20
- Message history beyond 14 days  -  hard deleted, non-negotiable

**What this gets right:**
- Post-quantum forward secrecy via PQ Double Ratchet
- Prekey bundle integrity via PQ digital signatures
- No server-side plaintext  -  ever. Not content, not sender identity, not timestamps.
- Cloudflare cannot identify who sent what, when, or to whom
- 14-day hard retention minimizes legal demand window and seized-device value
- Same trust model as the document platform  -  explicit, auditable, Signal-bootstrapped
- Entire stack on Cloudflare  -  zero-ops posture, no additional infrastructure
- flarelette-crypto handles all crypto  -  application code does not touch raw primitives

---

## Future Direction: Peer-to-Peer Delivery

The current architecture stores encrypted message blobs on the server (Durable Objects) to handle offline delivery. A future milestone could eliminate server-side message storage entirely for online peers.

**How it would work:**

When both peers are online, messages flow directly over a WebRTC DataChannel  -  the server acts as a signaling layer only (ICE candidate exchange, session negotiation) and never touches message content. OIDC authentication still applies at the signaling layer to verify identity and enforce membership before facilitating a connection. The PQ Double Ratchet runs on top of the DataChannel payload  -  WebRTC's DTLS transport provides one encryption layer, the hybrid PQ ratchet provides a second.

For offline peers, the architecture falls back to the current DO-buffered model with the same 14-day hard delete. The server only ever holds a message if the recipient was offline at send time.

**What this gains:**
- Genuinely nothing at rest for online delivery  -  not even encrypted blobs
- No legal demand yields message content or metadata for synchronous conversations
- Signaling server is stateless  -  no Durable Objects needed for real-time delivery

**What it trades off:**
- Offline delivery reliability  -  if Alice's device goes offline before Bob reconnects, the message is lost unless buffered
- Multi-device sync requires Alice to maintain separate DataChannels per device
- Group messaging sends N-1 copies  -  no server fan-out
- NAT traversal fails on some corporate networks, forcing TURN relay fallback (which routes through a server anyway)
- No message history if a device is lost  -  nothing to sync from

**When to consider it:**

This is the right architecture for synchronous communication between online peers  -  real-time sessions, live collaboration. The current server-buffered model remains the right default for async messaging where delivery reliability matters. A hybrid approach  -  P2P when both peers are online, server buffer as fallback  -  gives the best of both without sacrificing reliability.

Not a near-term priority. Plenty to build before getting here.

---
---

# Secure Collaborative Document Platform

App-specific architecture for the document platform. This doc covers what's unique to this app. For the shared trust model, authentication stack, gateway pattern, encryption primitives, and device security  -  read [platform.md](./platform.md) first.

---

## Overview

A self-hosted-style secure document platform built on Cloudflare's stack. Documents are end-to-end encrypted  -  the server stores and serves opaque blobs. Only authenticated, approved group members can decrypt content.

A legal demand gets encrypted blobs and metadata. Useful to an adversary only if they also compromise member devices.

---

## What This App Adds

| Concern | Platform default -> Docs app |
|---|---|
| Storage |  -  -> R2 encrypted blob store |
| Encryption unit |  -  -> per-document hybrid KEM |
| Forward secrecy |  -  -> none (channel key is long-lived; acceptable for documents) |
| Collaboration |  -  -> checkout/checkin lock, one editor at a time |
| Content retention |  -  -> documents persist until deleted |

---

## Encryption Architecture

### Channel Key

A symmetric key that encrypts all documents in a channel. Generated by the admin at channel creation. Never exists in plaintext on the server.

### Key Bundle

The channel key wrapped with each member's passkey-derived credential. Stored in D1/KV per user per channel. The server holds encrypted bundles it cannot read.

### Runtime Flow

```
User authenticates (OIDC + passkey)
  -> Worker validates JWT
  -> Worker returns encrypted key bundle
  -> Browser unwraps channel key locally (Web Crypto API)
  -> Documents encrypted/decrypted entirely in browser
  -> R2 only ever sees opaque encrypted blobs
```

### Key Management Options

Several approaches exist for bootstrapping and sharing keys, each with different tradeoffs.

| Approach | Notes |
|---|---|
| PBKDF2 / passphrase | Simple. Key derived locally from a strong passphrase shared over Signal. No infrastructure. Hard to rotate. |
| URL fragment (CryptPad model) | Key lives in the `#` fragment  -  browsers never send it to the server. Share the full URL to grant access. Revocation is hard. |
| Passkey-wrapped bundle | User's passkey credential wraps the key bundle. Best UX. Server holds encrypted bundle it can't read. **Recommended.** |
| Age / PGP keypairs | Per-user keypairs. Clean revocation. Solid security model, rough UX for non-technical users. |
| HashiCorp Vault | Enterprise key management. Undermines E2E story  -  a subject to compelled access Vault hands over keys. Better for server-side encryption at rest. |

### Credential Zero

Every scheme pushes the bootstrap problem back one level. Credential zero is a human problem, not a technical one  -  don't solve it in-band. Bootstrap over Signal. See [platform.md  -  Trust Model](./platform.md#trust-model).

Key rotation (when someone leaves a group) is a credential-one problem. You still need the trusted out-of-band channel to distribute the new key. Signal again.

### Post-Quantum Hybrid Document Encryption

Document content is encrypted with the hybrid KEM scheme from flarelette-crypto. Full rationale is in [platform.md  -  Encryption Architecture](./platform.md#encryption-architecture). Algorithm choices are internal to flarelette-crypto  -  the document platform calls the package API and does not depend on specific primitives.

#### Key Agreement Flow

```
Key generation (once per channel, stored in key bundle):
  flarelette-crypto.generateChannelKeypairs() -> keypair bundle per member

Encapsulation (encrypting a doc for a recipient):
  flarelette-crypto.encapsulateChannelKey(recipientPublicKeypairs, channelId)
    -> { encapsulation, masterKey }

Decapsulation (decrypting a doc):
  flarelette-crypto.decapsulateChannelKey(encapsulation, memberSecretKeypairs, channelId)
    -> masterKey
```

#### Document Encryption

```
flarelette-crypto.encryptDoc(plaintext, masterKey)
  -> { nonce, mac, ciphertext }

flarelette-crypto.decryptDoc(ciphertext, nonce, mac, masterKey)
  -> plaintext (or error on MAC failure  -  fails fast, no decryption attempted)
```

#### Channel Binding

The channel ID is bound into key derivation. Keys derived for channel A cannot decrypt content from channel B  -  even if the same member keypairs are enrolled in both. This is enforced inside flarelette-crypto; application code gets it for free by passing `channelId`.

#### Encrypted Document Envelope

```typescript
// Stored in D1/KV  -  plaintext, server-readable
interface DocIndex {
  id:        string  // UUID  -  storage key
  channelId: string  // access control scoping
}

// Stored in R2  -  opaque to server
interface EncryptedDoc {
  id:            string  // matches DocIndex.id
  channelId:     string  // bound in key derivation
  encapsulation: string  // base64: opaque KEM output from flarelette-crypto
  nonce:         string  // base64: encryption nonce
  mac:           string  // base64: authentication tag over ciphertext
  ciphertext:    string  // base64: encrypted DocPayload
}
```

#### Performance

Key agreement adds under 2ms on first open  -  imperceptible to users. For reference, the breakdown by operation:

| Operation | Time |
|---|---|
| Classical KEM | ~50µs |
| PQ KEM encapsulate | ~731µs |
| PQ KEM decapsulate | ~744µs |
| Key derivation | ~10µs |
| Symmetric encryption (typical doc) | <1ms, hardware-accelerated |
| **Total** | **<2ms** |

---

## Document Model

Documents are JSON envelopes, encrypted before upload. The Worker never sees plaintext. R2 is a dumb encrypted blob store.

The envelope has two parts: a plaintext outer shell with only what the server needs for storage and access control, and an encrypted inner payload containing everything else.

```typescript
// Plaintext  -  stored in D1/KV for indexing. Server can read this.
interface DocIndex {
  id:        string   // UUID  -  storage key only
  channelId: string   // access control scoping
  permanent: boolean  // retention flag  -  drives R2 lifecycle rule
}

// Encrypted  -  only members can read this
interface DocPayload {
  type:      'richtext' | 'spreadsheet' | 'checklist'
  title:     string
  content:   unknown   // editor-specific JSON
  owner:     string    // sub claim of creator, encrypted
  updatedAt: string    // ISO timestamp
  updatedBy: string    // sub claim of last editor, encrypted
}
```

The server index holds only `id`, `channelId`, and the `permanent` retention flag. Title, type, owner, timestamps  -  all inside the encrypted blob.

### Document Retention

Default expiry is 90 days, enforced via R2 object lifecycle rules  -  no code required. Permanent docs are explicitly opted in and stored indefinitely.

**Retention is configured per channel at creation time.** Options:

| Setting | Behaviour |
|---|---|
| Default (90 days) | All docs in the channel expire after 90 days unless marked permanent |
| Permanent default | All docs in the channel are permanent unless explicitly expired |
| Custom | Channel-level expiry window (e.g. 30 days, 1 year) |

**Marking a doc permanent:**

Any channel member can mark a doc permanent. The Worker updates the `permanent` flag in D1 and removes the R2 lifecycle tag from the object. Removing permanent status re-applies the channel's default expiry from that point forward  -  it does not backdate.

**Channel dissolution:**

When a channel is closed, all non-permanent docs are deleted immediately. Permanent docs require an explicit admin decision  -  archive to a new channel or delete. This prevents permanent docs from accumulating indefinitely from disbanded channels.

**R2 lifecycle rules:**

Expiring docs get an R2 lifecycle tag on upload keyed to the channel's expiry window. R2 handles deletion automatically within 24 hours of expiry. Permanent docs have no lifecycle tag. Changing a doc from expiring to permanent removes the tag; changing from permanent to expiring re-applies it.

Media attachments in R2 follow the same expiry window as their parent document.

### Editor Implementations

| Type | Implementation |
|---|---|
| Rich text | TipTap  -  lightweight, outputs JSON natively (not HTML), easy to serialize |
| Spreadsheet | 2D array in JSON + HyperFormula for formula evaluation |
| Checklists / kanban | Pure React state, trivially serializable |

---

## Collaboration Model

No real-time collaboration. Explicit save model  -  one editor at a time. A lightweight lock system prevents conflicts: when a user opens a doc for editing, the Worker writes a lock to KV with a TTL. Other users see a read-only view with an 'Alice is editing' indicator. Lock releases on save or TTL expiry.

Real-time collaboration is out of scope for this threat model. Operational transforms and CRDTs require a server that understands document structure  -  which means the server sees plaintext, or the encryption model gets significantly more complex. Either outcome undermines the core guarantee. TipTap has Yjs integration, but wiring it in would require rethinking the encryption architecture, not just adding a library.

---

## Reducing Friction Without Compromising Security

Most friction comes from unfamiliarity, not actual complexity. A well-designed onboarding flow eliminates most of it without touching the security model.

### Local Cache (IndexedDB)

After first load, the decrypted doc lives in IndexedDB. Subsequent opens are instant. Sync on save, background-sync on open to check for a newer version. This also gives basic offline support for free.

### Client-Side Search

Decrypt all docs locally, index in memory or IndexedDB with Fuse.js, search runs in the browser. The server index only holds observable metadata (doc ID, title, type, timestamp). Fine for small doc sets  -  the primary use case.

### Notifications

The Worker stores notification events (doc ID, who edited, timestamp) in D1 without touching content. Users see a badge on open. No content leakage, useful signal.

---

## Intentionally Constrained

Some things that feel like friction are load-bearing for this threat model:

- **Manual admin approval**  -  keeps the trust boundary explicit
- **Explicit saves**  -  no hidden auto-save race conditions
- **No real-time collaboration**  -  eliminates CRDT complexity and a class of sync bugs
- **Signal for bootstrap**  -  acknowledges that credential zero is a human problem

Don't sand these away.

---

## Tradeoffs

**What this gives up:**
- Real-time collaboration
- Rich formatting beyond TipTap's capabilities
- Automated onboarding
- Recovery without a pre-enrolled backup credential

**What this gets right:**
- No server operator can read your documents
- No Big Tech provider holds your data
- Minimal infrastructure, minimal attack surface
- Trust model is explicit, auditable, and understood by all members
- Near-zero ops burden compared to self-hosting Nextcloud or CryptPad
- Entire stack runs on Cloudflare free/cheap tier
- No third-party OIDC provider  -  auth infrastructure is fully self-owned
- ES512 algorithm pinning prevents downgrade attacks end to end




