[<- Docs](../README.md)

# C3 - Docs Worker Components

```mermaid
C4Component
    title Docs Worker - Components

    System_Boundary(docs, "Docs Worker (TypeScript / Workers)") {
        Component(doc_api, "Doc API Handlers", "TypeScript", "Create/read/update/delete encrypted docs")
        Component(policy, "Retention and Sealed Delete Policy", "TypeScript", "Enforces retention and sealed delete rules")
        Component(index, "Index Adapter", "TypeScript", "Minimal index and membership-key lookups")
        Component(blob, "Blob Adapter", "TypeScript", "R2 encrypted blob read/write")
        Component(tombstone, "Tombstone Guard", "TypeScript", "Prevents recreation after sealed delete")
    }

    System_Ext(gateway, "Gateway Worker")
    System_Ext(r2, "R2")
    System_Ext(d1kv, "D1/KV")

    Rel(gateway, doc_api, "[1] Scoped internal request")
    Rel(doc_api, tombstone, "[2] Check sealed status")
    Rel(doc_api, index, "[3] Resolve minimal index")
    Rel(doc_api, blob, "[4] Store/fetch encrypted blobs")
    Rel(policy, index, "[5] Apply retention metadata")
    Rel(blob, r2, "[6] Blob operations")
    Rel(index, d1kv, "[7] Index + policy state")
```

## Behavioral Flow - Sealed Delete

```mermaid
sequenceDiagram
    participant A as Admin Client
    participant GW as Gateway
    participant DOC as Docs Worker
    participant R2 as R2
    participant IDX as D1/KV

    A->>GW: POST /docs/{id}/sealed-delete
    GW->>DOC: Scoped internal request
    DOC->>R2: Delete encrypted blob
    DOC->>IDX: Delete index row
    DOC->>IDX: Write tombstone marker
    DOC-->>GW: Sealed delete complete
    GW-->>A: Success
```

## Security References

- In-transit controls for link `[1]`: [Encryption in Transit](../security/security-architecture.md#encryption-in-transit)
- At-rest controls for links `[3]`, `[4]`, `[6]`, `[7]`: [Encryption at Rest](../security/security-architecture.md#encryption-at-rest)
- Envelope/profile and sealed-delete cryptographic policy: [Algorithm Direction](../security/security-architecture.md#algorithm-direction)
