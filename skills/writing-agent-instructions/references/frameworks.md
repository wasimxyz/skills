# Where each layer lives, by framework

Where to find each layer of guidance in common agent frameworks, and the quirks that affect how text reaches the model. Frameworks change between releases, so treat this as a list of what to look for and confirm it in the docs that ship with the installed version. Source IDs refer to `sources.md`.

## Contents

- Finding the layers in any repo
- eve
- AI SDK
- OpenAI Responses API and Agents SDK
- Claude API and Claude Agent SDK
- Coding agents: AGENTS.md, CLAUDE.md, Codex, and Claude Code
- AI gateways

## Finding the layers in any repo

1. Read the repo's AGENTS.md or CLAUDE.md, including any in subfolders. They often say where the prompt, skills, and tools live, and which tests pin them.
2. Find the framework and its version in the package manifest or lock file, then read the docs bundled with the package (often under `node_modules/<package>/docs/`). A public docs site may describe a different release.
3. Grep for the system prompt by its first words, and for where per-turn context is added, such as resolvers, middleware, or hooks.
4. List the tools with their descriptions and schemas, including tools served by MCP servers, and note which are always loaded and which are found by search.
5. Find the hard limits in code: approval settings, permission checks, step limits, and network policy.
6. Find any tests that pin the prompt (hashes, size caps, required phrases) and the eval suite, if one exists.

## eve

Vercel's agent framework (V1). Its docs ship in `node_modules/eve/docs/`, and they differ between versions, so check the installed one.

- **Instructions:**
  - A static system prompt is `agent/instructions.md`, or markdown files in `agent/instructions/`.
  - TypeScript files there are resolvers that build instructions with `defineInstructions` and `defineDynamic`.
  - Check the composition order in the installed docs.
- **Roles:**
  - System-role instructions stay outside the history and are sent on every model call.
  - User-role instructions join the history once, and again whenever their content changes or a compaction or clear removes them.
  - Use user-role for context that changes, so the earlier prefix stays the same (V1, `instructions.mdx`).
- **Dynamic fragments:** a `defineDynamic` fragment runs before every model call, not once per turn, so memoize fetches with `ctx.memo`.
- **Skills:**
  - Skills live in `agent/skills/`, as flat markdown files or as folders with a `SKILL.md`, and a packaged skill needs a `description`.
  - The name comes from the file or folder, at most 64 characters. eve reads only `description`, `license`, `metadata`, and `deferred` from frontmatter and ignores the rest, `name` included (`skills.mdx`).
  - The model loads a skill with `eve__skill`, and loading one adds instructions, never tools.
  - eve's own docs disagree about whether the skill list sits in the system prompt or in an appended note (`skills.mdx` and `instructions.mdx`).
  - Vercel has a guide to adding skills (V15).
- **Tools:**
  - Define a tool with `defineTool`.
  - `approval` gates a call in code.
  - With `endsTurn: true`, eve adds the turn-ending sentence to the description the model sees, so leave it out of your own text (`tools/index.mdx`).
  - `deferred: true` keeps a tool out of the tool list until the model finds it with `eve__search` and calls it with `eve__tool`.
  - `toModelOutput` lets the model see a short version of a large result while the interface keeps the full one.
  - Newer versions can save oversized results to a file (`offloadContent`, about 20 KB by default in 1.6.1, absent in 1.1.0).
- **Subagents:** a subagent's `description` is its routing text, and the child sees only the message it is sent. Delegating creates no approval check (`subagents/index.mdx`).
- **Approvals:** human-in-the-loop approvals can be static or decided by a reviewing model with your own criteria (`auto()`). A denial should return a reason (`tools/human-in-the-loop.md`).
- **Compaction:** the default threshold is set in the harness docs (`concepts/default-harness.md`). Summaries use the turn's model.
- **Evals:** evals live under `evals/` and can stub tools. Newer versions have `t.calledSkill`, `--repeat`, and `--strict` (`evals/`).

## AI SDK

Vercel's TypeScript SDK for model calls and agents (V12, V13). Its docs ship in `node_modules/ai/docs/` in recent versions.

- **System prompt:** pass `system` or the agent's `instructions`. AI SDK 7 rejects system messages inside the message history by default, because a client could send them (V12, prompts page).
- **Agents and loops:**
  - The `ToolLoopAgent` stops at 20 steps by default; set `stopWhen` for your own limit.
  - `prepareStep` can change settings per step.
  - `activeTools` and `toolChoice` narrow tools per phase without changing the definitions.
  - Use plain code instead of an agent when the path is fixed and mistakes are costly (V12, loop control and workflows pages).
- **Tools:**
  - The tool description and the schema's field descriptions are what the model reads.
  - `inputExamples` adds example inputs, natively on Anthropic and through middleware elsewhere.
  - Tool approvals and policy approvals gate calls in code.
  - Tool search loads definitions on demand.
  - `toolOrder` keeps the tool order stable for caching (V12).
- **Caching:** provider-specific cache settings go in `providerOptions` (V12).
- **Subagents:** a subagent is a tool that runs another agent. Its brief and its final summary are all that pass between parent and child (V12, subagents page).

## OpenAI Responses API and Agents SDK

- **Roles:**
  - OpenAI's chain of command ranks platform rules, then developer messages, then user messages (O7, O11).
  - Put stable instructions in a developer message at the start of the input.
  - On GPT-6.2, the top-level `instructions` parameter comes after the input and is never cached. Add a new developer message when something changes (O1, O13).
- **Caching:**
  - Keep the prefix, including tool definitions and their order, unchanged.
  - Narrow tools per turn with `allowed_tools` instead of removing them (O13, O14).
- **Tools:**
  - Use strict function schemas where possible (O5, O14).
  - Tool search groups tools; keep a group under about 10 (O14).
  - Structured Outputs enforce a response format, which works better than describing the format in the prompt (O3, O14).
- **Agents SDK:**
  - An agent's `instructions` can be a string or a function, for dynamic instructions.
  - Handoffs and guardrails are separate settings, and guardrails run as code (O8).
- **Skills:** on OpenAI's platform, skill text counts as user input, not system-level instructions (O15).
- **Retired products:** Agent Builder, hosted Evals and graders, reusable prompt objects, and the prompt optimizer shut down on 2026-11-30. Advice tied to them no longer applies (O12, O17).

## Claude API and Claude Agent SDK

- **System prompt:** the `system` parameter, outside the message list.
  - Mid-conversation system messages add operator-level text later in a session. Phrase them as facts, never put tool output in them, and give one-turn reminders an expiry (A16).
  - Instructions in user messages carry slightly less weight than system text (A25).
- **Caching:**
  - Cache breakpoints mark the stable prefix (A19).
  - On models with preserved thinking, changing the system prompt or tools mid-conversation invalidates earlier thinking (A17).
- **Tools:**
  - Tool search loads definitions on demand (A21).
  - Programmatic tool calling lets code filter results before the model sees them (A22).
  - `input_examples` covers format-sensitive parameters (A3, A26).
  - The memory tool stores memory as files (A24).
- **Refusals:** some prompts, such as asking for a running log of reasoning, can trigger refusals. Plan a fallback (A18).
- **Agent SDK:** you can use a preset system prompt, append to it, or replace it. Check how the SDK loads CLAUDE.md and project settings for the version you use (A25).

## Coding agents: AGENTS.md, CLAUDE.md, Codex, and Claude Code

- **Repository files:** coding agents load AGENTS.md or CLAUDE.md at the start of a session, and some load a folder's file only when they open a file there.
  - Keep the main file short, about 100 lines that point elsewhere (O19).
  - Move rules the agent keeps breaking into lint or CI checks whose messages explain the fix (O19).
  - Add a rule only after the same mistake happens twice (A15).
- **Index, don't explain.** In Vercel's evals, an 8 KB index in AGENTS.md that pointed to doc files beat a skill holding the same knowledge (V7).
- **Codex:** the skill catalog is capped at about 2% of the context window or 8,000 characters, and descriptions are shortened first (O15).
- **Claude Code:**
  - Hooks, deny rules, and permission settings enforce what must hold. CLAUDE.md, skills, and subagents shape what the model tends to do (A15, A37).
  - When emphasis in CLAUDE.md keeps failing, move the rule to a hook or shorten the file (A15).

## AI gateways

- **Fallbacks:** a gateway's fallbacks can quietly send a request to another vendor's model. The response records which model answered (`modelAttempts` in Vercel's AI Gateway), so check it when results look off (V14).
- **Caching:** some gateways need caching turned on for Anthropic models, or manual cache markers (V14).
- **Session affinity:** keeps a session on the same provider, which helps the cache (V14).
- **Preserved reasoning:** whether a gateway carries a model's earlier reasoning across calls as the provider's own API does is often undocumented. Check before adding per-turn system text that could discard it.
- **Schemas:** providers fill the same schema differently, and support for strict schemas varies. Normalize inputs in code (V12, V14).
