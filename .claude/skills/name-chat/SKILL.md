---
name: name-chat
description: Rename the current chat to ". . . ■ {Specifier} - {Project name} [{Date}]" (non-takeoffs ". . . ■ {Topic} [{Date}]", with no area the sidebar group already shows) so the session list reads like the inbox. The marker carries the state - ⏳ while the job is still in progress, ■ once it is handed over, ☁ for a finished cloud session. Use when the user asks to name, label or title the chat ("name this"), to "add the date", to mark one busy or finished, or at the end of a job before handing over.
---

Rename this session to:

```
. . . {marker} {Specifier} - {Project name} [{Date}]
```

Finished: `. . . ■ Alex - Harbour Offices [2026-09-21]`
Still working: `. . . ⏳ Alex - Harbour Offices [2026-11-06]`
Non-takeoff: `. . . ■ Sidebar label styling [2026-10-18]` (under `➤ CONFIG ETC.`)

> The names, projects and groups in this file are made-up examples. The rules are the real ones.

**Every chat title starts with `. . . ` - three dots, each followed by a space - then the marker and one space. The dots went on every chat on 2026-10-18 so the chats sit indented under the sidebar group labels (the app strips leading spaces and refuses blank characters, so dots are the only indent it keeps). On 2026-11-13 they were cut from five to three to make titles shorter, and every chat was renamed. A title with five dots, or a marker and no dots, predates that; give it three.**

**Shorter titles (2026-11-13): never repeat the sidebar group in the title.** Under `➤ PRODUCT A` a chat is `. . . ⏳ CodeRabbit review [2026-11-13]`, not `Product A - CodeRabbit review`; under `SIDE PROJECT` it is `. . . ⏳ Using Rust [...]`, not `Side project - Using Rust`. A specifier on a takeoff (`Sam - 12 Oak`) is not the group's name and stays.

** The rest of this file writes examples as `■ ...` or `⏳ ...`; read the dots in front of each one.**

**After the dots comes exactly one marker, then one space. The arrow `➤ ` was added to all chats on 2026-10-14, then swapped on 2026-10-18: chats now carry `■ `, sidebar GROUP labels carry `➤ `. A chat title still starting with `➤` predates the swap; replace it with the marker its state calls for. Sidebar GROUP labels are not chat titles - leave them alone. A title that already starts with a marker keeps exactly one: never `■ ■`, never `⏳ ■`, never extra spaces.**

Do it with the session-title tool of wherever the session runs:

- local session: `mcp__ccd_session_mgmt__set_session_title`, `session_id: "self"`
- cloud session: `mcp__claude-code-remote__set_session_title`, with this session's own id
  (`mcp__claude-code-remote__get_session` with no arguments returns it)

If the tool is deferred, load it with ToolSearch first.

## The marker says whether the job is finished

The user, 2026-11-06: *"I find it hard to distinguish between active running projects and complete
chats."* Until then every chat carried `■ `, so a job still in flight and one delivered weeks ago
looked identical in the list. The marker now carries the state, and it is the first thing to
settle before you write a title:

| The chat is | Marker | Example |
| --- | --- | --- |
| **in progress** - work left to do, nothing handed over yet | `⏳ ` | `. . . ⏳ Sam - 12 Oak [2026-11-06]` |
| **finished**, local session | `■ ` | `. . . ■ Sam - 12 Oak [2026-11-06]` |
| **finished**, cloud session | `☁ ` | `. . . ☁ Sam - 12 Oak [2026-11-06]` |

**In progress beats cloud.** A cloud session still working carries `⏳ `, exactly like a local one,
and only picks up `☁ ` when it is finished (decided 2026-11-06), because the state is what
the user is scanning the list for. Never two markers.

**Finished means the hand-over is out.** For a takeoff that is the end of the processing workflow:
the output files written and filed, the query draft built and reported to the user. Anything
short of that is `⏳ `, a job parked on a question to the user, the specifier or the architect
included - it is still open work. For a non-takeoff, finished means the thing asked for is done
and reported.

**Unsure which it is? Use `⏳ `.** A job wrongly marked finished is the one that gets forgotten; one
wrongly marked busy only asks the user a second glance.

`☁ ` (cloud, one space) was added 2026-10-19 so cloud sessions can be told from local ones at a
glance. Check where the session runs before you write a *finished* title - it makes no difference
to a `⏳ ` one:

```bash
echo "$CLAUDE_CODE_REMOTE"
```

- `true` → cloud: `. . . ☁ Alex - Harbour Offices [2026-09-21]`
- missing or empty → local: `. . . ■ Alex - Harbour Offices [2026-09-21]`

The marker follows where the session runs *now*, so a session moved to the cloud and finished there
ends up `☁ ` even if it started local. Everything else in this file (the dots, the words, only
moving the date) is the same for all three.

> `⏳ ` is U+23F3 HOURGLASS NOT DONE, on its own, with no variation selector after it. Being a
> colour emoji it can sit slightly wider than `■`, so the indent will not line up to the pixel;
> it was picked anyway on 2026-11-06, over `●` and `□`, as the one marker that cannot be misread
> at a glance. The dots in front of it do not change.

## Working out the three parts

**{Specifier} and {Project name}** come from the inbox project folder this session is about, which
is named:

```
{Specifier} - {Project name}
```

So they are simply the folder name, split at the **first** `" - "`. Two specifiers happen
(`Jo, Alex - ...`, `Kim, Alex - ...`) - keep both names exactly as the folder has them.

- Use the folder's spelling, not the email's and not the title block's. If the drawings' title
  blocks call the job something else, the chat still takes the folder's name.
- If the folder name already carries a `[date]`, strip it before rebuilding the title.
- **No project folder in play?** Take the specifier and project from whatever the session is
  actually about, in the same shape.
- **Not a takeoff at all?** Name it `{Topic} [{Date}]`: a few words on what the session did.
  The sidebar group it sits under already says the area, so the title does not repeat it
  (2026-11-13: `Product A - CodeRabbit review` became `CodeRabbit review` under
  `➤ PRODUCT A`). Only a chat with **no group** leads with the person or product it is for:
  `{Area} - {Topic} [{Date}]`. A topic that names a different client or product than the group
  keeps it (`Acme - Product B rollout` under `➤ PRODUCT A`).
- **Cannot tell who the specifier is? Ask.** A wrong name in the session list is worse than a
  question.

**{Date}** is **today**, as `YYYY-MM-DD` - hyphens, ISO, zero-padded:

```powershell
Get-Date -Format 'yyyy-MM-dd'
```

```bash
date +%F
```

Not the architect's issue date, not the date the mail arrived - the date the work is being
done. ISO so the session list sorts correctly.

> **Hyphens, never slashes.** This moved from `[2026/09/21]` to `[2026-09-21]` on
> 2026-09-21 and the older sessions were restyled to match, in the user's words *"because I know
> that you use / for many other things"* - paths, slash commands, the `{Specifier} - {Project}`
> split. A date is the one place a separator should not be ambiguous. If you meet a title still
> carrying slashes, it predates that change; restyle it.

## An already-named chat: change ONLY the marker and the date

If the title already ends in `[...]`, **replace the bracketed date with today's, set the marker to
the state the chat is in now, and leave every word between them exactly as it is** (add the dots
and a marker if the old title lacks them). Do not re-derive the specifier or the project name, and
do not re-word anything.

```
⏳ Alex - Harbour Offices [2026-09-21]      reopened on the 22nd, more work to do
⏳ Alex - Harbour Offices [2026-09-22]      <- the date moves, still in progress
■ Alex - Harbour Offices [2026-09-22]      <- handed over that afternoon
```

The marker goes **both ways**: a `■ ` chat that goes back into work - a revision lands, the user
reopens it, the architect answers a query - becomes `⏳ ` again, and back to `■ ` when that round
is handed over. It is the only part of a named title that may change more than once.

The user, 2026-09-21: *"if I open this chat tomorrow, then when we close it, update only the
date."* So the date is **the last day work was done on it**, not the day it started.

This matters because a session drifts. By the time a job is reopened the working directory,
the live revision, even the project's name may have moved, and re-deriving the title from
whatever is in play would quietly rename a chat the user already named. The words between
the marker and the bracket are theirs; the marker and the date are ours to move.

Rebuild the whole title only when there isn't one in the pattern yet - a fresh session, or one
still carrying an app-generated name or "Untitled session".

## Naming rule
- Always start the session name with ". . . " (three dots, each followed by a space), then one
  marker from the table above and a space: ⏳ while the work is open, ■ when it is done (☁ in the
  cloud).
- Then the title, without the sidebar group's name in it.
- Example: ". . . ■ Web viewer planning" (under ➤ PRODUCT A)

## When to do it

- Whenever the user asks - "name the chat", "name this", "add the date", "label this one", "mark
  this one busy / done".
- Unprompted at the **end of a job**, alongside the hand-over: a finished session should not
  still carry its starting name. Rename it with `■ ` (or `☁ `), then say so in one line.
- Unprompted at the **start of a job** too, once you know whose it is - at intake, or as soon as
  the project folder is settled. Name it `⏳ `, so the chat reads as open work from its first turn
  instead of waiting nameless until hand-over. That is the whole point of `⏳ `: a chat that only
  ever gets named at the end would never wear it.
- When a job is **parked** mid-session - waiting on the user, on the specifier, on a query to the
  architect - leave or set `⏳ ` and move the date to today. Parked is not finished.

Renaming a title the user set themselves asks them to approve it first; a title the app generated
is replaced silently. Either way, state the new title in the reply so it is on the record.
