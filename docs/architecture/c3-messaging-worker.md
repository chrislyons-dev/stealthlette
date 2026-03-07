[<- Docs](../README.md)

# C3 - Messaging Worker Components

```mermaid
C4Component
    title Messaging Worker - Components

    System_Boundary(msg, "Messaging Worker (TypeScript / Workers)") {
        Component(msg_api, "Message API Handlers", "TypeScript", "Send/list encrypted envelopes")
        Component(ws_gate, "WebSocket Upgrade Gate", "TypeScript", "Auth check before websocket upgrade")
        Component(conv_router, "Conversation Router", "TypeScript", "Maps conversationId to Durable Object instance")
        Component(attach, "Attachment Adapter", "TypeScript", "Encrypted attachment storage/retrieval")
        Component(policy, "Retention + Membership Policy", "TypeScript", "Retention window and membership checks")
    }

    System_Ext(gateway, "Gateway Worker")
    System_Ext(conv_do, "Conversation Durable Object")
    System_Ext(r2, "R2")
    System_Ext(d1kv, "D1/KV")

    Rel(gateway, msg_api, "[1] Scoped internal request")
    Rel(gateway, ws_gate, "[2] Scoped websocket upgrade")
    Rel(msg_api, conv_router, "[3] Forward ciphertext envelope")
    Rel(ws_gate, conv_router, "[4] Attach websocket to conversation")
    Rel(conv_router, conv_do, "[5] Conversation actor calls")
    Rel(attach, r2, "[6] Attachment blob operations")
    Rel(policy, d1kv, "[7] Membership + retention checks")
```

## Behavioral Flow - Realtime Message Delivery

```mermaid
sequenceDiagram
    participant C as Client
    participant GW as Gateway
    participant MW as Messaging Worker
    participant DO as Conversation DO

    C->>GW: WSS upgrade with external JWT
    GW->>MW: Scoped websocket upgrade
    MW->>DO: Attach socket(conversationId)
    C->>GW: POST /messages (ciphertext envelope)
    GW->>MW: Scoped send request
    MW->>DO: Persist + assign seqNo + broadcast
    DO-->>MW: accepted(seqNo)
    MW-->>GW: accepted(seqNo)
    GW-->>C: accepted(seqNo)
    DO-->>C: broadcast(envelope + seqNo)
```

## Security References

- In-transit controls for links `[1]`, `[2]`, `[5]`: [Encryption in Transit](../security/security-architecture.md#encryption-in-transit)
- At-rest controls for links `[6]`, `[7]` and DO persistence flow: [Encryption at Rest](../security/security-architecture.md#encryption-at-rest)
- Messaging envelope/profile policy: [Algorithm Direction](../security/security-architecture.md#algorithm-direction)
