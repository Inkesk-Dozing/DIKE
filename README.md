# DIKE: Distributed Idempotency Key Engine

[![License](https://img.shields.io/badge/License-See_LICENSE-blue.svg)](LICENSE)
[![Architecture](https://img.shields.io/badge/Architecture-3--Tier_Hybrid_Idempotency-green.svg)](docs/ARCHITECTURE.md)
[![IETF Spec](https://img.shields.io/badge/Standard-IETF_Idempotency--Key_Draft-blueviolet.svg)](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)
[![Node.js](https://img.shields.io/badge/Node.js-%3E%3D20.0.0-339933.svg?logo=nodedotjs&logoColor=white)](package.json)

**DIKE** is a high-throughput Distributed Idempotency Key Engine and transparent reverse proxy built to stop duplicate transactions, double-charges, and inconsistent mutations across microservice fleets.

---

## ⚡ Quickstart

Requires **Node.js >= 20.0.0** (plus Redis and PostgreSQL for full L2/L3 storage).

```bash
# 1. Clone and install dependencies
git clone https://github.com/Inkesk-Dozing/DIKE.git
cd DIKE
npm install

# 2. Configure environment variables
cp .env.example .env

# 3. Run in development mode
npm run dev

# 4. Run tests and k6 concurrency benchmarks
npm test
npm run benchmark:k6
```

---

## 📌 Executive Architecture & Highlights

Most idempotency solutions force a trade-off: in-memory Redis loses state on failovers, while relational database constraints cause write amplification and connection pool exhaustion under load.

DIKE solves this with a **Hybrid Three-Tier Storage Pipeline** and an **Asynchronous Connection Parking Engine** that eliminates thundering-herd retry storms:

```mermaid
flowchart TD
    subgraph Clients["Client Mutation Layer"]
        C1["Client Request A (Leader)"]
        C2["Client Request B (Concurrent Duplicate)"]
    end

    subgraph DIKE["DIKE Engine Architecture"]
        GW["API Gateway / Mesh Interceptor (Envoy WASM / Kong / Fastify)"]
        Hash["Streaming BLAKE3 & Semantic JSON Hasher"]
        Park["Async Connection Parking Multiplexer"]
        
        subgraph StorageTier["Hybrid 3-Tier Storage Hierarchy"]
            L1["L1: In-Memory Ring Buffer (Sub-microsecond, < 0.1 µs)"]
            L2["L2: Redis Distributed Lease & Fencing Tokens (0.5 - 1.5 ms)"]
            L3["L3: PostgreSQL ACID Cold Vault & Audit Log (2.0 - 5.0 ms)"]
        end
        
        Attest["Cryptographic HMAC / Ed25519 Attestation Signer (Vault / KMS)"]
    end

    subgraph Upstream["Upstream Business Services"]
        API["Payment / Mutation API (Stripe, Billing, Orders)"]
    end

    C1 -->|HTTP POST with Idempotency-Key| GW
    C2 -->|Simultaneous POST with Same Key| GW
    
    GW --> Hash
    Hash --> L1
    L1 --> L2
    
    L2 -->|Lease Granted: STARTED| API
    L2 -->|Lease Active: Park Connection| Park
    
    API -->|Mutation Complete| L3
    L3 --> Attest
    Attest -->|Store Resolved Result| L1
    
    L3 -->|Broadcast Resolution Event| Park
    Attest -->|Response with Attestation Signature| C1
    Park -->|Direct Replay without Upstream Call| C2
```

### Key Capabilities
- **Zero-Polling Connection Parking:** Holds concurrent duplicate requests on an async event bus and resolves them as soon as the in-flight leader finishes, avoiding `409 Conflict` retry loops.
- **Streaming Incremental Hashing (BLAKE3 / SHA-256):** Computes payload fingerprints on the fly with $O(1)$ memory overhead on large payloads.
- **Semantic Payload Hashing & Ignore Paths:** Strips benign nonces, timestamps, and client UUIDs so harmless fields don't trigger false `422 Payload Mismatch` errors.
- **Three-Tier Storage Hierarchy:** Pairs lock-free in-memory lookups (L1) with Redis distributed leases and monotonic fencing tokens (L2) and PostgreSQL ACID durability (L3).
- **Service Mesh & Gateway Filters:** Includes Envoy WebAssembly (Rust), Kong Gateway (Lua), and Cloudflare Edge Worker integrations.
- **Cryptographic Attestation Receipts:** Signs replayed responses with HMAC-SHA256 / Ed25519 via Vault or AWS KMS for financial audit provenance.

---

## 📚 Platform Engineering Documentation

1. **[Architectural Design & Technical Rationale](docs/ARCHITECTURE.md):** Tiered storage, connection parking, streaming hashing, WASM filters, and stack trade-offs.
2. **[Domain Data Model & Storage Schema](docs/DATA_MODEL.md):** PostgreSQL DDL, GiST/B-tree indexing, Redis lease protocols, and L1 buffer topologies.
3. **[STRIDE Threat Model & Security Posture](docs/THREAT_MODEL.md):** Payload poisoning defenses and lease hijacking mitigations.
4. **[Engineering Roadmap & Milestones](docs/ROADMAP.md):** 74-issue trajectory across 7 phases.
5. **[Phase Issue Specifications](docs/.issues/):**
   - [Phase 1: Foundation & Core Engine (`#01` to `#11`)](docs/.issues/01-phase-1-foundation-and-core-engine.md)
   - [Phase 2: Concurrency & Connection Parking (`#12` to `#23`)](docs/.issues/02-phase-2-concurrency-and-parking.md)
   - [Phase 3: Proxy & Attestation Receipts (`#24` to `#34`)](docs/.issues/03-phase-3-proxy-and-attestation.md)
   - [Phase 4: Gateway Ecosystem & Native Plugins (`#35` to `#43`)](docs/.issues/04-phase-4-gateway-ecosystem-and-plugins.md)
   - [Phase 5: Developer Console & Audit UI (`#44` to `#55`)](docs/.issues/05-phase-5-developer-console-and-audit-ui.md)
   - [Phase 6: Advanced Security & Multi-Region (`#56` to `#65`)](docs/.issues/06-phase-6-advanced-security-and-multi-region.md)
   - [Phase 7: Polyglot SDKs & K8s Operator (`#66` to `#74`)](docs/.issues/07-phase-7-polyglot-sdks-and-k8s-operator.md)
6. **[Issue Label Taxonomy & Governance](docs/.issues/labels.md)**

---

## 🛠️ Technology Stack

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Control Plane** | Node.js 24 LTS & TypeScript 5+ | Async I/O event loop, native streams, strict typing |
| **HTTP Framework** | Fastify v5 | Low-overhead routing and TypeBox schema validation |
| **Service Mesh / WASM** | Rust (`proxy-wasm`) | Compiles directly to Envoy WebAssembly bytecode |
| **Durability Store** | PostgreSQL 16+ | ACID transactions, row-level locks, `jsonb` storage |
| **Coordination Store** | Redis 7+ / Dragonfly | Microsecond lease acquisition and Pub/Sub unparking |
| **Hashing Engine** | BLAKE3 / Streaming SHA-256 | Cryptographic digests with $O(1)$ memory usage |
| **Test & Benchmarking** | Vitest + k6 + Toxiproxy | Concurrency verification and network partition testing |

---

## 🤝 Contributing & License

Check out [CONTRIBUTING.md](CONTRIBUTING.md) and the open [roadmap issues](https://github.com/Inkesk-Dozing/DIKE/issues) if you'd like to help build out Phase 3–7.  
See [LICENSE](LICENSE) for license terms.

---

<sub>Built by <a href="https://github.com/Inkesk-Dozing">@Inkesk-Dozing</a>. If you work on distributed systems or dev tools, you might also like <a href="https://github.com/Inkesk-Dozing/DOSS">DOSS</a> (distributed object storage) and <a href="https://github.com/Inkesk-Dozing/entab-D">entab-D</a>.</sub>
