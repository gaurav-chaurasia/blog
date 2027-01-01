---
layout: default
title: Design WhatsApp from Scratch
parent: High-Level System Design
grand_parent: Engineering
nav_order: 1
permalink: /engineering/system-design/whatsapp
date: 2027-01-01
categories: [System Design, Distributed Systems, WebSocket, ScyllaDB, Redis, Kafka]
state: Published
description: "How WhatsApp delivers messages in under 200ms across 100 million concurrent connections without losing a single text offline — explained step by step with whiteboard diagrams."
---

# Design WhatsApp from Scratch
{: .no_toc }

How Real-Time Messaging Scales to 100M Concurrent Connections and 1.15M Writes/Sec
{: .fs-5 .fw-300 }

{% include post-meta.html %}

---

## Table of contents
{: .no_toc .text-delta }
1. TOC
{:toc}

---

## The Core Problem

When you open WhatsApp and text a friend *"Hey, are you free tonight?"*, it feels instantaneous. You see one tick, then two, maybe blue ticks a second later — and even if your friend walks into a subway tunnel with zero signal, that message still shows up in the exact order it was sent the moment their phone reconnects.

Instead of jumping straight to a sprawling architecture diagram and memorizing boxes, let's build WhatsApp the way a real system evolves: **start with the simplest version that works, find what breaks under scale, and add one focused tool to solve that exact pain.**

---

## 1. Requirements & Back-of-the-Envelope Scale

Before drawing a single server or database, let's lock down the requirements.

### Functional Requirements
- **One-on-one and group chat** (up to a few hundred members per group)
- **Reliable delivery** — once a user hits send, a message never silently disappears
- **Offline support** — messages wait safely while a device is offline and arrive in order on reconnect
- **Online presence** — showing whether someone is online or last seen
- **Layered later:** read receipts (`✓` / `✓✓` / blue ticks) and photo/video sharing

### Non-Functional Requirements
- **Low latency:** under `200ms` end to end when both users are online
- **Zero lost messages** once accepted by the server
- **Strict ordering** inside every conversation

### Capacity Estimates
Using ballpark production-scale figures:

| Metric | Estimate | Notes |
|---|---|---|
| Registered users | `~2B` | Global user base |
| Daily active users (DAU) | `~500M` | Active every day |
| Concurrent connections | `~100M` | Open WebSocket sessions at peak |
| Messages per day | `~100B` | ~200 messages / DAU / day |
| Write throughput | `~1.15M writes/s` | `100B ÷ 86,400s` (3–5× higher at peak) |
| Daily text storage | `~10 TB/day` | `100B × ~100 bytes` (text only) |
| Yearly text storage | `~3.65 PB/yr` | Before replication & media |
| WebSocket servers | `~1,000` | At `~100K` concurrent connections/server (+ redundancy) |

One single database instance will not survive `1.15M writes/s` and `3.65 PB/yr`, and one server cannot hold `100M` open sockets. That math immediately justifies every distributed piece we'll add below.

![Functional requirements, non-functional requirements, and capacity estimates]({{ '/assets/system-design/whatsapp/01-requirements-capacity.png' | relative_url }})

---

## 2. Core Entities

Before choosing protocols or databases, nail down the mental model:

- **User** — every account is modeled identically
- **Chat** — either a 1-on-1 conversation or a group
- **Message** — lives inside a chat, ordered deterministically
- **Device** — phone, laptop, or web browser

The crucial subtlety here is separating **User** from **Device**:

> **A device goes offline, not the person.**

If Naruto's phone loses signal on a train while his laptop is still open at home, the server delivers immediately to the laptop and queues the message only for the offline phone. Modeling delivery per device makes multi-device support clean from day one.

![Core entities separating User, Chat, Message, and Device]({{ '/assets/system-design/whatsapp/02-core-entities.png' | relative_url }})

---

## 3. Connection Protocol: Why WebSocket

Plain HTTP is always initiated by the client. Sending a message works fine (`POST /messages`), but receiving one in real time breaks down:

- **Short polling** wastes bandwidth and CPU hammering the server with empty replies.
- **Long polling** cuts empty responses, but still tears down and recreates HTTP overhead on every message.
- **WebSocket** keeps a single, persistent, bidirectional TCP connection open between the client and the server.

![Why HTTP short polling wastes server resources on empty replies]({{ '/assets/system-design/whatsapp/03a-http-polling.png' | relative_url }})

It starts as one ordinary HTTP request with an `Upgrade` header:

```http
GET /chat HTTP/1.1
Upgrade: websocket
Connection: Upgrade

→ HTTP/1.1 101 Switching Protocols
```

Once upgraded, both Gaurav's phone and the server can push frames immediately with near-zero overhead.

**The trade-off:** WebSocket servers are **stateful**. Naruto's phone is pinned in memory to one specific machine. That single constraint drives our next problem.

![WebSocket HTTP 101 Switching Protocols handshake and bidirectional connection]({{ '/assets/system-design/whatsapp/03-websocket-handshake.png' | relative_url }})

---

## 4. Cross-Server Routing (Redis Registry + Pub/Sub)

With `~1,000` WebSocket servers sitting behind a load balancer, Gaurav lands on **Server A**, Naruto lands on **Server B**, and Sasuke lands on **Server C**. When Gaurav sends *"Hey"* to Naruto, Server A has no idea where Naruto's live socket lives.

Two lightweight Redis primitives solve this cleanly:

1. **Connection Registry (Redis):** fast key-value directory mapping each connected device to its active server (`naruto → Server B`).
2. **Redis Pub/Sub:** each chat server subscribes to its own channel (`ch: server-B`). Server A looks up Naruto, publishes the message to `ch: server-B`, and Server B immediately pushes it down Naruto's open WebSocket connection.

**Watch the trade-off:** Pub/Sub is **fire-and-forget**. If Naruto disconnects right as the packet arrives, or if Server B crashes, Pub/Sub alone won't remember the message. That brings us directly to durable offline delivery.

![Cross-server routing using Redis Connection Registry and Redis Pub/Sub]({{ '/assets/system-design/whatsapp/04-cross-server-routing.png' | relative_url }})

---

## 5. Offline Delivery (Inbox + Push + Acknowledgement)

When a target device isn't reachable over a live WebSocket, we store a lightweight pending entry inside an **Inbox** table keyed by:

- **Partition key (`PK`):** `device_id`
- **Sort key (`SK`):** `message_id`
- Plus `chat_id`

On reconnect, loading every missed message for that device is **one sequential partition lookup**.

Equally important is *when* we delete rows:

- The server pushes missed messages to Naruto's device.
- **Only after the device sends back an explicit acknowledgement** does the server delete those rows from `Inbox`.
- If the connection drops halfway through, no acknowledgement arrives — the messages stay safely in `Inbox` and retry automatically on the next reconnect.
- While offline, the server also triggers **APNs (iOS)** or **FCM (Android)** so the user gets a wake-up notification.

![Offline delivery via Inbox table with acknowledgement-driven deletes]({{ '/assets/system-design/whatsapp/05-offline-delivery.png' | relative_url }})

---

## 6. Storage & Message Ordering (ScyllaDB + Snowflake IDs)

Now think about permanent chat history and the hottest read query in the app:

> *"Load the last 50 messages of this chat."*

If we generated random UUIDs as primary keys, sequential messages would scatter across random pages on disk. Instead, we design the `Messages` table around that exact access pattern:

- **`PK`:** `chat_id` (keeps every message of one conversation grouped together)
- **`SK`:** `message_id` (a **64-bit Snowflake ID**)
- Remaining columns: `sender_id`, `body`, `media_url`, `status`

Inside a **64-bit Snowflake ID**:

| Segment | Bits | Purpose |
|---|---|---|
| Timestamp | `41 bits` | Time-sortable ordering |
| Machine ID | `10 bits` | Unique across ~1,024 generators without coordination |
| Sequence | `12 bits` | Up to 4,096 IDs per ms per machine |

*(If tiny clock drift ever puts two near-simultaneous messages out of order, a local client sequence counter handles tie-breaking.)*

### Why Cassandra / ScyllaDB over Postgres / MySQL?
- **Postgres / MySQL (B-Tree):** amazing for strong relational joins and general workloads, but single-primary write scaling and heavy random B-Tree updates become painful to shard past `1M+ writes/s`.
- **Cassandra / ScyllaDB (LSM-Tree):** append-only writes flush sequentially to disk and scale horizontally across nodes by `chat_id`, matching `10 TB/day` / `3.65 PB/yr` chat workloads naturally.

![Data model with Snowflake IDs and B-Tree vs LSM-Tree comparison]({{ '/assets/system-design/whatsapp/06-storage-lsm-vs-btree.png' | relative_url }})

---

## 7. Group Chats, Read Receipts & Online Presence

### Group Chats (Kafka + Fan-out Workers)
In a 500-person group, having the sender's chat server loop synchronously through 500 Redis lookups and 500 Inbox writes stalls the request. Instead:

1. The chat server writes **one event** to **Kafka** and immediately returns *"Sent!"* to Gaurav.
2. **Fan-out workers** consume the event asynchronously, fetch the group member list, and deliver/enqueue each copy in parallel.

![Group chat asynchronous fan-out with Kafka and worker pool]({{ '/assets/system-design/whatsapp/07-group-fanout-kafka.png' | relative_url }})

### Read Receipts
The familiar WhatsApp ticks map directly to simple state transitions:
- **1 grey tick (`✓`):** persisted safely in `ScyllaDB`
- **2 grey ticks (`✓✓`):** recipient's device acknowledged delivery
- **2 blue ticks (`✓✓`):** recipient opened the chat and sent a read event

Each transition is a lightweight status event routed straight back to the sender over WebSocket.

![Read receipts state flow: sent, delivered, and read ticks]({{ '/assets/system-design/whatsapp/07a-read-receipts.png' | relative_url }})

### Online Presence (Redis Heartbeats + TTL)
Writing *"online / offline"* to a durable database on every app switch would drown storage in noisy updates. Instead, each active client sends lightweight heartbeats that refresh a short-lived **Redis key with a TTL** (e.g., `naruto:online`, `TTL: 30s`). If the app dies or loses signal, the key expires automatically — no stuck ghost "online" badges.

![Online presence implemented with Redis heartbeats and a 30-second TTL]({{ '/assets/system-design/whatsapp/08-presence-ttl.png' | relative_url }})

---

## 8. Media & Files (Pre-Signed URLs + S3 + CDN)

Never route a 50 MB video through stateful WebSocket chat servers — it clogs memory and starves tiny text messages.

1. Gaurav requests a short-lived **pre-signed upload URL** from the server.
2. Gaurav's phone uploads the photo or video **directly to object storage (S3)**.
3. Gaurav sends a tiny text message containing only the **CDN URL** (`media_url`).
4. Naruto streams the file from the nearest **CDN edge**, keeping the chat servers completely lean.

![Direct media upload via pre-signed URL to S3 and delivery through CDN]({{ '/assets/system-design/whatsapp/09-media-s3-cdn.png' | relative_url }})

---

## 9. A Quick Note on End-to-End Encryption

Every component above works cleanly with **End-to-End Encryption (E2EE)**:
- Gaurav's device encrypts *"Hey!"* **before** it leaves the phone — private keys never leave the client devices.
- Chat servers, Redis, Kafka, and ScyllaDB only ever route and store **opaque ciphertext** (`x9K#2$pQ7m!vL4z`).
- Naruto's device decrypts it back into *"Hey!"* locally.

A full deep dive into the **Signal Protocol** (X3DH key exchange, Double Ratchet, and group Sender Keys) deserves its own dedicated post.

![End-to-end encryption overview keeping private keys exclusively on client devices]({{ '/assets/system-design/whatsapp/10-e2ee-overview.png' | relative_url }})

---

## 10. Final End-to-End Architecture

Putting every piece together — and tracing one message from Gaurav to Naruto:

1. **Gaurav → Load Balancer → Server A** over a persistent WebSocket connection.
2. Server A generates a **64-bit Snowflake ID**, writes the message to **ScyllaDB** (`PK: chat_id, SK: message_id`), and sends back **1 grey tick (`✓`)**.
3. Server A checks the **Redis Connection Registry** to locate Naruto.
4. **Online path:** Server A publishes to **Redis Pub/Sub (`ch: server-B`)** → Server B pushes down Naruto's WebSocket → Naruto sends back **acknowledgement** → ticks update to **`✓✓`**.
5. **Offline path:** Stored in **Inbox** (`PK: device_id`) + **APNs/FCM push** sent → drained on reconnect and **deleted only after acknowledgement**.
6. **Special paths:** Group chats go through **Kafka → Fan-out workers**; media goes **directly to S3 → CDN**.

![Complete end-to-end WhatsApp high-level architecture diagram]({{ '/assets/system-design/whatsapp/11-high-level-architecture.png' | relative_url }})

---

## Key Takeaway

That's the difference between memorizing boxes and actually engineering a system:

- **Start simple.**
- **Do the math** (`100M` sockets, `1.15M writes/s`, `3.65 PB/yr`).
- **Find the exact bottleneck** and add **one focused tool** to solve it.

Every single box in the diagram above earned its place by solving a real problem.

Next natural deep dives from this architecture are the building blocks underneath it — **how Kafka handles millions of events reliably**, and **how Nginx manages massive concurrent connections**.
