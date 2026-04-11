This page describes what happens internally when a request hits a SignalTrace endpoint.

SignalTrace processes every request synchronously — there are no background workers, queues, or delayed processing. All scoring and classification happens at request time.

---

## Request Flow

1. **Request received**
   - HTTP request hits a tracked path or token
   - Client IP is resolved (respecting `TRUSTED_PROXY_IP` if configured)

2. **Token resolution**
   - Path is matched against known tokens
   - Unknown-token hits are still processed and logged

3. **Request logging**
   - Core fields recorded:
     - IP address
     - timestamp
     - path/token
     - headers
     - query string
     - user agent

4. **Signal extraction**
   - Detection signals are evaluated:
     - header presence/absence
     - user agent characteristics
     - request behavior (bursting, repetition)
     - path risk level
     - ASN / network classification

5. **Score calculation**
   - Starting score: 50
   - Signals apply positive or negative adjustments
   - Final score is clamped to 0–100

6. **Classification**
   - Score is mapped to a label:
     - `human` ≥ 75
     - `likely-human` ≥ 60
     - `suspicious` ≥ 25
     - `bot` < 25

7. **Post-processing outputs**
   - Threat feed inclusion (if above threshold)
   - Webhook trigger (if configured)
   - Export availability via API endpoints

---

## Important Characteristics

### Synchronous processing
- All scoring happens immediately
- No delayed classification
- No background jobs required

### Deterministic scoring
- Given the same request, the score will always be the same
- No randomness or ML-based variation

---

## What is NOT happening

- No JavaScript challenges
- No browser fingerprinting beyond headers
- No active probing or interaction with the client
- No external API calls during scoring

---

## Why this matters

This design ensures:

- Predictable scoring behavior
- Low operational complexity
- No external dependencies
- Easy integration into SIEM and automation workflows