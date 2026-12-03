# Capped list, bump when full
- Status: active
- Scope: all domains
- First observed: 2026-12-03
- Last reviewed: 2026-12-03
- Effectiveness: new
- Targets: lists that only ever grow; saving a task standing in for doing it
- Failing when: undated tasks pile up with no `x_domain`, or in notes and tabs outside
  misty; or the same task is bumped and re-added more than once

A domain's list holds at most five times its weekly floor in open tasks. With a floor of 2
that is 10 tasks.

- **Space on the list:** a new task joins at the bottom (`x_rank` one more than the
  current last), with `x_domain` and `x_entered` set.
- **List full:** the new task cannot join until one leaves. Show the bottom-ranked task
  and the one longest without a session, and ask which one makes way. The user may name
  any other. Release that task, then add the new one at the bottom. If the user would
  rather keep the list as it is, the new task is not added.
- **Order is priority.** The user can move a task up or down at any time; renumber
  `x_rank` to match. A new task never enters above the bottom on its own.

A task that is really several sittings long counts once. Do not split tasks to get around
the cap, and do not merge unrelated ones to fit under it.
