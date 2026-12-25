# Why it's set up like this

## Your app gets four agents of its own

The builder, the reviewer and the researcher start fresh each time, without the whole conversation in their heads. That keeps the work focused, and the reviewer judges the code with new eyes. Claude Code can start agents like these from files in your app. OpenClaw needs each one in its settings, which is why you get four.

## Your app's folder is the only source

With Claude Code, everything about your app is in its folder: the rules, the decisions and the code. We want the same in OpenClaw, so three things are set for the four agents:

- **OpenClaw's own instruction files are off.** Otherwise the agent would get two sets of rules, and OpenClaw's come first.
- **Its memory is off.** Otherwise an agent could remember a decision you never approved, and the other three wouldn't know about it.
- **Temporary files go in a folder outside your app.** Otherwise the agents' try-outs would end up in your git history.

Each setting is listed in [What we change from OpenClaw's defaults](files.md#what-we-change-from-openclaws-defaults).

## A plugin watches what they do

A plugin is an add-on that OpenClaw loads. Ours does three things:

- **It tells the agents the rules** at the start of every session.
- **It checks each command and file change before it happens.** Some are refused, such as writing in your `director/` folder or reading files with passwords. Others wait for your yes, such as pushing to main or publishing a release ([the full list](../frameworks/app-director.md#what-asks-you-first)). If the plugin can't do its check, the answer is no.
- **It sees when you approve something.** That's why it needs to read your messages to these four agents. It only counts when the message comes from you and is nothing but the approval.

It uses the same checks as in Claude Code, and it leaves your other agents in OpenClaw alone.

## A model has to pass a test before it may build

OpenClaw can use almost any AI model, including small ones that run on your own computer. Some of them forget the rules halfway, or say that something works when it doesn't. So each model does five small jobs in a practice app first. A model that fails can still answer your questions, but it can't change your files.

## A model needs a context window of 64K

Much of it is taken before the agent has done anything. This is roughly what the orchestrator uses when it starts on a task:

| What | Tokens |
|---|---|
| OpenClaw's own instructions and its tools | 12K |
| App-Director's rules and your `AGENTS.md` | 6K |
| The instructions for the kind of work, such as building the next task | 5K |
| **Used before the work starts** | **23K** |

The rest is for the work itself: your task list and design, the code it reads, what the commands and the check print, and its own answers. All of that adds up while it works.

- **With 32K,** about 9K is left. A few code files fill that, so the agent runs out in the middle of a task and never finishes it.
- **With 64K,** about 40K is left, which is enough for one task at a time.
- **With more,** it can read more of your code at once. That helps when the app grows or a task touches many files.

The builder, the reviewer and the researcher each have a context window of their own, so what they read doesn't fill the orchestrator's.

## What it doesn't protect against

The plugin reads the text of each command. A command written to hide what it does can get past it, and then OpenClaw's own questions are what's left. It's there to stop mistakes, not someone who is trying to get around it.

It's built and tested on Windows.
