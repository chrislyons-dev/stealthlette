[<- Docs](../README.md)

# C1 - System Context

Stealthlette provides secure docs and messaging for small, trusted groups operating under an untrusted-cloud assumption.

```mermaid
C4Context
    title Stealthlette - System Context

    Person(member, "Member", "Creates/reads docs, sends/receives secure messages")
    Person(admin, "Admin", "Approves invites, revokes members, triggers key rotation")

    System_Boundary(stealthlette, "Stealthlette") {
        System(spa, "Client SPA", "Browser client that authenticates, encrypts/decrypts content, and drives workflows")
        System(oidc, "OIDC Worker", "Passkey-first identity, token issuance")
        System(gateway, "Gateway Worker", "Validates external JWT, mints short-lived internal JWT, routes to private workers")
        System(docs, "Docs Worker", "Encrypted document API and policy enforcement")
        System(msg, "Messaging Worker", "Encrypted messaging API and websocket/session plumbing")
    }

    System_Ext(signal, "Signal", "Out-of-band trust verification channel")
    System_Ext(cloudflare, "Cloudflare Runtime", "Workers, Durable Objects, R2, D1, KV")

    Rel(member, spa, "[1] Uses app", "HTTPS")
    Rel(admin, spa, "[2] Admin workflows", "HTTPS")
    Rel(spa, oidc, "[3] Auth + token flow", "HTTPS / passkey")
    Rel(spa, gateway, "[4] API calls with external JWT", "HTTPS")
    Rel(gateway, docs, "[5] Scoped service calls", "Service Binding + internal JWT")
    Rel(gateway, msg, "[6] Scoped service calls", "Service Binding + internal JWT")
    Rel(spa, signal, "[7] Verifies invites/recovery/rotation", "Out-of-band")
    Rel(oidc, cloudflare, "[8] Identity state", "Workers + D1/KV")
    Rel(docs, cloudflare, "[9] Encrypted docs", "R2 + D1/KV")
    Rel(msg, cloudflare, "[10] Encrypted messages", "Durable Objects + R2 + D1/KV")
```

## Nodes

**Member** - authenticated user operating docs and messaging workflows.

**Admin** - trusted group operator handling membership, revocation, and security ceremonies.

**Client SPA** - browser client that runs auth UX, key handling, encryption/decryption, and request orchestration.

**OIDC Worker** - self-hosted identity path: passkey challenge/verification and JWT issuance.

**Gateway Worker** - security choke point that validates external auth and mints short-lived internal scoped JWTs.

**Docs Worker** - document APIs for encrypted blob lifecycle, retention policy, and sealed delete behavior.

**Messaging Worker** - messaging APIs for ciphertext envelopes, delivery, and conversation state routing.

**Signal** - credential-zero trust channel for out-of-band human verification.

**Cloudflare Runtime** - hosting and storage substrate; treated as operationally useful but not trusted for plaintext confidentiality.

## Security References

- In-transit controls for links `[1]` through `[6]`: [Encryption in Transit](../security/security-architecture.md#encryption-in-transit)
- At-rest controls for storage paths `[8]`, `[9]`, `[10]`: [Encryption at Rest](../security/security-architecture.md#encryption-at-rest)
- Specific cryptographic techniques/profiles: [Algorithm Direction](../security/security-architecture.md#algorithm-direction)
