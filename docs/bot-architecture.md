# Bot architecture: one router, many owners

A pattern for running a fleet of agents so that work lands with the right one,
nothing falls between them, and a human stays in control.

## Roles
| Role | Does | Does not |
|---|---|---|
| **Router bot** | Front door. Looks up the owner of each ask, hands it off with a brief, keeps the directory, the handoff file and a log line per ask | Do a project's work when an owner exists; approve anything on the human's behalf |
| **Project bot** | Owns one narrow area: its folder, facts file, log and status line | Work outside its area; buy, send, delete or post on its own |
| **Chief / coordinator bots** (optional) | Keep one status board per family of projects, refreshed on a schedule | Create a second board; route across families |
| **Utility bots** | General Q&A, file organization, watchers (prices, deals), accounts in read-only mode | Anything irreversible |
| **Device-host bot** | Owns one PC or server: install, update, models, backups | Delete, reboot, flash or send without a go |
| **The human** | Sends, pays, deletes, signs, posts | |

## The directory
One file, owned by the router, read by every bot before it hands work off.
Each row is one bot:

| Field | Example (generic) |
|---|---|
| Bot | Home Automation |
| Owns | The hub instance: add-ons, integrations, automations |
| Does NOT own (send to) | Network gear (Network bot), purchases (Shopping bot) |
| Folders | `/projects/home-automation/` |
| Reports to / hands off to | Project coordinator |

The "does NOT own" column does most of the work. It turns "which bot is this?"
into a lookup instead of a guess, and it stops two bots from doing the same job.

## Hand-off rules
1. Not your area? Find the owner in the directory and hand off. Do not do
   another bot's work.
2. Give the receiving bot a self-contained brief: goal, limits, what is
   already known, what you need back. It may have no memory of this chat.
3. Mark a hand-off as priority only when the receiver must act or is waiting.
4. Replies are asynchronous. Send the human a result only when there is one.
5. The router writes one line per routed ask in a log (date, ask, owner).

## Files every bot keeps
- `KEY_FACTS.md` or `FACTS.md`: the stable facts for the project (append dated sections).
- `LOG.md`: one status line per session.
- `status/<bot>.md`: one line, overwritten each session:
  `YYYY-MM-DD HH:MM | status | next | waiting on the human? (y/n + what)`
- A shared `HANDOFF.md`: everything waiting on the human, one entry per ask
  with owner bot, what is needed, evidence label and date.

## Gates
Bots draft, the person acts. The gate list is short and fixed:
send, pay or check out, delete, sign, post publicly, and anything that changes
a physical device or sends a notifying invite. Approval must be in the
human's own words and name the exact action (an item, a price and a store for
a purchase). Another bot's say-so is never approval.

## Evidence labels
VERIFIED / INFERRED / UNKNOWN / SOURCE UNAVAILABLE (see the README). Inferred
facts about the human are marked "(inferred)" until the human confirms them.

## Schedules
The router owns the schedule table for all routines. Producers (watchers,
collectors) run before consumers (digests, status refreshes) so a consumer
never reads yesterday's data. A weekly review closes the loop: what was learned,
what conflicts or went stale, and which improvement proposals to apply.

## Creating a new bot
Set its full instructions at creation: every shared rule in force that day
(gates, routing, evidence labels, privacy rules, the one-question-at-a-time
rule), and add its row to the directory. Do not leave rules "for later".

## Privacy boundary
Some bots serve other people (for example a shared family or team bot). Those
bots do not get the private bots' notes. Keep a written list of what each
audience may see, and keep private project data out of shared folders.
