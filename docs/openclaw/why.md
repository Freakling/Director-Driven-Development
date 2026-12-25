# Why it's set up like this

## Your app gets four agents of its own

The builder, the reviewer and the researcher start fresh each time, without the whole conversation in their heads. That keeps the work focused, and the reviewer judges the code with new eyes. Claude Code can start agents like these from files in your app. OpenClaw needs each one in its settings, which is why you get four.

## Their own files stay out of your app

OpenClaw writes files of its own for every agent. If they landed in your app's folder, they would end up in your git history, so we point each workspace somewhere else.

## A plugin watches what they do

A plugin is an add-on that OpenClaw loads. Ours does three things:

- **It tells the agents the rules** at the start of every session.
- **It checks each command and file change before it happens.** Some are refused, such as writing in your `director/` folder or reading files with passwords. Others wait for your yes, such as pushing to main or publishing a release ([the full list](../frameworks/app-director.md#what-asks-you-first)). If the plugin can't do its check, the answer is no.
- **It sees when you approve something.** That's why it needs to read your messages to these four agents. A message only counts when it comes from you, in OpenClaw's own chat.

It uses the same checks as in Claude Code, and it leaves your other agents in OpenClaw alone.

## A model has to pass a test before it may build

OpenClaw can use almost any AI model, including small ones that run on your own computer. Some of them forget the rules halfway, or say that something works when it doesn't. So each model does five small jobs in a practice app first. A model that fails can still answer your questions, but it can't change your files.

## A model needs room to think

That's why we ask for 64K tokens. With half of that, the rules and instructions alone fill it up, and it never finishes a task.

## What it doesn't protect against

The plugin reads the text of each command. A command written to hide what it does can get past it, and then OpenClaw's own questions are what's left. It's there to stop mistakes, not someone who is trying to get around it.

It's built and tested on Windows.
