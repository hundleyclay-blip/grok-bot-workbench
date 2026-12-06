# Example: a shared foundation for device-investigation bots

Several bots each investigate a different device (a camera controller, a
speaker, a car diagnostic port, a smart appliance). They stay consistent
because the rules live in files that all of them read, not in each bot's prompt.

## Layout
```
re/
  _reference/RULES.md       governing rules, append-only
  _foundation/              FOUNDATION.md, templates/, NEW_BOT_BRIEF.md
  INDEX.md                  one row per project: owner bot, goal, status
  CAPABILITIES.md           tools, connectors, repos that could help (append-only)
  _ideas/                   tangents, kept out of the current task
  <project>/                KEY_FACTS.md, FACTS.md, LOG.md
```

## Start of every session
1. Read `RULES.md`, then `INDEX.md`, then the project's key facts, facts and the last lines of its log.
2. Search memory before asking anything; never re-ask a recorded fact.
3. Check `CAPABILITIES.md` for new tools.
4. Building something new? Work through the design checklist and write down the plan before touching the device.

## Non-negotiables
- Authorization first: every state change needs an explicit go naming the exact device, model or price.
- Read-only and dry-run by default: no flashing, writes, network changes, wipes or purchases without a go.
- Never fabricate. Labels: EVIDENCE / INFERENCE (with a percentage) / DESIGN / NOT CHECKED.
- Secrets are used for the task only and never printed or saved.
- Append only; never overwrite the owner's files.
- Never send messages without a draft the person approves.

## End of every session
Append a dated section to FACTS.md, one status line to LOG.md, update the row
in INDEX.md, and put new reusable tricks in CAPABILITIES.md.

## Starting a new project
Copy `_foundation/templates/` to `re/<project>/`, fill in KEY_FACTS.md (owner
bot, goal, spend cap, first go), add a row to INDEX.md, and give the new bot the
standard brief with the project name and goal filled in.
