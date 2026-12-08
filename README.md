# BLACKBOX — bank integrity recovery

BLACKBOX is a synthetic bank settlement demo that reconstructs and recovers from duplicate, missing, and tampered payment effects. It shows why a balanced ledger can still be wrong, preserves the original journal history, and requires a human approval step before applying a correction.

**[Watch the 2.5-minute demo](demo/BLACKBOX_demo.mp4)** · [Architecture](docs/ARCHITECTURE.md) · [Live demo guide](docs/DEMO_SCRIPT.md) · [API contract](docs/API_CONTRACT.md)

## What it demonstrates

- Payment instructions, settlement events, and journal entries are stored as separate evidence.
- Seven independent integrity checks compare expected payment intent with observed settlement and ledger effects.
- Duplicate, missing, and altered settlement faults can be injected into a repeatable synthetic scenario.
- BLACKBOX identifies affected payments, contains the settlement service, and proposes append-only compensating entries.
- A correction is checked against an isolated copy before a human approval action can apply it. The original journal entries remain in place.
- A React operations console uses the live FastAPI API and server-sent event stream.

All account and payment data is synthetic. The demo does not connect to a bank or move real money.

## Run locally

Requirements: Python 3.10+ and Node.js 22.12+.

Start the backend in one terminal:

```sh
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Start the console in another terminal:

```sh
cd frontend
npm ci
npm run dev
```

Open <http://localhost:5173>. The interactive API docs are at <http://localhost:8000/docs>. Vite proxies `/api` requests to the local backend.

The local isolated-copy validator works without credentials. To add an optional remote parity check, set `DAYTONA_API_KEY` before starting the backend. Set `BLACKBOX_DAYTONA=0` to disable Daytona even when a key is configured. The local validation remains authoritative.

## Repeat the demo

1. In **Attack Simulator**, reset the baseline and start traffic.
2. Inject **Duplicate Settlement**. In **Bank Operations**, compare the still-balanced debit and credit totals with the failed integrity checks.
3. Follow the incident into **Recovery Sandbox**. Try an unsafe correction to see it rejected, then approve the valid proposal as `ops.lead@bank`.
4. Confirm the correction and seven checks in **Recovery Verification**, then release `settlement-svc`.

For the full live walkthrough and reset notes, see the [demo guide](docs/DEMO_SCRIPT.md).

## Verify

```sh
cd backend && pytest -q
cd ../frontend && npm test && npm run build
```

## Boundaries and limitations

- State exists only in the running process; restarting or resetting the backend discards the demo session.
- The named approver values are a demonstration gate, not authenticated identities or production authorization.
- There is no real payment rail, bank integration, durable database, or production deployment configuration.
- Incident detection and correction rules are deterministic. Optional Daytona validation checks a synthetic copy; it does not approve or apply a correction.
- This repository does not currently include a license file.

## Repository map

- `backend/app/` — FastAPI API, synthetic bank, settlement service, integrity checks, recovery coordinator, and event stream.
- `backend/tests/` — backend API, ledger, incident, recovery, and event-stream tests.
- `frontend/src/` — live React operations console.
- `frontend/scripts/` — frontend logic tests and browser acceptance scripts.
- `docs/` — API contract, architecture, and demo guide.
