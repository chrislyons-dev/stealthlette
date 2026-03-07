[<- Docs](../README.md)

# C3 - Client SPA Components

```mermaid
C4Component
    title Client SPA - Components

    System_Boundary(spa, "Client SPA (TypeScript)") {
        Component(auth_ui, "Auth UI", "React", "Passkey enrollment/login, session bootstrap")
        Component(key_mgr, "Key Manager", "TypeScript", "Unwraps/wraps local key material and session key state")
        Component(crypto_boundary, "Crypto Boundary Adapter", "TypeScript", "Calls flarelette-crypto APIs only")
        Component(docs_ui, "Docs Module", "React", "Document editing, save/load flow")
        Component(msg_ui, "Messaging Module", "React", "Conversation UI, send/receive flow")
        Component(local_cache, "Encrypted Cache", "IndexedDB", "Stores ciphertext caches and local state")
    }

    System_Ext(oidc, "OIDC Worker")
    System_Ext(gateway, "Gateway Worker")
    System_Ext(signal, "Signal")

    Rel(auth_ui, oidc, "[1] Passkey auth flow", "HTTPS")
    Rel(auth_ui, key_mgr, "[2] Session bootstrap")
    Rel(docs_ui, crypto_boundary, "[3] Encrypt/decrypt docs")
    Rel(msg_ui, crypto_boundary, "[4] Encrypt/decrypt messages")
    Rel(crypto_boundary, key_mgr, "[5] Uses key material")
    Rel(docs_ui, gateway, "[6] Docs API calls", "HTTPS")
    Rel(msg_ui, gateway, "[7] Messaging API + websocket", "HTTPS/WSS")
    Rel(key_mgr, local_cache, "[8] Stores encrypted-only local state")
    Rel(auth_ui, signal, "[9] Trust ceremony instructions", "Out-of-band")
```

## Behavioral Flow - Document Save

```mermaid
sequenceDiagram
    participant U as User
    participant UI as Docs UI
    participant K as Key Manager
    participant C as Crypto Adapter
    participant G as Gateway

    U->>UI: Edit and click Save
    UI->>K: Request active channel key context
    K-->>UI: Ephemeral key handle
    UI->>C: Encrypt payload with profile/version
    C-->>UI: Ciphertext envelope
    UI->>G: PUT /docs/{id} (ciphertext only)
    G-->>UI: Accepted
```

## Security References

- In-transit controls for links `[1]`, `[6]`, `[7]`: [Encryption in Transit](../security/security-architecture.md#encryption-in-transit)
- At-rest controls for link `[8]`: [Encryption at Rest](../security/security-architecture.md#encryption-at-rest)
- Envelope/profile selection for client crypto calls: [Algorithm Direction](../security/security-architecture.md#algorithm-direction)
