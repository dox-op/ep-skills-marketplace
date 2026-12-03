# Review Rubric for Agent Changes

Review through whichever lenses are relevant. Not every lens applies to every change. Trace the mechanism; do not flag "this could be unclear" without showing how the agent would act on it.

## Behavior and Instructions

- Does the changed prompt or skill still produce the intended behavior in ordinary conversations?
- Instruction conflicts: does a new rule contradict an older one (always/never, exceptions, priority)? Which one will the model weigh more, and why?
- Ambiguity that a model resolves in the wrong direction; rules that depend on information the agent does not have at that point.
- Scope creep in wording: "always" or "never" where the real rule has exceptions; a rule that now triggers in contexts it was not meant for.
- Does the description of a skill or agent still trigger on the phrases it should, and not on the ones it should not? Does it now overlap another one?

## Tool Contracts

- Renamed, removed, or narrowed tools, parameters, and enums: do prompts, skills, examples, or other agents still reference the old form?
- Tool output shape, ordering, truncation, language, or fields: how does the next turn's reasoning consume it?
- Tool descriptions: do they tell the model when not to call the tool, and what the result means?
- Errors and empty results: what does the agent do when the tool fails, times out, or returns nothing?

## Conversation and State

- Multi-turn behavior: what happens on the second and fifth turn, after a correction, after the user changes their mind, after a long message or several short ones?
- Memory and persisted state written by the old version and read by the new one; conversations in flight at the moment of deploy.
- Interruption and resume; retries; concurrent turns.
- Context budget: prompt growth, prompt-cache invalidation, content pushed out of the window in long conversations. Measure tokens; do not eyeball.

## Handoffs and Consumers

- Sub-agent and handoff contracts: what is passed, what returns, in what format; does the caller parse free text?
- Downstream consumers of agent output: parsers, UI, webhooks, other agents, markers, fixed phrases, JSON shapes.

## Safety and Permissions

- Does a tool become broader, a confirmation vanish, a guardrail move from code into prompt text?
- Prompt injection surface: content from tools or users that can now steer a tool with effects.
- Data exposure: what the agent can now reveal, to whom, in logs or replies.
- For each finding, trace the path from input to the sensitive action and show it.

## Model and Runtime

- Model, version, or parameter changes: refusal behavior, format adherence, tool-use style, language.
- Pinned versions, local patches, flags and environment differences in the runtime that interprets prompts and tools.

## Verification

- Are there evals or tests for this behavior? Do they test conversational outcomes or implementation details?
- Does the passing eval measure the old behavior, or is the fixture too narrow to cover the change?
- Check the real thing, not a proxy: does anything rely on a self-report ("I did X") instead of the actual tool result?
- If this fixes a bug: is there a replayable conversation for the bug?

## Root Causes vs. Symptoms

- Is the change fixing the actual problem or adding one more instruction on top of a symptom?
- A rule written in prose that could be enforced structurally (schema constraint, validator, code check, tool permission) so the wrong thing becomes impossible.
- A fix in one prompt that really belongs in a tool contract or in another agent's responsibility.

## Complexity Budget

- Prompt growth for cases that do not exist; duplicated instructions across files that will drift.
- Special cases bolted into otherwise generic instructions; "if X then Y" patches that tangle the flow.
- Dead instructions, obsolete tools still described, vestigial parameters.
- Simpler is better unless simpler is wrong. Look for a restructuring that deletes instructions rather than adding to them.

## Code (if the change includes code)

Apply the usual lenses: correctness and edge cases, error handling, boundary validation, idempotency, concurrency, security of inputs reaching dangerous sinks.
