# INFRIA — System Architecture & Detailed Design (SADD)

**Document ID:** INFRIA-SADD-001  
**Version:** 0.1  
**Status:** Baseline / Architecture Locked for MVP  
**Scope:** Area 1 — Arsitektur Data Flow & Golden Path; Area 2 — Spesifikasi API & Struktur Database  
**Produk:** INFRIA — AI Infrastructure for Mobile Applications  
**Primary Mobile Target:** Flutter  
**Web Console:** Next.js + Vercel  
**Core Engine:** Firebase Cloud Functions + Node.js/Express  
**Database:** Firebase Firestore  
**AI Orchestration:** n8n  
**LLM Strategy:** Bring Your Own Key (BYOK)

---

## 0. Purpose & Status of This Document

Dokumen ini merupakan baseline teknis awal INFRIA dan ditujukan sebagai sumber kebenaran bersama (single source of truth) sebelum implementasi MVP dimulai.

Dokumen ini secara khusus mengunci keputusan untuk:

1. alur data dari Developer Experience sampai User Experience;
2. pembagian tanggung jawab Web Console, Flutter SDK, Firebase Functions, n8n, Firestore, dan LLM provider;
3. protokol runtime antara Flutter SDK ↔ INFRIA API;
4. protokol orchestration antara Firebase Functions ↔ n8n;
5. mekanisme Function Calling sampai callback lokal Flutter;
6. model multi-tenant pada Firestore;
7. endpoint API utama;
8. aturan dasar authorization, tenant isolation, secret handling, dan trust boundary.

> **Status keputusan:** seluruh keputusan yang ditandai **LOCKED** dianggap sebagai baseline development. Perubahan setelah implementasi dimulai harus dicatat sebagai Architectural Decision Record (ADR) agar tidak menimbulkan implementasi yang berbeda antar anggota tim.

---

# 1. Product & Architectural Positioning

## 1.1. Definisi produk

INFRIA adalah platform **AI Infrastructure for Mobile Applications** yang memungkinkan developer aplikasi mobile, khususnya Flutter, menambahkan kemampuan AI Customer Service berbasis knowledge retrieval dan dynamic function execution tanpa membangun seluruh AI infrastructure dari awal.

Customer Service merupakan **reference implementation** dari infrastructure yang lebih umum.

```text
                           INFRIA PLATFORM
                                │
                ┌───────────────┴───────────────┐
                │                               │
        AI Infrastructure                Flutter SDK
                │                               │
       ┌────────┼────────┐                      │
       │        │        │                      │
      RAG     Agent     LLM                     │
       │     Routing   Adapter                  │
       └────────┬────────┘                      │
                │                               │
                └──────────────┬────────────────┘
                               ▼
                     Customer Service App
                       Reference Product
```

## 1.2. Architectural principles

### P1 — Backend is the trust boundary

Firebase Functions bertanggung jawab terhadap authentication/credential validation, tenant resolution, authorization, policy validation, input validation, rate limiting, dan validasi terhadap hasil orchestration.

### P2 — n8n adalah orchestration/execution layer

n8n bertanggung jawab terhadap workflow AI dan integrasi/execution tertentu, tetapi tidak menjadi sumber utama authorization atau tenant isolation.

### P3 — Flutter SDK tidak memegang secret LLM

Credential seperti Gemini/OpenAI API key tidak pernah dikirim ke dan tidak pernah disimpan di aplikasi Flutter.

### P4 — Every runtime request is tenant-scoped

Setiap request runtime wajib memiliki project context yang telah divalidasi oleh backend.

### P5 — Function Calling is policy-controlled

LLM tidak diperbolehkan mengeksekusi function secara bebas. Function call harus melewati policy validation di backend.

### P6 — MVP minimizes infrastructure components

Untuk MVP 3 bulan, Firestore digunakan sebagai primary metadata store dan vector store untuk menghindari penambahan vector database eksternal sebelum dibutuhkan.

### P7 — SDK/API protocol is versioned

Public runtime contract menggunakan prefix `/v1` agar perubahan protocol di masa depan dapat dibuat backward-compatible melalui versi baru.

---

# 2. High-Level System Architecture

```mermaid
flowchart TB
    DEV[Developer] -->|flutter pub add| SDK[INFRIA Flutter SDK]
    WEB[INFRIA Web Console\nNext.js / Vercel] -->|HTTPS| API[Firebase Cloud Functions\nNode.js / Express]
    SDK -->|HTTPS / JSON| API

    API --> AUTH[Auth / API Key Validation]
    AUTH --> TENANT[Tenant Resolver & Authorization]
    TENANT --> ORCH[AI Orchestrator Gateway]

    ORCH -->|Normalized Orchestration Payload| N8N[n8n AI Orchestration]
    N8N -->|Metadata / Knowledge Query| FS[(Firestore)]
    N8N -->|LLM Request| LLM[LLM Provider\nBYOK]
    N8N -->|Function Execution Request| POLICY[Backend Function Policy]
    POLICY --> SDK
    SDK --> CALLBACK[Local Flutter Callback]
    CALLBACK --> RESULT[Function Result]
    RESULT --> API
    API --> N8N
    N8N --> API
    API --> SDK
```

---

# 3. Area 1 — Developer Experience Golden Path

## 3.1. Goal

Developer harus dapat mengintegrasikan INFRIA ke aplikasi Flutter tanpa membangun sendiri:

- chat UI;
- request/response protocol;
- AI session handling;
- RAG retrieval pipeline;
- LLM integration;
- function-call protocol.

Developer experience yang ditargetkan:

```bash
flutter pub add infria_sdk
```

kemudian:

```dart
final infria = Infria(
  projectId: 'prj_demo_store',
  apiKey: 'inf_pub_xxx',
);

InfriaChat(
  client: infria,
);
```

> **LOCKED:** Public SDK credential adalah project-scoped public/client credential. Credential ini bukan LLM secret dan tidak boleh digunakan untuk mengakses provider LLM secara langsung.

---

# 4. Area 1 — Golden Path Web Console

## 4.1. Project Creation

Developer/Admin:

```text
INFRIA Console
    ↓
Create Organization
    ↓
Create Project
    ↓
Generate Public Project Key
```

Project minimal memiliki:

- projectId;
- organizationId;
- project name;
- platform;
- status;
- AI configuration;
- project credentials metadata.

## 4.2. Knowledge Registration

```text
Console
  ↓
Create Knowledge
  ↓
Validate Content
  ↓
Chunking
  ↓
Embedding Generation
  ↓
Store Knowledge + Chunks + Embeddings
  ↓
Status = ready
```

MVP input utama berbasis teks terstruktur. PDF ingestion bukan dependency wajib untuk baseline MVP.

## 4.3. Function Registration

Developer mendefinisikan function yang boleh digunakan AI.

Contoh:

```json
{
  "name": "check_order_status",
  "description": "Mengambil status pesanan berdasarkan order ID.",
  "parameters": {
    "type": "object",
    "properties": {
      "orderId": {
        "type": "string"
      }
    },
    "required": ["orderId"]
  },
  "execution": {
    "type": "client_callback"
  }
}
```

Function definition menjadi metadata yang dibaca oleh orchestration layer.

---

# 5. Area 1 — Runtime Golden Path: RAG

## 5.1. User Request

Contoh:

> "Apakah barang rusak bisa dikembalikan?"

Request dari SDK:

```json
{
  "projectId": "prj_demo_store",
  "sessionId": "sess_123",
  "message": "Apakah barang rusak bisa dikembalikan?"
}
```

## 5.2. Backend Processing

```text
Flutter SDK
   ↓
POST /v1/runtime/chat
   ↓
Validate API key
   ↓
Resolve project
   ↓
Validate project status
   ↓
Build tenant context
   ↓
Build normalized orchestration payload
   ↓
n8n
```

Normalized payload:

```json
{
  "requestId": "req_01J...",
  "project": {
    "id": "prj_demo_store"
  },
  "session": {
    "id": "sess_123"
  },
  "user": {
    "id": "user_987"
  },
  "message": "Apakah barang rusak bisa dikembalikan?"
}
```

> Backend tidak mengirim request mentah dari Flutter ke n8n. Backend menormalisasi dan menyaring data terlebih dahulu.

## 5.3. RAG Pipeline

```mermaid
flowchart TD
    Q[User Query] --> QE[Generate Query Embedding]
    QE --> VS[Firestore Vector Search]
    VS --> TOP[Top-K Chunks]
    TOP --> TH{Similarity Threshold}
    TH -->|Tidak relevan| FALLBACK[Grounded Fallback]
    TH -->|Relevan| CTX[Context Builder]
    CTX --> PROMPT[Grounded Prompt]
    PROMPT --> LLM[LLM Provider]
    LLM --> ANS[Final Answer]
```

## 5.4. RAG Reliability Rule

Top-K result **tidak otomatis dianggap relevant**.

Minimal policy:

```text
if topScore < configuredThreshold:
    return NO_RELEVANT_CONTEXT
else:
    buildContext()
```

Response fallback:

> "Informasi tersebut belum tersedia dalam knowledge base."

Tujuannya adalah mengurangi kemungkinan model menjawab dengan informasi yang tidak didukung oleh knowledge base.

---

# 6. Area 1 — Runtime Golden Path: Function Calling

## 6.1. User Request

Contoh:

> "Cek status pesanan ORD123."

Flow utama:

```mermaid
sequenceDiagram
    participant U as End User
    participant SDK as Flutter SDK
    participant API as Firebase Functions
    participant N8N as n8n
    participant LLM as LLM Provider
    participant APP as Local Flutter App

    U->>SDK: Cek status pesanan ORD123
    SDK->>API: POST /v1/runtime/chat
    API->>API: Authenticate + Resolve Tenant
    API->>N8N: Normalized Orchestration Payload
    N8N->>LLM: Analyze + Select Function
    LLM-->>N8N: function_call(check_order_status)
    N8N-->>API: function_call event
    API->>API: Validate function + tenant + arguments
    API-->>SDK: function_call event
    SDK->>APP: Local callback(args)
    APP-->>SDK: Function result
    SDK->>API: POST /v1/runtime/function-result
    API->>N8N: Function result + request context
    N8N->>LLM: Finalize answer
    LLM-->>N8N: Final response
    N8N-->>API: message event
    API-->>SDK: message event
    SDK-->>U: Tampilkan jawaban
```

## 6.2. Function Call Envelope

```json
{
  "requestId": "req_123",
  "type": "function_call",
  "data": {
    "function": "check_order_status",
    "arguments": {
      "orderId": "ORD123"
    }
  }
}
```

## 6.3. Function Result Envelope

```json
{
  "requestId": "req_123",
  "function": {
    "name": "check_order_status",
    "arguments": {
      "orderId": "ORD123"
    }
  },
  "result": {
    "status": "shipped",
    "estimatedDelivery": "2026-08-25"
  }
}
```

## 6.4. Local Callback Contract

Konsep SDK:

```dart
InfriaChat(
  client: infria,
  functions: {
    'check_order_status': (args) async {
      return await orderService.getStatus(
        args['orderId'],
      );
    },
  },
);
```

> **LOCKED:** Backend tidak melakukan direct call ke Flutter. Backend mengirimkan event/command terstruktur yang diproses oleh SDK, kemudian SDK mengeksekusi callback lokal.

---

# 7. Area 1 — Runtime Response Protocol

Semua runtime response menggunakan envelope terstandardisasi.

## 7.1. Base Envelope

```json
{
  "requestId": "req_123",
  "type": "message",
  "data": {}
}
```

## 7.2. Supported Runtime Event Types (MVP)

```text
message
function_call
error
```

Future-capable event types:

```text
stream_start
stream_delta
stream_end
function_result
```

## 7.3. Normal Message

```json
{
  "requestId": "req_124",
  "type": "message",
  "data": {
    "content": "Produk dapat dikembalikan maksimal 7 hari."
  }
}
```

---

# 8. Area 2 — Firestore Multi-Tenant Data Model

## 8.1. Hierarchy

```text
organizations/{organizationId}
    │
    ├── members/{userId}
    │
    └── projects/{projectId}
            │
            ├── knowledge/{knowledgeId}
            │       └── chunks/{chunkId}
            │
            ├── functions/{functionId}
            ├── apiKeys/{keyId}
            ├── conversations/{conversationId}
            │       └── messages/{messageId}
            │
            ├── analytics/{eventId}
            │
            ├── config/{configId}
            │
            └── versions/{versionId}
```

## 8.2. Organization

Path:

```text
/organizations/{organizationId}
```

Schema:

```json
{
  "name": "Demo Store",
  "slug": "demo-store",
  "ownerId": "uid_123",
  "plan": "development",
  "status": "active",
  "createdAt": "timestamp",
  "updatedAt": "timestamp"
}
```

## 8.3. Organization Member

Path:

```text
/organizations/{organizationId}/members/{userId}
```

Schema:

```json
{
  "role": "owner",
  "status": "active",
  "joinedAt": "timestamp"
}
```

MVP roles:

```text
owner
admin
developer
viewer
```

---

# 9. Project Schema

Path:

```text
/organizations/{organizationId}/projects/{projectId}
```

Schema:

```json
{
  "name": "Demo Store Mobile",
  "slug": "demo-store-mobile",
  "description": "Customer Service demo",
  "status": "active",
  "runtime": {
    "platform": "flutter",
    "sdkVersion": "0.1.0"
  },
  "ai": {
    "defaultLanguage": "id",
    "temperature": 0.2
  },
  "createdAt": "timestamp",
  "updatedAt": "timestamp"
}
```

MVP project status:

```text
active
suspended
archived
```

---

# 10. Project API Key

Path:

```text
/projects/{projectId}/apiKeys/{keyId}
```

Schema:

```json
{
  "name": "Demo Android",
  "keyPrefix": "inf_pub_7x3",
  "keyHash": "hash",
  "type": "public",
  "status": "active",
  "createdAt": "timestamp",
  "lastUsedAt": "timestamp"
}
```

Rules:

- actual key hanya diberikan saat creation/rotation;
- Firestore menyimpan hash atau metadata yang diperlukan untuk validation;
- key tidak boleh masuk application logs;
- key tidak boleh diperlakukan sebagai LLM secret.

---

# 11. Knowledge Model

## 11.1. Knowledge Document

Path:

```text
/projects/{projectId}/knowledge/{knowledgeId}
```

Schema:

```json
{
  "title": "Kebijakan Pengembalian Produk",
  "category": "refund",
  "content": "Produk dapat dikembalikan...",
  "status": "published",
  "chunkCount": 4,
  "embeddingStatus": "ready",
  "createdBy": "uid_123",
  "createdAt": "timestamp",
  "updatedAt": "timestamp"
}
```

Status:

```text
draft
processing
ready
failed
archived
```

## 11.2. Knowledge Chunk

Path:

```text
/projects/{projectId}/knowledge/{knowledgeId}/chunks/{chunkId}
```

Schema:

```json
{
  "index": 0,
  "text": "Produk dapat dikembalikan maksimal 7 hari...",
  "embedding": [0.0123, -0.193, 0.084],
  "metadata": {
    "category": "refund",
    "title": "Kebijakan Pengembalian Produk"
  },
  "tokenCount": 82,
  "createdAt": "timestamp"
}
```

> **MVP decision:** Firestore digunakan untuk menyimpan embedding dan melakukan vector retrieval. Vector database eksternal tidak diperlukan pada baseline MVP.

---

# 12. Function Registry Model

Path:

```text
/projects/{projectId}/functions/{functionId}
```

Schema:

```json
{
  "name": "check_order_status",
  "description": "Mengambil status pesanan berdasarkan order ID.",
  "status": "active",
  "execution": {
    "type": "client_callback"
  },
  "parameters": {
    "type": "object",
    "properties": {
      "orderId": {
        "type": "string"
      }
    },
    "required": ["orderId"]
  },
  "security": {
    "requiresConfirmation": false,
    "requiresAuthentication": true
  },
  "createdAt": "timestamp",
  "updatedAt": "timestamp"
}
```

Execution type yang dipersiapkan:

```text
client_callback
server_webhook
n8n_workflow
```

**MVP:** `client_callback` menjadi implementation priority.

---

# 13. AI Configuration

Path:

```text
/projects/{projectId}/config/ai
```

Schema:

```json
{
  "name": "Mira",
  "role": "Customer Service",
  "tone": "friendly",
  "language": "id",
  "systemInstruction": "Jawab berdasarkan knowledge base...",
  "updatedAt": "timestamp"
}
```

---

# 14. Conversations & Analytics

## 14.1. Conversation

Path:

```text
/projects/{projectId}/conversations/{conversationId}
```

Schema minimal:

```json
{
  "sessionId": "sess_123",
  "userId": "user_123",
  "startedAt": "timestamp",
  "lastMessageAt": "timestamp",
  "messageCount": 18
}
```

## 14.2. Message

Path:

```text
/projects/{projectId}/conversations/{conversationId}/messages/{messageId}
```

Schema minimal:

```json
{
  "role": "user",
  "type": "message",
  "content": "Bagaimana refund?",
  "createdAt": "timestamp"
}
```

## 14.3. Analytics Event

Path:

```text
/projects/{projectId}/analytics/{eventId}
```

Schema:

```json
{
  "type": "ai_request",
  "requestId": "req_123",
  "latencyMs": 1832,
  "route": "rag",
  "retrieval": {
    "topScore": 0.91,
    "resultCount": 4
  },
  "llm": {
    "provider": "gemini"
  },
  "status": "success",
  "createdAt": "timestamp"
}
```

Raw conversation storage tetap dianggap **opsional** untuk MVP. Analytics event yang aman dan terukur lebih diprioritaskan untuk evaluation.

---

# 15. BYOK Secret Model

LLM API key adalah secret dan tidak boleh disimpan plaintext pada dokumen project biasa.

Conceptual structure:

```text
/projects/{projectId}/secrets/{secretId}
```

Firestore menyimpan metadata, misalnya:

```json
{
  "provider": "gemini",
  "status": "active",
  "lastValidatedAt": "timestamp",
  "createdAt": "timestamp"
}
```

Actual key harus disimpan pada secret/encrypted storage yang tepat.

> **LOCKED:** Flutter App tidak pernah menerima LLM API key.

---

# 16. API Architecture

API dibagi menjadi dua domain utama:

```text
/v1/console/*
/v1/runtime/*
```

## 16.1. Console API

### Projects

```http
POST   /v1/console/projects
GET    /v1/console/projects
GET    /v1/console/projects/:projectId
PATCH  /v1/console/projects/:projectId
DELETE /v1/console/projects/:projectId
```

### Knowledge

```http
POST   /v1/console/projects/:projectId/knowledge
GET    /v1/console/projects/:projectId/knowledge
GET    /v1/console/projects/:projectId/knowledge/:knowledgeId
PATCH  /v1/console/projects/:projectId/knowledge/:knowledgeId
DELETE /v1/console/projects/:projectId/knowledge/:knowledgeId
POST   /v1/console/projects/:projectId/knowledge/:knowledgeId/reindex
```

### Functions

```http
POST   /v1/console/projects/:projectId/functions
GET    /v1/console/projects/:projectId/functions
PATCH  /v1/console/projects/:projectId/functions/:functionId
DELETE /v1/console/projects/:projectId/functions/:functionId
```

### Configuration

```http
GET   /v1/console/projects/:projectId/config
PATCH /v1/console/projects/:projectId/config
```

---

# 17. Runtime API

## 17.1. Chat

```http
POST /v1/runtime/chat
```

Request:

```json
{
  "projectId": "prj_demo",
  "sessionId": "sess_123",
  "message": "Bagaimana refund?"
}
```

Normal response:

```json
{
  "requestId": "req_123",
  "type": "message",
  "data": {
    "content": "Produk dapat dikembalikan maksimal 7 hari."
  }
}
```

## 17.2. Function Result

```http
POST /v1/runtime/function-result
```

Request:

```json
{
  "requestId": "req_123",
  "function": {
    "name": "check_order_status",
    "arguments": {
      "orderId": "ORD123"
    }
  },
  "result": {
    "status": "shipped"
  }
}
```

Response:

```json
{
  "requestId": "req_123",
  "type": "message",
  "data": {
    "content": "Pesanan ORD123 sedang dalam pengiriman."
  }
}
```

---

# 18. Authentication & Authorization Boundaries

## 18.1. Web Console

```text
Next.js
   ↓
Firebase Authentication
   ↓
ID Token
   ↓
Firebase Functions
   ↓
Resolve UID
   ↓
Organization Membership
   ↓
Project Authorization
```

## 18.2. Mobile Runtime

```text
Flutter SDK
   ↓
Project Public API Key
   ↓
Firebase Functions
   ↓
Validate key
   ↓
Resolve project
   ↓
Check status / limits
   ↓
Create TenantContext
```

## 18.3. Tenant Context

Backend harus membentuk context seperti:

```typescript
interface TenantContext {
  organizationId: string;
  projectId: string;
  apiKeyId: string;
}
```

Seluruh repository/service layer yang mengakses tenant data wajib menerima context ini.

---

# 19. Critical Security Rules

## Rule 1 — Do not trust client projectId

Field `projectId` dari Flutter hanya merupakan request hint. Backend tetap harus menentukan apakah credential memiliki akses terhadap project tersebut.

## Rule 2 — Do not trust LLM function call

Nama function dan arguments dari LLM harus divalidasi terhadap function registry dan tenant context.

## Rule 3 — Do not expose LLM secrets

LLM key tetap server-side.

## Rule 4 — No cross-tenant vector retrieval

Retrieval harus selalu scoped ke project/tenant.

Konseptual query:

```text
WHERE projectId == currentTenant.projectId
```

## Rule 5 — Backend is the authorization boundary

Server-side Firestore/Admin SDK dapat melewati Firestore Security Rules, sehingga authorization pada backend tidak boleh diasumsikan berasal dari Firestore Rules saja.

## Rule 6 — n8n cannot become an authorization authority

n8n menerima payload yang telah dinormalisasi dan di-scope oleh backend.

---

# 20. Backend Code Architecture

Baseline module structure:

```text
functions/
│
├── api/
│   └── app.ts
│
├── middleware/
│   ├── auth.ts
│   ├── tenant.ts
│   ├── validation.ts
│   └── rateLimit.ts
│
├── modules/
│   ├── projects/
│   ├── knowledge/
│   ├── functions/
│   ├── runtime/
│   └── analytics/
│
├── services/
│   ├── rag.service.ts
│   ├── orchestration.service.ts
│   ├── llm.service.ts
│   ├── function.service.ts
│   └── embedding.service.ts
│
└── repositories/
    ├── project.repository.ts
    ├── knowledge.repository.ts
    ├── function.repository.ts
    ├── conversation.repository.ts
    └── analytics.repository.ts
```

## Dependency direction

```text
Route
  ↓
Middleware
  ↓
Controller
  ↓
Service
  ↓
Repository
  ↓
Firestore
```

Orchestration external call:

```text
Service
  ↓
Orchestration Adapter
  ↓
n8n
```

---

# 21. Locked Architectural Decisions

| ID | Decision | Status | Reason |
|---|---|---|---|
| ADR-001 | Firebase Functions + Express menjadi API Gateway | LOCKED | Sesuai stack tim dan menjadi trust boundary tunggal |
| ADR-002 | n8n menjadi orchestration/execution layer, bukan authorization layer | LOCKED | Memisahkan business/security boundary dari workflow engine |
| ADR-003 | Flutter SDK berkomunikasi melalui HTTP/JSON versioned API | LOCKED | SDK tetap independen dari internal implementation |
| ADR-004 | Firestore menjadi metadata + vector store untuk MVP | LOCKED | Mengurangi komponen dan cukup untuk baseline vector retrieval |
| ADR-005 | Function Calling menggunakan event/command protocol | LOCKED | Backend tidak memanggil Flutter secara direct |
| ADR-006 | LLM API key tidak pernah masuk Flutter | LOCKED | Security dan tenant isolation |
| ADR-007 | Semua runtime operation scoped by project/tenant | LOCKED | Mencegah cross-tenant access |
| ADR-008 | Public API version menggunakan `/v1` | LOCKED | Menyiapkan backward compatibility |
| ADR-009 | Customer Service adalah reference implementation, bukan batas produk | LOCKED | Menjaga platform positioning |
| ADR-010 | MVP knowledge input berbasis structured text; PDF bukan dependency utama | LOCKED | Mengutamakan kualitas core RAG dalam timeline 3 bulan |

---

# 22. Non-Goals Area 1–2

Hal berikut **belum menjadi bagian dari baseline Area 1–2**:

- billing/subscription;
- enterprise SSO;
- multi-SDK selain Flutter;
- voice AI;
- multimodal AI;
- fine-tuning model;
- marketplace workflow;
- external vector database;
- complex PDF/OCR pipeline;
- advanced distributed caching;
- Kubernetes/microservice decomposition.

Hal tersebut hanya dapat ditambahkan jika core golden path sudah stabil.

---

# 23. Reference Technical Flow

```mermaid
flowchart LR
    A[Developer] --> B[Next.js Console]
    B --> C[Firebase Functions]
    C --> D[(Firestore)]
    C --> E[n8n]
    E --> D
    E --> F[LLM Provider]

    G[Flutter Developer] --> H[flutter pub add infria_sdk]
    H --> I[INFRIA SDK]
    I --> C

    I --> J[User Question]
    J --> C
    C --> E
    E --> K{Route}
    K -->|RAG| D
    K -->|Function| L[Function Policy]
    L --> I
    I --> M[Local Callback]
    M --> I
    I --> C
    C --> E
    E --> F
    F --> E
    E --> C
    C --> I
    I --> N[User Answer]
```

---

# 24. Implementation Checklist for Next Phase

Sebelum Area 3 dimulai, baseline berikut harus dianggap selesai secara konseptual:

- [x] Product positioning sebagai AI Infrastructure
- [x] Four-layer system architecture
- [x] Golden path Developer Experience
- [x] Golden path RAG
- [x] Golden path Function Calling
- [x] Runtime envelope protocol
- [x] Multi-tenant Firestore hierarchy
- [x] Knowledge + chunk + embedding schema
- [x] Function registry schema
- [x] Console endpoint baseline
- [x] Runtime endpoint baseline
- [x] Trust boundary definition
- [x] BYOK secret boundary
- [x] Initial backend module structure

---

# 25. Area 3 Entry Point

Setelah dokumen ini disepakati, tahap berikutnya adalah:

**Area 3 — Desain Modul & MVP**

Fokus:

1. Web Console Next.js: halaman, component hierarchy, state, dan API usage;
2. Flutter SDK: package architecture, state machine, response parser, callback registry;
3. mekanisme `function_call → local callback → function_result` secara implementatif;
4. batas fitur MVP yang wajib selesai dalam 3 bulan;
5. acceptance criteria yang dapat digunakan sebagai definition of done.

---

# 26. Technical References

- Firebase Firestore data model: https://firebase.google.com/docs/firestore/data-model
- Firestore vector search: https://firebase.google.com/docs/firestore/vector-search
- Firebase HTTP functions: https://firebase.google.com/docs/functions/http-events
- Firebase callable functions: https://firebase.google.com/docs/functions/callable
- Firestore security rules and server access model: https://firebase.google.com/docs/firestore/security/rules-structure
- Firebase Functions getting started / supported runtimes: https://firebase.google.com/docs/functions/get-started

---

**End of INFRIA-SADD-001 v0.1**
