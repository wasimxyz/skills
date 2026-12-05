# Context, caching, and memory

How guidance that changes during a session reaches the model, how to keep requests cacheable, and how compaction and memory affect what the model believes. Source IDs refer to `sources.md`. Exact behavior depends on the framework and its version, so check `frameworks.md` and the installed docs.

## Contents

- Where per-turn values go
- Message roles and how much weight they carry
- Prompt caching
- Preserved reasoning
- Compaction and history
- Memory
- Long sessions and position

## Where per-turn values go

Put anything that changes per person, turn, or session after the stable part of the request, never inside it.

- **Append, don't edit.** Add a changed value as a new message, and leave earlier messages and the system prompt as they were (A16, A17, O1, O13).
- **Give the date once,** and again only when it changes, in its own text block of the newest user message. A date line in every request breaks the cache (A17). GPT-5.5 and later already know the current UTC date, so a date line there only matters for the user's local date (O3).
- **Phrase changes as facts,** such as "The user switched the project to read-only", not as new orders (A16).
- **Place mid-turn user messages carefully.** A user message sent while the agent is working goes after the last tool result, in the same user message, never inside a tool result. Harness notices go in a separate system message (A2 Sonnet 5.5).
- **Build dynamic prompts with a pure function** you can unit-test (V3).
- **Run dynamic fragments once per turn.** Some frameworks run them before every model call, not once per turn, so memoize any fetch or query (V1).

## Message roles and how much weight they carry

Frameworks offer two ways to add context mid-session, with different trade-offs:

- **User-role notes.** These join the conversation history when their content changes, so they keep the earlier prefix the same and the cache intact (V1). On Claude, instructions in user messages carry slightly less weight than system-prompt text. When an app adds its own notes as user messages, say once in the system prompt that those notes are application context, not the user's words (A25).
- **Mid-conversation system messages** (Claude only). These carry operator authority and override earlier system text. Phrase them as context rather than commands, never put tool output or retrieved documents in them, and give a reminder meant for one turn an expiry, which the API can clear at the next user message (A16, A17).
- **Developer messages** (OpenAI). On GPT-6.2, top-level `instructions` go after the input and are never cached. Put stable instructions in a developer message at the start of the input, and add a new developer message later when something changes (O1, O13).

Whatever the role, text that others can edit, such as memory, retrieved documents, or uploaded files, belongs in tool results and nowhere else (A17).

## Prompt caching

Providers cache the unchanging start of a request (A11, A19, O13). To keep it unchanged:

- **Order the request from stable to changing:** the system prompt, then the tool definitions, then history, with new content last.
- **Keep the tool list and its order fixed for the session.** Narrow tools per turn with an allowed-tools setting rather than removing definitions (O13, O18). The AI SDK has a `toolOrder` option for this (V12).
- **Mind tool search.** Tool search that adds definitions mid-run breaks the cache unless the framework appends them (V1, V12).
- **Mind MCP servers.** A server that changes its tool list mid-session breaks the cache (O18).
- **Mind model switches.** Switching models mid-session starts a new cache (V14).
- **Mark the stable part when pruning.** Pruning or compaction that rewrites the middle of the history misses the cache unless a cache marker covers the stable part (V3).
- **Turn caching on where needed.** Through some gateways, Anthropic models need caching turned on or manual cache markers (V14).
- **Check that it works.** Read the cache-read token counts in responses (V3).

Replit reports about 90% lower cost from never changing its core prompt (P3). Anthropic calls prompt caching the most important lesson from building Claude Code (A11).

## Preserved reasoning

Some models carry their earlier reasoning forward between turns, and changing what came before throws that reasoning away:

- **Claude:** on models with preserved thinking (Fable 5.1 and later, Opus 5.5, Sonnet 5.5, Haiku 5.5), changing the system prompt or tool list mid-conversation invalidates earlier thinking. Rewording one tool description is enough (A17, A2). Put new content in the newest turn instead.
- **GPT-6.2:** changing tools, reasoning effort, or output format mid-conversation discards earlier reasoning (O1).

Still remove leaked secrets or injected text when you find them, even at that cost (A17).

## Compaction and history

- **Keep history append-only.** Summarizing older turns in place invalidates thinking, and compacting early to save cost can be a bad trade (A1, A2 Fable 5.1).
- **Check what a summary drops.** A compaction summary that drops a constraint quietly corrupts the context (V11). Check what a framework's summary keeps, and re-add instructions that must survive. Some frameworks re-add user-role instructions after compaction by themselves (V1).
- **Keep notes in files for long work.** Compaction can summarize away details held only in the conversation (A8, A30). Have notes record progress and decisions, not a running log of reasoning. Asking a model to write out its reasoning can trigger refusals on some Claude models (A18, A2).
- **Mind long sessions.** Sessions that span many context windows do better with a progress file, a feature list, and a clear first step for each new window (A30).

## Memory

- **Say what memory is for, not how to use it.** A fixed rule such as "record only failures" cut Opus 5's gain from memory, while older models needed a prompt to read memory at all (A33, measured).
- **Store one item per file or page.** This avoided write collisions in Anthropic's tests: all 57 facts were kept, against 41 of 57 (A33).
- **Record how each rule was verified,** so later sessions can judge whether it still holds (A33).
- **Curate memory when it is written,** because it is read back as fact (V11).
- **Keep it hygienic.** Strip sensitive data, cap file size, expire old entries, and block path traversal (A24).
- **Return recalled memory in tool results,** labeled with where it came from, never in system or user text (A17).

## Long sessions and position

- **Compliance decays over a conversation.** In SysBench, the share of conversations that fully followed the system message fell from about 85% after one turn to about 34% by turn five, for the best model (R4). Spreading a task across turns cost 39% on average (R8). Compliance also fell as a coding session went on (R22).
- **Longer input hurts** even when retrieval is perfect (R6, R7). Older models used information in the middle of long contexts worst (R5).
- **Put long documents first and the question last.** Anthropic found this improved quality by up to 30% (A1). Google also puts the question at the end of long contexts (G1).
- **A short reminder can help.** Claude 5 models rarely need instructions repeated (A12), but some Claude 5 pages advise a short reminder near the end of a long system prompt (A2). Replit found short reminders injected near the end of the context beat the same text in the system prompt, and that more than three or four reminders hurt (P3).
- **Show no token or context countdowns.** Models that saw one wrapped up early, and one treated real user messages as injection (A2).

**In practice:**
- Standing rules go in the static system prompt, which is resent on every call.
- Task-specific procedures load as skills when needed.
- Long work keeps its notes in a file.
- Values that change are appended as the newest message.
