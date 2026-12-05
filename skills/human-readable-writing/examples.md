# Examples

Same content. Different register.

## Layman's terms

**Avoid**

The hydration pass reconciles the serialized payload against the client tree so subsequent interactions dispatch against live fibers.

**Prefer**

After the HTML arrives, React matches it to the live page in the browser so clicks work. That matching step is called hydration.

## Flows

**Avoid**

A checkout request hits the edge, the session is hydrated, inventory is reserved, then the payment intent is confirmed and a 201 is returned if the cart still matches.

**Prefer**

- The user submits checkout.
- The server loads the session.
- It reserves inventory.
- It charges the card.
- If the cart still matches, it returns 201.

## Lead with the answer

**Avoid**

The situation here is a bit more subtle than it first appears. There are a few interacting pieces, and it is worth being careful about which one is actually in play. After looking at the logs, the handler, and the cache headers, what stands out is that this is not really a timeout problem.

**Prefer**

The 502s come from the origin, not from the CDN timeout. `/health` returns 200 in 40ms; `/checkout` returns 502 after the origin hits its 10s limit.

## Contrastive negation

**Avoid**

This is not a permissions issue. It is not a race. It is a missing index on `orders.user_id`.

**Prefer**

`orders.user_id` has no index, so the query scans the table.

## Invented jargon

**Avoid**

They're tightening, term-locking, and having the counter-probe answer loaded. None of these are "you don't get it" gaps. Instrumentation is the unlock.

**Prefer**

The API started rejecting unknown fields. Add request timing and you will see which handler is slow.

## Compression mistaken for concision

**Avoid**

Auth bypass in staging only; prod gated; 3/7 regions stale config; blast radius limited.

**Prefer**

Staging is the only environment where auth is skipped. Production still requires a session. Three of seven regions are on the old config, so only those three can hit the bug.

## Role-name instead of mechanism

**Avoid**

The ledger write is load-bearing. This is where a VP smells hand-waving.

**Prefer**

If the ledger write fails, the consumer reads a stale tag and shows the old price.

## Restatement

**Avoid**

The nightly rebuild reads the manifest, diffs it against the store, and writes the changed entries. The rebuild, reading first and writing second, is what keeps the store in sync. That last part matters more than it sounds.

**Prefer**

The nightly rebuild reads the manifest, diffs it against the store, and writes the changed entries.

## Unintroduced "the"

**Avoid**

The fix is straightforward. The tail is what hurts here. The ask is that we ship this week.

**Prefer**

Moving the iptables rule above the ipset match is straightforward. p99 is four times p50, and that is what users feel. They want this shipped this week.

## Argumentative framing

**Avoid**

Here's where I'd push back. You're avoiding the real question. I'd hold the line on the original schema.

**Prefer**

The original schema still matches how the app reads the data. Changing it now means a migration we do not need for this bug.
