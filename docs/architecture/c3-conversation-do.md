[<- Docs](../README.md)

# C3 - Conversation Durable Object Components

```mermaid
C4Component
    title Conversation Durable Object - Components

    System_Boundary(do, "Conversation Durable Object") {
        Component(ordering, "Sequence Allocator", "Durable Object logic", "Assigns monotonic seqNo per conversation")
        Component(store, "Ciphertext Log Store", "Durable Object storage", "Stores encrypted envelopes only")
        Component(fanout, "WebSocket Fanout Hub", "Durable Object logic", "Broadcasts accepted envelopes to connected sockets")
        Component(backfill, "Backfill Engine", "Durable Object logic", "Returns seqNo > lastSeq on reconnect")
        Component(retention, "Retention Alarm", "Durable Object alarms", "Deletes messages beyond retention window")
    }

    System_Ext(msg, "Messaging Worker")

    Rel(msg, ordering, "[1] Submit ciphertext envelope")
    Rel(ordering, store, "[2] Persist with seqNo")
    Rel(store, fanout, "[3] Broadcast accepted message")
    Rel(msg, backfill, "[4] Sync(lastSeq) requests")
    Rel(retention, store, "[5] Purge expired envelopes")
```

## Behavioral Flow - Backfill and Live Stream

```mermaid
sequenceDiagram
    participant C as Client
    participant MW as Messaging Worker
    participant DO as Conversation DO

    C->>MW: Open websocket
    MW->>DO: Attach socket
    C->>DO: sync(lastSeq)
    DO-->>C: backfill(messages where seqNo > lastSeq)
    C->>MW: Send encrypted message
    MW->>DO: submit(envelope)
    DO->>DO: assign seqNo + persist
    DO-->>C: broadcast(envelope + seqNo)
```

## Security References

- In-transit controls for links `[1]`, `[4]`: [Encryption in Transit](../security/security-architecture.md#encryption-in-transit)
- At-rest controls for links `[2]`, `[5]`: [Encryption at Rest](../security/security-architecture.md#encryption-at-rest)
- Conversation envelope/profile policy: [Algorithm Direction](../security/security-architecture.md#algorithm-direction)
