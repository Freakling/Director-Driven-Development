# Day to day in OpenClaw

You work the same way as in Claude Code: you talk to the orchestrator, decide what gets built and approve it. These are the differences.

## What is different from Claude Code

- **Approving.** In both, you type an approval word such as "ok". In Claude Code you can also click Approve in a question. In OpenClaw you type it, in OpenClaw's own chat. If it doesn't count, see [An approval isn't recognised](../how-to/trouble.md#an-approval-isnt-recognised).
- **The check.** Claude Code also runs it whenever the agent finishes its turn. In OpenClaw it runs when something is built and when it's committed.
- **Changes to your records without your approval.** Claude Code tells the agent right away. In OpenClaw it's stopped later, when the agent tries to commit.
- **New releases.** Claude Code tells you when there is a newer App-Director. In OpenClaw you look for yourself.
- **Upgrading.** In OpenClaw there is one more step: [I want to upgrade App-Director](i-want-to.md#i-want-to-upgrade-app-director).

## Good to know

- **The agents don't remember anything outside your app.** OpenClaw's memory is off for them. A decision is remembered because it's written in your app's records, so if something matters, ask for it to be recorded.
- **They have no personality of their own.** OpenClaw's other agents may have a name and a tone. These four follow your app's rules and nothing else.
- **Fewer questions over time.** OpenClaw asks before a command it doesn't know. Click Allow Always for the ones you trust.
