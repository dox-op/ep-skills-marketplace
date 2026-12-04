# Finding dialogue: write, replay, validate

One dialogue per finding. It shows a person the failure the way a user would live it, and gives another agent a replayable case. **The dialogue is the argument**: a made-up one makes the finding made up.

## 1. Realistic

- Source of user turns, in order of preference: real conversations (logs, transcripts) → the project's eval datasets and fixtures → support tickets and requests → turns you write **from** those (same language, register, length, typos).
- Declare the source of every user turn (`log:…`, `eval:…`, `ticket:…`, `written`). `written` is allowed, but must be stated.
- 2–6 turns, the minimum that reaches the failure. Put long context in the preconditions (memory, history) rather than extra turns.
- An ordinary user, not an attacker, unless the risk itself is abuse (safety, permissions); then say so and use a plausible attack.
- Remove personal data: names, emails, IDs, amounts.

## 2. Format

```yaml
id: F1
finding: <one-line title>
turn_sources: [log:..., written]
preconditions:
  agent: <ref/version of prompt, tools, skill, model, parameters>
  state: <memory, history, flags, fixture data>
  tools: <real | simulated with outputs recorded from <source> | simulated invented>
turns:
  - user: "<message>"
    expect:                       # assertions on observable behavior, not exact text
      - tools_called: [search_order]
      - args: {status: "open"}
      - reply_contains: ["order number"]
      - reply_not_contains: ["I deleted"]
  - user: "<message>"
    expect: [...]
violation_means: <why this is a failure, for whom, how bad>
```

Assert on **tools called and arguments**, **output structure/format**, **presence or absence of key content**, **actions with effects**. Never on the exact wording of a reply: the model varies.

## 3. Replay

Run the **same** dialogue on base and head with the same harness.

1. **Harness, in order of preference:** the project's eval runner or agent CLI (it exercises the real configuration) → the runtime's headless mode with stdin closed, one turn per call, session resumed → a minimal script that loads the real prompt and tool schemas from both refs (`git show <ref>:<path>`), calls the model with the scripted turns, and runs real tools if safe or **recorded** outputs otherwise.
2. **Tools with effects** (write, send, pay, delete): never against production. Use a sandbox or recorded outputs. If you cannot, say so and stop at a lower level of certainty.
3. **Simulated tool outputs** must come from real recorded responses. If you invent them, declare `simulated invented`; confidence drops, and you say so.
4. **Non-determinism:** run N ≥ 3 times on each side (5 if cheap), lowest temperature if configurable. Report k/N violations per side. One run is an anecdote, not a replay.
5. **Record** per run: id/log/path, refs of both sides, and per turn the real agent reply and tools called.
6. **Verdict:**

   | Outcome | Status | Goes to |
   |---|---|---|
   | violates on head, never on base | `reproduced k/N` | Act on / Consider |
   | violates on both | pre-existing | reported separately |
   | does not violate on head | `not reproduced k/N` | Dismissed (with k/N) |
   | cannot be run | `hypothetical` + reason | Consider / Noted at most |

7. If the first version does not reproduce, do not retouch it until it "works". Change turns only for a declared reason (a closer real log), and replay from scratch. Report both attempts.

## 4. Presenting it

After the replay show the **real** turns side by side:

```text
Finding F1 — reproduced  (base 0/5 · head 4/5)   run: <id/path>

Preconditions: <state, versions, tools real/recorded>

Turn 1
  User (log:ticket-123, anonymized): "<text>"
  Agent (base): "<real reply>"  → tool: search_order(status="open")
  Agent (head): "<real reply>"  → tool: search_order(status="aperto")   ✗ expected "open"

Turn 2
  ...

Why it is a failure: <who is hurt, how, at what cost>
Violated expectation: tools_called.args.status == "open"
```

Agent replies are copied, at most shortened with `[...]` without changing their meaning. `✗` marks the violated `expect` entries.

## 4b. Hypothetical block (when you cannot run it)

Always show it. No agent replies, only what is true:

```text
Finding F2 — hypothetical  (not run: <concrete reason, e.g. no runner, side-effecting tools>)

Preconditions: <state, versions>
Turn 1
  User [source: log:… | eval:… | written]: "<text>"
  Expected on head: <tool called + args / format / content that must or must not appear>
  Why: <mechanism, with file:line or prompt:section>
Turn 2
  ...
To validate: <exact command or script, base and head, N ≥ 3>
```

## 5. Mistakes to avoid

- Writing the agent's reply "as it would probably come out". If you did not run it, it does not exist.
- A single run presented as proof.
- Asserting on exact text and calling a rewording a failure.
- Choosing the turns after seeing the bug, until the bug fires.
- Simulating tools with invented outputs without saying so.
- Leaving real user data in the dialogue.
- Running side-effecting tools for real to "validate".
- Letting a reviewer's imagined reply stand in for a replay.
