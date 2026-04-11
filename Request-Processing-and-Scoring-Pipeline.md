# Request Processing & Scoring Pipeline

This page describes what happens internally when a request hits a SignalTrace endpoint.

SignalTrace processes every request synchronously — there are no background workers, queues, or delayed processing. All scoring and classification happens at request time.

---

## Request Processing Flow

```
Incoming Request
       │
       ▼
┌──────────────────────┐
│  Token Resolution    │
│  (known / unknown)   │
└──────────────────────┘
       │
       ▼
┌──────────────────────┐
│  Request Logging     │
│  IP, headers, path   │
└──────────────────────┘
       │
       ▼
┌──────────────────────┐
│  Signal Extraction   │
│  headers, behavior,  │
│  path, ASN           │
└──────────────────────┘
       │
       ▼
┌──────────────────────┐
│  Score Calculation   │
│  start: 50           │
│  apply adjustments   │
└──────────────────────┘
       │
       ▼
┌──────────────────────┐
│  Classification      │
│  bot / suspicious /  │
│  likely-human / human│
└──────────────────────┘
       │
       ▼
┌────────────────────────────┐
│  Outputs                   │
│  • Threat feed             │
│  • Webhook (deduplicated)  │
│  • Export API              │
└────────────────────────────┘
```

All steps occur synchronously at request time. No background jobs or external services are required.

---

## Detailed Flow

### 1. Request received
- HTTP request hits a tracked path or token
- Client IP is resolved
  - Direct connection: remote address
  - Behind proxy: derived from headers if `TRUSTED_PROXY_IP` is configured

---

### 2. Token resolution
- Path is matched against defined tokens
- If no match:
  - Request is still processed
  - Marked as an **unknown token**

---

### 3. Request logging
SignalTrace records:

- IP address  
- Timestamp  
- Path / token  
- Headers  
- Query string  
- User agent  

This forms the base record used for scoring and later analysis.

---

### 4. Signal extraction
Detection signals are evaluated across multiple categories:

- **Headers**
  - Missing or inconsistent browser headers
- **User agent**
  - Known automation signatures
  - Spoofed browser detection
- **Behavior**
  - Rapid repeat requests
  - Multi-token scanning
- **Path**
  - Known sensitive or exploit paths
- **Network**
  - ASN / hosting provider classification

Each signal contributes to the final score.

---

### 5. Score calculation
- Starting score: **50**
- Signals apply weighted adjustments:
  - Negative for bot-like indicators
  - Positive (where applicable) for human-like signals
- Final score is clamped to **0–100**

---

### 6. Classification
Score is mapped to a classification:

| Score Range | Classification   |
|------------|------------------|
| ≥ 75       | human            |
| ≥ 60       | likely-human     |
| ≥ 25       | suspicious       |
| < 25       | bot              |

---

### 7. Post-processing outputs

After classification, the event may trigger:

- **Threat feed inclusion**
  - If score meets configured threshold
- **Webhook alerts**
  - Triggered on classification (typically `bot`)
  - Deduplicated per IP within a short time window (default: 5 minutes)
- **Export availability**
  - Accessible via `/export/json` and `/export/csv`

---

## Important Characteristics

### Synchronous processing
- All evaluation happens during the request
- No background processing or delayed scoring

### Deterministic scoring
- Same request → same score
- No randomness or machine learning variation

### Stateless evaluation
- Each request is evaluated independently
- Behavioral signals use short activity windows, not long-term profiling

---

## What is NOT happening

- No JavaScript challenges
- No active client interaction
- No browser fingerprinting beyond headers
- No external API calls during scoring

---

## Why this design

This approach ensures:

- Predictable and explainable scoring
- Low operational complexity
- No external dependencies
- Easy integration with SIEMs and automation workflows