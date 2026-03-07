[<- Docs](../README.md)

# Operational Playbooks

These playbooks define how Stealthlette behaves under pressure: legal demand, compelled provider action, device seizure, and duress.

Read this alongside [Security Architecture](./security-architecture.md) and [Security Requirements](./security-requirements.md).

---

## OP-1 legal demand / Legal Demand

### Objective

Produce only what architecture permits: ciphertext artifacts plus minimal metadata.

### Required posture

1. Preserve legal process chain-of-custody.
2. Do not alter retention behavior outside approved legal workflow.
3. Produce only data classes already defined as storable at rest.
4. Do not create new plaintext reports that reconstruct user content or trust graphs.

### Data classes expected

- Encrypted document and attachment blobs
- Encrypted message envelopes
- Minimal index/policy rows required for routing/retention
- Security event logs (redacted policy-compliant format)

### Prohibited actions

- ad hoc plaintext extraction tooling
- adding debug logging to reconstruct content/identity links
- one-off data joins that create behavioral graphs outside policy

---

## OP-2 Compelled Provider / Infrastructure Monitoring

### Objective

Assume provider visibility into traffic and stored artifacts; prevent plaintext disclosure and minimize correlation value.

### Required posture

1. Treat provider-facing paths as observable.
2. Keep all sensitive payloads encrypted before server ingress.
3. Minimize plaintext metadata and linkability.
4. Enforce profile/versioned crypto policy centrally.

### Response actions

- Increase monitoring for anomalous query/data-access patterns
- Tighten retention windows where policy allows
- Trigger key/profile rotation workflow if compromise is suspected
- Notify operators through pre-defined security comms channels

---

## OP-3 Device Seizure

### Objective

Limit seized-device value and prevent lateral compromise.

### Required posture

1. Keys stay memory-only during active use where feasible.
2. Local persistent state remains encrypted.
3. Session/JTI revocation capability is operational.
4. Membership and key redistribution workflows are ready.

### Response actions

1. Revoke active sessions and associated JTIs.
2. Revoke affected membership/device trust entries.
3. Rotate relevant channel/session material.
4. Re-verify trust graph out-of-band for affected groups.

---

## OP-4 Duress Activation

### Objective

Allow plausibly normal client flow while silently triggering containment.

### Required posture

1. Duress path must not visibly fail.
2. Duress claim propagates end-to-end through auth/routing.
3. Server-side alerts and revocation hooks execute automatically.
4. Post-event rotation and trust-verification ceremonies are mandatory.

### Response actions

1. Mark session as duress.
2. Trigger silent revocation path.
3. Emit security event for responders.
4. Initiate controlled key rotation + trust ceremony.

---

## OP-5 Incident Closure

### Objective

Close incidents with verifiable recovery and hardening actions.

### Closure checklist

- Incident timeline reconstructed from approved logs
- Scope confirmed (users/channels/devices/profiles affected)
- Revocation/rotation completed
- Trust ceremonies completed where required
- Follow-up requirement updates filed in security docs



