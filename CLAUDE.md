# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

Stealthlette is a secure docs + messaging workspace for small, trusted groups. The core invariant: **the server is untrusted**. All content is encrypted in the browser before it reaches the backend. A legal demand or compromised infrastructure yields ciphertext and minimal metadata  -  not readable content.

Implementation will be a React/TypeScript SPA deployed to Cloudflare Pages with a Workers + R2 + D1/KV + Durable Objects backend.

## Key Documents

| File | Purpose |
|---|---|
| `docs/stealthlette.md` | Authoritative architecture spec  -  system boundaries, storage contracts, crypto envelopes |
| `docs/GUIDELINES.md` | Development guardrails  -  invariants, storage rules per component, PR checklist, dependency policy |
| `docs/STYLE_GUIDE.md` | Product + docs + UI voice, naming conventions, error message rules |
| `docs/DEVELOPER_GUIDE.md` | Monorepo setup, local dev, Worker patterns, UI system, quality gates |

The versioned spec files at the root (`stealthlette-0.0.1.md` etc.) are historical drafts. Ignore them.

## Stack and Dev Setup

See `docs/DEVELOPER_GUIDE.md` for the full setup: npm workspaces, local dev ports, Vite proxy, `USE_HTTP_SERVICES` flag, dev JWT minting, Worker patterns (Hono + flarelette-hono), and all quality gate configs.

Key facts Claude needs:
- npm workspaces monorepo. Use npm  -  not pnpm or bun.
- `flarelette-crypto`, `flarelette-jwt-kit`, `flarelette-hono` are external deps (separate repos), not workspace packages.
- All Workers use Hono + flarelette-hono auth. No Cloudflare Access  -  OIDC is self-hosted.
- App code never imports crypto primitives directly. Only `flarelette-crypto` high-level exports.
- Zod + `@hono/zod-validator` on all Worker request bodies. Treat envelope parsing as hostile input.
- `npm run check` must pass before merging (type-check + lint + format:check + api-security + test).

---

## Architecture: Critical Invariants

These are hard requirements. Violating them breaks the threat model.

### Encryption boundary
- All encryption happens **in the browser** before requests reach the backend.
- Auth (OIDC/Gateway) controls who can call APIs. Encryption controls who can read content. These are independent  -  breaking auth does not reveal content.
- App code calls only high-level `flarelette-crypto` exports (`encryptDoc`, `decryptDoc`, `encapsulateChannelKey`, `decapsulateChannelKey`, and messaging session/ratchet APIs when available). It never touches primitives directly.

### Keys never touch disk
- Channel keys live **in memory only**. They are zeroed on idle timeout, backgrounding, sign-out, or tab close.
- Encrypted blobs may be cached in IndexedDB. The key itself must never be written to IndexedDB or localStorage.
- On every app open, require a fresh passkey assertion before touching local caches. Session cookies are not sufficient.

### Plaintext at rest is forbidden except for opaque identifiers
- Only `channelId`, `docId`/`messageId`, `seqNo`, and boolean membership state may be stored in plaintext.
- Titles, timestamps, sender identity (`sub`), recipients, and message bodies must always be encrypted inside payloads.
- Do not store `sub` in plaintext at rest; it enables behavioral graphs without content access.

### Membership index: unlinkable without server secret
- Membership and key bundle storage keys must be HMAC-derived:
  - `memberKey = HMAC(serverSecret, channelId + ":" + sub)`
  - `bundleKey = HMAC(serverSecret, "bundle:" + channelId + ":" + sub + ":" + deviceId)`
- Anyone holding storage but not `serverSecret` cannot enumerate memberships.

### Duress credential is first-class
- OIDC issues external JWT with `isDuress: boolean`.
- Gateway copies `isDuress` into the internal JWT.
- App Workers branch on `isDuress` but **must not deny access or "fail closed"**  -  duress must look like success to the user.

---

## Architecture: Key Patterns

### Two JWT layers

| Layer | Algorithm | TTL | Purpose |
|---|---|---|---|
| External JWT (OIDC) | ES512 (ECDSA P-521) | 15 min | User identity + authorization |
| Internal JWT (Gateway) | EdDSA (Ed25519) | 60 sec | Gateway-to-service routing |

The Gateway validates the external JWT, mints a short-lived internal JWT, and routes to downstream Workers via Service Bindings (no public fetch). The internal signing keypair rotates on every deploy.

### OIDC surface (self-hosted, minimal)
`GET /.well-known/openid-configuration` · `GET /jwks` · `GET /authorize` · `POST /token` (PKCE) · `GET /userinfo`. No passwords  -  passkeys only.

### Crypto: hybrid post-quantum
`flarelette-crypto` currently provides hybrid KEM (classical + PQ), authenticated encryption, and channel binding. The hybrid design defends against "harvest now, decrypt later."

**Required, not yet implemented in flarelette-crypto** (tracked in `docs/reqs/`):
- Double Ratchet for 1:1 sessions (`initSession`, `initRatchet`, `ratchetEncrypt`, `ratchetDecrypt`)
- Sender Keys infrastructure for group sessions (sender chain key + PQ-X3DH distribution)
- PQ signatures for prekey bundles (`signBundle`, `verifyBundle`, `safetyNumber`, canonical encoding)
- `deriveStorageKey(assertion)` for WebAuthn PRF-based storage key derivation

### JTI revocation KV
Every Worker using `authGuard` from `flarelette-hono` must be provisioned with a KV namespace for JTI revocation. This enables sign-out revocation and isDuress auto-revocation (decoy response, then silent JTI revoke). Required wrangler config per app Worker and Gateway:

```toml
[[kv_namespaces]]
binding = "JWT_REVOKE_STORE"
id = "<shared-namespace-id>"  # same namespace across Gateway + all app Workers

[vars]
JWT_JTI_REVOCATION = "true"
JWT_JTI_KV_BINDING = "JWT_REVOKE_STORE"
```

Use one shared namespace. The 60-second internal JWT TTL is the upper bound on revocation propagation lag  -  acceptable given the threat model.

### Messaging: Durable Objects + ratchet encryption
Each conversation is one Durable Object. The DO assigns `seqNo`, stores ciphertext envelopes, broadcasts via WebSocket, and backfills on reconnect from `lastSeq`. The DO never sees plaintext. Messages are hard-deleted after 14 days (non-configurable, enforced by DO alarms and R2 lifecycle rules). "Read" receipts are not supported  -  they create pressure to store per-recipient timing metadata.

Encryption model (both required, pending in flarelette-crypto):
- **1:1 conversations:** full Hybrid Double Ratchet with PQ KEM at the ratchet step  -  forward secrecy per message.
- **Group conversations:** Sender Keys  -  each sender maintains a symmetric ratchet chain; key distribution and membership changes use PQ-X3DH. See `docs/reqs/group-messaging.md`.

### Docs: R2 blobs + explicit-save checkout lock
Docs use a KV lock with TTL for editing (no real-time CRDT  -  it would either force server-side plaintext or undermine the encryption guarantee). Default retention is 90 days via R2 lifecycle rules; "permanent" is an explicit opt-in.

### Sealed delete
Both docs and conversations support admin-triggered immediate purge. The tombstone for a sealed record must not contain plaintext titles, owners, or timestamps.

### Signal as credential zero
All out-of-band trust actions (invites, membership changes, key rotation, recovery) happen over Signal. This is load-bearing security, not UX guidance. Invite links are single-use, short-TTL tokens generated by an admin and sent over Signal.

### WebAuthn PRF for storage key derivation
Where `prf` extension is supported, the storage wrapping key is derived without server involvement. When unavailable, a wrapped fallback key is stored server-side. `flarelette-crypto` exposes `deriveStorageKey(assertion)`  -  callers don't need to branch on support.

---

## UI, Style, and Quality

See `docs/DEVELOPER_GUIDE.md` for the full details. Key facts Claude needs:

**UI:** Tailwind v4, `@theme` block, no `tailwind.config`. Night Ops palette  -  token names from `docs/STYLE_GUIDE.md` (`nightfall`, `stealth-teal`, `signal-amber`, `alarm-red`, `secure-green`, etc.). Semantic `--theme-*` CSS variables; never use raw tokens in markup. Dark mode via `.dark` class on `<html>`. Home app (`C:\Users\chris\git\home\src\styles\global.css`) is the reference for the pattern, not a copy source.

**Style:** `must/should/may` RFC convention throughout. "Channels" (docs) / "Conversations" (messaging) / "sealed delete" / `isDuress`. No "military-grade," "unbreakable," or "anonymous" unless precisely defined. Error messages never leak IDs, token claims, or stack traces.

**Logging:** Never log JWTs, `sub`, credential IDs, ciphertext, or envelope contents. No sensitive data in production logs  -  build better local tooling instead.

**Quality (all must pass via `npm run check`):**
- `strict: true` + `noUnusedLocals/Params/noFallthroughCases` + `noEmit` on all packages
- `@typescript-eslint/no-explicit-any: error` everywhere; `react-hooks` rules on SPA packages
- Prettier: `semi: false`, `singleQuote: true`, `tabWidth: 2`, `printWidth: 100`
- Spectral lints Gateway OpenAPI specs (`openapi-public.yaml` + `openapi-admin.yaml`)
- Vitest per package (`jsdom` for SPA, `node` or `@cloudflare/vitest-pool-workers` for Workers)
- Playwright E2E: `tests/e2e/`, Desktop + Mobile Safari, `retries: 2` in CI

---

## Known Explicit Gaps (Track, Don't Paper Over)

- Internal JWTs are classical-only (Ed25519). Acceptable because short-lived; content encryption is independent.
- Internal JWTs are not request-bound. Short TTL limits blast radius. Future hardening item.
- Cloudflare sees connection IPs and request timing. IP privacy requires additional routing (Tor/mixnet) and must be stated clearly to users.
- Group messaging >20 members: reconsider the threat model.
- **flarelette-jwt-kit:** `isDuress?: boolean` is typed in `JwtPayload` (added in v1.14.0). ✓
- **flarelette-jwt-kit:** `jti` is auto-generated at signing time if absent (added in v1.14.0). ✓
- **flarelette-crypto:** Double Ratchet (1:1), Sender Keys (groups), PQ signatures for prekey bundles, and `deriveStorageKey` are not yet implemented. Required; see `docs/reqs/` for specs and acceptance criteria.



