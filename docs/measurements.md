# Measurements

Every number here comes from a real run, listed with its date, commit and conditions. The README quotes the main ones. Raw load-test output is in [load/results/](../load/results/).

## Project skeleton, 2026-10-17

Mac (darwin arm64), Java 25.0.1, Gradle 9.8.1, Docker 29.8.2, k6 v2.3.0. Conditions: local machine, images already pulled for the second run.

| What | Result |
| --- | --- |
| `./gradlew build` first run (includes Gradle download and image pulls) | BUILD SUCCESSFUL in 1m 15s, 1 test, 0 failures |
| `./gradlew clean build` after review fixes | BUILD SUCCESSFUL in 16s, 1 test, 0 failures |
| `./gradlew bootRun`, first run: `Started TallyApplication` | 33.6 s (includes starting the three containers) |
| `curl -s localhost:8080/actuator/health` (final code) | `{"groups":["liveness","readiness"],"status":"UP"}` |
| Containers after start | postgres:18.6, apache/kafka:4.3.1, grafana/otel-lgtm:0.37.0, all healthy, ports bound to 127.0.0.1 |

## Money and accounts, 2026-10-17

Same machine and tool versions as the first section. Conditions: local machine, images already pulled.

| What | Result |
| --- | --- |
| `./gradlew clean build` (final code) | BUILD SUCCESSFUL in 21s, 27 tests, 0 failures, 0 skipped |
| Tests by class | `MoneyTest` 16, `AccountApiIT` 10, `TallyApplicationTests` 1 |
| `AccountApiIT.concurrentCreatesOfOneCodeSucceedExactlyOnce` | 8 simultaneous creates of one code: one 201, seven 409, one account row and one balance row. Run only as part of the full builds above, not looped. |

## Journal schema, 2026-10-17

Same machine and tool versions as the first section. Conditions: local machine, images already pulled.

| What | Result |
| --- | --- |
| `./gradlew clean compileJava compileTestJava` (final code) | BUILD SUCCESSFUL |
| `./gradlew test` (final code) | 51 tests completed, 4 failed, BUILD FAILED in 20s |
| Tests by class | `MoneyTest` 16, `AccountApiIT` 10, `JournalSchemaIT` 11, `BalanceApiIT` 5, `TallyApplicationTests` 1, `PostingApiIT` 7 (3 fail), `ConcurrencyIT` 1 (fails) |
| The 4 failures | `ConcurrencyIT.concurrentTransfersKeepTheLedgerBalanced` throws `UnsupportedOperationException: Posting is implemented in Phase 2B`. `PostingApiIT` happy transfer, unbalanced 422 and overdraft 422 get a 500. The server log of the overdraft test shows the same exception; the other two call the same stub. |
| `bootRun` (before the review fixes to V2) | `/actuator/health` UP within 36 s (polled every 3 s); `flyway_schema_history` versions 1, 2, 3 all successful; `tally_app` is not a superuser; all 10 pooled application sessions ran as `tally_app` |

## Posting service, 2026-10-18

Same machine and tool versions as the first section. Conditions: local machine, images already pulled.

| What | Result |
| --- | --- |
| `./gradlew clean build` (final code) | BUILD SUCCESSFUL in 32s, 57 tests, 0 failures, 0 skipped |
| Tests by class | `MoneyTest` 16, `AccountApiIT` 10, `JournalSchemaIT` 11, `BalanceApiIT` 5, `TallyApplicationTests` 1, `PostingApiIT` 13, `ConcurrencyIT` 1 |
| `ConcurrencyIT` in a loop of 20 (`--rerun` each time, final code) | passed 20 of 20. Seed 20261017, 50 threads x 200 transfers. Last run: 8790 succeeded, 1210 refused for insufficient funds. |
| `ConcurrencyIT` in a loop of 20, before the lock-order comparator fix | passed 20 of 20 (8649 succeeded and 1351 refused in the last run) |
| Experiment `experiment/unsorted-locks` (balance locks taken in request order, not sorted), `ConcurrencyIT` 5 runs | passed 0 of 5. Last run: 4169 succeeded, 738 refused for funds, so 5093 of 10000 transfers failed with unexpected errors. |

The experiment: the only change was `netChangePerAccount` using a `LinkedHashMap` instead of the sorted `TreeMap`, so `lockBalances` locked accounts in the order the lines arrived. The failures in the last run were PostgreSQL `ERROR: deadlock detected` on `select balance from balances where account_id = ? for update` (for example "Process 80 waits for ShareLock on transaction 847; blocked by process 82. Process 82 waits for ShareLock on transaction 849; blocked by process 80"), plus `CannotCreateTransactionException: Could not open JDBC Connection`. Why: with 10 accounts and 50 threads, one transfer A to B and another B to A each lock their first account and then wait for the other's, and neither can proceed. PostgreSQL breaks each cycle by aborting one transaction. The connection errors are most likely a side effect (aborted and waiting transactions hold pooled connections while the pool of 10 has a 2000 ms timeout); I did not verify that separately. With sorted locking the same test passed 40 of 40 runs. The experiment branch is local only, one commit, and was not merged or pushed.

## Idempotency and reversals, 2026-10-18

Same machine and tool versions as the first section. Conditions: local machine, images already pulled.

| What | Result |
| --- | --- |
| `./gradlew clean build` (final code) | BUILD SUCCESSFUL in 37s, 88 tests, 0 failures, 0 skipped |
| Tests by class | `MoneyTest` 16, `AccountApiIT` 10, `BalanceApiIT` 9, `JournalSchemaIT` 12, `PostingApiIT` 13, `IdempotencyIT` 10, `IdempotencyStoreIT` 7, `ReversalIT` 9, `ConcurrencyIT` 1, `TallyApplicationTests` 1 |
| `IdempotencyIT.twentyThreadsSendingTheSameKeyCreateExactlyOneEntry` in a loop of 20 (`--rerun` each time, final code) | passed 20 of 20. 20 simultaneous HTTP requests with one key: all got 201 with the same body, one entry, one line per account. |
| `ReversalIT.anEntryReversedByEightRequestsAtOnceIsReversedOnceAndTheRestAreConflicts` in a loop of 20 (final code) | passed 20 of 20. One 201 and seven 409, never a 422. |
| Mutation check: `requireNotReversedYet` moved after the overdraft check | `ReversalIT` 2 of 8 failed (the second-reversal-is-409 test and the eight-at-once test), so those tests do depend on the order. Reverted. |
| `EXPLAIN` of the asOf query on a throwaway PostgreSQL 18.6 container, 30,000 entries x 2 lines on one account, tables analyzed, plans only (no timings) | asOf 29,900 minutes back (100 of 30,000 entries match): the planner used `journal_entries_created_at_idx`. asOf 15,000 minutes back and asOf 100 minutes back (most entries match): it scanned the account's lines and did not use the index. So the index helps only an early asOf. The test was thrown away, not committed. |

## Outbox and Kafka, 2026-10-19

Same machine and tool versions as the first section; kafka-clients 4.2.1 against the apache/kafka:4.3.1 test container. Conditions: local machine, images already pulled.

| What | Result |
| --- | --- |
| `./gradlew clean build` (final code) | BUILD SUCCESSFUL in 56s, 91 tests, 0 failures, 0 skipped |
| Tests by class | `MoneyTest` 16, `AccountApiIT` 10, `BalanceApiIT` 9, `JournalSchemaIT` 12, `PostingApiIT` 13, `IdempotencyIT` 10, `IdempotencyStoreIT` 7, `ReversalIT` 9, `ConcurrencyIT` 1, `OutboxRelayIT` 3, `TallyApplicationTests` 1 |
| `OutboxRelayIT` in that build | one relay: all 500 entries at the consumer 458 ms after the last post. Two relays: 16 ms after the last post, the second relay published 487 rows. 0 duplicates in both (asserted). |
| `OutboxRelayIT` in a loop of 10 (`--rerun` each time, final code) | passed 10 of 10. One relay: 154 to 382 ms after the last post. Two relays: 9 to 14 ms, the second relay published 485 to 494 rows. 0 duplicates in every run (asserted). |
| Mutation check: `for update skip locked` removed from the relay's select | the two-relays test failed with 29 duplicates (code before the review fixes) and with 32 duplicates (final code); the other two tests passed. Reverted both times. |
| Producer settings in effect (from the `ProducerConfig values` log) | `acks = -1` (all), `enable.idempotence = true`, `delivery.timeout.ms = 3000`, `request.timeout.ms = 2000`, `max.block.ms = 1000`, `linger.ms = 5` |
| Relay rollbacks and WARN/ERROR lines in the final build's test logs | 0 and 0 |

The two-relays times are lower because the second relay runs in a tight loop and sends rows as soon as they commit; the scheduled relay alone waits up to 200 ms between batches. The posting in these tests is sequential (500 transfers through the service), so none of them comes near the relay's maximum rate (see [limitations.md](limitations.md)).

## Reconciliation and observability, 2026-10-26 (UTC 2026-10-27)

Same machine, Java 25.0.1, Gradle 9.8.1, Docker 29.9.2; postgres:18.6, apache/kafka:4.3.1, grafana/otel-lgtm:0.37.0. Conditions: local machine, images already pulled.

| What | Result |
| --- | --- |
| `./gradlew clean build` (final code) | BUILD SUCCESSFUL in 51s, 118 tests, 0 failures, 0 skipped |
| Tests by class | `MoneyTest` 16, `AdminApiKeyInterceptorTest` 13, `AccountApiIT` 10, `BalanceApiIT` 9, `JournalSchemaIT` 12, `PostingApiIT` 13, `IdempotencyIT` 10, `IdempotencyStoreIT` 7, `ReversalIT` 9, `ConcurrencyIT` 1, `OutboxRelayIT` 3, `ObservabilityIT` 7, `ReconciliationIT` 7, `TallyApplicationTests` 1 |
| `ReconciliationIT` in a loop of 20 (`--rerun` each time) | passed 20 of 20. 4 posters x 100 transfers while the test recounts in a loop: 840 to 967 recounts per run, 833 to 956 of them while transfers were committing (the test needs 3), and no busy account was ever reported as drift. |
| Mutation check: the two failure log lines added after code review removed | `ObservabilityIT` 2 of 7 failed (the failed-posting and refused-batch tests). Restored. |
| Final code (2026-10-27 04:01 UTC): `bootRun` with a throwaway admin key, `Started TallyApplication` | 33.2 s |
| 20 transfers with a curl loop | 20 of 20 answered 201; the receiving account's balance is 21000 (100 + 200 + ... + 2000) |
| `POST /admin/reconcile` | without a key: 401; with the key: 200 `{"driftedAccounts":0,"drift":[]}` |
| transfer 7, entry `8d9e3bd6-f75c-484a-b4c9-896086b8e12b`, Grafana Explore, Tempo, TraceQL `{ span.entry_id = "<id>" }` | two traces: `1bc54e4b...` root `http post /transfers` (6 ms) and `7a8d44d5...` root `outbox publish` (174 ms, 9 `ledger.entries send` spans, one per entry in the batch) |
| the app's console output, lines with `"entry_id":"<id>"` | two JSON lines: "Posted entry ... idempotencyKey=verify-...-7" with the posting trace's `traceId` and the `idempotency_key`; "Published entry ... partition 1 offset 26" with the publish trace's `traceId` |
| OTLP log export off (`jcmd GC.class_histogram` and `jstack` on the running app) | no `OtlpHttpLogRecordExporter` object; one `OtlpHttpSpanExporter` (traces still exported); Spring Boot's `BatchLogRecordProcessor` and its worker thread still exist, wrapping a `NoopLogRecordExporter` |
| dashboard (run before the log appender was removed; no metrics code changed since) | "tally ledger" (uid `tally-ledger`) provisioned once, no warning from its provider; all 7 panels returned data after a second batch of 20 (the first batch after a restart does not show in the rate panels, see [limitations.md](limitations.md)) |

Three earlier runs of the same check on 2026-10-26 and 27 gave the same traces for other entries. The first, before the review fixes, found its log lines in Loki; its first Tempo search, made seconds after the posts, found only the posting trace, and the same search a minute later found both, so the gap was Tempo's indexing delay, not missing data. The second, after the review fixes, also found both log lines in Loki (`{service_name="tally"} | entry_id="<id>"`) through the OpenTelemetry Logback appender. I chose not to keep that appender because it is an alpha release. The third, on the code without it, found both log lines in the console and none in Loki; the final run above adds the switched-off log exporter.

## Failure testing, 2026-10-27

Apple M4, 16 GB (read with `sysctl`), Java 25.0.1, Gradle 9.8.1, Docker 29.9.2, k6 v2.3.0; postgres:18.6, apache/kafka:4.3.1, ghcr.io/shopify/toxiproxy:2.13.0 in the failure tests, and the compose.yaml stack (with grafana/otel-lgtm:0.37.0) for the crash test. Conditions: local machine, images already pulled. The failure tests share one set of containers per test JVM.

| What | Result |
| --- | --- |
| `./gradlew clean build` (final code, 18:44 UTC) | BUILD SUCCESSFUL in 1m 59s, 122 tests, 0 failures, 0 skipped |
| Tests by class | the 118 before, plus `DbConnectionDropIT` 1, `SlowDbIT` 1, `KafkaOutageIT` 1, `RetryStormIT` 1 |
| `DbConnectionDropIT` (final code, 18:46 UTC) | seed 20261027, 200 clients; 43 posted when the cut was in place, 0 failed attempts before it and 157 after (every one a 503 problem), 3,801 ms in all; 200 keys, 200 entries, 0 repeats on Kafka |
| `SlowDbIT` (final code) | 2,000 ms latency, 1 s transaction timeout: 5 of 5 answered a 503 problem after 4,184 ms; 0 lines, 0 saved keys, balances 0 |
| `KafkaOutageIT` (final code) | 496 transfers posted during the 60 s cut, all 201 (497 in the test); 497 rows unpublished at the restore; the outbox was empty 2,232 ms after the restore; 0 repeats |
| `RetryStormIT` (final code) | 50 requests with one key: all 201 with identical bodies, timed as 1 posted and 49 replayed; 1 entry |
| `scripts/crash-test.sh` (final code, 18:48 UTC) | 5,000 iterations, 20 VUs, kill -9 once 1,666 had posted. At the kill 1,756 entries had committed and the first run had 1,755 answers of 201. The replay answered 5,000 of 5,000 with 201 (1,756 replayed, 3,244 posted), giving 5,000 entries; reconcile `{"driftedAccounts":0,"drift":[]}`; 0 WARN or ERROR lines in both app logs |
| Earlier crash test runs (17:34 and 17:49 UTC) | both passed: 1,746 posted at the kill, then 1,746 replayed and 3,254 posted; and 1,676 committed against 1,675 answered, then 1,676 replayed and 3,324 posted. Drift 0 both times |
| `DbConnectionDropIT` in a loop of 20 (`--rerun` each time; code after the review fixes, later commits changed only comments and commit boundaries) | passed 20 of 20. Posted when the cut was in place: 27 to 45 of 200; failed attempts before the cut: 0 in every run; after it: 154 to 173; repeats: 0 |
| First runs, before the 503 handler | `DbConnectionDropIT` passed, but its 164 failed attempts were 500 with Spring Boot's error JSON (154 `CannotCreateTransactionException`, 10 `TransactionSystemException`); `SlowDbIT` failed: `expected: 503 but was: 500`, 5 of 5 after 4,223 ms |
| `KafkaOutageIT`, first run | 492 posted during the cut, 493 unpublished at the restore, empty 1,701 ms after it; during the cut the relay failed 49 batches, each "Topic ledger.entries not present in metadata after 1000 ms", logged as 1 ERROR (spring-kafka's `LoggingProducerListener`) and 2 WARN lines; 21 more WARN lines from the producer's `NetworkClient` |
| A `DbConnectionDropIT` run with repeats (17:50 UTC) | 17 entries reached Kafka twice: Kafka acknowledged a relay batch, then its `update outbox set published_at` failed on the cut link and the batch was sent again after the restore. The consumer kept one copy of each |
| Socket timeout experiment (throwaway test, deleted), before `socketTimeout` | 15 s database cut, 6 transfers sent just after it: all answered 503 after 15,065 to 15,073 ms, when the restore closed their connections; the relay waited the same way |
| The same experiment with `socketTimeout` 35 s | 15 s cut: 6 of 6 answered 503 after 15,088 ms; 40 s cut: 6 of 6 answered 503 after 35,053 to 35,055 ms, before the link came back at 40,015 ms |
| Toxiproxy check before the tests were written (throwaway test, deleted) | with the Kafka link cut, a transfer answered 201 and its outbox row stayed unpublished; with the database link cut, a transfer answered 500 after 5,050 ms and its retry after the restore 201; the after-test checks passed with 2 repeats on Kafka |

## Random simulation, 2026-10-27

Apple M4, 16 GB, Java 25.0.1, Gradle 9.8.1, Docker 29.9.2; postgres:18.6, apache/kafka:4.3.1, grafana/otel-lgtm:0.37.0 (the normal test containers). Conditions: local machine, images already pulled, one sequential client.

| What | Result |
| --- | --- |
| `./gradlew simulationTest` (final code `171a985`, 20:05 UTC, default 20 seeds) | BUILD SUCCESSFUL in 38s; 20 of 20 seeds passed; 10,000 operations; 25,940 ms of run time. The run time leaves out the containers and Spring starting up, and includes the balance read after every step and each seed's end-of-run checks |
| Outcomes over the 20 seeds (final run) | 8,475 answers of 201 (629 of them replays), 299 of 404, 433 of 409, 793 of 422; 528 accounts and 7,318 entries. Per seed: 404 to 449 of 201, 6 to 20 of 404, 13 to 38 of 409, 27 to 48 of 422, 23 to 44 replays; 950 to 2,535 ms |
| Replay | two runs of the same code (19:44 and 20:05 UTC) gave every seed the same accounts, entries, replays and status counts; before the key-reuse change, `-Dseed=2` alone gave seed 2 the same numbers as a two-seed run |
| `./gradlew clean build` (final code) | BUILD SUCCESSFUL in 1m 59s, 122 tests, 0 failures; `SimulationIT` is not run |
| Mutation checks on the final code, each reverted | the API's overdraft rule loosened by one cent: seed 1 failed at step 71 (`Transfer[from=8, to=3, amount=3326, currency=USD]`, expected 422 but was 201); the API's key-conflict check removed: seed 1 failed at step 40 (`ReuseKey[operation=6, ...]`, expected 409 but was 201). Both failures showed the seed, the step, the replay command and the last 10 steps on the console |

## Load test, 2026-10-27 and 28 (UTC)

Apple M4, 10 cores, 16 GiB, macOS 27.0 (read from the OS by `scripts/load.sh`), Java 25.0.1, k6 v2.3.0, Docker 29.9.2 with 5 CPUs and 8,320,163,840 bytes for its VM; postgres:18.6, apache/kafka:4.3.1, grafana/otel-lgtm:0.37.0. Conditions: k6, the app (the boot jar with the `load` profile) and the Compose stack share this machine; connection pool 10 connections (read from the running app); 1,000 seeded accounts with 10,000,000 cents each; a new Idempotency-Key per iteration. Scenario A (`load/transfers.js`) pays between random accounts, scenario B (`load/hot-account.js`) pays account 1 every time; both ramp to 50 VUs over 1 min and hold 3 min. Numbers are the transfers alone (k6 sub-metric); k6 divides by the whole run (about 241 s, or 181 s for a saturation step), which includes about 1 s of seeding. "Outbox at end" counts the rows the relay had not yet published to Kafka when k6 finished. Every summary, console output, conditions file and sample file is in `load/results/<UTC date>/`, named by the run's start time.

final code `79f7837`, current `scripts/load.sh` (every run on a new stack with an empty database), started 2026-10-28 00:51 UTC.

| Run | Requests | req/s | p50 ms | p95 ms | p99 ms | Failed | Outbox at end |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A, transfers | 447,581 | 1,857 | 24.2 | 35.8 | 47.4 | 0% | 341,525 |
| B, hot account | 165,168 | 685 | 66.3 | 95.4 | 140.9 | 0% | 72,233 |

Saturation run on scenario A: final code `79f7837`, started 2026-10-28 01:00 UTC; each step holds a fixed number of VUs for 3 min with no ramp, on a new stack. The last five columns are means of the samples taken during the step, about 7 s apart; PostgreSQL CPU is percent of one core, host CPU percent of all ten.

| VUs | req/s | p50 ms | p95 ms | p99 ms | Pool active | Waiting for a connection | Idle in transaction | PostgreSQL CPU | Host CPU |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 5 | 1,128 | 3.8 | 7.1 | 10.3 | 4.4 | 0.0 | 3.0 | 93 | 61 |
| 10 | 1,524 | 5.9 | 9.8 | 14.4 | 8.8 | 0.0 | 6.3 | 145 | 75 |
| 25 | 1,503 | 15.4 | 24.9 | 35.2 | 9.3 | 13.7 | 6.3 | 155 | 77 |
| 50 | 1,223 | 35.0 | 72.8 | 138.4 | 9.1 | 37.0 | 5.9 | 150 | 81 |
| 100 | 1,309 | 69.1 | 121.0 | 184.1 | 9.3 | 83.3 | 6.3 | 149 | 78 |
| 200 | 1,345 | 136.7 | 229.4 | 322.0 | 9.2 | 175.9 | 6.1 | 152 | 76 |

The knee is at 10 VUs, the pool size. Up to 10, every request has a connection and p95 stays under 10 ms. Past it, throughput stops rising (1,524 at 10 VUs, 1,503 at 25) and every extra VU waits for a connection, so p95 grows with the queue: 24.9 ms at 25 VUs, 229.4 ms at 200. At the knee the pool is full, but on average only 2.4 of its sessions are running a statement in PostgreSQL while 6.3 are idle in transaction: the transaction is open and the app is between statements, on a round trip. Lock waits are 0.0, PostgreSQL uses about 1.5 of the VM's 5 CPUs, and the host is at 75%. So a posting holds its connection mostly for round trips, which is what the one change below shortens. The 50-VU step is below the 25 and 100 steps because posting slowed for about 80 s in its middle (01:13:57 to 01:15:17 UTC): the outbox grew 295 to 822 rows a second instead of 891 to 1,315 before it, host CPU rose to 83 to 94% and the app's own CPU fell from 13 or 14% to 7 to 11%. The samples do not show what else used the host.

| What | Result |
| --- | --- |
| Baseline, before the change (`396bbae`, first `load.sh`, 2026-10-27 21:02 UTC) | A: 372,769 requests, 1,543 req/s, p50 29.1 ms, p95 41.5 ms, p99 56.6 ms, 0% failed, 266,714 rows unpublished at the end. B: 140,895 requests, 584 req/s, p50 80.0 ms, p95 107.2 ms, p99 149.2 ms, 0% failed. The first `load.sh` started one stack per invocation, so B ran on A's database and its outbox backlog (269,505 rows unpublished at B's first sample) |
| First saturation run, before the change (`396bbae`, 21:11 UTC, steps of 5, 10, 25, 50, 100, 200 VUs, 3 min each) | req/s and p95: 1,070 and 7.0 ms, 1,189 and 11.9 ms, 1,102 and 32.3 ms, 1,070 and 68.4 ms, 954 and 156.3 ms, 971 and 323.2 ms; 0% failed. Same knee at 10 VUs. All six steps shared one stack and one JVM, and the backlog grew from 108,585 to 718,818 rows, so only the shape counts: the 50-VU step gave 1,070 req/s where scenario A on a new stack gave 1,543 ten minutes earlier |
| Host during that run's 50-VU step (`top`, 21:22 UTC) | 16.7% idle, load average 10.6 on 10 cores. Docker's VM (PostgreSQL, Kafka, LGTM) 274%, `com.docker.backend` (the host side of the published ports, which every database round trip passes through) 100%, the JVM 88%, `kernel_task` 50%, `fileproviderd` 44%, k6 20%. 110M of memory unused, 7582M in the compressor (as `top` prints them) |
| Check that the load test posted nothing twice (database of the first saturation run) | 1,151,537 transfer entries for 1,151,537 transfers sent by k6, plus 66 opening-balance entries; 1,151,603 saved keys and 1,151,603 outbox rows |
| The one change (`f47b380`), one statement per step | a posting reads its accounts, locks their balance rows and updates them with one statement each, not one per account: `AccountService.getAll`, `BalanceRepository.findBalancesForUpdate` (`where account_id in (...) order by account_id for update`, so PostgreSQL still locks in ascending id order) and `updateBalances`. A transfer sends 9 statements and the commit instead of 12 and the commit. The runs measure the three steps together and cannot say which one gave the gain. Chosen because at the knee connections sit idle in transaction between round trips |
| Checks of the change (`f47b380`) | `./gradlew build` 122 tests, 0 failures; `ConcurrencyIT` passed 20 of 20 in a loop script (`--rerun` each time); `./gradlew simulationTest` gave the same totals as the first simulation runs on all seven counts (528 accounts, 7,318 entries, 629 replays, 8,475 of 201, 299 of 404, 433 of 409, 793 of 422) |
| Checks of the final code (`79f7837`) | `./gradlew build` BUILD SUCCESSFUL in 1m 54s, 123 tests, 0 failures, 0 skipped; `./gradlew simulationTest --rerun` BUILD SUCCESSFUL in 30s with the same seven totals, 10,000 operations in 18,931 ms. `ConcurrencyIT` was not looped again: the commits after `f47b380` add the empty-entry check and set the order in which the overdraft check names accounts, and lock nothing differently |
| Relay to Kafka, measured | published = transfers + 11 opening-balance entries - rows unpublished at the end, over the run time. Runs on a new stack: 410 to 443 rows a second in the eight A runs from 21:02 UTC on (A always started on a new stack), 440 in the final A, 386 in the final B; in the final saturation steps 476 and 480 at 5 and 10 VUs, falling to 452, 402, 358 and 294 at 25 to 200 VUs. The relay takes its connection from the same pool of 10 as the postings, which fits the fall as the queue grows. Under A the outbox grows by the posting rate minus the relay's, 780 to 1,417 rows a second over the nine A runs, and Kafka ended the final A run 341,525 rows behind, about 13 min of relay work at 440 rows a second. No money is lost; Kafka is late |
| Cost of the sampler's outbox count , on a 320,276-row backlog | `explain analyze`: parallel index-only scan on `outbox_unpublished_idx`, 33.3 ms; then 19.5 ms and 12.5 ms timed. One count per sample, about 7 s apart. Kept |

Before and after: scenario A and B on the first `load.sh` (A on a new stack each time, B on A's database and backlog), alternating the pre-change code (`5bf65df`) and the change (`f47b380`) from 21:46 UTC. The baseline is listed as a fourth "before": it ran 44 min earlier, before the first saturation run, and was not part of the alternation.

| Run (UTC start) | Code | A req/s | A p50 ms | A p95 ms | A p99 ms | B req/s | B p95 ms |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 21:02 (baseline) | before | 1,543 | 29.1 | 41.5 | 56.6 | 584 | 107.2 |
| 21:46 | after | 1,710 | 26.3 | 39.3 | 52.1 | 572 | 123.8 |
| 21:54 | before | 1,190 | 37.4 | 58.5 | 87.0 | 510 | 134.2 |
| 22:03 | after | 1,528 | 29.5 | 43.2 | 57.4 | 602 | 110.4 |
| 22:13 | before | 1,363 | 34.0 | 48.3 | 64.5 | 513 | 128.5 |
| 22:22 | after | 1,552 | 29.2 | 42.8 | 57.1 | 616 | 106.2 |
| 22:31 | before | 1,302 | 34.9 | 49.1 | 65.3 | 530 | 123.3 |
| 22:40 | after | 1,534 | 29.7 | 43.9 | 58.8 | 611 | 106.0 |

Scenario A, median of four runs each: 1,333 req/s before and 1,543 after, about 16% more; p95 48.7 ms before and 43.0 ms after. Every "after" run was faster than the "before" runs either side of it. The gain is about the size of the spread between runs of one version (1,190 to 1,543 req/s for the pre-change code), so a single pair would not have shown it. The final A run, on the change, gave 1,857 req/s, above all eight. Scenario B, median of four: 522 req/s before and 607 after, but every one of these B runs started on A's leftover database and backlog. The final B, on a new stack, gave 685.

Hot account, in plain words: every transfer in scenario B pays account 1, so every posting has to lock account 1's balance row and keep it until it commits. Only one posting can hold that lock at a time, so the postings form a single queue, and B's throughput is one posting per lock hold, whatever the number of users, connections or cores. The samples show it: in the final B run about 7.8 of the 8.0 active database sessions were waiting on a lock, the pool was full with 32 requests waiting for a connection, and PostgreSQL used about 36% of one core against about 141% in the final A run. B runs at about a third of A's rate on the same machine. Shorter lock holds help a little (B's median rose from 522 to 607 req/s with the change, on the B runs above that started on A's backlog), but only spreading the hot account's balance over several rows, which this ledger does not do, would lift the ceiling itself.

## Fresh clone and README check, 2026-10-28 (UTC)

Apple M4, 16 GiB, Java 25.0.1, Docker 29.9.2; postgres:18.6, apache/kafka:4.3.1, grafana/otel-lgtm:0.37.0. Conditions: local machine, images already pulled. The fresh clone is a local `git clone` of this repository at `c88bbc4` (the code of `main`), run with an empty `GRADLE_USER_HOME` and `COMPOSE_PROJECT_NAME=tally-fresh`, so Gradle, every dependency, the stack and its database volume were new; it ran no Docker image pull.

| What | Result |
| --- | --- |
| Fresh clone, `./gradlew bootRun` (clone started 02:47:02 UTC) | `/actuator/health` UP 66 s after the clone started; "Started TallyApplication in 33.798 seconds"; 282M of Gradle and dependencies downloaded; a transfer posted right after answered 201 |
| README "Try it" block, copied out of README.md and run with `zsh -f` against that app (03:00:36 UTC); the copy is byte for byte the block committed in `47792ce` | exit 0, every answer as its comment says: the transfer and its replay the same entry with the same body, Bob with one line, the same key with another amount 409, too much 422 ("has 7500 and the entry changes it by -1000000"), balance 7500, asOf the funding entry 10000, Alice with two lines, the reversal 201, the second reversal 409, the recount `{"driftedAccounts":0,"drift":[]}` |
| Tempo through Grafana's data source API, TraceQL `{ span.entry_id = "<id>" }`, polled every 5 s | an entry posted once: 2 traces on the 6th poll, `http post /transfers` 39 ms and `outbox publish` 198 ms; the README's payment, posted and replayed once: 3 traces on the 6th poll, two `http post /transfers` (11 and 8 ms) and `outbox publish` (21 ms) |
| The demo's `./gradlew test --tests 'RetryStormIT' --tests 'DbConnectionDropIT' --rerun` in the fresh clone while its `bootRun` ran | BUILD SUCCESSFUL in 26s the first time (26.52 s wall; it compiled the test classes), 12s the second (12.44 s wall); `bootRun` stayed UP. The printed lines were not on the console, only in `build/test-results/test/TEST-*.xml`: `RetryStormIT: requests=50 posted=1 replayed=49` and `DbConnectionDropIT seed=20261027 clients=200 postedWhenCut=36 failedBeforeCut=0 failedAttempts=163 totalMs=3781` |
| The same command in this checkout, earlier | BUILD SUCCESSFUL in 15s and then 12s; `postedWhenCut=35`, `failedAttempts=163`, `totalMs=3698` |
| Ctrl+C on the fresh clone's `bootRun` (SIGINT to the Gradle client, as a terminal sends it) | the app's JVM exited within 7 s, and the three containers stopped (postgres and lgtm exit 0, kafka 143), not removed. In the Spring Boot 4.1.1 bytecode, `DockerComposeLifecycleManager` registers the stop only when it started the services itself |
| `docker images` | grafana/otel-lgtm:0.37.0 3.49GB, apache/kafka:4.3.1 690MB, postgres:18.6 672MB. How long a first pull takes was not measured |
| `./gradlew build` on `47792ce` | BUILD SUCCESSFUL in 1m 59s, 123 tests, 0 failures, 0 skipped |

## Risk decision call, 2026-10-28 (UTC)

Apple M4, 16 GiB, Java 25.0.1, Docker 29.9.2; postgres:18.6, apache/kafka:4.3.1, grafana/otel-lgtm:0.37.0. Conditions: local machine, images already pulled, nothing listening on port 8000 (the risk URL's default) during the check.

| What | Result |
| --- | --- |
| `./gradlew build` on the final code (`06d019e`) | BUILD SUCCESSFUL in 2m 16s, 145 tests, 0 failures, 0 skipped: the 123 earlier tests, unchanged, plus 22 in `RiskDecisionIT` (21, and 1 in its nested `CheckOff`) |
| `./gradlew build` after the code review fixes (`e795e19`) | BUILD SUCCESSFUL in 2m 17s, 144 tests, 0 failures, 0 skipped |
| `./gradlew build` before the code review | 142 tests, 0 failures |
| `RiskDecisionIT` timeout cases in the final build, test timeout 1,000 ms and stated margin 300 ms; each figure is the whole test, the HTTP request to tally included | a fake that never answers 1.012 s, one that answers after 2,000 ms 1.010 s, one that sends headers and no body 1.018 s |
| `RiskDecisionIT` call cap, on a client of its own with a 10 s timeout | 100 calls held by a silent fake; the 101st was no decision (`unavailable`) in under 300 ms without reaching the fake; a call after the 100 ended was decided; the test took 0.113 s |
| `RiskDecisionIT` keep-alive, on a client of its own | two calls in a row on one connection (one client port), a call after 5 s on a new one; the test took 5.009 s |
| `RiskDecisionIT` configured default, on a client of its own with `on-timeout-default` `block` | backup answer `block` before any reply, `hold` after a reply naming hold |
| The two new tests with their fix undone, in a scratch worktree (no cap; the test JVM at the JDK's 30 s keep-alive) | both failed: the 101st call waited 10.131 s and timed out instead of being `unavailable` at once; the call after 5 s reused port 50980 |
| Final code (`06d019e`): `TALLY_RISK_ENABLED=true ./gradlew bootRun` | "Started TallyApplication in 33.351 seconds"; health UP; `jcmd <pid> VM.system_properties` shows `jdk.httpclient.keepalive.timeout=4` |
| Final code: one transfer with `curl -w '%{time_total}'` (17:20:53 UTC) | `HTTP 503 time_total 0.034354s`, type `/problems/risk-unavailable`, within the 100 ms timeout with no margin needed; one WARN line, "Risk check gave no decision, outcome=unavailable; using the backup answer hold", with `idempotency_key` and `traceId` |
| Final code: `kafka-console-consumer.sh --bootstrap-server host.docker.internal:9094 --topic ledger.entries --from-beginning --max-messages 1` in a throwaway `apache/kafka:4.3.1` container | printed the entry posted just before it (`d233d727-...`, kind `entry`) with `"riskCheck": "none", "decisionId": null` |
| Earlier code: before the code review (14:51 UTC) and after its fixes (`e795e19`, 17:08 UTC) | the same steps: 503 in 0.025218 s and 0.031996 s, and each time the container read an event with both fields |
| SIGTERM to the app's JVM after the check | port 8080 free, and Compose stopped its three containers |

## Idle connection lifetime, 2026-12-22

Apple M4, Java 25.0.1. A throwaway program answered one request per connection, then timed how long the JDK's `HttpClient` left the idle connection open.

| `jdk.httpclient.keepalive.timeout` | Connections | Shortest | Longest |
| --- | --- | --- | --- |
| 4 s (before) | 300 | 3,022 ms | 6,999 ms |
| 1 s (now) | 1,000 | 5 ms | 3,994 ms |

In both runs most connections closed within the setting, and the rest took up to 3 s longer. With 1 s, a throwaway loop of 300 runs of the keep-alive test's steps on `RiskClient` passed 300 of 300: calls in a row reused a connection, and a call after 5 s never did.
