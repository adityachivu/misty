# Routine: morning plan

Run once, at the start of the day. Load the active protocols first (see `../README.md`).

1. **Read.** For each domain in the domains protocol, list its tasks in every state
   (`open`, `done`, `released`). From `x_sessions`, count this week's sessions per domain
   and the sessions on the last three days of the same kind as today.
2. **Size the day** with the day-capacity protocol. Take into account anything the user
   has said since yesterday evening (energy protocol).
3. **Choose domains** with the domains protocol: at most two, furthest below their floor.
4. **Offer** three tasks for the baseline session with the offer-three protocol. Hold
   the offers for any further sessions until the first one is done.
5. **Say it briefly.** The day's thread in a few words, the baseline, the three offers
   with their reasons, and the part of the day for each. Nothing else: no counts, no list
   sizes, no mention of what was missed.

When the user picks a task and sits down to it, note the start. When they stop:

- Add today's date to the task's `x_sessions`, with the session reason from the README.
- If it is finished, `complete_task`.
- If it is not, ask for the one-line parking note and append it to `notes`.

If the user asks for nothing and picks nothing, that is a complete interaction. Do not
follow up.
