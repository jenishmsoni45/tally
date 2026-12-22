# Design influences

## Wealthsimple, [Inside the Book of Record](https://engineering.wealthsimple.com/inside-the-book-of-record)

The post says "The book of record is the source of truth for what happened to a client's money." It records "in double-entry form, append-only, with reversal symmetry", and "corrections are compensating entries, never edits". "Every event has a stable identifier." "The same event submitted twice is a no-op; the same identifier with a different payload is a validation error."

What tally does with it: the journal tables are tally's book of record, and every entry balances per currency. `tally_app` cannot UPDATE or DELETE a journal row, so a correction is a reversal entry with the mirror-image lines, allowed once per entry. A posting's stable identifier is its `Idempotency-Key`: the same request again replays the saved response, and the same key with a different request is refused.

Where tally differs: it answers a key reused with a different request with 409 Conflict rather than as a validation error. The post names no database, message broker or language; PostgreSQL, the outbox and Kafka are tally's own choices.

## Shopify, [10 Tips for Building Resilient Payment Systems](https://shopify.engineering/building-resilient-payment-systems) (Bart de Water, 2022)

The post recommends lower timeouts for calls to other services ("an open timeout of one second with a write and read or query timeout of five seconds is a decent starting point"), circuit breakers, understanding capacity (Little's law) and limiting incoming work, and monitoring the four golden signals: latency, traffic, errors and saturation. It recommends structured logs in JSON or key=value with an ID that links related lines, and idempotency keys so a payment or refund happens exactly once. It describes reconciling Shopify's records against its financial partners' records and recording mismatches as anomalies in its database. It recommends load testing, noting that queues start growing around 70 to 80 percent of capacity.

What tally does with it:

- Explicit timeouts, with the reason for each written next to it in `application.yaml` or the code: 2,000 ms to get a pooled connection, 5 s per posting transaction, 10 s per relay batch, 30 s for the recount, a 35 s socket read timeout, Kafka sends bounded by `delivery.timeout.ms` 3000, `request.timeout.ms` 2000 and `max.block.ms` 1000, and 100 ms for the risk check's call when it is on, with at most 100 such calls in flight.
- JSON console logs that carry `traceId`, `entry_id` and `idempotency_key`, so one posting attempt can be followed across lines and into its trace.
- An `Idempotency-Key` on every posting endpoint.
- A dashboard with posting latency, postings per second, outcomes (posted, replayed, rejected, failed), balance lock wait, the outbox backlog, drifted accounts, and risk check calls by outcome with their p99. Pool use is not on it; `scripts/load.sh` samples it during load runs.
- A recount that records drift, and a saturation run that found where requests start to queue (see [measurements.md](measurements.md)).

Where tally differs: with the risk check off, tally calls no other services, so its timeouts bound its own pool, transactions, socket and Kafka sends. With it on, its one HTTP client call, to the risk engine, ends within `tally.risk.timeout` plus a small margin for tally's own work and thread scheduling (`RiskDecisionIT` holds it to 300 ms over a 1,000 ms timeout), and a missing answer becomes the backup answer. Its recount checks stored balances against their own lines, not against a partner's records; it appends what it finds to `reconciliation_drift` and never fixes a balance. There are no circuit breakers and no load shedding on the posting endpoints; neither is built (see [limitations.md](limitations.md)). Only the risk check sheds: a transfer that finds 100 calls in flight gets the backup answer at once. A request waits up to 2,000 ms for one of the pool's 10 connections and then gets a 503.

## Shopify, [Building Resilient GraphQL APIs Using Idempotency](https://shopify.engineering/building-resilient-graphql-apis-using-idempotency) (Todd Jefferson, 2019)

The post has every mutation take an idempotency key that uniquely identifies the request. "If the request was previously completed, the previous response can be returned immediately." A concurrent request with the same key is rejected with HTTP 409, so the client can retry shortly, and the work is split into recovery points so the state is known after an error.

What tally does with it: every posting endpoint requires an `Idempotency-Key`, and a completed posting's response is saved in the same transaction as its entry and replayed on every retry.

Where tally differs: a concurrent request with the same key does not get a 409. Its `insert ... on conflict do nothing` waits for the first request's uncommitted row, then finds the saved response and replays it. In `RetryStormIT` (2026-10-27), 50 identical requests at once gave 50 answers of 201 with identical bodies and one entry. A key reused for a different request is a 409; the post does not cover that case. The Wealthsimple post refuses it too, as a validation error. There are no recovery points, because the posting transaction makes no external calls (the risk check runs before it and saves nothing) and commits whole or not at all. Only a completed posting saves its key: a refused one (404, 422, or the risk check's 403 and 503) saves none and runs again on retry.
