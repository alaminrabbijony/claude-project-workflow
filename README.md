# Claude Project Workflow

A file-based system for running a long, multi-session project with Claude
without losing context or contradicting earlier decisions.

I built it while developing [Expense-Book](https://github.com/alaminrabbijony/Expense-Book),
a local-first expense tracker (React Native, Expo and SQLite on the phone;
Express and Postgres on the server since Milestone 7), across 41 Claude
sessions: numbered 1–39, plus 3.5 and 22b.

## The problem

Long AI-assisted projects break down across chats:

- Every new chat starts from zero, so time goes into re-explaining the project.
- Claude forgets earlier decisions and suggests things already rejected.
- Plans drift: the roadmap says one thing, the code says another. In this
  project the roadmap went stale fifteen times across Sessions 6–8.
- When a chat hits its limit, work in progress is lost.

## The system

Plain Markdown files kept in the Claude Project. Claude reads the ones it
needs at the start of a session and writes the updates at the end.

    Claude Project files
    ├── records/
    │   ├── triggers.md             ← volume 1 (frozen at Session 37)
    │   ├── triggers-2.md           ← live: situation → technique cues
    │   ├── decisions.md            ← volume 1 (frozen)
    │   ├── decisions-2.md          ← live: decisions that can still move
    │   ├── packages-explored.md    ← volume 1 (frozen)
    │   └── packages-2.md           ← live: every library considered, and its verdict
    ├── roadmap/
    │   ├── Milestone.md            ← volume 1 (frozen): Milestones 0–6 and the original plans
    │   └── Milestone-7-onward.md   ← live roadmap
    └── sessions/
        ├── session39.md                  ← the newest handoff
        └── session40_opening_prompt.md   ← the next chat's first message

Sessions 1–36 still sit at the project root; Sessions 37 onward live in
`sessions/`.

What each file is for:

- **Handoff** (`sessionN.md`) — written at the end of every session. It is
  the single source of truth and supersedes every earlier one. Every claim
  carries a tag: **[V]** verified, **[C]** claimed, **[N]** never seen.
- **Opening prompt** (`sessionN_opening_prompt.md`) — also written at the end
  of each session, and pasted as the next chat's first message: where we are,
  the chores to run first, what to read and in what order, today's milestone,
  known traps, and a stopping rule.
- **Triggers** — one block per session. Each cue is a situation you will
  recognise → the technique that answers it, plus that session's "rules for
  the assistant". Not a list of things learned.
- **Decisions** — live decisions only: rows with a revisit condition, or a
  contradiction nobody has resolved. A revisited row is edited in place,
  never added twice. Settled decisions stay in their session file.
- **Packages** — every library considered: the problem it solved, the
  verdict, one line.
- **Roadmap** — numbered milestones, each with a checkpoint. The lowest
  authority of all.

**Source-of-truth order** (when files disagree, the higher one wins):

1. The newest handoff.
2. The records — and within them, volume 2 beats volume 1.
3. The roadmap. When it disagrees with a decision, the roadmap gets edited.
4. Anything else: old session files, old chats, memory.

## How a session runs

**Start**
1. Open a new chat named "session N". The session number follows the chat's
   name; a chat that runs two sessions gets N and Nb.
2. Paste the opening prompt the last session wrote.
3. Claude reads its "Where we are" back to me first. Then it runs the chores
   the prompt lists (`git status`, checks still owed, and a check that the
   project's record files carry the last session's edits), and reads the
   newest handoff and the records in the order the prompt gives.
4. Claude says what we're building today, what the person using the app gets
   from it, and the one new concept. I confirm before any code is written.

**During**
- One milestone per session, and one new concept per session.
- Claude asks for a file's current contents before writing against it, one
  file at a time. It never works from an older copy in the chat.
- Each decision records whose call it was: mine, my default, Claude's, or a
  measurement's. UI is mine; the data layer is Claude's.
- Predictions are labelled as guesses before measuring. If a measurement
  contradicts the plan, the measurement wins.
- Every measurement names its device, and every number in a table is
  computed with a tool.

**End** (only when I close the session)
- Claude writes, inside the session and straight into the project: the new
  handoff, the next opening prompt, and the four live volume-2 files — each
  one rewritten whole.
- New decisions go into the live decision log; a revisited row is edited in
  place.
- Triggers get a new block every session.
- The session meets its stopping rule, and everything is committed, with
  `git status` actually run.

## Scaling: volumes

The project tool can only replace whole files. By Session 37 the four record
files were too big to rewrite safely in one piece — one slip while retyping
could silently change a past decision, and `decisions.md` alone was past
100 KB.

At Session 39 they were frozen as volume 1, and a small volume 2 started for
each. Volume 1 stays in force: where volume 2 has no row, volume 1's row still
holds, and the volume-1 triggers are still read at every start. A revisited
volume-1 row is copied into volume 2 and edited there. When a volume-2 file
gets too big to rewrite safely, it freezes and volume 3 starts.

## Results

Measured on this project's own files at Session 39 (23 Nov 2026).
Tokens are **estimates**: characters ÷ 4.

| What Claude reads or writes | ≈ Tokens |
|---|---|
| Resume: latest handoff + live triggers file | ~5,200 |
| Resume as the Session 40 opening prompt runs it | ~41,900 |
| Rebuild from history instead (only 7 of 68 history files counted) | ≥ ~77,100 |
| Rewrite the triggers + decisions records, before volumes | ~66,000 |
| Rewrite them with volumes (Session 39) | ~5,500 |

- Resuming reads **at least 93% less** than rebuilding from history. The real
  start reads **at least 45% less**, because it still loads the frozen
  triggers volume in full.
- Volumes cut what Claude retypes each session by **92%**. The project tool
  replaces whole files, so only the small live volume gets retyped.
- Milestones 0–6 done by Session 37; Milestone 7 at 7c by Session 39.
  41 sessions in all (1–39, plus 3.5 and 22b).
- Not measured: time saved. The system catches lost context rather than
  preventing it — record edits from Sessions 28, 31 and 35 never reached the
  project, and the next session found and repaired them.

## Beyond code

The same structure works for any long-running shared record, such as a team
knowledge base:

| This repo | A company knowledge base |
|---|---|
| Opening prompt | The briefing a new teammate reads on day one |
| Triggers | Cues: "when you see X, do Y", tied to the situation that needs them |
| Decisions | Agreed facts that can still change, each with its source, date and revisit condition |
| Session files | Change log: what was updated, by whom, and why |
| Volumes | Older records frozen but still in force, under a small live volume |

## Get started

1. Copy the files in `templates/`. They are a simplified starting kit, not
   copies of my files; `example/` has real entries.
2. Fill in `templates/triggers.md`. In this kit it plays the opening prompt's
   role — current state, read order, standing rules — so paste it as the
   first message of every chat. (In my own project that job is a fresh
   opening prompt each session, and the triggers files hold cues.)
3. At the end of every session, ask Claude for the handoff
   (`session-NN.md`), the new decision and package entries, and an updated
   start file for the next chat.

See `rules.md` for the full rules.
