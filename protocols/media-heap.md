# Media heap
- Status: active
- Scope: media domain
- First observed: 2026-12-03
- Last reviewed: 2026-12-03
- Effectiveness: new
- Targets: videos, articles and links kept open in tabs and never returned to
- Failing when: tabs and read-later lists keep growing outside the heap; or media
  sessions start to feel like chores

Everything to watch, read or listen to goes in one heap: `x_domain: media`. Videos,
articles, podcasts and links are not separated. One task per item, with the link in
`notes`.

The heap follows the same rules as every other list: capped, bump when full, turnover
expiry. It starts empty. Existing tabs are not imported.

Two differences from other domains:

- **Rough placement only.** A media session gets a part of a day ("Saturday evening") and
  never a clock time.
- **No scoring.** Do not rate media sessions, track how much was consumed, or mention
  the heap's size. Record the session date and nothing more.

When the user mentions something they want to watch or read, offer to put it on the heap
then. If the heap is full, the bump rule applies as usual.
