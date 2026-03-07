[<- Docs](../README.md)

# C3 - D1/KV Index Components

```mermaid
C4Component
    title D1/KV Index - Logical Components

    System_Boundary(idx, "D1 + KV Index Layer") {
        Component(member_idx, "Membership Index", "KV/D1 records", "Unlinkable memberKey lookups")
        Component(bundle_idx, "Key Bundle Index", "KV/D1 records", "Encrypted per-device key bundle locations")
        Component(revoke_idx, "JWT Revocation Store", "KV records", "JTI revocation checks")
        Component(policy_idx, "Policy Metadata", "D1 rows", "Retention flags, tombstones, minimal routing metadata")
    }

    System_Ext(gateway, "Gateway Worker")
    System_Ext(docs, "Docs Worker")
    System_Ext(msg, "Messaging Worker")
    System_Ext(oidc, "OIDC Worker")

    Rel(gateway, member_idx, "[1] Membership authorization checks")
    Rel(gateway, revoke_idx, "[2] Revocation checks")
    Rel(docs, policy_idx, "[3] Doc policy/tombstone reads/writes")
    Rel(msg, member_idx, "[4] Membership checks")
    Rel(msg, bundle_idx, "[5] Key bundle location reads")
    Rel(oidc, policy_idx, "[6] Auth/session metadata reads/writes")
```

## Behavioral Flow - Membership Check

```mermaid
sequenceDiagram
    participant G as Gateway
    participant K as KV/D1

    G->>G: Compute memberKey = HMAC(secret, channelId:sub)
    G->>K: Lookup memberKey
    K-->>G: true/false
    G->>G: Allow or deny route
```

## Security References

- In-transit controls for worker-to-index operations `[1]` through `[6]`: [Encryption in Transit](../security/security-architecture.md#encryption-in-transit)
- At-rest controls for index data classes: [Encryption at Rest](../security/security-architecture.md#encryption-at-rest)
- Key derivation/profile policy for membership and bundle keys: [Algorithm Direction](../security/security-architecture.md#algorithm-direction)
