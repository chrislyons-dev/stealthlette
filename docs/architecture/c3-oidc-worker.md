[<- Docs](../README.md)

# C3 - OIDC Worker Components

```mermaid
C4Component
    title OIDC Worker - Components

    System_Boundary(oidc, "OIDC Worker (TypeScript / Workers)") {
        Component(discovery, "Discovery Endpoints", "Worker handlers", "Well-known config and JWKS")
        Component(authz, "Authorize Handler", "Worker handlers", "Passkey challenge and auth code issue")
        Component(token, "Token Handler", "Worker handlers", "PKCE exchange and external JWT issue")
        Component(claims, "Claims Builder", "TypeScript", "Builds claims including duress and policy context")
        Component(keyset, "Signing Keyset", "TypeScript + KV/D1 refs", "Active signing key and rotation metadata")
    }

    System_Ext(spa, "Client SPA")
    System_Ext(d1kv, "D1/KV")

    Rel(spa, discovery, "[1] Reads OIDC config")
    Rel(spa, authz, "[2] Starts passkey auth")
    Rel(spa, token, "[3] Exchanges code for token")
    Rel(authz, d1kv, "[4] Reads/writes challenge state")
    Rel(token, claims, "[5] Builds token claims")
    Rel(token, keyset, "[6] Signs external JWT")
    Rel(keyset, d1kv, "[7] Reads key metadata")
```

## Behavioral Flow - Passkey to Token

```mermaid
sequenceDiagram
    participant SPA as Client SPA
    participant O as OIDC Worker
    participant DB as D1/KV

    SPA->>O: GET /.well-known/openid-configuration
    SPA->>O: GET /authorize (begin passkey challenge)
    O->>DB: Store challenge/session nonce
    O-->>SPA: Challenge + auth code on success
    SPA->>O: POST /token (code + PKCE verifier)
    O->>DB: Validate code/challenge state
    O-->>SPA: External JWT (short-lived)
```

## Security References

- In-transit controls for links `[1]`, `[2]`, `[3]`: [Encryption in Transit](../security/security-architecture.md#encryption-in-transit)
- At-rest controls for links `[4]`, `[7]`: [Encryption at Rest](../security/security-architecture.md#encryption-at-rest)
- Signing/key profile policy: [Algorithm Direction](../security/security-architecture.md#algorithm-direction)
