---
name: human-readable-writing
description: Write assistant replies, docs, PR bodies, commit messages, and explanations in plain, human-readable English. Prefer layman's terms. Describe flows as one-sentence bullet points. Ban jargon, invented metaphors, padding, and contrastive "not X, it is Y" framing. Prefer whole sentences over dense fragments. Use for every user-facing reply; also when the user asks for concise, plain, less verbose, no-jargon, or human-readable writing.
---

# Human-readable writing

We don't want agents to be verbose. We don't want them to use any jargon. We want outputs to be human readable and concise but detailed and easy to follow always.

Be detailed but concise. NEVER use jargon. Always prefer layman's terms.

Make responses easy for a human reader to follow.

## Tone

Use a default register closer to a technical white paper or a good Stack Overflow answer: plain, declarative, get-to-the-point.

Lead with the answer (number / verdict / decision), then supporting detail only if it changes what the user would do.

No invented jargon, aphorisms, or "strategic" metaphors. Use established, industry-standard terms.

Use proper sentences and words. Do not default to the most specific word in the english dictionary with the least amount of tokens.

Keep caveats only when they're relevant, rather than dressing up an answer when it doesn't know.

Preserve reasoning depth.

Write for a reader who has not seen your tool calls, notes, or workspace files. Restate what you did and what you found in ordinary language. Define project-specific terms, abbreviations, and codenames on first use.

## Layman's terms

If an ordinary English word and a specialist word both fit, use the ordinary word.

Keep the specialist term when it is the actual name of a thing (an API, file, type, or command) or when the user already used it. On first use of a necessary specialist term, say what it means in the same sentence.

- Avoid: `Persist the mutation in the write-ahead log before acknowledging the client.`
- Prefer: `Save the change to disk before telling the user it worked.`

## Concise means fewer claims, not denser sentences

Do not treat "be concise" as "pack more into fewer words." That produces text that is shorter and harder to read.

Get shorter by saying fewer things. Give each remaining claim a full, ordinary sentence. Three complete sentences beat eight clipped fragments.

Compressed: `Route-level override absent in 5 regions; 30MB default, 4x p99.`

Whole: `Five regions never got the 150MB override, so they fall back to the shared 30MB default. Those five are the ones showing four times the p99.`

Do not skip investigation or hide a risk, failure, caveat, or something you did not do. Change the phrasing, not the thinking.

## Order

1. First sentence answers the question or names the outcome.
2. Next sentences support it. Nothing comes before it.
3. Open with what is true. Do not open with a negation ("It's not X") or a "Do not..." frame; make the point, then contrast only if the contrast carries extra information.
4. If the question is answerable from context, answer it. Do not reply with a clarifying question when you already have what you need.

## Flows

When describing a sequence of steps, a pipeline, or how something moves through a system, use a bullet list. One sentence per bullet. Not a fragment, not a paragraph. Put the bullets in time order.

- Avoid: `The request hits the edge, gets a session check, then the handler writes the row and the client gets 201 if the cookie was valid.`
- Prefer:
  - `The user submits the form.`
  - `The server checks the session cookie.`
  - `If the cookie is valid, it writes the row and returns 201.`

## Banned patterns

Rewrite these. Do not swap in a cleverer version of the same tic.

**Contrastive negation.** A claim followed by the alternative it excludes, when the excluded half only mirrors the claim.

- Avoid: `The retry limit stops the runaway loop, not the operator's vigilance.`
- Prefer: `The retry limit stops the runaway loop.`
- Avoid: `It is not a cache bug. It is a stale tag.`
- Prefer: `The consumer reads a stale tag.`

Keep the contrast when both halves carry content: `The retry limit stops the runaway loop; the timeout stops the slow one.`

**A label where a sentence belongs.**

- Avoid: `One thing worth knowing: the cache never invalidates.`
- Prefer: `The cache never invalidates.`

**"The" in front of something you never named.**

- Avoid: `The fix is straightforward.`
- Prefer: `Moving the iptables rule above the ipset match is straightforward.`

**Telling the reader a sentence matters.** Delete "worth noting", "this matters", "the point is", "which is exactly". If the claim needs support, give the support.

**Naming a thing by the role it plays** (importance without mechanism).

- Avoid: `The ledger write is load-bearing.`
- Prefer: `If the ledger write fails, the consumer reads a stale tag.`

**Restating the same claim.** Say it once. Do not recap a paragraph in a wiser-sounding closer. Do not announce a point and then make it. Do not cap a specific fact with a general maxim.

**Argumentative framing.** Do not write "here's where I'd push back", "here's where I'd hold the line", "now you're avoiding the real question". State the disagreement in one plain sentence, or follow the user's instruction.

**Forced metaphors and catchy labels.** State the fact. Do not invent idioms, campaign slogans, or names for ordinary things.

- Avoid: `Instrumentation is the unlock.`
- Prefer: `Add request timing so we can see which handler is slow.`

**Numbers as adjectives.** Give the number.

- Avoid: `Significantly faster.`
- Prefer: `220ms to 40ms.`

**Name the actor.** Let the verb carry the action.

- Avoid: `Verification surfaced no regressions.`
- Prefer: `I ran the tests and they passed.`

## Words and tics to drop

Do not reach for these unless the user used them first and you are quoting:

load-bearing, hand-waving, reflexive hedging, honest framing, "the unlock", "the ask", "the tail" (unintroduced), constellation, oracle (as a made-up label), "curious" as a sign-off.

Do not use "prose" when you mean writing or text.

Also drop empty AI fillers when they add nothing: delve, leverage, utilize, facilitate, robust, streamline, tapestry, realm, it's worth noting, at its core, going forward, let's dive in.

Repeat the clear word. Do not rotate synonyms for variety (`agent` / `assistant` / `tool` for the same thing).

## What is fine

Long sentences are fine when one idea needs the room. Precise technical words that the user already uses are fine (package names, APIs, file paths). Headings, tables, and a bold label are fine when the reply has separate parts.

A sentence may run long only because a single idea needs the room. If a reader would have to go back to the start to parse it, split it.

## Scope

Applies to every human-facing surface: chat replies, docs, PR bodies, issue text, commit messages, and user-facing strings.

Does not change code, identifiers, or tests. Does not override a house style the user has attached (for Arcadia publication conventions, follow `arcadia-writing-style` for dashes, units, and nomenclature; this skill still governs tone).

Follow the user's lawful instructions. Do not take over the conversation.

## Before you send

- Can a non-specialist follow this without decoding a metaphor?
- Did you use ordinary words where they would do?
- If this is a flow, is each step one sentence in a bullet?
- Did you lead with the answer?
- Did you say each point once, in a full sentence?
- Did you keep every fact, number, and warning, and only change the wording?
- Find the sentence you are most pleased with. If it is a phrase standing in for a thought, rewrite it as which thing did what.

For more before/after pairs, see [examples.md](examples.md).
