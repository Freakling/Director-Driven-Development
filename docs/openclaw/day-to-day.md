# Day to day in OpenClaw

You talk to the orchestrator in OpenClaw's chat, and it gets the work done with the other three agents. It's the same way of working as in Claude Code, but a few things are different.

## You say yes in two ways

**When the orchestrator wants to write down a decision,** it shows you the exact text first. Type `ok` and nothing else, in OpenClaw's own chat. Claude Code has an Approve button for this, and OpenClaw doesn't. If your ok doesn't seem to count, see [An approval isn't recognised](../how-to/trouble.md#an-approval-isnt-recognised).

**When an agent wants to run a command,** OpenClaw asks if you haven't allowed that command before. Choose Allow Always for the ones you trust, and you'll be asked less and less. Some things you're asked about every time, such as pushing to main, merging a pull request or publishing a release.

## Other differences

- **The agents don't use OpenClaw's memory.** If you tell the orchestrator something it should still know next week, ask it to write it down in your app.
- **The check runs less often.** This is the tests and scans that have to pass before a commit. In OpenClaw they run when something has been built and when it's committed. Claude Code also runs them each time the agent finishes its turn.
- **A decision you haven't approved is caught later.** If an agent writes one down anyway, Claude Code tells it right away. In OpenClaw the commit is refused, so you may see the text in the file before that.
- **You look for new versions yourself.** Claude Code tells you when there is one. With OpenClaw, look at the releases on GitHub now and then: [App-Director](https://github.com/Freakling/App-Director/releases), [Godot-Director](https://github.com/Freakling/Godot-Director/releases) or [SaaSAllTheThings](https://github.com/Freakling/SaaSAllTheThings/releases). [Upgrading](i-want-to.md#i-want-to-upgrade-the-framework) also takes a few more steps.
