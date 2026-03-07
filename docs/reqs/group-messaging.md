## Requirement: Secure Group Messaging (Sender Keys) without 1:1-only constraint

Stealthlette must support **group conversations from day one** while still meeting the threat model's forward secrecy goals. We will not ship a "single long-lived conversation key" design as the default for messaging.

### Design choice (groups compromise)

- **Groups use Sender Keys** (Signal-style): each sender maintains a per-group **sending chain key** (symmetric ratchet) for outbound messages.
- **Pairwise session establishment uses PQ-X3DH** only for key distribution and trust bootstrap, not for per-message group encryption.
- The server (Durable Object) remains an untrusted relay and ordering actor. It must never hold plaintext or ratchet state.

### Security properties (required)

- **Forward secrecy within group conversations (per sender stream):**
  - Compromise of a sender's current sending chain key must not expose that sender's past messages beyond a bounded window (ratchet provides this).
- **No long-lived shared group key that decrypts the entire history:**
  - There must not exist a single static "group channel key" that can decrypt all messages indefinitely.
- **Server cannot read content or correlate sender identity/timestamps at rest:**
  - Sender identity and timestamps are encrypted in the payload; the DO stores only ciphertext + `seqNo`.

### Protocol requirements (required)

1. **Initial trust + distribution**
   - Each device publishes a prekey bundle.
   - When a member joins a group, the join flow results in that member receiving the necessary sender key material for existing senders via pairwise wrapping (PQ-X3DH).
   - Prekey substitution must be mitigated by safety-number verification out-of-band (Signal) at bootstrap, with PQ signatures as a future hardening item.

2. **Sender key distribution message**
   - When a sender first speaks in a group (or after rotation), they must distribute a fresh sender key to all current members:
     - For each member, wrap the sender key using PQ-X3DH and include it in a `key_dist` message.
   - Distribution overhead is **O(n)** in group size and is acceptable.

3. **Per-message encryption**
   - Normal group messages are encrypted with the sender's current sender chain key and advance the chain per message:
     - Each message derives a unique message key from the chain and rotates the chain forward.
   - Normal message overhead is **O(1)**.

4. **Membership changes**
   - On member removal:
     - Remaining members must rotate sender keys and redistribute to current members only.
     - Removed members must not receive new sender keys after removal.
   - On member addition:
     - New member must receive current sender keys for active senders via `key_dist` events.

### Storage/state requirements (required)

- **Client-owned state:** sender chain keys and receiving state live on the client and must be stored encrypted at rest (wrapped under passkey-derived storage key).
- **DO-owned state:** the Durable Object stores only ciphertext envelopes + monotonic `seqNo` + retention mechanics. No plaintext sender identity, timestamps, member lists, or per-recipient read/delivery metadata.

### Explicit non-goals (for this compromise)

- We do not require "full Double Ratchet per pair per message" inside groups.
- We do not require real-time read receipts.
- Multi-device group sync is allowed to be constrained initially, but must not regress the security properties above.

### Tracked future hardening (not required for first release)

- PQ signatures for prekey bundles (ML-DSA or SLH-DSA) to reduce reliance on out-of-band verification for bundle integrity.
- Stronger post-compromise healing semantics for groups (beyond per-sender stream rotation) where feasible.

