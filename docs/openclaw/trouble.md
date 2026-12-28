# Troubleshooting with OpenClaw

Start by running this in your app's folder:

```
node .openclaw/doctor.mjs
```

It goes through the whole setup and says how to fix what's wrong. Commit your changes first, because it also complains about uncommitted files. If OpenClaw has its own Windows account, run it in that account.

If that doesn't help, look for what you see here:

| What you see | What to do |
|---|---|
| The agent reads and answers, but changes nothing | Its model hasn't passed the test. Run `node .openclaw/doctor.mjs --models` |
| A build fills the context and never finishes | Give the model a context window of 64K tokens or more, both in the program that runs it and as `contextWindow` in OpenClaw |
| Your app's skills are missing when you type `/` | Run `node .openclaw/setup.mjs --workspaces` in your app's folder. It copies them again |
| The chat says "Compacting" long before the model's context is full | Look for `contextTokens` in the model's settings in OpenClaw. It's a limit of its own, so give it the same number as `contextWindow` |
| The agent doesn't follow your app's rules, or never asks before a push | OpenClaw may not be using your app's folder or the plugin. `node .openclaw/doctor.mjs` checks both |
| The agent can't find bash, grep or another program | Run `node .openclaw/doctor.mjs`, which names the missing ones. Install what's missing, run `node .openclaw/setup.mjs --apply` and restart OpenClaw |
| On Windows, OpenClaw refuses one command after another, and you're never asked | OpenClaw on Windows takes one plain command at a time and refuses commands joined with `;` or a pipe. The plugin tells the agents how to write them instead. If yours keep trying, [update the framework](i-want-to.md#i-want-to-upgrade-the-framework), so that they get the plugin that does |
| A builder stops with half-written files and no report | It was started with a time limit, and the time it waited for your answers counted. The plugin tells your app's agent to start builders without one. If it still happens, [update the framework](i-want-to.md#i-want-to-upgrade-the-framework), then ask the agent to look at what is left of the task and finish it |
| The agent wants to introduce itself or asks who you are | OpenClaw's own first-run file, `BOOTSTRAP.md`, is left in the agent's workspace. The command above says where it is. Delete it |
| Your approval doesn't count | See [An approval isn't recognised](../how-to/trouble.md#an-approval-isnt-recognised) |

Problems that aren't about OpenClaw, such as a failing check or a refused commit, are in [Troubleshooting](../how-to/trouble.md).
