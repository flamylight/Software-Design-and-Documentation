# Labwork 1

## 🔹 Variant 8 — End-to-End Encryption (Conceptual)
**Focus:** security and privacy

**Additional requirements:**
- Server cannot read message content
- Encryption keys exist only on clients

**Key questions:**
- What data can the server store?
- What features become limited or impossible?

---

## Part 1 — Component Diagram

```mermaid
graph LR

ClientA -->|Encrypted Message| API
API --> MessageService
MessageService --> Database
MessageService --> Queue

Queue --> ClientB

ClientB -->|Upload Public Key| API
ClientA -->|Request Public Key| API
```

---

## Part 2 — Sequence Diagram

```mermaid
sequenceDiagram
    participant User A
    participant Client A
    participant API / Message Service
    participant DB
    participant Queue
    participant Client B

    Note over Client B: Generates keys Priv/Pub
    Client B->>API / Message Service: Upload Public Key
    API / Message Service->>DB: save(PublicKeyB)
    
    User A->>Client A: Enters a message
    Client A->>API / Message Service: Request Public Key B
    API / Message Service-->>Client A: Public Key B
    
    Note over Client A: Encrypts the message for B
    
    Client A->>API / Message Service: POST /send (Encrypted Message)
    
    API / Message Service->>DB: save(encrypted_message)
    API / Message Service->>Queue: enqueue delivery
    
    API / Message Service-->>Client A: 202 Accepted
    
    Queue->>Client B: Push Encrypted Message
    
    Note over Client B: Decrypts with your Private Key
```

---

## Part 3 — State Diagram

```mermaid
stateDiagram-v2
    [*] --> Plaintext: User types message
    Plaintext --> Encrypted: Encrypted on Client A with PubKey B
    Encrypted --> Sent: Dispatched to API
    
    state Server_Blind_Zone {
        Sent --> Stored: Saved as Blob in DB
        Stored --> Queued: Placed in Delivery Queue
    }
    
    Queued --> Delivered: Pushed to Client B
    Delivered --> Decrypted: Private Key B applied on device
    Decrypted --> Read: User B views message
    
    Sent --> Failed
    Failed --> Retried: Resending Encrypted Blob
    Retried --> Sent
```

---

## Part 4 — ADR (Architecture Decision Record)

### ADR-001: Use End-to-End Encryption for Message Privacy

#### Status
Accepted

#### Context
The messaging system must protect user privacy. Messages travel through backend services and may be stored temporarily, but the server should not be able to read their contents. Users may be online or offline, so the system needs secure storage and delivery without exposing message data.

#### Decision
All messages are encrypted on the sender’s client and decrypted only on the recipient’s client. The backend stores and transports only encrypted payloads and public keys. Private keys never leave client devices.

#### Alternatives
- Server-side encryption (rejected — server could access plaintext)
- Transport-only encryption like TLS (rejected — protects transit but not server access)

#### Consequences
+ Strong privacy guarantees  
+ Reduced trust required in server infrastructure  
- Limited server-side features (search, moderation)  
- More complex key management on clients
