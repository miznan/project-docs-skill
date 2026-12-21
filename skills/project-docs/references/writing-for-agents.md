Adapted from mattpocock/skills (MIT). Excerpt of its `writing-for-agents` skill, for `AGENTS.md` and `REVIEW.md`.

# Writing for agents

An agent reads `AGENTS.md` (through `CLAUDE.md`) and `REVIEW.md` on every run. Each line costs context on every turn, so each line must change what the agent does.

## Context pointers

A **context pointer** is a line in always-loaded context that names out-of-context material and the condition for reaching it. A line in `AGENTS.md` that names a doc is one (`- Schema & migrations: [DATABASE.md](DATABASE.md)`).

- The pointer's wording, not its target, decides when the agent reaches the material and how reliably. A must-have doc behind a weakly worded pointer is a variance bug: sharpen the wording first, and inline the material only if sharpening fails.
- A pointer does two jobs: say what the material is, and list the cases that should trigger reading it.
- Front-load the leading word: the first words do the triggering.
- One trigger per case. Synonyms that rename one case are that case written twice; collapse them.
- Cut identity the target doc already carries.

## The two loads

- **Context load:** always-loaded material (an `AGENTS.md` line, a `REVIEW.md` rule) spends tokens and attention on every turn, whether or not it fires.
- **Cognitive load:** the human must know which docs exist and when to reach for each. Spend it where human judgment matters.

Material reached only through a pointer escapes context load at the price of the pointer's own line.

## Information hierarchy

A doc holds **steps** (ordered actions) and **reference** (rules and facts consulted on demand). Rank each piece by how soon the agent needs it:

1. In-file step: what the agent does, in order.
2. In-file reference: consulted on demand. A flat list of peer rules (every rule of a review on one rung) is fine.
3. Disclosed reference: pushed into a separate doc, reached by a context pointer, loaded only when the pointer fires.

Push too little down and the top bloats. Push too much and you hide what the agent needs.

**Progressive disclosure** is the move down the ladder, out of the main file and behind a pointer, so the top stays legible. The test: inline what every case needs, and push behind a pointer what only some cases reach. For project docs, `AGENTS.md` is the top; the other docs are disclosed reference.

**Co-location:** keep a concept's definition, rules, and caveats under one heading, not scattered.

**Sprawl** is a doc simply too long, even when every line is live. Attention thins across the excess. The cure is the ladder: disclose reference behind pointers.

## Completion criteria

Every step ends on a condition that tells the agent the work is done ("what must pass before done" in `AGENTS.md`).

- **Clarity:** can the agent tell done from not done? A vague bound invites premature completion. Sharpen the bound.
- **Demand:** "every modified model accounted for" forces thorough work where "produce a change list" does not.

The strongest criteria are both checkable and exhaustive: a command that exits 0, a list with no gaps.

## Leading words

A **leading word** is a compact concept the model already knows (_tight_ loop, _red_ test) that anchors a whole region of behavior in one token. Repeat it as a token, never as a restated sentence. When the same word lives in your prompts, your docs, and your code, the agent links them and reaches the material more reliably. The GLOSSARY's canonical terms work the same way.

## Prompt the positive

Steering by prohibition drags the forbidden behavior into context and makes it more available, not less. State the target behavior ("write one-line comments") so the banned one is never spoken.

A prohibition earns its place only as a hard guardrail you cannot phrase positively. Even then, pair it with the positive target so attention lands on what to do. This is why an `AGENTS.md` prohibition always names the alternative ("Never call the DB client directly — use repos in `src/repos/`").

## Pruning

- **Single source of truth.** Keep each meaning in one place, so a change is a one-place edit. Duplication costs maintenance and tokens, and inflates a meaning's prominence past its real rank.
- **The environment is a source of truth.** `package.json` scripts, config files, the directory layout, and `--help` output are sources of truth too. A doc that restates them is a **cache**: a copy of a lookup, worth its load only when the lookup is expensive. Cache what the agent cannot find by looking: the unwritten convention, the reason behind a choice, the gotcha no config confesses. Leave one-file, one-command lookups to the environment, where they cannot go stale.
- **Relevance.** Check every line: does it still bear on what the doc does? Without pruning, stale layers settle as **sediment**, because adding feels safe and removing feels risky.
- **The no-op test.** An instruction the model already obeys by default pays load to say nothing. Ask of each sentence: does it change behavior versus the default? When a sentence fails, delete the whole sentence rather than trim words from it. A leading word too weak to beat the default (_be thorough_) is a no-op too; the fix is a stronger word (_relentless_).
