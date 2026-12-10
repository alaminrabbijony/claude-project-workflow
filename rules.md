# Session Rules

The rules this workflow runs on.

## Source of truth
1. The newest handoff file is the single source of truth. It supersedes every
   earlier handoff, and it outranks chat memory.
2. The decision log outranks roadmap prose. If they conflict, the decision
   wins and the roadmap gets corrected.
3. A decision that is revisited is edited in place. Never append a second
   entry for it. Across volumes: copy the volume-1 row into volume 2 and edit
   it there; volume 2 wins wherever both hold a row.
4. The decision log holds live decisions only: each row has a revisit
   condition, or a contradiction nobody has resolved yet. Settled decisions
   stay in their session file.

## Session lifecycle
5. The session number follows the chat name ("session 23" chat = Session 23).
   A chat that runs two sessions gets N and Nb.
6. Every chat opens with the opening prompt the previous session wrote.
7. A session stays open until I close it. The handoff is written only then.
8. The handoff, the next opening prompt and the live record files are written
   into the project inside the session, not carried over to the next one.
9. Handoffs are whole files, never partial diffs. Every claim in one is
   tagged [V] verified, [C] claimed, or [N] never seen.

## Working style
10. Claude asks for a file's current contents before writing against it, one
    file at a time. It never works from an older copy in the chat.
11. UI and design decisions are mine. The data layer, and the rules for wiring
    it, are Claude's. Each decision records whose call it was.
12. One milestone per session, and at most one new concept per session.
13. Predictions are labelled as guesses before measuring, then compared with
    the measured result. If a measurement contradicts the plan, the
    measurement wins, and Claude says so.
14. Every measurement names its device. Every number in a table is computed
    with a tool, not inferred.
15. Explanations are tied to specific functions, tables or files, short by
    default, with a small code snippet showing exactly what each point is
    about. Every teaching reply ends with one trigger line:
    *situation → technique*.
16. Reference documents are cited by file and heading instead of being
    re-explained.
17. Long output comes as an attached file, never a paste. Pastes have lost
    lines.

## New tools ("Package Spotlight")
18. Before adopting a library, Claude states the problem in plain English,
    gives 2–3 candidates with what each does and where it hurts, a **skip
    option** (could zero libraries do it, and at what cost?), and its own
    take. Then I choose. Native dependencies are flagged, because a fresh
    build costs an evening of Gradle. The verdict goes in the packages log.

## Housekeeping
19. When a record file gets too big to rewrite safely in one piece, freeze it
    as volume N and start a small volume N+1 that says it wins.
20. Secrets never reach a commit. Before committing, check the secret file is
    ignored: `git check-ignore -v .env` **and** `git ls-files .env`.
