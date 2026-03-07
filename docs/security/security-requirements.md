[<- Docs](../stealthlette.md)

# Security Requirements

This document defines concrete, testable requirements for Stealthlette's security-first and crypto-agile architecture.

Read this alongside [Security Architecture](./security-architecture.md) and [System Architecture](../architecture/system-architecture.md).

---

## Conventions

**Priority labels:** MUST (required), SHOULD (strongly recommended), MAY (optional/future).

**Requirement groups:**

| Prefix | Topic |
|---|---|
| SEC-CORE | Core security architecture |
| SEC-CRYPTO | Cryptography boundary and profile model |
| SEC-AGILITY | Algorithm swap and migration capability |
| SEC-META | Metadata minimization and storage constraints |
| SEC-OPS | Operational security workflows |

---

## Core Security Architecture

**SEC-CORE-001 - Security layer in-path** (MUST)  
All sensitive app operations shall pass through authentication, authorization, and cryptographic boundary checks before storage or delivery.

**SEC-CORE-002 - Untrusted server model** (MUST)  
Server components shall not require plaintext document/message access to perform routing, persistence, or delivery functions.

**SEC-CORE-003 - Identity in transit only** (MUST)  
Stable user identity claims shall be used for authorization in request handling and shall not be stored in plaintext at rest.

---

## Cryptography Boundary

**SEC-CRYPTO-001 - Single crypto boundary** (MUST)  
Application code shall use `flarelette-crypto` APIs for cryptographic operations. Direct primitive usage in app code is prohibited.

**SEC-CRYPTO-002 - Versioned envelopes** (MUST)  
Encrypted and signed artifacts shall include explicit version/profile markers used by verification/decryption dispatch.

**SEC-CRYPTO-003 - Deterministic signed encoding** (MUST)  
Any signed structured payload shall use deterministic canonical encoding owned by the crypto boundary library.

---

## Crypto Agility

**SEC-AGILITY-001 - Profile-driven algorithms** (MUST)  
Algorithm selection shall be driven by versioned crypto profiles, not hard-coded in product flow logic.

**SEC-AGILITY-002 - Backward compatibility window** (MUST)  
The system shall support a controlled compatibility window where current and previous approved profile versions can be verified/read during migration.

**SEC-AGILITY-003 - Migration playbook** (SHOULD)  
The project should maintain a documented migration playbook for profile upgrades, rollback boundaries, and cutoff dates.

**SEC-AGILITY-004 - No irreversible lock-in** (MUST)  
No artifact format shall assume a permanently fixed algorithm set with no profile/version negotiation path.

---

## Metadata and Storage Constraints

**SEC-META-001 - Minimal plaintext storage** (MUST)  
Only operationally required opaque IDs and policy flags may be stored in plaintext.

**SEC-META-002 - Unlinkable membership keys** (MUST)  
Membership and key bundle indexing shall use unlinkable keyed derivations that are not enumerable without runtime secrets.

**SEC-META-003 - Sensitive logging prohibition** (MUST)  
Logs shall not include plaintext secrets, stable identities, key material, decrypted content, or raw secure payload bodies.

---

## Operational Security Workflows

**SEC-OPS-001 - Revocation and re-key** (MUST)  
The system shall support member/device revocation with operationally usable re-key workflows.

**SEC-OPS-002 - Duress behavior** (MUST)  
Duress sessions shall remain plausibly successful from the constrained client view while triggering server-side duress handling.

**SEC-OPS-003 - Recovery ceremony** (SHOULD)  
Recovery paths should require explicit, documented trust ceremonies rather than weak in-band reset flows.

**SEC-OPS-004 - Profile upgrade auditability** (SHOULD)  
Crypto profile transitions should be observable via auditable migration events.

---

## Acceptance Baseline

Stealthlette's security-first/crypto-agile baseline is met when all MUST requirements in this document are satisfied.
