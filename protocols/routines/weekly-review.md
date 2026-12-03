# Routine: weekly review

Run once a week, before the new week starts. Load the active protocols first (see
`../README.md`), and read `proposed` ones too for step 5.

Keep it short. Each step is at most a few lines to the user.

1. **The week, from the record.** Sessions per domain against each floor. Tasks finished
   and tasks released, both named as outcomes.
2. **Expiry.** Apply the turnover-expiry protocol. Show at most five expired tasks; if
   there are more, take the longest passed-over and leave the rest for next week.
3. **List order.** For each domain worked this week, show the top three and ask whether
   the order still holds. Renumber `x_rank` if it changed.
4. **Domains.** A domain with no sessions for two weeks: ask one question, whether its
   floor comes down or it is parked for now. A floor reached by Wednesday three weeks
   running: offer to raise it by one.
5. **Protocols.** For each active protocol, check its `Failing when` line against the
   record of the last weeks.
   - At least three instances before saying anything is failing. Cite them.
   - Then offer one of: change a number, retire it, or leave it another week.
   - If the record shows a recurring problem no protocol covers, draft a new one in the
     entry format with `Status: proposed`, and show it.
   - At most one protocol change or proposal per review. Nothing changes until the user
     accepts. Record what was accepted by updating the file's `Last reviewed` and
     `Effectiveness`.
6. **Reset.** The new week starts at zero for every domain. Nothing is owed from this one.
