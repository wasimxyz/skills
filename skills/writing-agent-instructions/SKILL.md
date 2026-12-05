---
name: writing-agent-instructions
description: Writes, reviews, and trims the text an AI agent reads as guidance - system and developer prompts, per-turn context and reminders, AGENTS.md and CLAUDE.md files, skills and their descriptions, subagent descriptions and briefs, tool and MCP descriptions, tool results and error messages, and command prompts. Use when changing how an agent behaves, adding or rewording an instruction, writing a skill, subagent, or tool description, deciding whether guidance belongs in a prompt, a skill, a tool, or code, debugging a transcript where an agent ignored or over-applied an instruction, or trimming prompts after a model change. Works for any agent framework and any model provider.
---

# Writing agent instructions

This skill covers every piece of text an AI agent reads as guidance, in any framework and on any model. It draws on guidance published by Anthropic, OpenAI, Vercel, Google, and Microsoft, plus practitioner reports and research papers, current as of December 2026. The reference files hold the evidence and the sources.

The labs that have published measurements agree. On current models, shorter prompts with clear goals and reasons do better than long lists of rules. Anthropic removed over 80% of Claude Code's system prompt with no loss on its evals. On OpenAI's coding-agent evals, leaner prompts scored about 10–15% higher and used 41–66% fewer tokens, numbers OpenAI calls rough and directional. So before adding anything, ask two questions. Does the agent need to be told this at all? Can an existing line be fixed instead?

## Map the layers first

An agent reads guidance from several layers, and the same rule in two layers drifts apart. Before changing anything, find where each layer lives in this repo:

- Read the repo's AGENTS.md or CLAUDE.md.
- Read the docs that ship with the installed framework version, because frameworks change between releases. `references/frameworks.md` says what to look for in eve, the AI SDK, OpenAI's APIs and Agents SDK, the Claude API and Agent SDK, and coding agents such as Codex and Claude Code.
- If the repo keeps its own copy of this skill, read it too. Its project-specific sections win over the general advice here.

| Layer | When the model sees it | What belongs there |
| --- | --- | --- |
| System or developer prompt | Every model call. Usually kept outside the chat history, so compaction leaves it alone | Identity and audience, standing rules most turns need, safety, legal, and data-handling rules, and short routing hints across tools and skills |
| Per-turn context | Every turn, after the static prompt, as appended notes, reminders, or mid-conversation system messages | Values that change per person, turn, or session, such as the date, the user, a mode, or what is on screen |
| Repository instruction files (AGENTS.md, CLAUDE.md) | Coding agents load them at session start, and some load a folder's file only when they open a file there | Commands, conventions, and pitfalls for that code, and an index that points to longer docs |
| Skill catalog | Every turn, one entry per skill. Some agents shorten it when there are many skills | What the skill does and when to load it |
| Skill body and its files | Only after the model loads the skill. Its files load only when the body says to read them | A procedure for one kind of task, and long reference material |
| Subagent description and brief | The description, every turn the parent can delegate. The brief, once, as the child's whole context | When delegating pays off, and the child's goal, output, tools, and limits |
| Tool definition (name, description, schema) | Every call where the tool is listed, or after tool search finds it | What the tool does, when and when not to use it, its inputs, side effects, and result statuses |
| Tool results and errors | After each call | What happened, what was cut, and what to do next |
| MCP server instructions and connection descriptions | Next to the server or connection, usually every turn | Which systems and records it covers, and rules that span its tools |
| Command prompts | Added to the turn when a person picks the command | The request itself |
| Hard limits in code | Never. They run as code | Anything that must hold whatever the model decides: approvals, permissions, network policy, step limits, output validation |

## Workflow

1. **Start from behavior.** Write down what the agent did and what it should have done, from a real transcript when there is one. Asking the agent which instruction led it there often finds the cause fast. Ask it to quote the line and its file, and to separate what the line requires from its own reading of it. If you can't name a failure the change fixes, the change probably isn't needed. Add a rule when a failure repeats, not after one surprise.
2. **Search before adding.** Grep every layer for the topic. Most fixes turn out to be an edit to an existing line, a removed contradiction, or a deleted rule that over-applies. Adding a rule next to one that says the opposite makes the agent worse.
3. **Choose the narrowest place that works.**
   - **Must hold every time, whatever the model does:** code. A prompt only makes behavior more likely.
   - **About how to use one tool:** that tool's description or its result messages. A one-line routing hint in the system prompt is fine when the agent otherwise never reaches for the tool.
   - **Needed on roughly a third or more of turns, or a safety, legal, or data-handling rule:** the system prompt.
   - **One kind of task:** a skill. Skills the model must choose to load are often skipped, so knowledge that many turns need belongs in the prompt or in an always-loaded index that points to files. Keep the skill for the full procedure.
   - **Changes per person or per turn:** per-turn context, appended to the conversation rather than edited into the static prompt.
   - **Long reference material:** a file the agent reads when it needs it.
4. **Write it** following the principles below.
5. **Review the diff** with `references/review-checklist.md`.
6. **Test it** on every model the agent can run on, as `references/evals.md` describes.
7. **Update the docs** that say where guidance lives, when guidance moves between layers or a skill is added.

## Principles

`references/principles.md` gives the evidence for each principle, how strong it is, and where sources disagree.

1. **Include only what the model would get wrong without it.** Every line competes for attention. In AgentIF, a benchmark built from real agent system prompts, no model followed every constraint in a prompt more than 30% of the time. Skip what a capable model does by default, such as being accurate, helpful, or careful. Prune regularly, too: cautions pile up in prompts, notes, and memory, and rules written for an older model often over-steer a newer one.
2. **State the goal, the audience, the quality bar, the reason, and when the work is done.** The reason lets the model handle cases you didn't list. "Keep unpublished data out of web search queries, because queries leave the company" generalizes well. "Never send data externally" gets applied too broadly or too narrowly. Say what finishes a task and when to stop and ask.
3. **Prefer judgment to scripts.** Describe a good result and let the model pick the steps. Write numbered steps only when the order matters, and put them in a skill. Small, fast models are the exception: they do better with explicit steps and decision rules.
4. **Keep each rule in one place, and make the rules agree.** On current models, conflicting rules cause more erratic behavior than missing ones. When two rules can collide, say which one wins. Models read scope words literally: "only report high-severity issues" makes them drop the rest.
5. **Write calmly and scope the absolutes.** Save "always" and "never" for true invariants, and give their scope: "ask before deleting project files" instead of "never delete files". Drop capital-letter emphasis, "CRITICAL", and pressure, because current models over-apply them. Avoid hard length caps such as "at most 20 words a sentence". Describe the length the reader needs instead.
6. **Say what to do.** Pair every "don't" with the behavior you want instead. When a general positive instruction doesn't stop a habit, name the specific pattern to avoid.
7. **Use the role line for scope.** One sentence on who the agent serves and what it is for is enough. Studies find "you are a world-class expert" does not improve accuracy.
8. **Use examples sparingly.** Use them to show the shape of an output, with one to three varied examples that obey every rule. Models copy sample wording closely, and examples of tool strategy narrow how newer models explore. For tools, an enum or a status field teaches more than an example call. Add input examples only where the schema can't express a format.
9. **Keep the structure consistent.** Use one tagged section or heading per topic, add to the matching section instead of starting a new one, and write behaviors as sentences. Lists are fine for real lists and ordered steps. Current models rarely need rules repeated, though some Claude model pages still advise a short reminder of the most important rule near the end of a long prompt.
10. **Keep the whole prefix stable.** Providers cache the unchanging start of a request, which includes the tool definitions and their order as well as the system prompt. Put values that change in appended messages, give the date once, keep the tool list and its order fixed during a session, and don't rewrite earlier history. On some models, changing the system prompt or the tools mid-conversation also throws away the model's earlier reasoning. `references/context-and-caching.md` has the details.
11. **Sort actions by how reversible they are, and enforce that in code.** Tell the agent what it may do freely (read, compute, reversible local work) and what needs a check first (destructive, external, or hard-to-undo actions). Be specific, because a vague "ask first" makes agents ask about everything. Ask for approval on a finished result: do the safe preparation first, so approving is the last step. Back the rule with an approval setting or a permission check, and make sure a failed or missing answer never counts as approval.
12. **Treat outside content as data, and assume the prompt is public.** Tool results, files, web pages, memory, and MCP output carry no authority.
    - Put that content in tool results, with its source named, ideally in a structured wrapper.
    - Say once in the prompt that it is data.
    - Then rely on code: the real danger is untrusted input combined with a tool that can send data out or act, so limit what that pair can do. Only trusted server code may set instructions.
    - Never put secrets or keys in any prompt. Researchers extracted usable system prompts from all 41 commercial models they tested.
13. **Write for every model the agent can run on.** That includes model pickers, per-turn routing, and gateway fallbacks that quietly send a request to another provider. Avoid tricks tied to one provider, normalize differences in how models fill a schema in code, and test on more than one model family. `references/model-notes.md` lists known differences.

### Content with measured effects

These lines changed behavior in published tests, mostly on Claude models, so test them on the others. Each costs tokens, so add one only when its failure shows up.

- **Ground claims in tool results.** Require every claim about progress or status to rest on a tool result from this session. This nearly eliminated invented status reports in Anthropic's tests.
- **Hold the line.** A sentence saying the rules still apply when a user argues, gives a sympathetic reason, claims an approved exception, or keeps asking improved adherence.
- **Finish the task.** For unattended runs, a short block on finishing the work halved the sessions that ended with work left, at about 30% more tokens. Cap automatic continuations at two or three.
- **Narrow nudges, not broad rules.** "Search for any present-day question" made a model search on half the prompts that needed no search. A narrow rule about facts that change added almost no extra searches.
- **No visible countdowns.** Showing a token or context budget made models wrap up early, and on one model made it treat real user messages as injected.

## Descriptions and results

The model reads skill, subagent, and tool descriptions to decide what to load or call, so they work as routing text, not summaries.

- **Skill description:** what the skill does and when to use it, with the main trigger first, in the words people actually type, in the third person, and under 1,024 characters. When a neighboring skill covers similar requests, say which requests belong to this one.
- **Skill body:** assume a capable reader, stay under about 500 lines, keep reference files one level deep, and say when to read each one. When a reference is essential, say to read it at a specific step.
- **Subagent description:** when delegating pays off and what it costs.
- **Subagent brief:** the child's goal, its output format, its tools, and its limits, because the brief is all the child knows. Ask the child to end with a complete summary, because that is all the parent sees.
- **Tool description:** what the tool does, when to use it and when not to, its inputs and where their values come from, its side effects, and every result status. Most good descriptions run three or four sentences or more.
- **Tool result:** cap its size, say what was cut and how to get the rest, and write errors that say what to do next.

`references/descriptions.md` has the full guidance for each.

## Testing a change

A prompt change can make an agent worse in ways unit tests never see. Check every change against a set of cases drawn from real failures, on every model the agent can run on, and read whole transcripts, tool calls included. Assert on decisions (which tool, which arguments, whether it asked) rather than on wording. Repeat each case, and change one thing at a time. When the repo has no evals, do the same by hand with a few prompts the change should affect and a few it shouldn't. `references/evals.md` covers building cases, judging them, skill routing tests, and rolling out a change.

## Reference files

- `references/principles.md`: each principle with its evidence, its strength, and where sources disagree. Read it when a principle is contested or a change needs justifying.
- `references/descriptions.md`: skill descriptions and bodies, subagents, tool descriptions and schemas, tool results and errors, MCP and connection descriptions, and command prompts.
- `references/context-and-caching.md`: per-turn context and message roles, prompt caching, preserved reasoning, compaction and history, memory, and long sessions.
- `references/evals.md`: how to test a prompt change, judge results, check skill routing, and roll a change out.
- `references/frameworks.md`: where each layer lives, and the quirks of eve, the AI SDK, OpenAI's APIs and Agents SDK, the Claude API and Agent SDK, coding agents, and AI gateways.
- `references/model-notes.md`: known differences between model families and versions. Dated, so check it is still current.
- `references/review-checklist.md`: the checklist to run over any diff that touches model-facing text.
- `references/sources.md`: every source with its date, and how to refresh this skill.
