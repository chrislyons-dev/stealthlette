[<- Docs](../README.md)

# C3 - R2 Storage Components

```mermaid
C4Component
    title R2 Storage - Logical Components

    System_Boundary(r2, "R2 Storage") {
        Component(doc_blobs, "Document Blob Bucket", "R2 objects", "Encrypted document payloads")
        Component(msg_attach, "Message Attachment Bucket", "R2 objects", "Encrypted messaging attachments")
        Component(lifecycle, "Lifecycle Rules", "R2 policy", "Retention expiry for non-permanent blobs")
    }

    System_Ext(docs, "Docs Worker")
    System_Ext(msg, "Messaging Worker")

    Rel(docs, doc_blobs, "[1] Put/Get/Delete encrypted docs")
    Rel(msg, msg_attach, "[2] Put/Get/Delete encrypted attachments")
    Rel(lifecycle, doc_blobs, "[3] Enforce retention windows")
    Rel(lifecycle, msg_attach, "[4] Enforce retention windows")
```

## Behavioral Flow - Retention Expiry

```mermaid
sequenceDiagram
    participant W as Worker
    participant R2 as R2
    participant LC as Lifecycle

    W->>R2: Put encrypted object + retention tags
    LC->>R2: Evaluate object age/policy
    LC->>R2: Expire object at cutoff
```

## Security References

- In-transit controls for worker-to-R2 operations `[1]`, `[2]`: [Encryption in Transit](../security/security-architecture.md#encryption-in-transit)
- At-rest controls for buckets and lifecycle state: [Encryption at Rest](../security/security-architecture.md#encryption-at-rest)
- Ciphertext envelope/profile policy: [Algorithm Direction](../security/security-architecture.md#algorithm-direction)
