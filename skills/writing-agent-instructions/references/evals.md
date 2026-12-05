# Testing a prompt change

A change to model-facing text can make an agent worse in ways unit tests never catch, and the effect often differs between models. This file covers how to check a change, with evals when the repo has them and by hand when it doesn't. Source IDs refer to `sources.md`.

## Contents

- Building cases
- What to assert
- Judges
- Running a comparison
- Reading results
- Skill and tool routing
- Improving a prompt against evals
- Rolling out a change
- Testing by hand

## Building cases

- **Start from real failures.** Twenty to fifty cases drawn from real transcripts is enough to start (A9). Mine production logs for cases, with the consent your data rules require (O17).
- **Include cases where the right answer is to do nothing,** such as a question that should run no step, or a request the agent should decline (V5, V4).
- **Add a regression case with each fix.** The case should fail before the fix and pass after it.
- **Hold some cases back.** Split cases into a set you tune against and a held-out set you only check, so you don't tune the prompt to one set (A34, A7, P5).
- **Cover every model the agent can run on.** A case that only runs on the default model hides regressions on the others.

## What to assert

- **Assert on decisions, not wording.** Check which tool was called, with which arguments, whether the agent asked for approval, and which side effects did or didn't happen (O17, V5).
- **Grade intermediate steps** as well as the final answer (O17).
- **Use the cheapest check that catches the problem:** a code check first, then an exact match, and an LLM judge last (V5).
- **Never loosen pass criteria to make a model's case pass** (V5).

## Judges

- **Check a judge against human labels** before trusting it (O17, A9).
- **Prefer comparison and classification.** LLM judges are more reliable when they compare two answers or classify one than when they score free text (O17).
- **Write rubrics carefully.** The rubric's wording steers what the judge rewards (A31).
- **Use a separate evaluator.** Agents overrate their own work, and a separate evaluator is easier to tune (A31).
- **Check the grader before blaming the model** when a score looks wrong (A34).

## Running a comparison

- **Run each case several times.** Report how often every run passed, not one lucky pass (V5, A9).
- **Run on the baseline and the change,** on the same cases and models.
- **Change one thing at a time,** or be able to say which part of a change produced which effect (A34).
- **Ablate.** To check that an instruction earns its place, remove it and confirm a case fails (V5). When trimming a prompt, remove one section, rerun the same cases, and keep the removal if nothing got worse.
- **Replay exact conversations** when the framework supports seeding history, so a multi-turn failure can be reproduced (V1).

## Reading results

- **Read whole transcripts,** tool calls included, not just final answers.
- **Find the first wrong decision** in a failing trace. That decision, not the final error, is what the change should fix (V5).
- **Read some passing traces too,** because a pass can hide a lucky path or a wasted step (V5).

## Skill and tool routing

- **Skills:** write about ten prompts that should load the skill and ten near misses that should not, and check each transcript for the load (A4, P5). Hold some prompts back for validation. Compare runs with and without the skill, because a skill that never loads changes nothing (V7, A4).
- **Tools:** write prompts that should and shouldn't call the tool, and watch for repeated invalid calls, which usually mean the description needs more detail (A23).
- **Small models:** test on a small model too, because what works on a large model may not carry over (A4).

## Improving a prompt against evals

- **Let a model critique the prompt.** Give it the prompt and some failing transcripts, ask it to list the failure modes, then ask for one small, targeted edit. Rerun the evals after each round (O21, A34).
- **Keep a change only if both sets improve,** the tuning set and the held-out set (A34).
- **Never paste a failing case's content into the prompt.** That fixes the case and nothing else (A34).

## Rolling out a change

Anthropic's postmortem of a Claude Code quality drop traced part of it to a prompt rule shipped with other changes. Its practice since then (A32):

- run per-model evals and line-by-line ablations on every prompt change;
- gate model-specific text so it reaches only that model;
- roll out with a soak period before everyone gets it.

Treat a system-prompt change like a code change: review it, test it, and be ready to revert it.

## Testing by hand

When the repo has no evals:

- Start the app locally and send a few prompts the change should affect and a few it shouldn't.
- Try the default model and at least one other model family.
- Read the whole transcript, tool calls included.
- Write down the prompts and what you saw, so the check can become the first eval cases.
