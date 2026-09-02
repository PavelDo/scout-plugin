---
phase: core
name: signal-mining
slot: signal-mining
mode: [briefing, consolidation]
requires: null
---

## Enablement — Off by Default

Read `scout-config.yaml` before doing anything else in this phase. If `signal_mining.enabled` is not `true`, **skip the phase entirely**: create no file, append no evidence, ask nothing. The key is absent from every vault created before this shipped, and absent is not `true` — so an existing vault stays exactly as it is until {{USER_NAME}} opts in.

## The Second Pass

The action-items pass asks what {{USER_NAME}} has to *do*. This pass asks a different question of the same ingested content: **what keeps coming up that nobody has decided about?**

Run it after today's action-items list is composed — "untracked" is measured against that list, the open `task` entities, and the project files. Two shapes qualify:

- **`theme`** — a subject that surfaces across independent sources and appears in no action item, no task entity and no project file.
- **`contradiction`** — content that cuts against a priority {{USER_NAME}} has written down (a quarter framed as consolidation while three threads scope new work).

A subject the action-items pass already tracks is not a signal. That pass owns it.

## The Ledger — `knowledge-base/signals.md`

Each signal owns an entry under `## Evidence Log` and one row in `## Signal Summary`. `templates/signals.md.tmpl` is the source of truth for that table's header; the shape below is what to create the file with when it is absent, which is the case for any vault seeded before this pass shipped:

```markdown
| Signal | Kind | Count | Status | Last Seen |
|--------|------|-------|--------|-----------|
```

`Status` runs `Open` → `Asked`, then whatever {{USER_NAME}} writes (`Tracked` / `Declined`). `Last Seen` is the date of the newest evidence line and is written **only** when evidence is appended — no other event touches it. Evidence entries are append-only, one line per source:

```markdown
### <slug> — <one-line statement of the theme>
- `<connector>:<stable-id>` — <YYYY-MM-DD> — <what this source said>
```

### Hard Rule — The Count Is a Length, Not a Counter

`<stable-id>` must be immutable for that piece of content: a message timestamp, a thread id, a file path, an issue or PR URL, a meeting date + slug. **Before appending, check whether the key is already listed — ledger-wide, not just under this signal.** A source id recorded anywhere in the log is never appended a second time; if it is already there, do nothing, not even a date bump. (A source speaking to two themes therefore counts once, toward whichever it reached first. That under-counts, which is the direction this pass is built to fail in.)

Slugs are free text, so **before minting a new signal, scan `## Signal Summary` for a row that already means the same thing** and append to that one instead. The same subject phrased two ways across two runs is one signal, not two.

`Count` is the number of evidence lines under that signal. Recompute it by counting them; **never `+1` a stored number.** An increment counts *runs*, so a second pass over a corpus already read inflates it. The count must be a function of the corpus alone — that is what makes two runs over the same content agree. (The mistake audit next door does increment. It is counting a different thing.)

### Hard Rule — Nothing Below Three Leaves the Ledger

A signal below `Count: 3` is recorded and **nothing else**. It gets no action-item row in any tier, no line in Today's Focus, no Scout Digest entry, no mention in the wrap notification, no review-queue item. Recording is not recommending — two sources is a coincidence with a paper trail.

### Hard Rule — At Three, Ask Once, as a Question

When a signal reaches `Count: 3` **or more** while `Status: Open`, surface it **exactly once**, then set `Status: Asked`. `Asked` is terminal for surfacing: later evidence still appends and still raises the count, but the question is never re-asked. {{USER_NAME}} moves it to `Tracked` or `Declined` from there.

**The channel is the Scout Digest's "Your Input Needed" table** — one row, in the digest the action-items phase already maintains. That table is the vault's existing surface for questions awaiting {{USER_NAME}}'s answer, it is one-per-day and shared across every run, and a table row carries none of the urgency a wrap-notification push would imply. (It qualifies under that table's own rule: until {{USER_NAME}} answers, the signal's disposition is blocked.) Its `Priority` cell is always 🟢 — asking whether an absence is deliberate is never itself urgent.

The digest is rewritten in place through the day, so **the ledger's `Status: Asked` is the memory that the question was asked; the digest row is only the delivery.** Never re-derive "have I asked this?" from whether the row is currently rendered.

The surfaced row names the observation and the absence, then stops:

- **Good (a question):** "Onboarding drop-off has come up in three separate places this month and isn't in any open item — is that deliberate?"
- **Bad (an instruction):** "Add an onboarding drop-off review to this week's priorities."

Do not propose the action, estimate the effort, name an owner, or raise the priority cell above 🟢. The question ends at the question mark.

### Hard Rule — Counting Is {{INSTANCE_NAME}}'s Job, Judgment Is {{USER_NAME}}'s

**FORBIDDEN at any count:** writing an action item from a signal, minting a task entity, opening a tracker issue, editing a project file's priorities, or promoting a signal into Today's Focus. A signal becomes work only when {{USER_NAME}} says so — it then enters the action-items file through the normal path, and its row goes `Tracked`.

## What this pass does not do

Three is a repetition threshold, not an importance threshold. This pass counts recurrence; it cannot tell a theme that matters from one that merely repeats, and a noisy vendor thread reaches three as easily as a real strategic gap. Sameness is a judgment call too: the dedupe scan above collapses two phrasings of one theme only when {{INSTANCE_NAME}} recognizes them as one, and when it does not, the theme sits as two rows at count 2 and neither ever asks. Under-counting is the intended failure direction — an unasked question costs less than a confident wrong one — but it is a limit, not a feature.
