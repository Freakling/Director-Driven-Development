# Where everything is in OpenClaw

This page shows where the framework and OpenClaw keep their files, and what each agent is allowed to do.

!!! warning
    Don't change these files unless you're sure what you're doing. The agents and the safety checks depend on them, and a wrong change can make everything work worse.

## In your app's folder

Most of what the framework adds is saved with your code in git. If you also use Claude Code, the last column shows where it looks for the same thing. The names here are App-Director's, and [the other two](#names-in-each-framework) differ a little.

| What | OpenClaw | Claude Code |
|---|---|---|
| The rules and how to do each kind of work | `AGENTS.md` and `.app-director/` | The same files |
| The design and the task list | `product/` and `TASKS.md` | The same files |
| The check, which has to pass before a commit | `tools/` and `.githooks/` | The same files |
| The skills | `.agents/skills/` | `.claude/skills/` |
| Instructions for the builder, the reviewer and the researcher | `.openclaw/plugin/roles/` | `.claude/agents/` |
| The scripts that stop a command or ask you first | `.openclaw/plugin/guards/` | `.claude/hooks/` and `.claude/settings.json` |
| The scripts that set up OpenClaw and check the setup | `.openclaw/setup.mjs` and `.openclaw/doctor.mjs` | Not needed |

## On your computer

OpenClaw keeps its settings in a folder called `.openclaw` in your user folder, for example `C:\Users\you\.openclaw`. The setup adds your four agents and our plugin there. If you named your orchestrator `myapp`, this is what you'll find:

```
.openclaw/
  openclaw.json                  OpenClaw's settings, with your four agents
  extensions/app-director/       our plugin
  app-director/                  which models passed the test, and the git name in use
  workspace-myapp/               temporary files from the orchestrator
  workspace-myapp-builder/       temporary files from the builder
  workspace-myapp-reviewer/      almost empty, since the reviewer writes no files
  workspace-myapp-researcher/    almost empty, for the same reason
```

None of this is in git, so if you move to another computer you [run the setup again](i-want-to.md#i-want-to-move-to-a-new-computer) there.

Your app has a folder named `.openclaw` too. It holds the setup scripts and the original of the plugin, and OpenClaw runs its own copy.

Each workspace also has four short files that the setup made: `AGENTS.md`, `SOUL.md`, `IDENTITY.md` and `USER.md`. Keep them. They stop OpenClaw from creating its own and starting its usual introduction, where the agent asks who you are.

The orchestrator's workspace also has a folder named `skills`, with copies of your app's skills. OpenClaw's `/` menu looks for them there.

### Names in each framework

| Framework | Its rules in your app | The design | Its name in OpenClaw |
|---|---|---|---|
| App-Director | `.app-director/` | `product/` | `app-director` |
| Godot-Director | `.godot-director/` | `design/` | `godot-director` |
| SaaSAllTheThings | `.satt/` | `product/` | `saas-all-the-things` |

## What each agent may do

| Agent | Name in OpenClaw | What it may do |
|---|---|---|
| Orchestrator | `myapp` | Change files, run commands and start the other three |
| Builder | `myapp-builder` | Change files and run commands |
| Reviewer | `myapp-reviewer` | Read files and run commands that don't change anything |
| Researcher | `myapp-researcher` | The same as the reviewer, and use the web |

The plugin checks what all four of them do, and [stops some things or asks you first](why.md#a-plugin-watches-what-they-do).

The orchestrator uses the model you choose for it in OpenClaw. The other three use the models you picked for small, medium and large tasks, which are listed in `AGENTS.md`.

## What we change from OpenClaw's defaults

OpenClaw is made for personal assistants, so an agent normally has its own instructions and its own memory. When four agents build an app together, they all need to know the same rules and decisions. We keep those in your app's folder and turn off OpenClaw's own.

The setup does this for you. The list is here in case you open `openclaw.json` and wonder what something is for.

<div class="ddd-settings" markdown>

| Setting | We set it to | What it means |
|---|---|---|
| `cwd` | Your app's folder | The agents work directly on your app's files |
| `workspace` | A folder for each agent, outside your app | If an agent writes a script just to try something, it doesn't end up in git |
| `contextInjection` | `never` | OpenClaw doesn't add its own instruction files, such as `SOUL.md`, on top of your app's rules |
| `memory.search.enabled` | `false` | The agents don't look things up in OpenClaw's memory. What they need to remember is written in your app's files, where you can see it |
| `tools.exec.pathPrepend` | The folders where git, bash and the other programs are | On Windows, OpenClaw often can't find them by itself, and then the agents can't run your tests |
| `tools.exec.mode` | `ask` | OpenClaw asks you before it runs a command you haven't allowed before |
| `sandbox.mode` | `off` | Commands run directly on your computer, because the agents need your real files and programs |
| `tools.allow` | For the reviewer and the researcher: read files and run commands. The researcher also gets the web | They have no tool for changing files, and the plugin refuses commands that would |
| `subagents.allowAgents` | For the orchestrator: the other three | It can start them when there is work for them |

</div>

These settings only apply to the four agents. If `agents.ownership` is empty, we also set it to `explicit`, which OpenClaw needs when it has several agents.

To see the exact values for your app, run `node .openclaw/setup.mjs` in its folder. It only shows them and changes nothing.
