# Known limitations

What tally doesn't do yet, and what I'd change next. The numbers are from [measurements.md](measurements.md).

## Throughput

- **The relay is slower than posting.** It sends at most 100 rows, then waits 200 ms. Under load it published 294 to 480 rows a second against 685 to 1,857 postings a second, so Kafka falls behind. First fix to try: run again at once while batches come back full.
- **A hot account is one queue.** Each posting holds that account's row lock until it commits, which capped the hot-account run at 685 requests a second. Splitting the balance over several rows would raise that, but it changes the balance model.
- **The connection pool size (10) is where throughput levels off.** I haven't measured a larger pool.
- **Entry lines are inserted one at a time.** A single multi-row insert would save round trips on large entries.

## Kafka and the outbox

- A row that Kafka refuses permanently blocks every later row. It should be set aside after repeated failures.
- During an outage the relay retries every 200 ms with no backoff, holds a pooled connection for most of each attempt, and logs a stack trace each time.
- Published outbox rows are never deleted.
- If Kafka is down when the app starts, the broker may create the topic with its own defaults. Production should create the topic separately, with replicas.

## Idempotency

- Keys never expire and aren't scoped to a caller, so the table only grows and two callers could pick the same key.
- Refused requests don't save their key, so a retry runs again.
- No automated test forces a commit whose answer is lost. The manual crash test hit that case in two of its three runs.

## Reads and reconciliation

- `asOf` uses the time a transaction started, so it can miss a posting that is still committing.
- The recount runs only when an admin calls it. Nothing schedules it.
- The recount starts from `balances`, so it wouldn't notice an account whose balance row is missing. The app's role can't delete one.
- The drift gauge lives in memory, so it is empty after a restart until the next recount.

## Errors and logs

- An unexpected exception still gets Spring Boot's plain 500 body, not a problem response.
- 503 responses carry no `Retry-After` header.
- Refused postings, and transfers the risk check holds or blocks, aren't logged.
- Log lines go to the console as JSON, not to Loki. The OpenTelemetry Logback appender I tried has only alpha releases, so I removed it. The replacement I'd write is a small appender on the stable logs API.

## Schema

- Nothing ties `kind` and `reverses_id` together in `journal_entries`.
- Account codes aren't trimmed, so `cash` and `cash ` are different accounts.
- No test pins the balance lock order. Any new code that locks balances must follow it.

## Risk check

- There is no circuit breaker, so during an outage each transfer still asks the risk engine and can wait out the timeout.
- The limit of 100 calls in flight and the 4 s keep-alive haven't been measured under load.

## Testing

- The simulation uses one client and small amounts, so it covers neither concurrency nor overflow. Other tests do.
- `simulationTest` doesn't run in CI.
- Load numbers come from one laptop that also runs the database, Kafka and k6. Runs of the same code differ by up to 30%.
