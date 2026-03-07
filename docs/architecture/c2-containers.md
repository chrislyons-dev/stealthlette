[<- Docs](../README.md)

# C2 - Containers

Stealthlette splits identity, gateway routing, docs, messaging, and storage so security controls can be enforced per boundary.

```mermaid
C4Container
    title Stealthlette - Containers

    Person(member, "Member")
    System_Ext(signal, "Signal")

    System_Boundary(client, "Client Side") {
        Container(spa, "Client SPA", "TypeScript / Browser", "Passkey UX, key handling, encryption/decryption, docs + messaging UI")
    }

    System_Boundary(edge, "Cloudflare Edge") {
        Container(oidc, "OIDC Worker", "TypeScript / Workers", "Auth endpoints, passkey verification, external JWT issuance")
        Container(gateway, "Gateway Worker", "TypeScript / Workers", "External JWT validation, internal JWT minting, service routing")
        Container(docs, "Docs Worker", "TypeScript / Workers", "Encrypted doc APIs, retention, sealed delete")
        Container(msg, "Messaging Worker", "TypeScript / Workers", "Encrypted message APIs, websocket/session coordination")
        Container(do_conv, "Conversation Durable Object", "Durable Objects", "Per-conversation seqNo ordering and websocket fanout")
    }

    ContainerDb(r2, "R2", "Encrypted blob storage", "Document blobs and attachment ciphertext")
    ContainerDb(d1kv, "D1 + KV", "Index + policy state", "Minimal indices, membership checks, encrypted key bundles, revocation")

    Rel(member, spa, "[1] Uses")
    Rel(spa, oidc, "[2] Auth + token exchange", "HTTPS / passkey")
    Rel(spa, gateway, "[3] API + websocket requests", "HTTPS / WSS with external JWT")
    Rel(gateway, docs, "[4] Scoped route", "Service Binding + internal JWT")
    Rel(gateway, msg, "[5] Scoped route", "Service Binding + internal JWT")
    Rel(msg, do_conv, "[6] Conversation state + fanout")
    Rel(docs, r2, "[7] Stores/reads encrypted docs")
    Rel(msg, r2, "[8] Stores/reads encrypted attachments")
    Rel(docs, d1kv, "[9] Minimal index + policy checks")
    Rel(msg, d1kv, "[10] Membership + key bundle + revocation checks")
    Rel(spa, signal, "[11] Out-of-band trust verification")
```

## Notes

- Every public request path is mediated by the Gateway Worker.
- Crypto operations remain in the client and `flarelette-crypto` boundary.
- Storage containers are operational dependencies, not confidentiality roots.

## Security References

- In-transit controls for links `[2]` through `[6]`: [Encryption in Transit](../security/security-architecture.md#encryption-in-transit)
- At-rest controls for storage interactions `[7]` through `[10]`: [Encryption at Rest](../security/security-architecture.md#encryption-at-rest)
- Specific cryptographic techniques/profiles: [Algorithm Direction](../security/security-architecture.md#algorithm-direction)
