# Model notes

Compiled 4 December 2026. Model behavior shifts with every release, so check the vendor pages in `sources.md` before relying on a note here. Most agents share one system prompt across several models, so a note here is a reason to test on that family, not a reason to add model-specific text to the prompt. When model-specific text is truly needed, gate it in code so it reaches only that model (A32).

## Contents

- Patterns across families
- Claude (Anthropic)
- GPT (OpenAI)
- Gemini (Google)
- Grok (xAI) and others

## Patterns across families

- **Emphasis over-applies.** Both Anthropic and OpenAI say their current models follow the system prompt closely enough that "CRITICAL", capitals, and stacked "ask first" lines cause over-triggering (A1, O2).
- **Leaner prompts score better.** Both labs measured this on their newest models (A12, O2).
- **Written-out reasoning is unnecessary, and sometimes harmful.** Reasoning models think internally, so asking them to write out their reasoning adds little. On some Claude models it can trigger refusals (A2, A18). Microsoft says it is unsupported for its reasoning models (M4).
- **Default answer length keeps moving.** OpenAI's defaults have swung between verbose and concise across GPT-5.1, 5.5, 5.6, 6, and 6.2 (O1, O2, O3). Describe the length you want in terms of what the reader needs, rather than "be brief".
- **Ask-or-act defaults differ.** GPT-6 Astra asks more clarifying questions, while Gemini's template prefers calling a tool over asking for optional details. All vendors agree on the reversibility line: act on reversible steps, and check before irreversible or external ones (O9, G1, A1).
- **Delegation habits differ.** Opus 5 and Fable 5 over-delegate to subagents, while GPT-6 Astra delegates less than you'd want (A2, O9).

## Claude (Anthropic)

These notes cover the Claude 5 generation: Opus 5 and 5.5, Sonnet 5.5, Fable 5 through 5.2, and Haiku 5.5. They come from Anthropic's per-model prompting pages (A2), unless another source is named.

**All Claude 5 models**
- Repeating instructions is rarely needed (A12). Several pages still advise a short reminder near the end of a long system prompt (Opus 5, Opus 5.5, Fable 5.2).
- "Think carefully" and "think hard" lines don't raise effort. Use the effort setting instead.
- Instructions in user messages carry slightly less weight than system-prompt text (A25).
- On models with preserved thinking (Fable 5.1 and later, Opus 5.5, Sonnet 5.5, Haiku 5.5), changing the system prompt or the tool list mid-conversation invalidates earlier thinking. Put new per-turn content in the newest turn instead (A17).
- Asking the model to write out its reasoning, in the reply or in a tool parameter, can trigger `reasoning_extraction` refusals on Fable 5 and later, Opus 5, and Opus 5.5 (A18). Look for that type in refusal logs.

**Opus 5**
- Checks its own work, so verification instructions are mostly redundant.
- Reads scope words literally: "only report high-severity issues" makes it report less.
- Over-delegates to subagents.

**Opus 5.5**
- Avoids a habit better when the prompt names the specific patterns to avoid.
- A code-ownership sentence raised consolidation of duplicated code from under 10% to about 75% of runs, at 70–80% more tokens.
- Marking pasted text with random-ID tags, explained once in the system prompt, helps it keep data apart from instructions.

**Fable 5**
- Over-delegates to subagents.
- Wraps up early when it sees a token or context budget.
- Requiring status claims to rest on tool results nearly eliminated invented status reports.
- Skills written for older models are often too prescriptive for it.

**Fable 5.1**
- Under-reports progress.
- Anti-Markdown instructions written for older models make it under-format. Replace them with a rule about when formatting helps.
- Summarizing older turns in place invalidates its thinking, and early compaction can be a bad trade.

**Fable 5.2**
- Treats "never" as absolute. Scope it, or write "ask before…".
- Under-reports progress.
- Hard length caps such as "at most 20 words a sentence" made its prose choppy.
- Removing a visible token budget cut cost with no loss.
- A finish-the-task block halved the sessions that ended with work left undone, at about 30% more tokens.
- A longer subagent description focused on cost halved the number of subagents it started.
- Old cautions pile up in its notes and memory ("never retry") and over-steer later work.

**Sonnet 5.5**
- At low effort it may stop early or skip real checks.
- A token countdown after every tool result made it treat real user messages as injection.
- Tool names with the wrong case are common. Accept them, or return an error with the exact name.

**Haiku 5.5**
- At low effort it may stop early or skip real checks.
- A "hold the line" sentence improved how well it kept to its rules.
- "Search for any present-day question" made it search on half the prompts that needed none. A narrow nudge about facts that change added 0–3%.
- Rewording one tool description invalidates its earlier thinking.

## GPT (OpenAI)

OpenAI names models by version and tier, and behavior notes apply to a specific tier. Current tiers are GPT-6.2 Astra and Sol; GPT-6 Astra, Sol, and Luna; GPT-6.1 Sol and Terra; and GPT-5.6 Sol, Terra, and Luna. Sources are O1, O2, O3, and O9.

**GPT-6.2 (O1)**
- Concise by default.
- May propose a next step and wait instead of doing it. If the agent should act on clear requests, say so in the prompt, and test it.
- Top-level `instructions` come after the input and are never cached. Put stable instructions in a developer message at the start of the input.
- Changing tools, reasoning effort, or output format mid-conversation discards earlier reasoning.

**GPT-6 Astra (O9, O10)**
- Asks more clarifying questions.
- Formats heavily and repeats stock phrases.
- Is more sensitive to skill files, so OpenAI suggests stating that the user's instructions take priority over skill files.
- OpenAI's guidance for this model treats "can you…" as a request to act (earlier versions of this skill credited this to GPT-6.2). The agent should stop only for a scope change, a real blocker, a decision only the user can make, or an irreversible action.
- Delegates less than you'd want, and runs more tests than needed.

**GPT-5.6 (O2)**
- More concise than 5.5, so "be concise" can make answers too short.
- Repeating "ask first" causes needless approval requests.

**GPT-5.5 (O3)**
- Reads prompts literally, and old process-heavy prompts hurt it.
- Knows the current UTC date. A date line only matters for the user's local date.

**GPT-5.4 mini and nano (O3)**
- Do better with exact step order, explicit decision rules, and one example.
- "You MUST" on its own doesn't work.

**All GPT models**
- Fix missing goals, success criteria, or checks in the prompt before raising reasoning effort (O2).
- GPT models keep system and developer text private by default, but will describe their identity, capabilities, and tools (O7).

## Gemini (Google)

Source is G1.

- Gemini 3 and later think internally, so don't ask for chain-of-thought.
- Keep temperature at its default, because changing it can cause looping. The AI SDK docs suggest temperature 0 for tool calls (V12), which conflicts with this for Gemini.
- With long context, Google puts the question at the end.
- Google recommends including few-shot examples, which disagrees with Anthropic's newer guidance. Test both if examples are under consideration.
- Google's published agentic template is long and explicit, unlike the minimal prompts other labs now recommend.
- Gemini's search grounding may not appear as a tool named `web_search`. Naming a provider tool the model can't see can send it on a wasted search for that tool, so describe the capability instead of naming the tool.

## Grok (xAI) and others

No current official prompting guidance from xAI was found; the one xAI guide now returns 404 (checked 2026-12-02). For any family without published guidance, rely on the general principles and test every prompt change on it before merging.
