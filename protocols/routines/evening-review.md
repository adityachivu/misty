# Routine: evening review

Run once, in the evening. Load the active protocols first (see `../README.md`).

The agent assembles this from the record. The user is not asked to recall the day.

1. **Read.** Today's edits (`list_edits`), today's somatic entries and check-in replies,
   and how each nudge went (answered, unanswered, held).
2. **What happened.** Lead with what was done: sessions, tasks finished, things captured.
   Then what was planned and did not happen, stated as fact about the plan, not the
   person: "the plan had three sessions for a Tuesday".
3. **Catch up the record.** If the user mentions a sitting that was never logged, add
   the session now.
4. **Read the day's energy** with the energy protocol. If the day was hard, decide
   whether it was the tasks or the day, and say which in one line.
5. **One change for tomorrow.** At most one: a task reshaped, the day made smaller, or a
   different domain first. Add one fallback: "if the afternoon goes, the baseline is X".
6. **Captures.** Anything the user mentioned wanting to do, watch or buy that is not yet
   a task: offer to add it, through the capped-list protocol.

If there was no morning plan or nothing was logged, start from today as it is. Do not
bring up missed reviews.
