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
  workspace-myapp/               the orchestrator's folder for temporary files
  workspace-myapp-builder/       the builder's folder for temporary files
  workspace-myapp-reviewer/      the reviewer's folder, which it doesn't use
  workspace-myapp-researcher/    the researcher's folder, which it doesn't use
```

## Each agent has two folders

- **Your app's folder** is where all four work. The code, the design, the task list and everything else about your app goes here. OpenClaw calls it `cwd`.
- **A folder of its own** is for temporary files, such as a script it only wants to try something with. It's outside your app, so nothing of that ends up in git. OpenClaw calls it the `workspace`.

In each workspace there are four short files that our setup made: `AGENTS.md`, `SOUL.md`, `IDENTITY.md` and `USER.md`. Leave them there. If they're gone, OpenClaw makes its own versions.

## How each agent is configured

| Agent | Name in OpenClaw | What it may do | Which model it uses |
|---|---|---|---|
| Orchestrator | `myapp` | Everything the plugin lets through. The only one that starts the others | The one you choose in OpenClaw |
| Builder | `myapp-builder` | Everything the plugin lets through | The one for the task's size, from `AGENTS.md` |
| Reviewer | `myapp-reviewer` | Read files, and run commands that only read | The one for the task's size, from `AGENTS.md` |
| Researcher | `myapp-researcher` | The same as the reviewer, and search and read the web | The one for the task's size, from `AGENTS.md` |

## What we change from OpenClaw's defaults

An OpenClaw agent normally has a personality, a memory and instructions of its own. That suits a personal assistant. For building an app we want the rules and the decisions in one place: your app's folder. These are all the settings we change, and only for the four agents. Your other agents in OpenClaw stay as they are.

| Setting | What OpenClaw does by itself | What we set | Why |
|---|---|---|---|
| `contextInjection` | Gives the agent the instruction files in its workspace | `never` | Your app's rules are the only rules |
| `memory.search.enabled` | Lets the agent look things up in its memory | `false` | A decision belongs in your app's records, where you approved it and all four agents see it |
| `cwd` | Works in the workspace | Your app's folder | It works on your real code, as in Claude Code |
| `workspace` | Keeps the agent's own files there | A folder per agent, outside your app | Temporary files stay out of git |
| `tools.exec.pathPrepend` | Looks for programs where the computer looks by itself, which on Windows often leaves out bash and grep | The folders of the programs your app needs | The agent can run the check and the tools |
| `tools.exec.mode` | Your general setting for all agents | `ask` | You're asked before a command OpenClaw doesn't know |
| `sandbox.mode` | Your general setting for all agents | `off` | A sandbox is a sealed-off copy, and these agents work in your real folder. The plugin and the questions keep them in line |
| `tools.allow` | Your general setting for all agents | Reading only, for the reviewer and the researcher. The researcher can also use the web | They can't change what they look at |
| `subagents.allowAgents` | Your general setting for all agents | The orchestrator may start the other three | That's how it hands out work |

If OpenClaw had only one agent before, setup also sets `agents.ownership` to `explicit`, which it needs when there are several. Setup installs the plugin too, and lets it read your messages to these four agents, so that it sees when you approve something.

To see the exact values on your computer, run `node .openclaw/setup.mjs` in your app's folder. It prints them and changes nothing. The reasons are explained more in [Why it's set up like this](why.md).
