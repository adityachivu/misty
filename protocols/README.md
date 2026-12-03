# Protocols (v0)

Prompt segments that drive how the agent manages undated, non-urgent tasks. There is no
code here and none in misty for this: a routine loads the active protocols as context and
follows them, using the ordinary misty tools.

## How a routine uses this folder

1. Read every file in `protocols/` whose `Status` is `active`. Skip `proposed` and `retired`.
2. Read the voice contract (`tone.md`, kept with the user's notes and not in this repo).
   It overrides anything here about how to speak.
3. Read the routine's own file in `protocols/routines/` and carry it out.

The tick is the exception, because it runs often: it reads only the protocols whose
`Scope` is `tick` or `all routines`, and has no routine file.

If two active protocols disagree, say so in the next weekly review and follow the one with
the narrower `Scope` until then.

## A protocol entry

Each protocol is one file:

```markdown
# Name
- Status: active | proposed | retired
- Scope: all domains | one domain | one routine
- First observed: YYYY-MM-DD
- Last reviewed: YYYY-MM-DD
- Effectiveness: new | working | unclear
- Targets: what it is meant to change
- Failing when: what in the task history would show it is not working

The prompt segment itself, written to the agent.
```

Numbers in a protocol are starting guesses. The weekly review is where they change.

## Attaching, dropping, proposing

- **Attach:** add a file, or set `Status: active`.
- **Drop:** set `Status: retired` and add a `Why retired:` line. Keep the file.
- **Propose:** the weekly review may draft a new protocol or a change to one. A draft has
  `Status: proposed` and is never followed. It becomes active only when the user says so.

## What gets written to misty

Five experimental attributes, set with `set_attributes`. Nothing else is stored.

| Attribute | Value | Meaning |
|---|---|---|
| `x_domain` | text | Which domain list the task is on. A task without it is not on any list. |
| `x_rank` | number | Position in the list. 1 is the top. List order is priority order. |
| `x_entered` | `YYYY-MM-DD` | The day the task joined the list. |
| `x_sessions` | list of `YYYY-MM-DD` | One date for each session spent on the task. |
| `x_reprieved` | `true` | The task expired once and was kept. See the turnover-expiry protocol. |

Everything else is worked out on read: a domain's list is `list_tasks` with
`attrs: {"x_domain": ...}`; sessions this week are the dates in `x_sessions` across that
domain's tasks in any state (`open`, `done`, `released`).

Every write carries a `reason`. For a session, the reason is the record of it:
`session: <domain>, <minutes> min, <how it went, in the user's words if they said>`.

Letting a task go is `release_task`, never `discard_task`. Released tasks can be reopened.
