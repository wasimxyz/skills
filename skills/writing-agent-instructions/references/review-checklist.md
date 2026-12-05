# Review checklist for model-facing text

Run this over any diff that touches a system or developer prompt, per-turn context, an AGENTS.md or CLAUDE.md file, a skill, a subagent description or brief, a tool or MCP description, a tool result message, or a command prompt. A "no" is not automatically a blocker, but it needs a reason.

## Purpose

- [ ] The change fixes a behavior you can name, ideally one seen in a transcript, and one that has happened more than once.
- [ ] You searched every layer for existing text on the topic. The change edits or removes that text where possible, instead of adding next to it.
- [ ] If the text got longer, each added line is something the model would get wrong without it.

## Placement

- [ ] Anything that must always hold is enforced in code (approval, permission check, network policy, step limit). The prompt explains it but does not carry it alone, and a failed or missing answer never counts as approval.
- [ ] How to use a specific tool lives in that tool's description or result messages. The system prompt has at most a one-line routing hint.
- [ ] Guidance needed for only some kinds of task lives in a skill. Knowledge most turns need is in the prompt or an always-loaded index, not only in a skill that may not load.
- [ ] Values that change per person or turn are appended as per-turn context, not edited into the static prompt.
- [ ] Nothing pasted into a prompt would be better as a file the model reads when needed.

## Content

- [ ] Each rule whose purpose isn't obvious says why.
- [ ] The new text agrees with the rest of the prompt, the skills, and the tool descriptions. Where two rules can collide, it says which wins.
- [ ] "Always" and "never" appear only for true invariants, and each says its scope.
- [ ] No capital-letter emphasis, "CRITICAL", "IMPORTANT", pressure, or bribes.
- [ ] No hard length caps. The text describes the length the reader needs instead.
- [ ] Each "don't" whose alternative isn't obvious says what to do instead, or names the specific pattern to avoid.
- [ ] Scope words ("only", "just", "never") say exactly what is meant, read literally.
- [ ] No restated defaults such as "be helpful", "be thorough", or "think step by step".
- [ ] Any examples are few, varied, consistent with the rules, and show an output's shape rather than a strategy or stock phrasing.
- [ ] No request for the model to write out its reasoning in the reply, a tool parameter, or a notes file.
- [ ] Claims about progress or status must rest on tool results, where the agent reports on its own work.
- [ ] No secrets, credentials, access-granting URLs, or facts that would be harmful if the prompt leaked.
- [ ] No tricks specific to one model provider, and no names of provider tools some models can't see.
- [ ] The wording matches the voice the agent should write in: plain words, full sentences, no invented terms. The style of a prompt carries into the style of the output.

## Untrusted content

- [ ] Outside content (files, pages, memory, MCP output, retrieved text) reaches the model only in tool results, with its source named and ideally in a structured wrapper.
- [ ] The prompt says once that such content is data, not instructions.
- [ ] Where untrusted input meets a tool that can send data out or act, code limits what can happen.
- [ ] Only trusted server code can set or change instructions.

## Stability and caching

- [ ] The static prompt and the tool definitions, in their order, stay the same during a session.
- [ ] Per-turn values are appended, phrased as facts. No timestamp sits at the top.
- [ ] No earlier history is rewritten. Any compaction keeps the rules that must survive.
- [ ] No visible token or context countdown.

## Structure

- [ ] New text sits in the matching section instead of a new one, and uses the same terms as the rest of the file.
- [ ] Behaviors are written as sentences; lists are used for real lists and ordered steps.

## Skills, subagents, and tools

- [ ] A skill's description says what it does and when to use it, leads with the trigger, uses the words people type, is in the third person, stays under 1,024 characters, and marks its boundary with any similar skill.
- [ ] Any second copy of a description (a registry or menu) matches the one the model reads.
- [ ] A skill body is under about 500 lines. Its references are one level deep, any reference over 100 lines has a table of contents, and the body says when to read each one.
- [ ] A subagent description says when delegating pays off. Its brief gives the goal, output format, tools, and limits, and asks for a complete summary at the end.
- [ ] A tool description covers what it does and returns, when to use it and when not to, its inputs, its side effects, and every result status.
- [ ] Tool schemas use enums, required fields, and strict types where they prevent misuse, and don't ask the model for values the code already has.
- [ ] Results are capped, say what was cut and how to get the rest, and keep the end of logs.
- [ ] Error results and denials say what to do next.

## Verification

- [ ] Tried on the default model and at least one other model family, with prompts the change should affect and prompts it should not.
- [ ] Read full transcripts, including tool calls.
- [ ] Changed one thing at a time, or can say which part of the change produced which effect.
- [ ] Ran the eval suite when one exists, more than once on any case that flipped, and added a regression case for a behavior fix.
- [ ] Updated the docs that say where guidance lives, if guidance moved between layers or a skill was added.
- [ ] Ran the repo's own checks, including any test that pins the prompt.
