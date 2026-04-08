[<- Docs](../README.md)

# Trust Ceremonies

This document defines required trust ceremonies as enforceable product states, not optional guidance.

Read this alongside [Operational Playbooks](./operational-playbooks.md), [Metadata Resilience](./metadata-resilience.md), and [Core Spec](../stealthlette.md).

---

## Ceremony Model

Stealthlette treats high-risk trust events as explicit ceremonies:

1. Invite and first trust bootstrap
2. New device verification
3. Identity key change re-verification
4. Recovery ceremony
5. Post-revocation re-key ceremony

Out-of-band human verification is required for trust ceremonies. Signal is the current recommended default channel, but approved alternatives may be used.

---

## Required Product States

Each trust-sensitive object (device/member/channel) must have explicit states:

- `unverified`
- `verified`
- `changed_reverify_required`
- `revoked`
- `recovery_pending`

Transitions must be explicit and auditable.

---

## Ceremony Requirements

### TC-1 Invite bootstrap

- New membership starts in `unverified`.
- Sensitive operations are gated until verification completes.
- UI must show exact next action for out-of-band verification in the configured channel.

### TC-2 New device verification

- New `deviceId` triggers `unverified`.
- Safety number (or equivalent) must be shown and confirmed out-of-band.
- No silent auto-trust for new devices.

### TC-3 Identity change handling

- Identity key change for known device transitions to `changed_reverify_required`.
- Secure operations pause for affected trust edges until re-verification.

### TC-4 Recovery ceremony

- Recovery cannot be simple in-band reset.
- Requires approved backup factor or explicit out-of-band verification.
- Recovery actions create auditable events.

### TC-5 Revocation and re-key

- Revocation transitions target to `revoked`.
- Affected channels/conversations enter `recovery_pending` or equivalent until key redistribution completes.
- Completion requires explicit ceremony closeout.

---

## UX Requirements

1. Security states must be visible at point of action.
2. Messages must be specific and actionable.
3. "Skip for now" paths must not silently weaken sensitive workflows.
4. Duress-sensitive states must avoid revealing protective actions on constrained clients.

---

## Acceptance Criteria

1. State machine exists for trust objects with explicit transitions.
2. New devices and key changes cannot become trusted silently.
3. Recovery and revocation flows generate auditable events.
4. Ceremony gating is testable in integration flows.
