# Where everything is in OpenClaw

With Claude Code, everything is in your app's folder, and Claude Code's own parts are under `.claude`. With OpenClaw it's split in two: some files are in your app's folder, and the rest is in OpenClaw's own folder on your computer.

## In your app's folder, saved in git

| What | OpenClaw | Claude Code |
|---|---|---|
| The rules and how to do each kind of work | `AGENTS.md` and `.app-director/` | The same files |
| The design and the task list | `product/` and `TASKS.md` | The same files |
| The check | `tools/` and `.githooks/` | The same files |
| The skills | `.agents/skills/` | `.claude/skills/` |
| What the builder, the reviewer and the researcher are told | `.openclaw/plugin/roles/` | `.claude/agents/` |
| The scripts that stop or ask | `.openclaw/plugin/guards/` | `.claude/hooks/` and `.claude/settings.json` |
| The setup and the test | `.openclaw/setup.mjs` and `.openclaw/doctor.mjs` | Not needed |

The skills are read straight from your app's folder, so there is nothing to install for them.

## In OpenClaw's folder, on your computer only

It's called `.openclaw` and is in your user folder, such as `C:\Users\you\.openclaw`. It isn't the same as the `.openclaw` folder in your app. With an orchestrator called `myapp`, the parts that matter here are:

```
.openclaw/
  openclaw.json                  OpenClaw's settings, with your four agents
  extensions/app-director/       the installed plugin, a copy of the one in your app
  app-director/                  which models passed the test, and the git name in use
  workspace-myapp/               the orchestrator's own folder
  workspace-myapp-builder/       the builder's own folder
  workspace-myapp-reviewer/      the reviewer's own folder
  workspace-myapp-researcher/    the researcher's own folder
```

## Each agent has two folders

- **The folder it works in** is your app's folder. All four share it, and all code goes there. OpenClaw calls it `cwd`.
- **The folder it calls its own** is where OpenClaw keeps what belongs to that agent, such as `SOUL.md` for its personality and `MEMORY.md` for what it remembers. OpenClaw calls it the `workspace`.

**There are two files called `AGENTS.md`.** Yours is in your app's folder and has your app's rules. OpenClaw also puts one of its own in each workspace, about how the agent should remember things. The agent is given both, together with a note from us that your app's rules come first.

[Day to day](day-to-day.md#good-to-know) says what you may notice of OpenClaw's own.

## How each agent is configured

| Agent | Name in OpenClaw | What it may do | Which model it uses |
|---|---|---|---|
| Orchestrator | `myapp` | Everything the plugin lets through. The only one that starts the others | The one you choose in OpenClaw |
| Builder | `myapp-builder` | Everything the plugin lets through | The one for the task's size, from `AGENTS.md` |
| Reviewer | `myapp-reviewer` | Read files, and run commands that only read | The one for the task's size, from `AGENTS.md` |
| Researcher | `myapp-researcher` | The same as the reviewer, and search and read the web | The one for the task's size, from `AGENTS.md` |

Two settings are the same for all four:

- **OpenClaw's sandbox is off.** A sandbox is a sealed-off copy to work in. These agents work in your real folder, so what keeps them in line is the plugin and the questions you get.
- **OpenClaw asks before a command it doesn't know.** Click Allow Always for the ones you trust, and the questions get fewer.

To see the exact settings, run `node .openclaw/setup.mjs` without `--apply`. It prints them and changes nothing.
