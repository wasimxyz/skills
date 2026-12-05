# Descriptions, briefs, and results

Skill, subagent, and tool descriptions carry most of an agent's situational guidance, and tool results are instructions too, because the model reads what they say. Source IDs refer to `sources.md`.

## Contents

- Skill descriptions
- Skill bodies
- Subagents
- Tool descriptions
- Tool schemas and names
- How many tools
- Tool results and errors
- MCP server and connection descriptions
- Command prompts

## Skill descriptions

Most frameworks list every skill's name and description in the model's context. The model decides from that entry alone whether to load the skill, so a description that reads like a summary gets skipped. Write it as the situations that should trigger the skill (A4, P5, V1).

- **Say what it does and when to use it.** Put the main trigger in the first clause, then list the requests that should load it. Leave out how it works inside; the body covers that (A4).
- **Use the words people type,** such as "make this plot match our style" or "save this figure for print".
- **Write in the third person,** such as "Answers a research question by…" or "Use when…". Descriptions are inserted into the system prompt, where "I can help you" reads oddly (A4).
- **Name the boundary when a neighboring skill is close.** If two skills could both match a request, each description should say which requests belong to it. Saying when the skill should not trigger helps too (O15).
- **Keep it short.** The Agent Skills standard caps a description at 1,024 characters (P5), and Claude's platform uses the same cap (A4). Some agents shorten the catalog when it grows: Codex limits it to about 2% of the context window or 8,000 characters and cuts descriptions first (O15). Put the trigger first so it survives the cut.
- **Follow the naming rules.** Lowercase letters, digits, and hyphens, at most 64 characters, keep a skill portable (P5). Some frameworks take the name from the folder or file, and ignore a `name` field (V1). Claude's platform also rejects names that contain "anthropic" or "claude" (A4).
- **Keep copies in step.** If the app keeps a second copy of a description, for a menu or a registry, update it with the one the model reads.

**Skills often go unused.** In Vercel's Next.js evals, the model never called the skill in 56% of cases. The pass rate was 53% with the skill as written, the same as with no docs. With an explicit instruction to use it, the rate rose to 79%. An 8 KB index in AGENTS.md that pointed to doc files reached 100%. "Explore the project first, then use the skill" also beat "You MUST invoke the skill" (V7, measured on one suite). So put knowledge the model needs on many turns in an always-loaded index or in the prompt, keep skills for procedures, and test that the skill actually loads.

**Where skill text sits.** On OpenAI's platform, skill text counts as user input, not system-level instructions (O15). On Claude, instructions in user messages carry slightly less weight than system-prompt text (A25). A skill can't override the system prompt, so put rules that must win in the system prompt or in code.

## Skill bodies

- **Assume a capable reader.** Explain only what the model wouldn't know: the organization's systems, conventions, judgment calls, and failure modes (A4, A12). Skills written for older models are often too prescriptive for newer ones (A2 Fable 5).
- **Stay under about 500 lines.** Move long material into reference files and say in the body when to read each one. When a reference is essential, say to read it at a specific step, not just that it exists. Keep references one level deep, so no reference points to another (A4, P5).
- **Add a table of contents** to any reference file over 100 lines, because the model may preview only the top of a file (A4).
- **Match freedom to fragility.**
  - Where any reasonable approach works, give the goal and the quality bar.
  - Where one exact sequence matters, give exact steps or code to copy.
  - Use validate, fix, and repeat loops for tasks with a checkable result (A4).
- **Say whether each bundled script should be run or read** (A4).
- **Give a default instead of a menu.** Name one approach, and mention alternatives only when they apply (P5).
- **Include output templates** when the format matters.
- **Keep terminology consistent** within a skill and with the system prompt (A4).
- **Use fully qualified tool names** for MCP tools, because several servers can share a short name (A4).
- **Avoid dated facts.** If a skill must mention something time-bound, put it in a clearly labeled section that is easy to update (A4).
- **Know what a skill can't do.** In most frameworks, loading a skill adds instructions, never tools (V1). If the procedure needs a new capability, add a tool.
- **Write short pointers rather than itineraries,** and remember every model that will read the skill (O10).
- **Review third-party skills before installing them,** including every bundled script and any instruction to reach the network (A28, V16).

**System prompt or skill?** Anthropic's rule of thumb is to put guidance relevant to roughly a third or more of requests in the system prompt, along with any safety, legal, or data-handling rule, and the rest in skills (A13). Weigh that against how often skills go unloaded (V7). A skill with a broad description either costs a load on ordinary turns or gets skipped.

## Subagents

A subagent's description is routing text for the parent, and its brief is the child's whole context.

- **Description:** say when delegating pays off and what it costs. A longer description that focused on cost halved the number of subagents Fable 5.2 started (A2). Claude models such as Opus 5 and Fable 5 tend to over-delegate, and GPT-6 Astra tends to under-delegate (A2, O9).
- **When to delegate:** use subagents for independent, bounded work, and keep one agent when steps depend on each other (O16, A29, P2). Don't delegate what the parent could finish in a few steps (V3).
- **Brief:** state the objective, the output format, which tools to use, and the boundaries (A29). The child sees only the message it is sent, so include the goal, the steps that matter, the limits, and how to check the result (V1, V12).
- **Ending:** ask the child to end with a complete summary, because that is all the parent sees (V1, V12).
- **Tools:** give explorer subagents fewer tools, and let only the parent ask the user questions (V3).
- **Safety:** delegating does not create an approval check (V1). The agent must not use subagents to get around its scope or permissions (O7).

## Tool descriptions

The description is the most important factor in whether a tool gets used correctly (A3). A good description covers, in three or four sentences or more (A3):

1. What the tool does and what it returns, including the fields and types the result holds (A22).
2. When to use it, and when to use a different tool instead.
3. What each input means, including formats and where to get IDs. For example: "pass the `fileId` returned by `list_files`".
4. Side effects, and whether the call is safe to retry.
5. Every result status and what each one means.

Apply the intern test: could a new colleague use the tool correctly from what the model sees alone (O5)? Sources: A3, A7, O3, O5.

**Put tool guidance in the tool, and route in the prompt.** How to use a tool belongs in its description. Repeating it in the system prompt costs tokens every turn and lets the two drift apart (A12, O3). The system prompt should cover routing across tools and systems, and a one-line hint is fine where the agent otherwise never reaches for a tool (A2 Fable 5, A2 Opus 5.5, A21).

**Disagreement:**
- OpenAI's function-calling guide still says to use the system prompt to describe when to use each function (O5). Its newer guidance splits the work: per-tool guidance in the description, and routing that depends on context in the system prompt (O2).
- Vercel's Agent Academy repeats tool preferences in both places on purpose (V2). It also recommends capitalized WHEN TO USE and DO NOT USE sections with example calls (V3), from the author's own tests.
- Anthropic and OpenAI's newer pages don't support either practice.

## Tool schemas and names

- **Design the schema to teach.** Enums, required fields, and narrow types prevent misuse better than prose, and work better than usage examples on newer models (A12, O5, A6). Use strict schemas where the provider supports them (O5, O14). Add one to five input examples only for nested or format-sensitive parameters the schema can't express (A3, A26).
- **Don't ask the model for values the code already has,** such as the user, the project, or the session (O5).
- **Merge operations that are always used together.** Combine functions that are always called one after another (O5), or fold related operations into one tool with an `action` parameter (A3).
- **Name tools by service,** such as `github_create_issue` (A3). Names close to ones the model was trained on, such as `apply_patch` or `shell`, help OpenAI models (O21).
- **Name parameters without ambiguity,** such as `user_id` rather than `user` (A7).
- **Offer a `response_format` enum** (concise or detailed) when results can be long. In A7's example, a concise result used 72 tokens against 206 (A7).
- **Return stable, meaningful IDs.** Resolve UUIDs to names or short IDs where you can; this reduced hallucinated IDs (A3, A7).
- **Annotate MCP tools** that are destructive or reach the outside world, so clients can ask before running them (A7).
- **Tolerate near misses.** Accept a tool name with the wrong case, or return an error that gives the exact expected name. Repeated invalid calls usually mean the description needs more detail (A2 Sonnet 5.5, A23).

## How many tools

Overlapping tools confuse selection more than a large count does (O6, A7). The suggested limits differ:

- Anthropic: tool choice degrades past roughly 30–50 tools. Tool search is worth it at 10 or more tools, or 10k or more tokens of definitions. Keep the three to five most-used tools always loaded, and Opus 4's accuracy rose from 49% to 74% with tool search (A21, A26).
- OpenAI: fewer than about 20 tools available at the start of a turn, and fewer than 10 per tool-search group (O5, O14).
- The AI SDK docs: 5 or fewer (V12).

A few general tools can also beat many custom ones. When Vercel's d0 agent dropped from about 17 tools to files and a shell, it ran 3.5 times faster, used 37% fewer tokens, and succeeded on 5 of 5 queries instead of 4 (V8, a very small sample).

**With tool search or deferred tools:**
- Put task keywords in the descriptions, so a search finds them.
- Name the tool categories in one line of the system prompt (A21).
- Check that loading a definition mid-run doesn't break the cache (`context-and-caching.md`).

## Tool results and errors

The model reads what a tool returns, so result messages are instructions too.

- **Make errors actionable.** Say what went wrong and what to do next. A not-found error, for example, should name the tool that lists valid IDs (A7).
- **Return high-signal fields only.** Leave out internal IDs and raw blobs the model doesn't need (A7).
- **Filter large results in code** before the model sees them. One workflow went from 150k to 2k tokens. Programmatic tool calling gained 11% and used 24% fewer input tokens on research benchmarks (A22, A26, A27).
- **Cap every result.** Say what was cut and how to get the rest, and steer toward a narrower search (A7, V3). Keep the start and the end, because build and test errors sit at the end (O21, V3). Write very large results to a file and return its path (V1). A cut the model can't see is worse than no cut (V3).
- **Return something for every call.** A function with no return value should still return a success or failure string (O5). Return a denied or blocked call as a reason the model can act on, not a thrown error (V3, V12).
- **Keep your instructions out of third-party content.** Your tool's own guidance belongs in its description. Text the tool passes through from outside systems, such as web pages, documents, or MCP results, is data, so label it as data and name its source (A5).

## MCP server and connection descriptions

Agents show each server's or connection's description next to its name, and it is the main signal the model uses to decide which one to search (V1). List the kinds of records the system holds in the words people use. For example: "CRM: accounts, contacts, deals, and call notes. Not support tickets." Put routing rules that span several systems in the system prompt.

MCP servers can also send instructions of their own. Keep them to rules that span the server's tools, and remember that a server whose tool list changes mid-session breaks the client's cache (O18).

## Command prompts

A command's prompt is added to the turn when a person picks it, usually as user-role text, which carries slightly less weight than system text on Claude (A25). Write it as a complete, specific request: which system to use, what to compute, and what shape the output should take. It runs with whatever model the person picked, so avoid anything provider-specific. Hiding a command in a menu is not an access check. Put the real check where the command's work happens.
