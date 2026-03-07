[<- Docs](../README.md)

# Metadata Resilience

This document defines how Stealthlette reduces leakage from timing, traffic shape, and operational metadata.

Read this alongside [Security Architecture](./security-architecture.md), [Threat-model sections in Core Spec](../stealthlette.md), and [Operational Playbooks](./operational-playbooks.md).

---

## Why This Exists

Stealthlette's threat model assumes attackers may not get plaintext content but may still observe:

- who connected
- when requests happened
- rough size/frequency patterns
- storage access patterns

Metadata resilience is therefore required, not optional.

---

## Leakage Surfaces

1. Request timing and burst patterns
2. Payload size patterns
3. Read/write cadence per conversation/channel
4. Membership/index query patterns
5. Notification/event timing

---

## Required Controls

### MR-1 Bounded polling and batching

- Use bounded polling intervals and event batching where realtime is not strictly required.
- Avoid highly user-specific timing signatures for background sync.

### MR-2 Envelope normalization

- Use profile-defined envelope structures and bounded field sets.
- Avoid optional plaintext metadata fields that create high-cardinality signatures.

### MR-3 Index linkability limits

- Membership and bundle indices must remain unlinkable without runtime secrets.
- Avoid plaintext relationship tables.

### MR-4 Retention minimization

- Keep retention windows as short as operationally acceptable.
- Remove expired data deterministically.

### MR-5 Logging minimization

- No sensitive identifiers or payload internals in logs.
- Keep logs useful for security response without creating social/behavioral graphs.

---

## Optional Hardening Controls

1. Controlled jitter for background sync intervals
2. Fixed-size or bucketed payload padding for high-sensitivity channels
3. Scheduled fanout windows for non-urgent delivery classes
4. Periodic metadata-leakage review using synthetic traffic traces

---

## Acceptance Criteria

1. Metadata fields at rest are documented and policy-limited.
2. Membership/bundle lookups are unlinkable without runtime secret.
3. Retention deletion behavior is deterministic and testable.
4. Security logs pass sensitive-field linting checks.
5. At least one periodic review process exists for timing/traffic leakage risk.
