# Day to day in OpenClaw

You work the same way as in Claude Code: you talk to the orchestrator, decide what gets built and approve it. These are the differences.

## What is different from Claude Code

- **Approving.** In both, you type an approval word such as "ok". In Claude Code you can also click Approve in a question. In OpenClaw, type it in OpenClaw's own chat: a chat app such as Telegram may add text around your message, and then it isn't recognised.
- **The check.** Claude Code also runs it whenever the agent finishes its turn. In OpenClaw it runs when something is built and when it's committed.
- **Changes to your records without your approval.** Claude Code tells the agent right away. In OpenClaw it's stopped later, when the agent tries to commit.
- **New releases.** Claude Code tells you when there is a newer App-Director. In OpenClaw you look for yourself.
- **Upgrading.** In OpenClaw there is one more step: [I want to upgrade App-Director](i-want-to.md#i-want-to-upgrade-app-director).

## Good to know

- **The first time you write to an agent, it may want to introduce itself** and ask what to call it. That's OpenClaw's own welcome. Answer it or ask it to skip that, and then ask for what you want.
- **OpenClaw encourages agents to remember things in their workspace.** What you decide about your app belongs in your app's files, where it's in git and all four agents see it. If an agent says it has remembered a decision, ask it to record it in the project.
