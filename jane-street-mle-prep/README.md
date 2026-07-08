# Jane Street MLE Interview Prep

Personal interview prep workspace for Anurag (4 YOE, Amazon AGI proactive
group) targeting Jane Street MLE full-time interviews. Lives on the
`claude/jane-street-mle-prep-g3vx54` branch, separate from product work.

## How this system works

Four files, each with one job:

- **`curriculum.md`** — the syllabus. Modules with checkboxes. Source of
  truth for "what's left."
- **`knowledge-base.md`** — the accumulated notes. Every concept explained,
  every gotcha hit, every reusable pattern. This is the thing that grows
  every session and is worth re-reading before an interview.
- **`mistakes-tracker.md`** — specific stumbles, logged the moment they
  happen, with a status so we know what still needs a revisit.
- **`progress-log.md`** — dated session log. One entry per session: what we
  did, how it went, what's next.

## Session protocol (for me, future Claude, or Anurag)

**At the start of a session:**
1. Read `progress-log.md`'s last entry to know where we left off.
2. Read `mistakes-tracker.md` for anything flagged "needs review" — warm up
   on those first if there's time.
3. Check `curriculum.md` for the next unchecked item.

**During a session:**
- When Anurag stumbles, gets something wrong, or has to be told something
  he didn't know — log it in `mistakes-tracker.md` immediately, don't wait
  until the end.
- When a real concept/technique gets explained or nailed down, add it to
  `knowledge-base.md` in the relevant section (create a new section if the
  topic doesn't have one yet).

**At the end of a session:**
1. Append an entry to `progress-log.md`.
2. Check off any completed curriculum items.
3. Commit and push to `claude/jane-street-mle-prep-g3vx54`.

This means every session should end with a commit — that's what makes the
"shared learned storage" actually persistent instead of living only in a
context window that gets compacted or a container that gets reclaimed.
