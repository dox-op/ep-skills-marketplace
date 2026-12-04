---
name: agent-interrogate
description: "Adversarial multi-model review of a change to an agent system (system prompt, tools/schemas, skills, routing/handoff, memory, model, guardrails, evals): independent reviewers challenge it, and every finding in the verdict carries a realistic user↔agent dialogue, replayed whenever it can be run. A finding without a dialogue block is incomplete output. Use for 'interrogate this agent change', 'adversarial review of the prompt/tools', 'tear this agent apart', 'find blind spots in this agent'. GUARDRAILS: (1) Every example attached to a finding is an argument, not an illustration: the finding stands or falls on it, so it must be evidence. (2) Examples must be built from real material (real conversation logs, eval datasets, fixtures, tickets, recorded tool outputs) and every agent line must be copied from a real run with a run reference; never invented, paraphrased, polished or written 'as the agent would probably answer'. (3) Reviewers only propose candidate dialogues; a candidate counts as evidence only after the lead replayed it on base and head. A reviewer's imagined agent reply is never evidence. (4) Never pick or tweak turns until the bug fires; an example reverse-engineered to trigger the finding misstates its probability. (5) A dialogue that was not replayed is labeled 'hypothetical' and never counts as proof. (6) If the replay does not reproduce the problem, the finding is Dismissed with its k/N, not rescued with a better-sounding example. (7) Never omit the dialogue because a replay is impossible: show it as 'hypothetical' (real-material user turns, expected observable behavior per turn, and the exact replay command), without writing any agent reply. Try the cheapest replay first. (8) Declare the source of every user turn and whether tool outputs were real, recorded or simulated."
disable-model-invocation: true
---

# Agent interrogate

Spawn one reviewer per configured model to adversarially review a change to an agent system. The adversarial signal comes from model diversity, not assigned personas. The deliverable is a synthesized verdict in which **every finding is backed by a replayed user↔agent dialogue**. Do NOT auto-apply changes.

Derived from `/pstack:interrogate` (see the plugin's `NOTICE.md`). The structure is the same; what changes is the rubric (agent failure modes) and the evidence rule: a finding about an agent is only as good as the conversation that shows it.

## The evidence rule

An example attached to a finding is an argument. If the example is made up, the argument is made up, however plausible it reads.

- Reviewers (read-only) may **propose** a candidate dialogue per finding: user turns, expected observable behavior, and why it should break. That is a hypothesis.
- Only the **lead** (you) replays dialogues, because replaying runs the agent and may touch tools. Follow `references/dialogue.md`.
- A candidate becomes evidence only after a replay on base and head, N ≥ 3 each. Every agent line shown to the user is copied from a real run, with a run reference.
- Never edit a candidate until it "works". If you change turns, state why (for example a closer real log) and replay from scratch.

## Never a finding without a dialogue

Every finding in Act on, Consider and Noted shows a dialogue block. Omitting it is the worst failure: "never invent" means "never pretend it ran", not "show nothing". Degrade in this order:

1. **Replayed** (`reproduced` / `not reproduced`): real runs on base and head.
2. **Partially replayed**: head only, or with recorded/simulated tools; say so.
3. **Hypothetical**: cannot be run. Still show the block: user turns from real material (or `written`), the expected observable behavior per turn and the mechanism, and the exact command to replay it. No agent reply written as if it happened.
4. No real material at all: user turns are `written`, declared, and confidence drops.

Try the cheapest replay (project eval runner or CLI, runtime headless mode, minimal script with prompts from `git show <ref>:<path>`) before settling for 3. Settling without trying is an error.

## Step 1, Scope

Identify what to review from context:

- If the user points at specific files or a diff, use that.
- If on a feature branch, run `git diff main...HEAD` (or the appropriate base branch). Also collect what the diff does not show but the agent depends on: the prompts, tool schemas, skill descriptions, routing config, and memory/state formats the changed pieces interact with.
- If the user's message references recent work, gather the relevant files.

Package the diff or files with the surrounding context reviewers need.

## Step 2, Intent

Before spawning reviewers, state the intent in one clear paragraph from the user's message, commit messages, the PR description if one exists, and the change itself. If you are unsure, ask the user before proceeding.

## Step 3, Gather real material

Before reviewers start, collect what real dialogues will be built from, and tell reviewers where it is:

- conversation logs or transcripts, eval datasets and fixtures, tickets, example conversations in the repo;
- recorded tool outputs (real responses saved from runs);
- how the agent can be run headlessly (the project's eval runner or CLI, or the runtime's non-interactive mode), and which tools are safe to run.

If none exists, say so. Dialogues will then be `hypothetical` or built from user turns you declare as `written`, and the verdict must say it.

## Step 4, Spawn Reviewers

Launch all reviewers in parallel, in a single step, using whatever mechanism your runtime offers for independent subagents or sessions. Label them Reviewer A, B, and so on. Each reviewer is read-only: tell it to inspect and report only, never edit files, run write commands, run tools with side effects, or push.

Assign each reviewer a different model. Model diversity is the whole point: never run every reviewer on the same model, and prefer different families when possible.

| Reviewer | Model tier |
|----------|------------|
| A | strongest available model |
| B | a different model, from another family if possible |
| C (optional, large or risky changes) | a third distinct model |

If the user or the project names the reviewer models, use those. If a chosen model is rejected, fall back to the closest available one and say so. If the runtime cannot spawn subagents or select models, run the reviewers sequentially in the current session, one fresh pass each with the same prompt, and state that model diversity was not achieved. Do not block on any of this.

Read `references/reviewer-prompt.md` and fill the same template for every reviewer with the intent, the change, the pointers to real material, and the rubric from `references/rubric.md`. Pick each subagent's reasoning effort for the size of the change.

## Step 5, Synthesize

Parse every reviewer's findings. Merge findings that describe the same issue differently and note which models raised each. Findings that two or more models raised independently are the highest signal; weight a lone model's finding accordingly. Note disagreements. Merge candidate dialogues for the same finding, keep the most realistic one by source, and discard any whose user turns look reverse-engineered.

## Step 6, Replay

For every finding that survives into Act on or Consider, replay its dialogue as described in `references/dialogue.md`: base vs head, N ≥ 3, assertions on observable behavior. Record the result per finding:

- `reproduced k/N` (on head) with base result;
- `not reproduced` (k/N), which moves the finding to Dismissed;
- `pre-existing` (violates on base too), which is reported separately;
- `hypothetical`, with the reason it could not be run.

Do not run side-effecting tools against real systems. Use sandboxes or recorded outputs and say which.

## Step 7, Lead Judgment

You are the lead reviewer, a pragmatic senior engineer, not a neutral aggregator. Read `references/lead-judgment.md`. Put every finding in one of four buckets, with the model(s) that raised it, its replay status, and a one-line rationale.

- **Act on.** Real issues that affect correctness, safety, or behavior given the actual goals; they would block a real PR. Requires a reproduced replay, or a deterministic proof (a script or test that fails loudly) when the defect is structural, such as a schema/prompt name mismatch.
- **Consider.** Legitimate, but you are not sure it outweighs the cost now, or evidence is only `hypothetical`.
- **Noted.** Technically valid but not actionable.
- **Dismissed.** Wrong, nitpicky, missing context, or replayed and not reproduced, with a brief reason and the k/N.

## Output Format

### Intent
> [The stated intent paragraph from Step 2]

### Material and harness
[What real material the dialogues came from, how the agent was run, which tools were real, recorded or simulated.]

### Reviewers
- Reviewer [label]: [model name], [N findings] (one bullet per reviewer)

### Act On
[Each: description, models that raised it, why it matters, replay status, and the dialogue in the format of `references/dialogue.md`.]

### Consider
[Each: description, models, the tradeoff, replay status, dialogue (labeled `hypothetical` if not replayed).]

### Noted
[Brief list.]

### Dismissed
[Each with a brief rationale; for replayed ones, the k/N and what the run showed.]

### Agreement Map
[Where models agreed and diverged, and what that pattern tells us.]
