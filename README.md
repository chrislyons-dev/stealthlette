# <img src="./docs/images/stealthlette-icon-128.png" alt="" height="56" width="56" style="vertical-align:middle"> **Stealthlette**

Stealthlette is inspired by _Cryptonomicon_ by Neal Stephenson.  
In that story, crypto is never just "pick an algorithm and you are done." It is operational: who can be coerced, what metadata leaks, what signals reveal too much, and how systems fail under pressure. The WWII side of the book shows the paradox of intelligence and secrecy. The 1990s side shifts to building systems where secrets stay secret even when operators and infrastructure cannot be fully trusted.

Stealthlette follows that same end-to-end view. The goal is to make cloud compromise and compelled access to infrastructure yield ciphertext and minimal metadata, not content.

## What Stealthlette Does

Stealthlette is a private-by-design workspace for small, trusted groups:

- secure collaborative documents
- secure messaging
- passkey-first authentication
- end-to-end encryption in the client before storage
- untrusted-server architecture on Cloudflare

The server stores and routes encrypted blobs. Member devices hold the keys needed to decrypt.

## Security Model (Short Version)

- The server is untrusted by design.
- Identity is used in transit for auth, not stored in plaintext at rest.
- Content is encrypted client-side before it reaches backend storage.
- Trust ceremonies (invites, recovery, key rotation) require out-of-band verification (procedure/channel defined in operational guides).
- The system is designed for adversaries, incentives, and leakage, not just encryption on paper.

## Architecture Snapshot

- Frontend: static SPA (Pages)
- API/Auth: Gateway Worker + private Workers via Service Bindings
- Storage: R2 for encrypted blobs, D1/KV for minimal indices and encrypted key bundles
- Messaging: Durable Objects for per-conversation ordering and websocket fanout
- Auth chain: passkeys (WebAuthn) + self-hosted OIDC + short-lived internal service JWTs

## Threat Model Fit

Stealthlette is for small, trusted groups that assume:

- the cloud may be subject to compelled access
- devices may be seized
- infrastructure may be compelled

It is not aimed at anonymous comms, large untrusted groups, or users unwilling to do trust ceremonies.

## Project Status

This repository is currently architecture-first and requirement-driven.

Start here:

- `docs/README.md` - docs index (including C1/C2/C3 set)
- `docs/architecture/system-architecture.md` - architecture with security/encryption as core layers
- `docs/security/security-architecture.md` - security model and crypto agility policy
- `docs/security/security-requirements.md` - testable security requirements
- `docs/security/operational-playbooks.md` - incident and compulsion response playbooks
- `docs/security/metadata-resilience.md` - traffic/metadata leakage controls
- `docs/security/trust-ceremonies.md` - enforceable trust ceremony state model
- `docs/stealthlette.md` - detailed end-to-end architecture specification
- `docs/GUIDELINES.md` - non-negotiable invariants
- `docs/reqs/` - protocol and hardening requirements

## License

MIT. See `LICENSE`.
