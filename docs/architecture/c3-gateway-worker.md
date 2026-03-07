[<- Docs](../README.md)

# C3 - Gateway Worker Components

```mermaid
C4Component
    title Gateway Worker - Components

    System_Boundary(gw, "Gateway Worker (TypeScript / Workers)") {
        Component(jwt_verify, "External JWT Verifier", "TypeScript", "Validates OIDC token signature, claims, TTL")
        Component(policy, "Authorization Policy Gate", "TypeScript", "Checks membership/role/policy prerequisites")
        Component(int_jwt, "Internal JWT Mint", "TypeScript", "Issues 60s scoped internal JWT")
        Component(router, "Service Router", "TypeScript", "Routes to Docs/Messaging workers over Service Bindings")
        Component(revoke, "Revocation Check", "TypeScript + KV", "Checks JTI revocation state")
    }

    System_Ext(spa, "Client SPA")
    System_Ext(docs, "Docs Worker")
    System_Ext(msg, "Messaging Worker")
    System_Ext(d1kv, "D1/KV")

    Rel(spa, jwt_verify, "[1] Request with external JWT")
    Rel(jwt_verify, revoke, "[2] JTI revocation validation")
    Rel(jwt_verify, policy, "[3] Claims passed to policy gate")
    Rel(policy, d1kv, "[4] Membership/policy lookup")
    Rel(policy, int_jwt, "[5] Allow route scope")
    Rel(int_jwt, router, "[6] Attach internal JWT")
    Rel(router, docs, "[7] Route docs calls")
    Rel(router, msg, "[8] Route messaging calls")
```

## Behavioral Flow - Scoped Routing

```mermaid
sequenceDiagram
    participant SPA as Client SPA
    participant GW as Gateway Worker
    participant DB as D1/KV
    participant DOC as Docs Worker

    SPA->>GW: HTTPS request + external JWT
    GW->>GW: Verify signature/claims/expiry
    GW->>DB: Check membership + revocation
    GW->>GW: Mint internal JWT (short TTL, scoped)
    GW->>DOC: Forward via Service Binding + internal JWT
    DOC-->>GW: Result
    GW-->>SPA: Response
```

## Security References

- In-transit controls for links `[1]`, `[7]`, `[8]`: [Encryption in Transit](../security/security-architecture.md#encryption-in-transit)
- At-rest controls for links `[2]`, `[4]`: [Encryption at Rest](../security/security-architecture.md#encryption-at-rest)
- JWT profile/signature policy: [Algorithm Direction](../security/security-architecture.md#algorithm-direction)
