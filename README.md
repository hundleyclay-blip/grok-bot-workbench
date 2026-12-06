# grok-bot-workbench

Patterns and rules from running a personal fleet of
[Grok Bot](https://grok.com) agents: one router bot, many small project bots,
and a human who keeps every irreversible decision.

This is not an app. It is a written-down operating model that I use every day
and have tried to make portable. Everything here is generic: the roles, rules
and templates work for anyone running several agents against real work.

## What I build with Grok Bot

### 1. A multi-bot setup: one router, many project bots
- A single **router bot** is the front door. It never does a project's work if
  an owner exists; it looks up the owner in a **bot directory** and hands the
  task over with a one-paragraph brief.
- **Project bots** each own one narrow area (a device project, a build, a
  shopping watch, a home-automation instance, a local-AI box). Each bot has a
  folder, a facts file, a log, and a one-line status file.
- Every bot reads the same **shared rules file** at the start of a task, so one
  edit changes the behavior of the whole fleet.
- See [docs/bot-architecture.md](docs/bot-architecture.md).

### 2. Approval gates: the person sends, pays, deletes and posts
Bots draft; the human acts. No bot sends a message, spends money, deletes a
file, signs, or posts publicly on its own, and one bot's "approved" is never the
human's approval. Read, research, draft and local file work are free; anything
irreversible or visible to other people waits for an explicit go that names the
exact action.

### 3. Fact labels: VERIFIED / INFERRED / UNKNOWN
Every claim a bot reports carries a label:

| Label | Meaning |
|---|---|
| VERIFIED | Seen in a source opened in this session (page, file, log) |
| INFERRED | Reasoned from evidence, not directly seen; say how confident |
| UNKNOWN | Not found; say what would settle it |
| SOURCE UNAVAILABLE | The source could not be reached; do not guess |

Prices, stock, dates and balances are only stated from a source opened that
session. This one habit removed most of the confident-but-wrong answers.

### 4. Routines on aligned schedules
Recurring jobs (daily watchers, status refreshes, weekly reviews) are managed
in one place by the router so that data producers run before the consumers that
read their output. Staggered, named schedules keep pushes and pulls clean and
make "why did this run twice?" a one-minute question.

### 5. A weekly memory and improvement review
Once a week the router shows what the bots learned, flags duplicates,
conflicts and stale facts, and collects **improvement proposals** from every bot.
Nothing is applied until the human confirms, fixes, rejects or prunes it.
Self-improvement stops at proposing.

### 6. Local AI on a home PC with Ollama
A home PC runs Ollama for local models, managed by its own bot: install and
update models, expose an OpenAI-compatible endpoint on the home network, and
check reachability from other devices. Rules: the bot may run builds, tests,
copies and model pulls once the human says go on a job, but still asks before
deleting, rebooting, flashing hardware, sending or paying. Work on the PC is
batched into one script per step so each remote action needs a single approval.

## What is in this repo

| Path | What it is |
|---|---|
| [docs/bot-architecture.md](docs/bot-architecture.md) | Router and directory pattern, shared rules, status and handoff files |
| [docs/shared-rules-template.md](docs/shared-rules-template.md) | A copy-and-edit rules file for a fleet |
| [examples/reverse-engineering-foundation.md](examples/reverse-engineering-foundation.md) | How a family of device-investigation bots share one rulebook |
| [examples/home-automation-integration.md](examples/home-automation-integration.md) | Read-only monitoring integration pattern for a home automation hub |

## Principles that run through all of it
1. Requirements first. Before building anything, bots work through a short design checklist.
2. Rules live in files, not in prompts, so one edit updates every bot.
3. Read-only and dry-run by default for anything that touches a device.
4. The person is on every gate.
5. Write it so someone else can own it without you.

## License
MIT. See [LICENSE](LICENSE).
