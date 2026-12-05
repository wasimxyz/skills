# Sources

Last reviewed 4 December 2026. Vendor documentation pages are living documents without publish dates, so the date given for those is when they were read. The IDs here are the ones the other reference files cite.

## Contents

- Refreshing this skill
- Anthropic (A1–A38)
- OpenAI (O1–O21)
- Google (G1–G2)
- Microsoft (M1–M4)
- Vercel (V1–V16)
- xAI
- Practitioners (P1–P5)
- Research (R1–R23)

## Refreshing this skill

Model guidance changes with every model release, so check these sources again after a major release or every few months. The pages most likely to have changed are A1, A2, O1, O2, O9, G1, and the framework docs (V1, V12). When a new source contradicts a principle, update `principles.md` and record the disagreement instead of quietly replacing the old advice. Check the framework docs against the version a repo actually installs, not the latest public release.

## Anthropic

- **A1** Prompting best practices. platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices. Read 2026-12. The older system-prompt, XML-tag, long-context, and multishot pages now redirect to sections of this page.
- **A2** Per-model prompting pages, such as `prompting-claude-opus-5`, `prompting-claude-opus-5-5`, `prompting-claude-fable-5`, `prompting-claude-fable-5-1`, `prompting-claude-fable-5-2`, `prompting-claude-sonnet-5-5`, and `prompting-claude-haiku-5-5`, under the same docs path. Read 2026-12.
- **A3** Define tools. platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools. Read 2026-12.
- **A4** Skill authoring best practices. platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices. Read 2026-12.
- **A5** Mitigate jailbreaks and prompt injections. platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks. Read 2026-12.
- **A6** Building effective agents. anthropic.com/engineering/building-effective-agents. 2024-12-19.
- **A7** Writing effective tools for agents. anthropic.com/engineering/writing-tools-for-agents. 2025-09-11.
- **A8** Effective context engineering for AI agents. anthropic.com/engineering/effective-context-engineering-for-ai-agents. 2025-09-29.
- **A9** Demystifying evals for AI agents. anthropic.com/engineering/demystifying-evals-for-ai-agents. 2026-01-09.
- **A10** How we contain Claude. anthropic.com/engineering/how-we-contain-claude. 2026-05-25.
- **A11** Lessons from building Claude Code: prompt caching is everything. claude.dev/blog. 2026-04-30.
- **A12** The new rules of context engineering for Claude 5 generation models. claude.dev/blog. 2026-07-24. Source of the "removed over 80% of Claude Code's system prompt" result.
- **A13** The anatomy of effective commerce agents. claude.dev/blog. 2026-09-02. Source of the "a third or more of traffic goes in the system prompt" rule of thumb.
- **A14** Building agents: when to fold subagents into your main agent loop. claude.com/resources/articles. 2026-10-22. Earlier versions of this skill credited the 30–50 tool threshold to this article; it comes from A21.
- **A15** Claude Code docs: best practices and memory. code.claude.com/docs/en/best-practices and /memory. Read 2026-12.
- **A16** Mid-conversation system messages. platform.claude.com/docs/en/build-with-claude/mid-conversation-system-messages. Read 2026-12.
- **A17** Change tools or instructions without failing the prefix check. platform.claude.com/docs/en/build-with-claude/preserved-thinking/change-tools-or-instructions. Read 2026-12.
- **A18** Refusals and fallback. platform.claude.com/docs/en/build-with-claude/refusals-and-fallback. Read 2026-12.
- **A19** Prompt caching. platform.claude.com/docs/en/build-with-claude/prompt-caching. Read 2026-12.
- **A20** Context windows and compaction. platform.claude.com/docs/en/build-with-claude/context-windows and /compaction. Read 2026-12.
- **A21** Tool search tool. platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool. Read 2026-12. Source of the advice to use tool search above about 30–50 tools.
- **A22** Programmatic tool calling. platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling. Read 2026-12.
- **A23** Handle tool calls. platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls. Read 2026-12.
- **A24** Memory tool. platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool. Read 2026-12.
- **A25** Agent SDK: modifying system prompts. code.claude.com/docs/en/agent-sdk/modifying-system-prompts. Read 2026-12.
- **A26** Introducing advanced tool use. anthropic.com/engineering/advanced-tool-use. 2025-11-24. Source of the `input_examples` result (72% to 90% on complex parameters).
- **A27** Code execution with MCP. anthropic.com/engineering/code-execution-with-mcp. 2025-11-04.
- **A28** Equipping agents for the real world with Agent Skills. anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills. 2025-10-16; open-standard note added 2025-12-18.
- **A29** How we built our multi-agent research system. anthropic.com/engineering/multi-agent-research-system. 2025-06-13.
- **A30** Effective harnesses for long-running agents. anthropic.com/engineering/effective-harnesses-for-long-running-agents. 2025-11-26.
- **A31** Harness design for long-running application development. anthropic.com/research/harness-design-long-running-apps. 2026-03-24.
- **A32** An update on recent Claude Code quality reports. anthropic.com/research/april-23-postmortem. 2026-04-23.
- **A33** The components of agent memory. anthropic.com/research/components-of-agent-memory. 2026-11-06.
- **A34** Automating eval design and hillclimbing with Claude. claude.dev/blog/automating-eval-design-and-hillclimbing. 2026-09-28.
- **A35** Building effective agent automations. claude.dev/blog/building-effective-agent-automations. 2026-10-08.
- **A36** Claude's constitution. anthropic.com/constitution. January 2026 version.
- **A37** Steering Claude Code: skills, hooks, rules, subagents, and more. claude.com/blog/steering-claude-code-skills-hooks-rules-subagents-and-more. 2026-06-18.
- **A38** Prompt engineering best practices for 2026. claude.com/resources/articles/best-practices-for-prompt-engineering. 2025-11-10.

## OpenAI

Agent Builder, hosted Evals and graders, reusable prompt objects, and the prompt optimizer shut down on 2026-11-30. Pages that describe them are kept here only for their general advice.

- **O1** Using GPT-6.2. developers.openai.com/api/docs/guides/latest-model. Read 2026-12. GPT-6.2 was released 2026-11-17.
- **O2** Prompting guidance for GPT-5.6. developers.openai.com/api/docs/guides/prompt-guidance-gpt-5p6. GPT-5.6 was released 2026-07-09. Source of the 10–15% score and 41–66% token result for leaner prompts, which OpenAI calls directional, and of "conflicting rules can create more instability than missing detail".
- **O3** Model guides for GPT-5.5 and GPT-5.4. developers.openai.com/api/docs/guides/latest-model/gpt-5.5 and /gpt-5.4. 2026-04 and 2026-03.
- **O4** GPT-4.1 prompting guide (2025-04-14) and GPT-5 prompting guide (2025-08-07). developers.openai.com/cookbook. Both now marked archived.
- **O5** Function calling, "Best practices for defining functions". developers.openai.com/api/docs/guides/function-calling. Read 2026-12.
- **O6** A practical guide to building agents. cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf. 2025-04.
- **O7** Model Spec, version 2026-10-29. model-spec.openai.com.
- **O8** Agents SDK "Guardrails and human review" and the "Safety best practices" guide. developers.openai.com. Read 2026-12.
- **O9** Using GPT-6 Astra. developers.openai.com/api/docs/guides/latest-model/gpt-6-astra. Read 2026-12-04. The model launched around 2026-09-04, per press reports.
- **O10** Rethinking skills and prompts for GPT-6 Astra. developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra. No date on the page.
- **O11** Prompt engineering. developers.openai.com/api/docs/guides/prompt-engineering. Read 2026-12.
- **O12** Prompting, and Migrate from prompt objects. developers.openai.com/api/docs/guides/prompting and …/prompting/migrate-from-prompt-object. Read 2026-12. Shutdown notice 2026-06-03; shut down 2026-11-30.
- **O13** Prompt caching, and Keep the prefix unchanged. developers.openai.com/api/docs/guides/prompt-caching and …/keep-prefix-unchanged. Read 2026-12.
- **O14** Tool search, and Structured Outputs. developers.openai.com/api/docs/guides/tools-tool-search and …/structured-outputs. Read 2026-12.
- **O15** Skills (API), and Build skills (Codex). developers.openai.com/api/docs/guides/tools-skills and developers.openai.com/codex/skills. Read 2026-12.
- **O16** Multi-agent. developers.openai.com/api/docs/guides/responses-multi-agent. Beta, read 2026-12.
- **O17** Evaluation best practices, and Evaluate agent workflows. developers.openai.com/api/docs/guides/evaluation-best-practices and …/agent-evals. Read 2026-12.
- **O18** Unrolling the Codex agent loop. openai.com/index/unrolling-the-codex-agent-loop. 2026-01-23.
- **O19** Harness engineering. openai.com/index/harness-engineering. 2026-02-11.
- **O20** Designing agents to resist prompt injection. openai.com/index/designing-agents-to-resist-prompt-injection. 2026-03-11. See also "Understanding prompt injections", openai.com/index/prompt-injections, 2025-11-07.
- **O21** Codex Prompting Guide. developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide. 2026-03-06, from the cookbook index.

## Google

- **G1** Prompt design strategies, including the agentic workflows section. aistudio.google.com/docs/prompting-strategies (ai.google.dev redirects here). Read 2026-12.
- **G2** Agent Development Kit, "LLM agents". adk.dev/agents/llm-agents. Read 2026-12.

## Microsoft

- **M1** Safety system messages. learn.microsoft.com/en-us/azure/foundry/openai/concepts/system-message. Updated 2026-06-05.
- **M2** System message design. learn.microsoft.com/en-us/azure/foundry/openai/concepts/advanced-prompt-engineering. Updated 2026-06-05.
- **M3** How Microsoft defends against indirect prompt injection attacks. Microsoft Security Response Center blog. 2025-07-29.
- **M4** Prompt engineering techniques. learn.microsoft.com/en-us/azure/foundry/openai/concepts/prompt-engineering. 2026-05-13. A banner says these techniques are not recommended for reasoning models.

## Vercel

- **V1** eve documentation bundled with the installed package, at `node_modules/eve/docs/`: `instructions.mdx`, `skills.mdx`, `concepts/context-control.md`, `concepts/default-harness.md`, `tools/index.mdx`, `tools/human-in-the-loop.md`, `subagents/index.mdx`, `connections/mcp.mdx`, and `evals/`. Read against eve 1.1.0 and 1.6.1, whose docs differ; check the version a repo installs.
- **V2** Vercel Academy, "Structuring agent instructions". vercel.com/academy/build-ai-agent-harness/structuring-agent-instructions. Updated 2026-10-30.
- **V3** Vercel Academy, *Build Your Own AI Coding Agent Harness*. Lessons: descriptions-that-work, dynamic-prompt-construction, tool-output-design, pruning-old-results, cache-control, why-delegate, explorer-subagent, executor-subagent, structured-questions, verification-gates, verification-contract, skills-system, todo-tool. vercel.com/academy/build-ai-agent-harness/<lesson>. Updated 2026-10-30.
- **V4** Vercel Academy, *Enterprise Apps and Agents*: keep-policy-out-of-the-prompt and test-the-boundary. Updated 2026-11-04.
- **V5** Vercel Academy, *Creating a Software Factory*: test-the-stopping-rules, verify-in-fresh-context, learn-from-failure. Updated 2026-11-04.
- **V6** Vercel Academy, *Building Agents with eve*: scaffold-the-dispatcher and a-playbook-per-tier. Updated 2026-11-03.
- **V7** AGENTS.md outperforms skills in our agent evals. vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals. 2026-01-27. Source of "the skill was never invoked in 56% of cases".
- **V8** We removed 80% of our agent's tools. vercel.com/blog/we-removed-80-percent-of-our-agents-tools. 2025-12-22.
- **V9** How we made v0 an effective coding agent. vercel.com/blog/how-we-made-v0-an-effective-coding-agent. 2026-01-07.
- **V10** WTF are evals? vercel.com/blog/wtf-are-evals. 2026-11-16. With "AI agent evaluation frameworks for production", vercel.com/i/ai-agent-evaluation-frameworks-production, 2026-07-31, updated 2026-11-26.
- **V11** What is context engineering? vercel.com/i/context-engineering. 2026-07-30.
- **V12** AI SDK docs for AI SDK 7: Prompt Engineering, Prompts, Building Agents, Loop Control, Subagents, Tool Calling, Tool Search, Tool Approvals, and Policy Tool Approvals. ai-sdk.dev/docs, or locally at `node_modules/ai/docs/`. Read 2026-12-04.
- **V13** AI SDK 6. vercel.com/blog/ai-sdk-6. 2025-12-22.
- **V14** AI Gateway docs: automatic caching (updated 2026-11-17), session affinity (2026-11-18), and model fallbacks (2026-11-08). vercel.com/docs/ai-gateway/models-and-providers.
- **V15** How to add skills to your eve agent. vercel.com/kb/guide/how-to-add-eve-skills. Published 2026-06-19, updated 2026-11-07.
- **V16** Skills Night: 69,000 ways agents are getting smarter. vercel.com/blog/skills-night-69000-ways-agents-are-getting-smarter. 2026-02-20.

## xAI

No current official system-prompt guidance was found. xAI's Grok Code prompting guide at docs.x.ai now redirects to a page that returns 404 (checked 2026-12-02).

## Practitioners

- **P1** Manus, "Context Engineering for AI Agents: Lessons from Building Manus". manus.im/blog. 2025-07-18.
- **P2** Cognition, "Don't Build Multi-Agents" (2025-06-12) and "Multi-Agents: What's Actually Working" (2026-04-22). cognition.com/blog.
- **P3** Replit, "Decision-Time Guidance: Keeping Replit Agent Reliable". frontier.replit.com/decision-time-guidance. 2026-01-20.
- **P4** Cursor, "Improving the agent for OpenAI Codex models" (2025-12-04) and "Continually improving our agent harness" (2026-04-30). cursor.com/blog.
- **P5** Agent Skills specification and best practices. agentskills.io. Read 2026-12.

## Research

Peer-reviewed venues are noted. Items marked "preprint" have not been peer reviewed.

- **R1** Jaroslawicz et al., "How Many Instructions Can LLMs Follow at Once?" (IFScale). 2025. arxiv.org/abs/2507.11538.
- **R2** Harada et al., "When Instructions Multiply" (ManyIFEval). EMNLP Findings 2025. arxiv.org/abs/2509.21051.
- **R3** Qi et al., "AgentIF: Benchmarking Instruction Following of Large Language Models in Agentic Scenarios". NeurIPS 2025 Datasets and Benchmarks. arxiv.org/abs/2505.16944.
- **R4** Qin et al., "SysBench: Can LLMs Follow System Messages?" ICLR 2025. arxiv.org/abs/2408.10943.
- **R5** Liu et al., "Lost in the Middle: How Language Models Use Long Contexts". TACL 2024. arxiv.org/abs/2307.03172.
- **R6** Hong, Troynikov, Huber, "Context Rot". Chroma technical report, 2025. trychroma.com/research/context-rot.
- **R7** Du et al., "Context Length Alone Hurts LLM Performance Despite Perfect Retrieval". EMNLP Findings 2025. arxiv.org/abs/2510.05381.
- **R8** Laban et al., "LLMs Get Lost in Multi-Turn Conversation". 2025. arxiv.org/abs/2505.06120.
- **R9** Wallace et al., "The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions". OpenAI, 2024. arxiv.org/abs/2404.13208.
- **R10** Zhang et al., "IHEval: Evaluating Language Models on Following the Instruction Hierarchy". NAACL 2025. arxiv.org/abs/2502.08745.
- **R11** Geng et al., "Control Illusion: The Failure of Instruction Hierarchies in Large Language Models". AAAI 2026. arxiv.org/abs/2502.15851.
- **R12** Hines et al., "Defending Against Indirect Prompt Injection Attacks With Spotlighting". Microsoft, 2024. arxiv.org/abs/2403.14720.
- **R13** Nasr et al., "The Attacker Moves Second". Researchers from OpenAI, Anthropic, Google DeepMind, and universities, 2025. arxiv.org/abs/2510.09023.
- **R14** Debenedetti et al., "Defeating Prompt Injections by Design" (CaMeL). Google DeepMind, 2025. arxiv.org/abs/2503.18813.
- **R15** Zheng et al., "When 'A Helpful Assistant' Is Not Really Helpful: Personas in System Prompts Do Not Improve Performances of Large Language Models". EMNLP Findings 2024. arxiv.org/abs/2311.10054.
- **R16** Basil et al., "Prompting Science Report 4: Playing Pretend: Expert Personas Don't Improve Factual Accuracy". Wharton, 2025, preprint. arxiv.org/abs/2512.05858. A later preprint (arxiv.org/abs/2603.20225) disputes it. Earlier reports in the same series cover chain of thought, tipping, threats, and politeness: arxiv.org/abs/2503.04818, arxiv.org/abs/2506.07142, arxiv.org/abs/2508.00614.
- **R17** Sclar et al., "Quantifying Language Models' Sensitivity to Spurious Features in Prompt Design". ICLR 2024. arxiv.org/abs/2310.11324. With He et al., "Does Prompt Formatting Have Any Impact on LLM Performance?" 2024. arxiv.org/abs/2411.10541.
- **R18** Agrawal et al., "GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning". ICLR 2026. arxiv.org/abs/2507.19457.
- **R19** Zhang et al., "Agentic Context Engineering" (ACE). ICLR 2026. arxiv.org/abs/2510.04618.
- **R20** Zheng et al., "Just Ask: Curious Code Agents Reveal System Prompts in Frontier LLMs". ICML 2026. arxiv.org/abs/2601.21233.
- **R21** Zhang, Carlini, Ippolito, "Effective Prompt Extraction from Language Models". COLM 2024. arxiv.org/abs/2307.06865.
- **R22** McMillan, "Instruction Adherence in Coding Agent Configuration Files: A Factorial Study of Four File-Structure Variables". 2026, preprint. arxiv.org/abs/2605.10039.
- **R23** Rana, "Semantic Gravity Wells: Why Negative Constraints Backfire". 2026, preprint, one 7B model. arxiv.org/abs/2601.08070.
