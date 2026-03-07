# Requirement: Per-Device PQ-Signed Prekey Bundles

Status: proposed (implement now)

This requirement hardens Stealthlette's messaging trust model against server-side prekey substitution. It preserves Signal as credential zero while making bundle integrity and continuity cryptographically verifiable after bootstrap.

---

## Summary

Stealthlette must implement **per-device prekey bundles** that are **signed with a post-quantum signature**. Each device has its own identity. Clients verify bundle signatures on fetch. Identity changes trigger an explicit re-verification ceremony over Signal.

This does **not** replace Signal bootstrap. It reduces how much we rely on humans after bootstrap and prevents a malicious/compelled server from silently swapping prekey material.

---

## Goals

- Prevent **server-side prekey substitution** once a device identity is trusted.
- Support **multiple devices per user** with explicit per-device trust.
- Provide **clear, end-user security UX**: "new device," "device keys changed," "verify over Signal."
- Keep the server untrusted: no private keys and no plaintext identity metadata at rest.

---

## Non-Goals

- Anonymous communication (provider still sees IP/timing).
- Removing the need for out-of-band bootstrap entirely (Signal remains credential zero).
- Solving compromised endpoints (malware, hostile extensions, rootkits).
- Perfect post-compromise security for groups (separate requirement; Sender Keys handles forward secrecy per sender).

---

## Definitions

- **Device identity**: a set of long-lived public keys for a single device.
- **Prekey bundle**: published public keys used by others to establish sessions / wrap sender keys.
- **Safety number**: a user-comparable fingerprint derived from device identity keys.

---

## Required Security Properties

1. **Bundle origin integrity**

- Clients must be able to detect if the server modifies or substitutes a bundle.

2. **Continuity detection**

- If a previously known device identity changes, the client must detect it and require re-verification.

3. **No private key material on the server**

- All private keys remain client-side and are encrypted at rest locally.

4. **Minimal metadata at rest**

- The server must not store `sub` in plaintext within bundle records.
- Bundle storage keys must not encode user/channel relationships in plaintext.

---

## Required Data Model

### Per-device identity keys (client-side)

Each device generates and stores locally:

- KEM identity keypairs:
  - `classical` (e.g., X25519)
  - `postQuantum` (e.g., ML-KEM)
- PQ signature keypair:
  - `pqSig` (e.g., ML-DSA or SLH-DSA)

Private keys are stored locally, encrypted at rest under the passkey-derived storage key.

### Prekey bundle (public, stored on server)

A bundle must contain, at minimum:

- `deviceId` (random UUID, generated client-side, opaque)
- `bundleVersion` (integer)
- `kemIdentityPublic`:
  - `classicalPub`
  - `postQuantumPub`
- `sigIdentityPublic`:
  - `pqSigPub`
- `signedPrekey`:
  - `prekeyId` (UUID or monotonic ID)
  - `kemPublic` (classical + postQuantum)
  - `expiresAt` (optional; prefer coarse-grained if included)
- `oneTimePrekeys[]` (optional):
  - `{ prekeyId, kemPublic(classical+postQuantum) }`
- `capabilities` (optional):
  - `{ supportsPqSig: true, supportsSenderKeys: true, ... }`

### Bundle signature

- `signatureAlg` (explicit; e.g., `ML-DSA-87` or `SLH-DSA-*`)
- `bundleSig`: PQ signature over a deterministic canonical encoding of the bundle contents (excluding `bundleSig` itself)

---

## Canonicalization Requirement (Non-Negotiable)

Bundles must be signed over a deterministic encoding. JSON stringification is not acceptable.

Acceptable approaches:

- canonical JSON (RFC 8785/JCS-style)
- canonical CBOR

`flarelette-crypto` must define and own this canonicalization so clients and tests agree on the signed bytes.

---

## Storage Requirements (Server)

### Unlinkable storage keys

Bundle storage keys must not expose membership relationships to anyone who obtains storage without runtime secrets.

Required key derivation:

- `bundleKey = HMAC(serverSecret, "bundle:" || channelId || ":" || sub || ":" || deviceId)`

Membership checks must remain unlinkable as well:

- `memberKey = HMAC(serverSecret, channelId || ":" || sub)`

### Plaintext limits

At rest, the server may store:

- `bundleKey` (opaque)
- `deviceId` (opaque)
- ciphertext bundle blob + signature blob
- minimal policy flags if necessary

The server must not store:

- plaintext `sub`
- member lists
- device lists in plaintext (if needed, store encrypted or store unlinkable membership index entries)

---

## Client Verification Rules (Required)

On bundle fetch:

1. Parse bundle.
2. Verify `bundleSig` using `pqSigPub`.
3. If signature fails:
   - **hard stop** for that device (treat as malicious/corrupted)
4. If signature passes:
   - proceed only if device is trusted (see trust rules below)

### Trust bootstrap (Signal remains credential zero)

- For a new device (`deviceId` not previously seen), the client must require out-of-band verification over Signal before treating it as trusted.
- The UI must show a safety number for the device and guide users to verify it over Signal.

### Identity change handling (Required)

If a previously known `deviceId` changes its `pqSigPub` (or identity KEM pubs):

- treat as a potential attack or reinstall
- **block** and require re-verification over Signal
- do not silently accept

---

## Safety Number (Required)

Clients must compute and display a safety number per device derived from stable identity public keys.

Requirement:

- `safetyNumber = HASH(kemIdentityPublic || pqSigPub)` (exact concatenation and encoding must be specified in flarelette-crypto)
- Display format should be user-comparable (e.g., grouped base32 or wordlist)

---

## UX Requirements (End-User Security)

The product must include clear UI states:

- **New device needs verification**
  - "This device is not verified yet. Verify over Signal before sending sensitive messages."
- **Device keys changed**
  - "Security keys changed for this device. Don't continue until you verify again over Signal."
- **Signature verification failed**
  - "Can't verify this device's keys. Treat as unsafe."

No "security theater." Be specific and actionable.

---

## Integration Requirements

- All signing and verification logic lives behind `flarelette-crypto` interfaces.
- Application code must not implement ad-hoc signing or canonicalization.
- Prekey bundle verification must be performed before:
  - PQ-X3DH session setup
  - Sender key distribution (group messaging)

---

## Acceptance Criteria

- A device can generate a PQ signing keypair and publish a signed bundle.
- A client fetching a bundle can verify the signature deterministically.
- If the server modifies any signed field, verification fails.
- New devices require explicit Signal verification before being trusted.
- If a known device identity changes, the client blocks and requires re-verification.
- No private keys are ever uploaded or stored server-side.
- Server storage keys for bundles and membership are unlinkable without runtime secrets.

---

## Future Hardening (Out of Scope for This Requirement)

- Stronger group post-compromise healing semantics.
- Enhanced device management UI ("active sessions," "last used") with strict metadata limits.
- Alternative trust bootstraps beyond Signal.

