# Lead Judgment Framework

## Evidence first

Every finding is judged on its dialogue, and a dialogue is only evidence if it was replayed.

- **Reproduced on head, not on base** (k/N): strong. Weigh severity and probability honestly; report k/N.
- **Reproduced on both**: pre-existing. Report it separately; the change did not cause it.
- **Not reproduced**: Dismissed, with the k/N. Do not modify the dialogue to make it fire. A different dialogue may be tried only if it comes from a different real source, and its result replaces nothing: report both.
- **Not replayable**: keep the finding at `hypothetical`. It cannot be Act on unless a deterministic proof exists (a script or test that fails loudly, such as a prompt that names a tool the schema no longer has).
- A reviewer's imagined agent reply is never evidence. Discard it.
- A dialogue whose user turns look reverse-engineered to trigger the bug overstates probability. Prefer a more ordinary real turn and replay that.

## Filtering Principles

### Nitpick Gravity

Adversarial reviewers fill their review. If findings are all wording preferences, the change is probably fine. Say so.

### Hypothetical vs. Actual

"What if the user asks X?" is only a finding if real users do. Check the logs, evals, tickets. If no real conversation resembles it, say how unlikely it is; if the cost is high (safety, data), say that too.

### "I Would Have Phrased It Differently"

The most common false positive in prompt review. A finding is real only if a replay shows the behavior changing for the worse, or a contract is demonstrably broken. Dismiss taste.

### Model Variance

One run proves little. A behavior seen once in five is a finding with a probability, not a bug that always happens; a behavior seen zero in five is not a finding. Judge against the k/N and the cost of failure.

### Missing Context Signals

Reviewers working from a diff cannot always see the full agent: other prompts, the runtime, the consumers. Watch for findings that reveal this:

- Flagging wording consistent with the rest of the prompt set
- Suggesting changes to files the author did not touch
- Recommending approaches that conflict with constraints you know

Dismiss them gracefully.

## When Reviewers Are Right

Do not dismiss findings because they are uncomfortable. Signs a finding deserves attention:

- Multiple models flag the same issue independently, with candidate dialogues that converge
- The replay reproduces it on head and not on base
- It identifies a concrete mechanism (a named tool, a conflicting sentence, a shape change), not a vibe
- You read it and think "…yeah, actually"

Be especially careful about dismissing safety, permission and data-exposure findings: they deserve more scrutiny even from a single model, and a replay on a sandbox is worth the cost.
