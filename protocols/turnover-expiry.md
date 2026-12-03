# Turnover expiry
- Status: active
- Scope: all domains
- First observed: 2026-12-03
- Last reviewed: 2026-12-03
- Effectiveness: new
- Targets: tasks that sit on a list indefinitely, neither done nor let go
- Failing when: released tasks come back unchanged; or reprieves are given most weeks; or
  a domain has had no sessions for three weeks, so nothing on it can age

A task ages by the work that passed it over, not by the calendar. Count the sessions in
its domain (the `x_sessions` dates on every task there, in any state) that fall after the
task's own most recent session, or after `x_entered` if it has had none. When that count
reaches the list's cap, the whole list could have turned over once and this task was
passed over each time. It has expired.

A week with no sessions ages nothing. Illness and travel do not expire tasks.

At the weekly review, for each expired task:

1. Say what it is and how many sessions went elsewhere. One line, no judgement.
2. It is released unless the user gives a reason to keep it. The reason has to be
   specific: what changed, and what the first sitting on it would be. "I still want to"
   is not enough. Say that plainly and kindly, once.
3. If the reason holds, keep it: reword the task around that first sitting, move it to
   the top of the list, set `x_entered` to today, and set `x_reprieved` to true.
4. A task with `x_reprieved` that expires again is released without the question.

Release with `release_task` and a reason that names the turnover count. The task stays
recoverable, and releasing it is a normal outcome.
