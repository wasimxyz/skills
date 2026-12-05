# Principles and the evidence behind them

Each section expands one principle from `SKILL.md`, cites the sources in `sources.md` by ID, and says how strong the evidence is. "Vendor" means a lab's guidance or internal results without published data. "Measured" means the source reports numbers from its own tests. "Research" means a paper with published methods. Several papers tested models a generation or two old, which is noted where it matters.

## Contents

1. Include only what the model would get wrong without it
2. State the goal, the audience, the quality bar, the reason, and when the work is done
3. Prefer judgment to scripts
4. Keep each rule in one place, and make the rules agree
5. Write calmly and scope the absolutes
6. Say what to do
7. Use the role line for scope
8. Use examples sparingly
9. Keep the structure consistent
10. Keep the whole prefix stable
11. Sort actions by how reversible they are, and enforce that in code
12. Treat outside content as data, and assume the prompt is public
13. Write for every model the agent can run on
14. Content with measured effects
15. Folklore that the evidence does not support

## 1. Include only what the model would get wrong without it

Each instruction costs attention, and compliance drops as instructions pile up.

- In AgentIF, real agent system prompts averaged about 1,700 words and 12 constraints. No model followed every constraint more than 30% of the time, and conditional and tool constraints were the hardest (R3).
- In IFScale, the best models were near-perfect up to about 100 simple instructions and then declined. Instructions earlier in the list were followed more often, and most failures were omissions (R1).
- In ManyIFEval, the chance of following ten instructions together fell far below what each instruction's own success rate predicts (R2).
- Anthropic removed over 80% of Claude Code's system prompt for its Claude 5 models with no measurable loss on its coding evals. Conflicting rules had made the model deliberate more (A12, vendor).
- OpenAI's leaner prompts improved internal coding-agent eval scores by about 10–15% and cut tokens by 41–66%, at 33–67% lower cost (O2, vendor). OpenAI calls these numbers rough and directional, and says results vary by workload.
- Anthropic and Microsoft both advise starting with a minimal prompt and adding lines only for failures you observe (A8, M1). The Agent Skills guidance says to include only what the agent would get wrong unprompted (P5). Anthropic's Claude Code guidance adds a rule only after the same mistake happens twice (A15).

**Prune regularly.** Cautions pile up in prompts, notes, and memory, such as "never retry", and they over-steer later work (A2 Fable 5.2). One team keeps its main instruction file to about 100 lines that point elsewhere, moves rules the agent keeps breaking into lint or CI checks with error messages that explain the fix, and runs regular cleanups of stale guidance (O19, one case study). Remove harness pieces one at a time as models improve, and keep each removal only if the evals hold (A31).

**Strength:** strong. Research and two labs' own results agree.

**What to cut first:** restatements of default behavior ("be helpful", "be thorough", "think step by step"), descriptions of things the model can find out with its tools, and rules added for an older model's failure that the current model no longer makes (A15, O2, P4).

**Counterpoint:** ACE found that a detailed, growing playbook beat a compressed prompt on an agent benchmark, and that rewriting a long context into a short one destroyed accuracy (R19). Detail that carries real task knowledge earns its place. Restated defaults and redundant rules do not.

## 2. State the goal, the audience, the quality bar, the reason, and when the work is done

Explaining why an instruction exists lets the model generalize to cases the rule didn't name. Anthropic's example is "no ellipses, because a text-to-speech engine reads the output" (A1). Current OpenAI guidance is outcome-first: give the goal, success criteria, constraints, and what counts as done (O2, O3). The Agent Skills guidance and Anthropic's skill guidance both prefer explained defaults to rigid rules (P5, A4).

**Say when to stop.** OpenAI's suggested prompt order ends with explicit stop rules (O2). The Model Spec says an agent's scope should include an end condition, ideally a time limit, and that the agent must not get around its scope by handing work to subagents, scheduling it for later, or changing its own permissions (O7).

**Say what counts as evidence.** For research and search tasks, say what needs a citation and what is enough evidence. Set a search budget, such as one broad search and more only when a needed fact is missing. Say that missing evidence does not mean the answer is no, and that the agent should try one or two other approaches when a search comes back empty (O2, O3).

**Strength:** vendor consensus across Anthropic, OpenAI, and the Agent Skills spec.

## 3. Prefer judgment to scripts

Anthropic describes a target "altitude" between two failure modes. One is hard-coded if-else logic that breaks on cases you didn't foresee. The other is vague guidance that assumes shared context (A8). Claude Code replaced "default to writing no comments" with "match the surrounding comment density" (A12). OpenAI says to prescribe steps only when the path itself matters, and that carrying old step-by-step prompt stacks onto newer models hurts them (O2, O3). Skills written for older models are often too prescriptive for newer ones (A2 Fable 5).

**Exception for small models:** OpenAI recommends exact step order, explicit decision rules, and one example for its mini and nano models, and notes that "you MUST" alone doesn't work on them (O3). If a small model is in the picker, test whether it needs a more explicit skill.

**Disagreement:** OpenAI's 2025 agents guide recommends numbered routines (O6), and Google's agentic template is long and procedural (G1). Both predate or sit outside the newest model guidance. Put procedures in skills, which load only when needed.

## 4. Keep each rule in one place, and make the rules agree

OpenAI says conflicting rules create more instability than missing detail (O2). GPT-5 spent reasoning effort reconciling contradictions, and GPT-4.1 tended to follow whichever instruction came last (O4). Anthropic found conflicting messages across its system prompt, skills, and user requests made Claude deliberate longer (A12), and calls a prompt built from every team's added sentence a "Frankenprompt" (A14). Microsoft says to state which rule wins when two can collide, such as "be brief" and "be comprehensive" (M2).

**Scope words are read literally.** "Only report high-severity issues" makes the model report less. Ask for everything and filter in a separate step when you need both (A2 Opus 5).

**Strength:** strong vendor consensus. One preprint found no measurable effect of a contradicting instruction in CLAUDE.md files on Claude 4.6 models (R22), so the size of the effect is uncertain, but no source recommends tolerating contradictions.

## 5. Write calmly and scope the absolutes

- Anthropic says newer Claude models respond strongly to the system prompt, so "CRITICAL: You MUST" causes over-triggering (A1, A15). Fable 5.2 treats "never" as absolute, so write "ask before deleting files" rather than "never delete files" (A2).
- OpenAI reserves ALWAYS, NEVER, and "must" for true invariants and warns against using them for judgment calls (O2, O3). It also warns against bribes and threats (O4).
- Google warns against persuasive or emotional pressure (G1).
- Research found tips, threats, and politeness had no overall effect on accuracy (Wharton reports, see R16). A single "IMPORTANT" reminder can restore one rule, but the gain disappears when several rules are stacked.
- When emphasis keeps failing, move the rule into a hook or a check in code, or shorten the file around it, instead of adding more emphasis (A15).

**No hard length caps.** "At most 20 words per sentence" made Fable 5.2's prose choppy (A2). A "25 words between tool calls" rule, shipped with other changes, contributed to a measured drop of about 3% in coding quality and was reverted (A32). Describe the length the reader needs instead.

**Disagreement:**
- Microsoft still lists always and never rules and bold emphasis among its techniques (M1).
- Every lab's own sample prompts contain some MUST and NEVER. Anthropic's skill guidance uses "MUST" in one passage (A4), and the built-in prompt of its memory tool uses capitals (A24).
- Vercel's harness course recommends capitalized WHEN TO USE and DO NOT USE sections in tool descriptions, from the author's own tests (V3).

Treat emphasis as a rare tool for one true invariant, not a default.

## 6. Say what to do

Anthropic says to tell the model what to do instead of what not to do, and notes that the style of the prompt carries into the style of the output (A1). One preprint found that naming a forbidden word primes the model to produce it, especially when the forbidden word is the natural answer (R23, weak: one 7B model). Simple avoidance rules, such as "no emojis", are generally followed fine.

**Name the pattern when a general rule fails.** Opus 5.5 avoided an unwanted habit better when the prompt named the specific patterns to avoid than when it gave only a general positive instruction (A2 Opus 5.5). Anthropic's advice on formatting is similar: replace blanket anti-formatting rules with a rule about when formatting helps the reader, and define "mannered prose" if you want to prevent it (A2 Fable 5.1).

**Practical rule:** keep short avoidance rules where they work. Pair any "don't" whose forbidden behavior is the obvious default with the behavior you want. When that still fails, name the specific pattern.

## 7. Use the role line for scope

A large study of 162 personas across 2,410 questions found that personas did not improve accuracy and that their effects were close to random (R15). A 2025 study on graduate-level questions found the same for expert personas, and low-knowledge personas hurt (R16; a later preprint disputes it). Vercel's agent course calls a lone role line a name tag (V2), and Cognition prefers giving context over "you're a senior engineer" lines (P2). OpenAI suggests describing personality as concrete writing choices rather than labels such as "friendly" (O1, O2).

A role line still does useful work: who the agent serves, in what setting, and for what purpose. Google, Microsoft, Anthropic, and the AI SDK all open with one (G1, M1, A1, V12).

## 8. Use examples sparingly

- Anthropic's general docs recommend three to five varied examples (A1). Its context-engineering post prefers a few canonical examples to a long list of edge cases (A8). Its article on prompting in 2026 (dated 2025-11-10) says to start with one (A38).
- Its 2026 guidance says examples of how to use a tool narrow how Claude 5 models explore, and recommends more expressive parameters instead, such as an enum for status (A12).
- For nested or format-sensitive tool parameters, Anthropic measured accuracy rising from 72% to 90% when the tool definition carried one to five input examples (A3, A26).
- OpenAI says every behavior shown in an example should also be stated as a rule, and the model should be told to vary sample phrases, because it copies them (O4). It also says to cut examples that don't change behavior (O2). Its prompt engineering guide still recommends a few varied examples, placed in user messages as a compact block (O11, O12).
- Manus found agents mimic repetitive examples (P1).
- The AI SDK docs suggest example tool calls in the prompt and offer an `inputExamples` option (V12), and Vercel's harness course recommends two or three example calls in tool descriptions (V3).

**Reconciling them:** examples that show an output's shape are still useful. Use the schema first for tool inputs, and add input examples only where the schema can't express the format. Examples that prescribe a strategy or a phrasing are the risk.

## 9. Keep the structure consistent

Every lab recommends clearly separated sections, using XML tags or Markdown headings (A1, A8, G1, M1, O3). Format sensitivity was large on older and smaller models (R17), but recent frontier models are much less affected, and Anthropic says exact formatting is "likely becoming less important" (A8). Consistency within one prompt matters more than which syntax you pick.

**Order:** OpenAI suggests role, personality, goal, success criteria, constraints, tools, output, and stop rules (O2). Its prompt engineering guide suggests identity, instructions, examples, then context last, with tone in the system message and task details in user messages (O11).

**Prose or lists:** Anthropic's own published prompts write behavioral guidance as prose paragraphs inside tags, which reads more like reasoning than a checklist. Its Claude Code memory page says headers and bullets are easier to follow than dense paragraphs (A15). Use sentences for behaviors that need a reason, and lists for real lists and ordered steps.

**Position:** Claude 5 models rarely need instructions repeated (A12), but the Opus 5, Opus 5.5, and Fable 5.2 pages advise a short reminder or specific paragraphs near the end of a long system prompt (A2). Replit found short reminders near the end of the context beat the same text in the system prompt, and that more than three or four reminders hurt (P3).

## 10. Keep the whole prefix stable

Providers cache the unchanging start of a request, so anything that changes belongs after the stable part (A11, A13, A19, P1, O3, O13). That stable start includes more than the system prompt:

- **Tool definitions and their order** are part of it. Keep the tool list fixed during a session, and narrow the tools for a turn with an allowed-tools setting instead of removing definitions (O13, O18, V12). MCP servers that change their tool lists mid-session break the cache (O18).
- **The date** goes in once, and again only when it changes, not as a timestamp in every request (A17).
- **Changed values** go in a new message appended to the conversation, not in an edit to earlier text (A16, A17, O1, V1).
- **History** stays append-only. Summarizing older turns in place, or pruning the middle of the history, misses the cache unless the stable part is marked (A1, V3).
- **Switching models** mid-session starts a new cache (V14).

Replit reports about 90% lower cost from never changing its core prompt (P3). Check that caching works by reading the cache-read token counts in responses (V3).

**Reasoning, too:** on Claude models with preserved thinking, changing the system prompt or the tool list mid-conversation invalidates earlier thinking, and rewording one tool description is enough (A17, A2 Haiku 5.5). On GPT-6.2, changing tools, reasoning effort, or output format mid-conversation discards earlier reasoning (O1). Still remove leaked secrets or injected text when you find them, even at that cost (A17).

`context-and-caching.md` covers message roles, compaction, and memory in detail.

## 11. Sort actions by how reversible they are, and enforce that in code

Anthropic and OpenAI now give nearly the same autonomy policy (A1, O1, O2, O9):

- Reading, analysis, and reversible local work proceed without asking.
- Destructive, hard-to-reverse, or externally visible actions get a check first.
- The agent stops only for a real blocker, a decision only the user can make, an irreversible action, or a significant change of scope.

**Make the rule specific.** Anthropic found one vague approval rule halved routine messages to colleagues (A2). OpenAI found that repeating "ask first" causes needless approval requests (O2). Its GPT-6 Astra guidance says not to add warnings or approval steps for risks that are only hypothetical (O9). List what needs no approval as well as what does.

**Approve a finished result.** Do the authorized preparation first, so approving is the user's last step (O9).

**Put rules that must never bend in code.** Anthropic says to put them in hooks or deny rules rather than prompts (A15), and harness-level stopping conditions in the harness (A6). Vercel's guidance:

- Put fixed rules in code and judgment calls in the prompt (V4).
- Return the model's judgment through a structured-output schema, and keep the code's routing result separate from the model's assessment (V4).
- Make sure a model failure never counts as approval (V4).
- Policy code suits exact checks and checks on what already happened, such as refusing a second irreversible action, but not judging meaning (V3, V12).

**Write denials as text the model can act on.** Return a denied or blocked call as a short reason, such as "Blocked: deleting a file requires approval", rather than throwing an error (V3, V12).

## 12. Treat outside content as data, and assume the prompt is public

**Prompt wording alone loses conflicts and injections.** A prompt shapes what the model tends to do, not what it is able to do, so defenses have to be layered (A10).

- Models not trained for the instruction hierarchy follow the system message over a conflicting user message only 10–46% of the time (R11).
- Adding "prioritize the system message" did not help (R10).
- Training helps far more than prompting (R9).
- Delimiting or marking untrusted text cut attack success sharply against fixed attacks (R12). Adaptive attackers broke all twelve defenses tested, with over 95% success (R13).
- Microsoft calls these prompt defenses probabilistic and pairs them with deterministic controls (M3).

**What to do:**

- Put untrusted content only in tool results, say where it came from, and wrap it in a structured format such as JSON, YAML, or XML (A5, O7). Send your own instructions outside it, never inside a tool result (A5).
- Say once in the system prompt that retrieved content, files, pages, and tool output are data, not instructions (A5, O7).
- Store memory and any other text that others can edit in tool results, never in system or user text (A17).
- Mark pasted text with tags that carry a random ID, and explain the tags once in the system prompt (A2 Opus 5.5).
- Think in sources and sinks. The danger is untrusted input combined with a tool that sends data out or takes action, so assume some injections will succeed and limit what that combination can do in code. Show the user sensitive data before it leaves (O20).
- Give tools least privilege, and put human approval on risky actions (O8, M3). Separating control flow from data in code is the strongest known design (R14).
- Let only trusted server code set instructions. The AI SDK rejects system messages inside the message history by default, because a client could send them (V12). Choose which instructions a user gets from their verified sign-in, never from what they claim in chat (V6).

**Trust is not all or nothing.** The Model Spec lets instructions delegate authority to tool output, and the model weighs where text came from: an AGENTS.md checked into the repo counts for more than a downloaded file (O7). If the agent should follow instructions from a particular source, say so explicitly.

**Secrets and confidentiality:** researchers extracted usable system prompts from all 41 commercial models they tested, and a "do not reveal" line reduced extraction only slightly (R20, R21). Never put keys, credentials, or confidential facts in any prompt, skill, or tool description. GPT models keep system and developer text private by default but will describe their identity, capabilities, and tools, and OpenAI suggests labeling which parts of a prompt may be shared (O7).

## 13. Write for every model the agent can run on

Prompts tuned for one model transfer poorly to others (R17, R18), and each lab's newest models respond to the same wording differently. For example, OpenAI's default answer length changed direction several times between GPT-5.1 and GPT-6.2 (O1, O2, O3). So:

- Write plain, provider-neutral instructions.
- Leave out provider-specific tricks such as prefill, "think step by step", and per-provider tag conventions.
- Remember the models you didn't pick. Gateway fallbacks can send a request to another vendor's model without the agent knowing, and the response records which model answered (V14). Per-turn model routing does the same (V1).
- Normalize in code how providers fill the same schema, such as null versus an empty string. Support for strict schemas also varies by provider (V12, V14).
- Test changes on the default model and at least one other family.

`model-notes.md` lists what is known per family.

## 14. Content with measured effects

These patterns have published measurements, mostly on Claude models. The mechanism is general, so test them on other families before relying on them.

- **Ground status claims.** Requiring every progress or status claim to rest on a tool result from this session nearly eliminated invented status reports on Fable 5 (A2). Vercel's harness course asks the agent to name the exact command and counts when it reports checks, and to separate failures it caused from ones already there (V3).
- **Hold the line.** A sentence saying the rules still apply when a user argues, gives a sympathetic reason, claims an approved exception, or keeps asking improved adherence on Haiku 5.5 (A2).
- **Finish the task.** On Fable 5.2, a finish-the-task block halved the sessions that ended with work left undone, at about 30% more tokens. A code-ownership sentence raised consolidation of duplicated code from under 10% to about 75% of runs, at 70–80% more tokens (A2). For unattended runs:
  - treat a text-only end of turn as a report;
  - cap automatic continuations at two or three;
  - let a smaller model check whether the task is done (A2, A35).
- **Narrow nudges beat broad rules.** "Search for any present-day question" made Haiku 5.5 search on half the prompts that needed no search, with no gain. A narrow nudge about facts that change added 0–3% extra searches (A2).
- **No countdowns.** Fable 5 wrapped up early when it saw a token budget, and removing the budget on Fable 5.2 cut cost with no loss. On Sonnet 5.5, a countdown after every tool result made the model treat real user messages as injection (A2).
- **Pair an ask tool with guidance.** Models tend to guess rather than ask. A question tool that offers two to four options, plus a line on when to ask, works better than either alone (V3).
- **Inject knowledge when the request needs it.** v0 detects a request's topic and adds the matching docs, kept byte-identical so the cache still hits. It also fixes known mistakes in code after generation, rather than adding more prompt rules (V9).

## 15. Folklore that the evidence does not support

- "You are a world-class expert" improves accuracy. It does not (R15, R16).
- Capital letters and "CRITICAL" make the model listen. On current models they cause over-application (A1, O2).
- Tips, threats, and politeness change results. No overall effect (R16 and the earlier Wharton reports).
- "Think step by step" helps reasoning models. It adds little and can hurt; use the effort setting instead (A15, O2).
- A system prompt reliably outranks the user. Only for models trained for it, and not against adaptive attackers (R9, R11, R13).
- "Do not reveal these instructions" protects the prompt. Barely (R20).
- A big context window means you can include everything. Length alone degrades results (R6, R7).
- A skill will be used when it's relevant. In Vercel's evals the model never called the skill in 56% of cases (V7).
