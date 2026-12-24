# Working in OpenClaw

App-Director works in both Claude Code and OpenClaw. You direct your app the same way in both: same rules, same task list, same check. What differs is how much you have to set up first.

**With Claude Code there is almost nothing to set up.** You open it in your app's folder, and it reads the rules, skills and permissions from the files there. They're saved in git with your app, so they follow along to any computer you copy it to.

**OpenClaw works differently.** It's a program that is always running on your computer, with its own settings and its own agents, and it doesn't belong to any one app. A folder with the right files in it isn't enough. OpenClaw also has to be told that your app exists, which agents work on it, and what they may do. That part is stored on your computer, not in git, and we set it up in one particular way.

## What you end up with

<div class="ddd-flow" markdown>
<div class="ddd-flow__box ddd-flow__box--you" markdown>
**You, the director**
Decide what gets built, approve it, and answer when something needs a yes. You do it all in OpenClaw's chat.
</div>
<div class="ddd-flow__arrow">you talk to one agent</div>
<div class="ddd-flow__box" markdown>
<p class="ddd-flow__title">OpenClaw on your computer <span class="tag tag--tertiary">not in git</span></p>
<div class="ddd-flow__row ddd-flow__row--one" markdown>
<div markdown>
**Orchestrator**
The agent you talk to. It picks the next task, hands the work to the three below, and keeps the records.
</div>
</div>
<div class="ddd-flow__row" markdown>
<div markdown>
**Builder**
Writes the code
</div>
<div markdown>
**Reviewer**
Looks for mistakes, can only read
</div>
<div markdown>
**Researcher**
Finds things out, can only read
</div>
</div>
<div class="ddd-flow__row ddd-flow__row--two" markdown>
<div markdown>
**AI models you choose**
They do the thinking for the four agents. They can run on your computer or online.
</div>
<div markdown>
**App-Director's plugin**
Checks each command and file change before it happens: let it through, stop it, or ask you.
</div>
</div>
</div>
<div class="ddd-flow__arrow">what the plugin lets through happens here</div>
<div class="ddd-flow__box" markdown>
<p class="ddd-flow__title">Your app's folder <span class="tag tag--secondary">saved in git</span></p>
<div class="ddd-flow__row" markdown>
<div markdown>
**Your app**
The code and your design
</div>
<div markdown>
**Rules, skills and task list**
What the agents follow, and what's next
</div>
<div markdown>
**The check**
Has to pass before anything is committed
</div>
</div>
</div>
</div>

These are the same [roles](concept/roles.md) as in Claude Code. There, the orchestrator is the session you open, and the middle box needs no setup: the agents and the checks come from files in your app's folder.

## What you need before you start

- **OpenClaw,** installed and working, so that you can chat with an agent in it.
- **At least one AI model** in OpenClaw with room for 64K tokens. That's how much text it can keep in mind at once. Set it in two places: where the model runs, and as `contextWindow` for that model in OpenClaw.
- **The same programs as for Claude Code:** git, bash and gitleaks, and the tools for the kind of app you build. They're listed in [What to have installed](how-to/start.md#what-to-have-installed).
- **A folder for your app,** new or existing.

## Set it up

This is who does what, in order. The installing agent is the one you ask to set up App-Director: Claude Code, or an agent you already have in OpenClaw. The orchestrator doesn't exist until step 5.

| Step | You | The installing agent |
|---|---|---|
| 1. Install | Ask it to set up App-Director in your app's folder, and answer its questions about your app | Puts App-Director's files in the folder and shows you what it wants to commit |
| 2. Commit | Say yes, or say what to change | Commits the files. Nothing has changed in OpenClaw yet |
| 3. Name | Choose what your app's orchestrator will be called in OpenClaw. The app's name works well | Suggests a name |
| 4. Preview | Read what will change, and say if the agent should do it or if you'd rather run the commands yourself | Runs `node .openclaw/setup.mjs --agent <name>`, which only shows the changes |
| 5. Connect | Nothing, unless you chose to run the commands | Runs the same line with `--apply`. It creates the four agents and installs the plugin |
| 6. Restart | Run `openclaw gateway restart`. It interrupts what your other agents are doing, so pick a good moment | Waits. It never restarts OpenClaw itself |
| 7. Models | Say which of your models should do small, medium and large tasks, and say yes to the commit | Saves your choice in `AGENTS.md` |
| 8. Model test | Choose another model if one fails | Runs `node .openclaw/doctor.mjs --models`. It takes a while on your own computer, and a paid model costs tokens |
| 9. First message | Open OpenClaw and send your new orchestrator a message, such as "What's next?" | Waits for you |
| 10. Last check | Do the fixes that only you can do | Runs `node .openclaw/doctor.mjs`, which looks through the whole setup and says what is wrong and how to fix it. You're done when it says "All good" |

From then on you talk to the orchestrator, and the installing agent isn't needed any more.

**If OpenClaw runs under a Windows account of its own,** the installing agent can't reach it. Then you run the commands in steps 4, 5, 8 and 10 in that account, in your app's folder, and tell the installing agent what they printed.

If something doesn't work later on, run the command in step 10 again, or look at [Something is wrong in OpenClaw](how-to/trouble.md#something-is-wrong-in-openclaw).

### When you have to do some of it again

| When | You | The agent |
|---|---|---|
| You move to a new computer | Copy the app there with git, and do steps 3 to 10 again | Runs `bash tools/setup-clone.sh` first, which turns on the checks for commits |
| You upgrade App-Director | Say yes to the commit, then restart OpenClaw | Updates the files, then [installs the plugin again](how-to/trouble.md#make-sure-youre-on-the-latest-release) |
| You want another model | Say which one | Saves it, and runs the test in step 8 |

### Use a model that failed the test

You can let it build anyway. Run this yourself, then restart OpenClaw:

```
node .openclaw/doctor.mjs --build-anyway <provider/model>
```

Look closely at what it builds, since you already know it breaks some of the rules. A pass isn't a guarantee either: it shows that the model can follow the rules, not that it writes good code.

### Add OpenClaw to an app that already uses Claude Code

You can use both on the same app. Run the installer from the App-Director folder with `--tools claude,openclaw`, and then follow the steps above from step 2. The agent's own version of them is in [`ONBOARDING.md`](https://github.com/Freakling/App-Director/blob/v1.17.2/ONBOARDING.md).

## Where everything is

With Claude Code, everything is in your app's folder, and Claude Code's own parts are under `.claude`. With OpenClaw it's split in two: some files are in your app's folder, and the rest is in OpenClaw's own folder on your computer.

### In your app's folder, saved in git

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

### In OpenClaw's folder, on your computer only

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

### Each agent has two folders

- **The folder it works in** is your app's folder. All four share it, and all code goes there. OpenClaw calls it `cwd`.
- **The folder it calls its own** is where OpenClaw keeps what belongs to that agent, such as `SOUL.md` for its personality and `MEMORY.md` for what it remembers. OpenClaw calls it the `workspace`.

**There are two files called `AGENTS.md`.** Yours is in your app's folder and has your app's rules. OpenClaw also puts one of its own in each workspace, about how the agent should remember things. The agent is given both, together with a note from us that your app's rules come first.

A note isn't a lock, so two things are good to know:

- **The first time you write to an agent, it may want to introduce itself** and ask what to call it. That's OpenClaw's own welcome. Answer it or ask it to skip that, and then ask for what you want.
- **OpenClaw encourages agents to remember things in their workspace.** What you decide about your app belongs in your app's files, where it's in git and all four agents see it. If an agent says it has remembered a decision, ask it to record it in the project.

### How each agent is configured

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

## Why we set it up like this

### Your app gets four agents of its own

The builder, the reviewer and the researcher start fresh each time, without the whole conversation in their heads. That keeps the work focused, and the reviewer judges the code with new eyes. Claude Code can start agents like these from files in your app. OpenClaw needs each one in its settings, which is why you get four.

### Their own files stay out of your app

OpenClaw writes files of its own for every agent. If they landed in your app's folder, they would end up in your git history, so we point each workspace somewhere else.

### A plugin watches what they do

A plugin is an add-on that OpenClaw loads. Ours does three things:

- **It tells the agents the rules** at the start of every session.
- **It checks each command and file change before it happens.** Some are refused, such as writing in your `director/` folder or reading files with passwords. Others wait for your yes, such as pushing to main or publishing a release ([the full list](frameworks/app-director.md#what-asks-you-first)). If the plugin can't do its check, the answer is no.
- **It sees when you approve something.** That's why it needs to read your messages to these four agents. A message only counts when it comes from you, in OpenClaw's own chat.

It uses the same checks as in Claude Code, and it leaves your other agents in OpenClaw alone.

### A model has to pass a test before it may build

OpenClaw can use almost any AI model, including small ones that run on your own computer. Some of them forget the rules halfway, or say that something works when it doesn't. So each model does five small jobs in a practice app first. A model that fails can still answer your questions, but it can't change your files.

### A model needs room to think

That's why we ask for 64K tokens. With half of that, the rules and instructions alone fill it up, and it never finishes a task.

## What is different day to day

- **Approving.** In both, you type an approval word such as "ok". In Claude Code you can also click Approve in a question. In OpenClaw, type it in OpenClaw's own chat: a chat app such as Telegram may add text around your message, and then it isn't recognised.
- **The check.** Claude Code also runs it whenever the agent finishes its turn. In OpenClaw it runs when something is built and when it's committed.
- **Changes to your records without your approval.** Claude Code tells the agent right away. In OpenClaw it's stopped later, when the agent tries to commit.
- **New releases.** Claude Code tells you when there is a newer App-Director. In OpenClaw you look for yourself.
- **Upgrading.** In OpenClaw there is one more step, since the plugin is a copy outside your app: [install it again](how-to/trouble.md#make-sure-youre-on-the-latest-release). All your App-Director apps on the same computer share that copy, so upgrade them together.

## What it doesn't protect against

The plugin reads the text of each command. A command written to hide what it does can get past it, and then OpenClaw's own questions are what's left. It's there to stop mistakes, not someone who is trying to get around it.

It's built and tested on Windows.

## Take it away again

1. Run `openclaw plugins uninstall app-director`.
2. Delete the `app-director/` folder in the folder where OpenClaw keeps its data.
3. Remove the four agents from OpenClaw's settings.

Your app and its git history stay as they are. What the setup stores on your computer is listed in [`PRIVACY.md`](https://github.com/Freakling/App-Director/blob/v1.17.2/PRIVACY.md).
