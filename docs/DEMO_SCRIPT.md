# BLACKBOX demo guide

The repository includes a narrated [2:32 demo video](../demo/BLACKBOX_demo.mp4). It shows a healthy synthetic UAE bank, an integrity failure despite balanced debits and credits, an unsafe correction rejected by the lineage guard, and the corrected and verified recovery flow.

## Live walkthrough

Start the backend and console using the [README instructions](../README.md), then:

1. **Reset the baseline.** In **Attack Simulator**, choose **Reset baseline**. Confirm the bank is healthy, all seven checks pass, 100 seeded instructions are settled, there are no open incidents, and traffic is off.
2. **Create a real demo fault.** Start traffic and inject **Duplicate Settlement**. The next synthetic payment is posted twice. In **Bank Operations**, point out that debit and credit totals still balance while the independent checks report a violation.
3. **Inspect the evidence.** Open **Incident Investigation** and follow the payment instruction through its settlement events and journal entries. Wait for the recovery proposal to reach **awaiting approval**.
4. **Show the guardrails.** In **Recovery Sandbox**, try an unsafe correction such as reversing the original posting. The isolated copy rejects it because it would remove a legitimate payment effect from the history. The real journal remains unchanged. An approval attempt as `blackbox-agent` also returns HTTP 403.
5. **Approve and verify.** Select `ops.lead@bank` and approve the valid proposal. In **Recovery Verification**, show the new compensating entry, the preserved original, and seven passing checks.
6. **Release and reset.** Release `settlement-svc` so held instructions can settle, then reset the baseline before another run.

Run one fault at a time. Reset between fault types and after a rejected proposal; the demo intentionally prevents a second fault from being injected into an unrecovered state.

## Terminal alternative

With the backend running, the same flow can be demonstrated through the API. Start a second terminal with `curl -N http://localhost:8000/api/stream` to show live events, then use:

```sh
curl -X POST http://localhost:8000/api/reset
curl -X POST http://localhost:8000/api/traffic/start
curl -X POST http://localhost:8000/api/faults/duplicate
curl http://localhost:8000/api/integrity
curl http://localhost:8000/api/incidents
```

After the incident reaches `awaiting_approval`, inspect its details at `/api/incidents/incident-0001`. The [API contract](API_CONTRACT.md) documents the approval, verification, and release requests.

## Claims to keep precise

- All accounts and transactions are synthetic; no real bank or payment network is connected.
- Integrity detection is deterministic. Do not describe it as an AI model detecting fraud.
- Daytona is an optional remote parity check. The local isolated-copy validation remains authoritative, and approval never happens automatically.
- Named approvers are demo values, not authenticated users.
