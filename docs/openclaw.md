# Working in OpenClaw

App-Director works in both Claude Code and OpenClaw. You direct your app the same way in both: same rules, same task list, same check. What differs is how much you have to set up first.

**With Claude Code there is almost nothing to set up.** You open it in your app's folder, and it reads the rules, skills and permissions from the files there. They're saved in git with your app, so they follow along to any computer you copy it to.

**OpenClaw works another way.** It's a program that is always running on your computer, with its own settings and its own agents, and it doesn't belong to any one app. A folder with the right files in it isn't enough. OpenClaw also has to be told that your app exists, which agents work on it, and what they may do. That part is stored on your computer, not in git, and we set it up in one particular way.

## What you end up with

<div class="ddd-flow" markdown>
<div class="ddd-flow__box ddd-flow__box--you" markdown>
**You**
Decide what gets built, approve it, and answer when something needs a yes. You do it all in OpenClaw's chat.
</div>
<div class="ddd-flow__arrow">you talk to one agent</div>
<div class="ddd-flow__box" markdown>
<p class="ddd-flow__title">OpenClaw on your computer <span class="tag tag--tertiary">not in git</span></p>
<div class="ddd-flow__row ddd-flow__row--one" markdown>
<div markdown>
**Your app's agent**
The one you talk to. It plans the work and hands it to its three helpers.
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

With Claude Code, the middle box is just Claude Code itself: the agents and the checks come from files in your app's folder.

## What you need before you start

- **OpenClaw,** installed and working, so that you can chat with an agent in it.
- **At least one AI model** in OpenClaw with room for 64K tokens. That's how much text it can keep in mind at once. Set it in two places: where the model runs, and as `contextWindow` for that model in OpenClaw.
- **The same programs as for Claude Code:** git, bash and gitleaks, and the tools for the kind of app you build. They're listed in [What to have installed](how-to/start.md#what-to-have-installed).
- **A folder for your app,** new or existing.

## Set it up

This is who does what, in order. "The agent" is the one you ask to install App-Director: Claude Code, or an agent you already have in OpenClaw.

| Step | You | The agent |
|---|---|---|
| 1. Install | Ask it to set up App-Director in your app's folder, and answer its questions about your app | Puts App-Director's files in the folder and shows you what it wants to commit |
| 2. Commit | Say yes, or say what to change | Commits the files. Nothing has changed in OpenClaw yet |
| 3. Name | Choose what your app's agent will be called in OpenClaw | Suggests a name |
| 4. Preview | Read what will change, and say if the agent should do it or if you'd rather run the commands yourself | Runs `node .openclaw/setup.mjs --agent <name>`, which only shows the changes |
| 5. Connect | Nothing, unless you chose to run the commands | Runs the same line with `--apply`. It creates the four agents and installs the plugin |
| 6. Restart | Run `openclaw gateway restart`. It interrupts what your other agents are doing, so pick a good moment | Waits. It never restarts OpenClaw itself |
| 7. Models | Say which of your models should do small, medium and large tasks, and say yes to the commit | Saves your choice in `AGENTS.md` |
| 8. Model test | Choose another model if one fails | Runs `node .openclaw/doctor.mjs --models`. It takes a while on your own computer, and a paid model costs tokens |
| 9. First message | Open OpenClaw and send your app's new agent a message, such as "What's next?" | Waits for you |
| 10. Last check | Do the fixes that only you can do | Runs `node .openclaw/doctor.mjs`, which looks through the whole setup and says what is wrong and how to fix it. You're done when it says "All good" |

From then on you talk to your app's own agent, and it builds what you ask for.

**If OpenClaw runs under a Windows account of its own,** the agent can't reach it. Then you run the commands in steps 4, 5, 8 and 10 in that account, in your app's folder, and tell the agent what they printed.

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

## What is stored where

| | Claude Code | OpenClaw |
|---|---|---|
| The rules, the tasks and the check | In your app's folder | In your app's folder |
| The skills | In your app's folder | In your app's folder |
| The agents | In your app's folder | In OpenClaw's settings on your computer |
| What stops forbidden commands | In your app's folder | A plugin installed in OpenClaw |
| Which AI models may do the work | Claude's own models | Any model you've added to OpenClaw, once it passes a test |

## Why we set it up like this

### Your app gets four agents of its own

Each helper starts fresh, without the whole conversation in its head, so the reviewer judges the code with new eyes. Claude Code starts helpers like these from files in your app's folder. In OpenClaw they have to exist as agents in its settings, which is why you get four.

### They work in your app's folder, and keep their own things elsewhere

OpenClaw keeps files of its own for every agent. We put those outside your app, so they don't end up in your git history.

The agents work directly on your computer, not in a sealed-off copy. The next two points are what keeps them in line.

### A plugin watches what they do

A plugin is an add-on that OpenClaw loads. Ours does three things:

- **It tells the agents the rules** at the start of every session.
- **It checks each command and file change before it happens.** Some are refused, such as writing in your `director/` folder or reading files with passwords. Others wait for your yes, such as pushing to main or publishing a release ([the full list](frameworks/app-director.md#what-asks-you-first)). If the plugin can't do its check, the answer is no.
- **It sees when you approve something.** That's why it needs to read your messages to these four agents. A message only counts when it comes from you, in OpenClaw's own chat.

It uses the same checks as in Claude Code, and it leaves your other agents in OpenClaw alone.

### OpenClaw asks you about commands it doesn't know

On top of the plugin, these agents ask you before they run a command that isn't on OpenClaw's own list of allowed commands. You'll get many questions in the beginning. Click Allow Always for the commands you trust, and they get fewer.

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
