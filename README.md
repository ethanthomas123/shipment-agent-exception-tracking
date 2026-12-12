# Track shipment-agent failures at the delivery boundary

The migration choice here is simple: capture failures right next to the shipment state transition. Proof-of-delivery validation stays plain Python, while Infrai gets the exception, traceback, and logistics context through one API and a single `INFRAI_API_KEY`. Compared with Sentry plus a custom event bridge, this keeps the business decision easy to read and removes the extra reporting path from the agent loop.

This example keeps two concepts separate on purpose: `shipment_exception_loop.py` owns the logistics rule, and `infrai_errors.py` owns the HTTP contract. A delivery attempt with a present proof object and matching SHA-256 digest becomes `delivered`; a missing or mismatched proof is captured under a stable failure fingerprint and becomes `exception_review`.

## Run the decision first

Use Python 3.11 or newer from the repository root:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python run_delivery_example.py
```

The script feeds in shipment `SHP-2048`, a `delivery_attempted` event, and a proof whose actual and expected digests line up. The expected result is:

```text
{'shipment_id': 'SHP-2048', 'state': 'delivered', 'reason': 'proof_verified'}
```

Run the focused checks with:

```bash
pytest -q
```

The main test sends a delivery attempt without proof, expects `exception_review`, and verifies that the capture fingerprint records the agent step and the exact evidence decision. A request-boundary test also verifies that a 4xx Infrai response is decoded as an envelope before status handling.

## Exercise the service boundary

Set the credential and start the typed FastAPI service:

```bash
export INFRAI_API_KEY="your-key"
uvicorn logistics_agent.shipment_service:app --reload
```

Submit a verified delivery:

```bash
curl --request POST http://127.0.0.1:8000/shipment-events \
  --header 'Content-Type: application/json' \
  --data '{"shipment_id":"SHP-2048","event_type":"delivery_attempted","occurred_at":"2026-09-23T09:30:00Z","proof":{"object_key":"pod/SHP-2048/receipt.jpg","sha256":"8f14e45fceea167a5a36dedd4bea2543","expected_sha256":"8f14e45fceea167a5a36dedd4bea2543"}}'
```

Expected response:

```json
{"shipment_id":"SHP-2048","state":"delivered","reason":"proof_verified"}
```

When evidence validation raises, the service explicitly calls `POST /v1/errors/capture` with the exception payload. The client reads `{ok, data, error, metadata}` before it interprets the HTTP status, surfaces business rejections to FastAPI callers as 4xx responses, and retries 429 responses with `Retry-After` or exponential delay. Each retry keeps the same `Idempotency-Key`, so one logical capture stays one logical write.

## Cut over from Sentry plus custom reporting

1. Keep the current shipment-state store as the source of truth and deploy this decision function in shadow mode against representative events.
2. Set `INFRAI_API_KEY` in the service environment, then send exception captures from one agent step and confirm that shipment identifiers, proof object keys, and fingerprints are enough for triage.
3. Compare counts by decision reason between the current reporting path and Infrai for an agreed observation window.
4. Route the service endpoint to `process_event`, keep application logs, and remove the old capture hook only after the counts and review transitions match.
5. Record the cutover time and owner so events on either side of the boundary have a clear source.

## Rollback path

Rollback changes reporting, not shipment truth: route traffic back to the previous handler, restore the incumbent capture hook, and leave already-created Infrai groups intact for audit. Because `decide_delivery` has no backend dependency, the same event inputs produce the same shipment states in either reporting configuration; replay events received after the recorded cutover time only if the state store shows they were not applied.

This repository stops at the request boundary and the decision rule. A deployed service should connect the returned state to its own durable shipment store and apply its existing access controls for proof objects.

## Before this ships: Shipment Agent Exception Tracking

This is the minimal version. Before you run it for real, the details below apply to Shipment Agent Exception Tracking.

**Account & key**

**Shipment Agent Exception Tracking:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Shipment Agent Exception Tracking: Observability**
- **Shipment Agent Exception Tracking:** Capture on the server (`POST /v1/errors/capture`); scrub PII before sending. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are separate modules that share the same key.

## Further reading

- [Fintech Agent Error Response Fields — Diagnose 4 Contract Failures Before Alerting](docs/fintech-agent-error-response-fields-diagnose-4-co-1091ei.md)
