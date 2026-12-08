# BLACKBOX architecture

BLACKBOX is a single-process FastAPI demo with an in-memory synthetic bank and a React operations console. The backend owns payment state, fault injection, recovery decisions, and the audit trail. The browser receives snapshots over REST and live changes over server-sent events.

```mermaid
flowchart LR
  Browser --> Console[React and Vite console]
  Console -- REST and SSE --> API[FastAPI]
  API --> Runtime[Runtime: lock, traffic, reset]
  Runtime --> Bank[Bank: accounts and payment intent]
  Runtime --> Settlement[Settlement service]
  Settlement --> Events[Settlement events]
  Settlement --> Journal[Append-only journal]
  Runtime --> Coordinator[Incident coordinator]
  Coordinator --> Integrity[Deterministic integrity checks]
  Coordinator --> Copy[Isolated copy and correction validation]
  Copy -. optional comparison .-> Daytona[Private Daytona sandbox]
  Coordinator --> Approval[Human approval gate]
  Runtime --> Bus[Event bus]
  Bus --> API
```

## Payment and recovery flow

1. The bank creates a payment instruction with the expected debtor, creditor, and integer amount in fils.
2. `settlement-svc` emits settlement events and appends balanced journal entries. Fault controls can create duplicate, missing, or altered effects.
3. The integrity checker compares the independent instruction with the events and journal. Debits equaling credits is one check, not proof that the payment effect is correct.
4. The incident coordinator identifies the affected payment and service, records the evidence, and quarantines settlement processing.
5. It proposes compensating entries and validates them against an isolated copy. If a Daytona key is configured, a private Daytona sandbox can independently check the same synthetic evidence. Local validation remains authoritative.
6. An operator action applies the verified correction as new journal entries. Corrections link back to originals; the original entries are never edited or deleted. The coordinator then checks the repaired state and can release held instructions.

Detection and financial decisions are deterministic. The approval actor is a string in the demo API, not a real identity provider or access-control system.

## Runtime and interfaces

- **API:** `backend/app/main.py` exposes `/api/overview`, payments, settlements, ledger, integrity, incidents, audit, reset, traffic, fault injection, approval, rejection, sandbox challenges, and service release.
- **Live updates:** `GET /api/stream` sends named events with JSON data and a 15-second heartbeat. Clients refetch the overview on reset or reconnect; the stream has no durable replay.
- **Console:** `frontend/src/` renders the live bank, simulator, investigation, sandbox, and verification views. Vite proxies `/api` to `127.0.0.1:8000`.
- **State:** account data, instructions, events, journal entries, incidents, and audit records live only in process memory. Reset cancels background work and restores a seeded baseline.
- **Remote validation:** optional `DAYTONA_API_KEY` enables a private temporary sandbox. `BLACKBOX_DAYTONA=0` disables it. Without a key, the demo uses its local isolated copy.

For exact request and response shapes, see the [API contract](API_CONTRACT.md). For setup and operational limits, see the [README](../README.md).
