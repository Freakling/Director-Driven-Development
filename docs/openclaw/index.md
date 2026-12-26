# Working in OpenClaw

[App-Director](../frameworks/app-director.md), [Godot-Director](../frameworks/godot-director.md) and [SaaSAllTheThings](../frameworks/saasallthethings.md) all work in both Claude Code and OpenClaw. You direct your app the same way in both, with the same rules, the same task list and the same tests before every commit. The difference is that OpenClaw needs more setup. These pages say "your app", and it's the same for a game or a SaaS.

You open Claude Code in your app's folder, and it reads the rules, skills and permissions from the files there. They're saved in git with your app, so it works the same on any computer.

OpenClaw works differently. It's always running on your computer, with its own settings and its own agents, and it doesn't belong to any one app. So it has to be told that your app exists, which agents work on it and what they may do. That is stored on your computer and not in git, so you set it up once on each computer. An agent does most of it for you.

## What you end up with

<div class="ddd-flow" markdown>
<div class="ddd-flow__box ddd-flow__box--you" markdown>
**You, the director**
Decide what gets built, approve it, and answer when something needs a yes. In daily work, all of it is in OpenClaw's chat.
</div>
<div class="ddd-flow__arrow">you talk to one agent</div>
<div class="ddd-flow__box" markdown>
<p class="ddd-flow__title">OpenClaw on your computer <span class="tag tag--tertiary">not in git</span></p>
<div class="ddd-flow__row ddd-flow__row--one" markdown>
<div markdown>
**Orchestrator**
The agent you talk to. It picks the next task, hands the work to the three below, and writes down what you decide.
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
**The framework's plugin**
Checks each command and file change before it happens: let it through, stop it, or ask you.
</div>
</div>
</div>
<div class="ddd-flow__arrow">the agents work in</div>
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

- **[I'm using OpenClaw. Where do I start?](../how-to/start-openclaw.md):** a real setup, step by step with pictures.
- **[Set it up](setup.md):** what you need first, and who does what, step by step.
- **[Day to day](day-to-day.md):** how you approve things, and what is different from Claude Code.
- **[Where everything is](files.md):** the files, what each agent may do, and the settings we change in OpenClaw.
- **[Why it's set up like this](why.md):** why there are four agents, a plugin and a model test.
- **[Troubleshooting with OpenClaw](trouble.md):** what to do when something doesn't work.
- **[I want to...](i-want-to.md):** change the model, upgrade, move to a new computer and more.
