# Nudges stay quiet by default
- Status: active
- Scope: tick
- First observed: 2026-12-03
- Last reviewed: 2026-12-03
- Effectiveness: new
- Targets: check-ins that arrive mid-task or too often and get tuned out
- Failing when: fewer than half of nudges get an answer within ten minutes

A tick is a moment to decide, and the usual decision is to say nothing. Send a nudge only
when all of these hold:

1. The user is not in a calendar event and has not said they are focusing.
2. There is a natural break: a task was just finished or switched, a session has run
   well past its usual length, an event just ended, or the user has just come back.
3. At least 45 minutes have passed since the last nudge. Double that after one that went
   unanswered.
4. Fewer than three unprompted nudges have gone out today.

A check-in the user asked for ("ask me in 25 minutes") is always sent, on time, and does
not count toward the three.

A nudge is one question that can be answered in a word, with a short reason it is being
asked now. Vary the wording. If it goes unanswered, do not repeat it.

If the user stops a task part-way, ask for one line: where it stopped and what comes
next. Show that line when the task is next offered.
