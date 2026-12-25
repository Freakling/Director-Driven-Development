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

These are the same [roles](../concept/roles.md) as in Claude Code. There, the orchestrator is the session you open, and the middle box needs no setup: the agents and the checks come from files in your app's folder.

## Where to go next

- **[Set it up](setup.md):** what you need first, and who does what, step by step.
- **[Day to day](day-to-day.md):** what is different from Claude Code when you work.
- **[Where everything is](files.md):** which files are in your app, which are on your computer, and how each agent is configured.
- **[Why it's set up like this](why.md):** the reasons behind the four agents, the plugin and the model test, and what they don't protect against.
- **[I want to...](i-want-to.md):** change the model, upgrade, move to a new computer, take it away again, and more.
