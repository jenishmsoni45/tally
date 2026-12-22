# Design

## Problem

A service that moves money has to stay correct when things around it go wrong. Clients time out and retry. Two transfers touch the same account at once. The process dies between two writes. The message broker is down while customers are still paying. In each case the ledger must not lose money, create it, or move it twice, and it must be possible to show that afterwards.

## Goals

- Every money movement is one balanced entry that is never edited.
- A retried request moves money once and gets the same answer.
- Every committed entry reaches Kafka, and nothing uncommitted does.
- Stored balances can be checked against the journal at any time.
- These hold when the database or Kafka is slow, cut off or restarted, and automated tests show it.

## Non-goals

- Holds (authorise, capture, void) and currency conversion.
- User accounts and permissions. Only the admin endpoints need a key.
- Running across several regions or database shards.
- Fixing drift automatically. The recount reports it, and a person decides.

## Ledger rules

- Money is a `long` count of cents and a 3-letter currency code. Arithmetic throws on overflow.
- Every entry sums to zero in each currency. The code checks it, and a deferred constraint trigger checks it again at commit.
- `journal_entries` and `journal_lines` are insert-only. The app's database role has no UPDATE or DELETE on them, so a mistake is corrected with a reversal entry.
- A stored balance always equals the sum of its account's lines.
- Balance rows are locked in ascending `account_id` order, and only inside the posting transaction.
- The same idempotency key with the same request replays the saved answer. With a different request it is a 409.

## Posting, in one transaction

Validate, claim the idempotency key, lock the balance rows, check for overdraft, insert the entry and its lines, update the balances, insert the outbox row, save the response, commit. If any step fails, none of it happened.

The database is the source of truth and Kafka is a copy of what committed. Nothing writes to both separately.

## Limits and timeouts

Every pool, transaction, socket and Kafka send has an explicit limit, with its reason next to it in `application.yaml` or the code. When the database is slow or unreachable, callers get a 503 they can safely retry with the same key.

## Event ordering and delivery

Every posted entry is published once to the Kafka topic `ledger.entries`: the key is the entry_id and the value is the entry as the API returned it, lines and line ids included. The outbox stores the payload as jsonb, so the message has the same fields and values as the response but not necessarily the same key order or spacing; compare parsed JSON, not bytes.

- Kafka orders messages per entry, not per account. Order holds only within a partition, and the partition comes from the key, so two entries on the same account can land on different partitions and be read in either order. A consumer that needs one account's movements in order must sort them by the entry's line ids: lines are inserted only while the account's balance row is locked, so line ids on one account increase in commit order.
- Delivery is at-least-once. The relay marks rows published only after Kafka acknowledges them, and a batch whose acks or commit fail is sent again, so the same entry can arrive twice. Consumers dedupe on entry_id.

The value also carries `decisionId` and `riskCheck`, the result of the risk check a transfer can ask for before it posts ([risk-decision-call.md](risk-decision-call.md)). Both fields are always present, and null is sent as null, like `reversesId`:

| `riskCheck` | When | `decisionId` |
|---|---|---|
| `decided` | The risk engine answered allow | the risk engine's decision id |
| `fallback` | The risk engine gave no decision (no answer in time, an error, or a reply tally could not use) and the backup answer was allow | null |
| `none` | The check is off, or the entry isn't a transfer (general entries and reversals) | null |

Events whose outbox row was written before the risk check was added don't have the two fields. A consumer reads a missing field as `decisionId` null and `riskCheck` `none`.
