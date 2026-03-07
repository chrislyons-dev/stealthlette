# Stealthlette Guidelines

These guidelines exist for one reason: Stealthlette makes strong promises to end users about privacy under pressure. Those promises are easy to accidentally weaken with "small" convenience features. This doc is the guardrail.

If you're unsure whether a change violates the threat model, treat it as a security change and document it before shipping.

---

## What Stealthlette Is For

Stealthlette is for small, trusted groups who assume:

- the cloud might be subject to compelled access
- a device might be seized
- infrastructure might be compelled

The server is untrusted. It stores and routes encrypted blobs and minimal metadata. It cannot read content. If someone "takes the server," they should get ciphertext and little else.

---

## Threat Model

### In scope

- lawful process (legal demands, warrants) targeting your infrastructure provider
- compromised cloud provider / compelled logging
- seized devices (while locked or after the user is compelled to unlock)
- "harvest now, decrypt later" attacks on classical crypto

### Out of scope (say this plainly)

- anonymous communication (Cloudflare sees IPs and timing)
- a compromised endpoint (malware, keylogger, hostile browser extensions)
- users who won't perform trust ceremonies (Signal verification, recovery steps)
- large untrusted groups (scale changes the metadata and social attack surface)

---

## Non-Negotiable Invariants

These are load-bearing. Breaking any of them changes what Stealthlette *is*.

1) **No plaintext content on the server**  
   The server must never see document bodies, message bodies, titles, or rich metadata in plaintext.

2) **Identity is in transit only**  
   JWT `sub` is used for authorization in Workers. It must not be written to D1/KV/R2/DO records in plaintext.

3) **Keys never touch disk**  
   Channel keys and ratchet root keys live in memory only. They must not be written to IndexedDB, localStorage, or logs.

4) **Untrusted server by design**  
   Assume Workers, R2, D1/KV, Durable Objects can be subject to compelled access or compelled. The system must remain safe under that assumption.

5) **Duress must look like success**  
   Duress sessions must not "fail closed." They must render plausibly and trigger server-side duress actions without revealing it on the compromised device.

6) **Cryptography stays behind the boundary**  
   App code uses `flarelette-crypto` APIs only. No direct imports of primitives, no custom crypto glue in product code.

---

## What Can Be Stored in Plaintext (and Only This)

Plaintext storage exists only to make the system function.

Allowed in plaintext at rest:

- opaque IDs: `channelId`, `docId`, `conversationId`
- messaging ordering: `seqNo`
- minimal doc flags: `permanent` and similar policy flags
- membership boolean checks, **only** via unlinkable keyed storage (see below)
- tombstones (sealed delete markers), without identity or metadata

Forbidden in plaintext at rest:

- document titles, types, or timestamps
- message sender identity, recipients, timestamps
- stable user identifiers (`sub`) or anything that trivially derives to it
- contact lists, member lists, "recently active," "last seen," "typing," etc.

If a feature needs any forbidden plaintext metadata, it is not a Stealthlette feature without redesign.

---

## Storage Rules by Component

### R2
- Stores encrypted blobs only.
- Lifecycle rules enforce retention (docs default 90 days; messaging attachments 14 days).
- Object keys must not encode identity or relationships.

### D1 / KV
- Store only minimal indices and encrypted key bundles.
- Membership checks must be unlinkable without secrets:
  - `memberKey = HMAC(serverSecret, channelId || ":" || sub)`
  - store `{ memberKey -> true }`
- Key bundle storage keys must also be unlinkable:
  - `bundleKey = HMAC(serverSecret, "bundle:" || channelId || ":" || sub || ":" || deviceId)`
  - store `{ bundleKey -> encryptedBundle }`

### Durable Objects (messaging)
- Plaintext storage exists only for ordering and retention mechanics.
- DO may store `seqNo` and ciphertext envelopes.
- DO must not store plaintext sender identity, timestamps, or per-recipient delivery/read state.

### Logs / Analytics
Default stance: **minimize, redact, and don't get clever.**
- Never log: JWTs, claims, `sub`, credential IDs, ciphertext bodies, envelope contents, channel IDs if avoidable.
- If you can't debug without logging sensitive data, you need better local dev tooling, not production logging.

---

## Security Ceremonies (End-User Load-Bearing Steps)

Stealthlette relies on humans doing a few things right. We design the product to make those steps obvious and hard to skip.

### Signal is credential zero
All out-of-band trust actions happen over Signal:
- invites
- membership changes
- key rotation after removal
- recovery codes / recovery instructions
- safety number verification for sensitive relationships (messaging)

These steps must be surfaced as part of UX, not buried in docs.

### Recovery is not "email reset"
Recovery requires:
- a pre-enrolled backup passkey, or
- a deliberate recovery ceremony over Signal

If a feature proposal introduces "easy recovery," it is probably a security regression.

### Duress training
Duress only helps if users know it exists and can use it under pressure.
- onboarding must include duress setup
- the decoy workspace must be believable
- duress notifications must be server-side only (nothing that tips off an attacker holding the device)

---

## Crypto Boundary Rules

- App code calls `flarelette-crypto` at the edges: encrypt/decrypt, wrap/unwrap state, ratchet operations.
- App code does not:
  - pick algorithms
  - manage raw keys
  - implement KDF/MAC/AES wrappers
  - serialize crypto structures ad hoc
- Fail fast on auth/tag failures. Never "best effort" decrypt.
- Treat all envelope parsing as hostile input. Validate, bound sizes, reject unknown fields.

---

## Messaging Rules (Product + Privacy)

### Receipt semantics
Stealthlette supports:
- **accepted**: DO assigned `seqNo` and persisted ciphertext
- **delivered**: DO broadcasted to currently connected sockets

Stealthlette does not ship read receipts by default. If they ever exist, they must be end-to-end encrypted and must not force plaintext per-recipient metadata storage.

### Retention is part of the security story
- Messages are hard-deleted after 14 days (server and client).
- Attachments follow the same lifecycle.
- Sealed delete immediately purges server-side ciphertext and tombstones the ID to prevent recreation.

If someone wants "keep forever," that's a separate product decision because it changes legal demand window and seized-device value.

---

## Docs Rules (Product + Privacy)

- The server index is minimal (`docId`, `channelId`, policy flags).
- Titles, timestamps, ownership, and display metadata live in encrypted payloads.
- Collaboration is intentionally constrained (checkout/checkin lock). Real-time CRDT collaboration is out of scope unless you can prove it doesn't weaken the invariants.

---

## Feature Review Checklist (Required for PRs that touch data, auth, or storage)

If your change touches any of these, include a short "Security Impact" section in the PR description:

1) **What new data exists?**  
   Where is it stored? Is any of it plaintext? Why?

2) **Does it create new metadata?**  
   Can it reveal "who talked to whom," "when," "how often," or "what changed"?

3) **Does it change retention?**  
   Longer retention increases legal demand value.

4) **Does it touch identity?**  
   Confirm `sub` is still transit-only.

5) **Does it touch keys or secrets?**  
   Confirm keys never touch disk and are not logged.

6) **Does it weaken ceremonies?**  
   Anything that makes Signal verification "optional" is suspect.

7) **Does it change duress behavior?**  
   Confirm duress still looks like success and still triggers server-side events.

---

## Dependency & Supply Chain Policy

Stealthlette runs in a hostile environment (the browser). Treat dependencies like part of your attack surface.

- Pin versions with a lockfile.
- Use Renovate/Dependabot, but require manual review before merge.
- Prefer audited libraries.
- Avoid adding new dependencies for convenience.
- For any dependency that touches auth/crypto/storage, document why it exists and why it is safe.

---

## Security Reporting

Provide a `SECURITY.md` that includes:
- how to report vulnerabilities (private channel)
- what information to include
- a commitment to responsible disclosure
- what you consider "sensitive" (anything that risks plaintext leakage or metadata expansion)

---

## Tone for End Users

Stealthlette does not do security theater.

- Be plain. Be specific.
- Say what we protect, what we don't, and what users must do.
- Don't overpromise. Don't hand-wave.

A good Stealthlette sentence includes:
- the claim ("the server can't read your documents")
- the condition ("because encryption happens in your browser before upload")
- the limit ("but your provider can still see IP/timing")
- the action ("use Signal to verify invites; use passcodes over biometrics for sensitive use cases")

---

## If You Remember Only One Thing

Stealthlette is not "a normal app with encryption."  
It is a system that stays private under legal demand and compulsion because it refuses to collect or store the kinds of plaintext and metadata that make those demands effective.

Protect that.




