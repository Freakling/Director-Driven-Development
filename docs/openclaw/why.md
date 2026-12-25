# Why it's set up like this

## Your app gets four agents of its own

You could let one agent do everything, but its conversation gets long, and it starts to miss things. So the orchestrator hands each task to a builder that starts with an empty conversation and only that task to think about. When a review is needed, the reviewer hasn't seen how the code was written, and that makes it easier to spot mistakes.

Claude Code can start agents like these from files in your app. OpenClaw only knows the agents in its own settings, so the setup adds them there.

## A plugin watches what they do

A plugin is an add-on that OpenClaw loads. Ours gives the agents your app's rules when they start, and then checks every command and file change before it happens.

Most things go straight through. Some are refused, such as writing in your `director/` folder or reading files with passwords. Others wait until you've said yes, such as pushing to main or publishing a release ([the full list](../frameworks/index.md#what-asks-you-first)). If the plugin can't check a command, the command doesn't run.

The plugin also reads your messages to these four agents, because that's how it knows you've approved something. It does nothing with your other agents in OpenClaw.

## A model has to pass a test before it may build

OpenClaw can use almost any AI model, including small ones that run on your own computer. Some of them forget the rules halfway, or say that something works when it doesn't. So each model first does five small jobs in a practice app. If it fails, it can still answer your questions, but it can't change your files.

A model that passes can follow the rules. The test doesn't say how good its code is.

## A model needs a context window of 64K

A good part of it is used before the agent has done anything. This is roughly what the orchestrator has read when it starts on a task:

| What | Tokens |
|---|---|
| OpenClaw's own instructions and its tools | 12K |
| App-Director's rules and your `AGENTS.md` | 6K |
| The instructions for the kind of work, such as building the next task | 5K |
| **Total** | **23K** |

This is with App-Director. Godot-Director and SaaSAllTheThings use 1K to 2K more.

Your task list, the code it reads and the results of every command have to fit in what's left. With 32K, a few code files fill it, and the agent never finishes the task. 64K is enough for one task at a time. More helps when your app grows, or when a task touches many files.

## What it doesn't protect against

The plugin reads the text of each command. It catches mistakes, but a command that is written to hide what it does can get past it. OpenClaw still asks you about commands you haven't allowed before, so read those before you click.
