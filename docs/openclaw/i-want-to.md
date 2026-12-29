# I want to...

Short answers for when OpenClaw is already set up. Run the commands in your app's folder.

## I want to use another model

To give all four agents the same model, run this and then restart OpenClaw with `openclaw gateway restart`:

```
node .openclaw/setup.mjs --model <provider/model> --apply
```

The builder, reviewer and researcher can also have different models for small, medium and large tasks. Tell the orchestrator which model should do small, medium or large tasks. It saves that in `AGENTS.md` and asks you to approve the commit.

A new model has to pass the test before it may build:

```
node .openclaw/doctor.mjs --models
```

## I want to use a model that failed the test

You can let it build anyway, but look closely at what it makes, since you already know it breaks some of the rules.

```
node .openclaw/doctor.mjs --build-anyway <provider/model>
```

Then restart OpenClaw with `openclaw gateway restart`.

## I want the agents to use another program

Install the program, and then tell the setup about it. This is for a program called `ffmpeg`:

```
node .openclaw/setup.mjs --also ffmpeg --apply
```

Then restart OpenClaw with `openclaw gateway restart`.

## I want to use both Claude Code and OpenClaw

You can use both on the same app. If it already uses Claude Code, ask Claude Code to add OpenClaw to the framework, and follow [the setup](setup.md#set-it-up) from step 2. To do it by hand, run the framework's installer with `--tools claude,openclaw`. Its `ONBOARDING.md` shows how: [App-Director](https://github.com/Freakling/App-Director/blob/v1.20.2/ONBOARDING.md), [Godot-Director](https://github.com/Freakling/Godot-Director/blob/v4.14.2/ONBOARDING.md) or [SaaSAllTheThings](https://github.com/Freakling/SaaSAllTheThings/blob/v0.21.2/ONBOARDING.md).

## I want to try something in a prototype

A prototype is a separate copy of your project where you try an idea fast ([how prototypes work](../how-to/prototype.md)). An OpenClaw agent always works in the folder it was set up for, so the copy gets agents of its own.

1. Ask your orchestrator for one, for example `/prototype quick-add`. It makes the copy in a new folder beside your project and tells you where.
2. Open a terminal in that new folder and add the agents. The restart also stops what your other agents are doing, so wait until they're done:

    ```
    node .openclaw/setup.mjs --agent proto-quick-add --apply
    openclaw gateway restart
    ```

3. In OpenClaw, choose the agent `proto-quick-add` and try your idea with it.
4. When you've seen enough, go back to your usual orchestrator and ask for `/prototype harvest quick-add`. You then decide what to keep.
5. When the copy has been removed, remove its four agents too:

    ```
    openclaw agents delete proto-quick-add
    openclaw agents delete proto-quick-add-builder
    openclaw agents delete proto-quick-add-reviewer
    openclaw agents delete proto-quick-add-researcher
    ```

## I want to upgrade the framework

1. Ask the orchestrator to upgrade App-Director, or the framework you use. It updates the files in your app, and you approve the commit.
2. Run `node .openclaw/setup.mjs` to see what will change in OpenClaw.
3. Run it again with `--apply`.
4. Restart OpenClaw with `openclaw gateway restart`.
5. Run `node .openclaw/doctor.mjs`, and fix what it finds.

If you have several apps with the same framework on one computer, upgrade them all. They share one copy of the plugin.

## I want to move to a new computer

1. Copy the app there with git.
2. Run `bash tools/setup-clone.sh`, or ask an agent to. It turns on the checks that run when you commit.
3. Do steps 3 to 10 of [the setup](setup.md#set-it-up), since your agents and their settings aren't in git.

## I want to know if the setup is still right

```
node .openclaw/doctor.mjs
```

It goes through the whole setup and says how to fix what's wrong. Commit your changes first, because it also complains about uncommitted files.

## I want to remove it

The commands here are for App-Director. For the other two, use [their name in OpenClaw](files.md#names-in-each-framework) instead.

1. Run `openclaw plugins uninstall app-director`.
2. Open the `.openclaw` folder in your user folder. Delete `app-director/` and the four workspace folders with your app's name.
3. Remove the four agents from `openclaw.json` in the same folder.

Your app and its git history stay as they are. Each framework's `PRIVACY.md` lists everything the setup stores on your computer: [App-Director](https://github.com/Freakling/App-Director/blob/v1.20.2/PRIVACY.md), [Godot-Director](https://github.com/Freakling/Godot-Director/blob/v4.14.2/PRIVACY.md) and [SaaSAllTheThings](https://github.com/Freakling/SaaSAllTheThings/blob/v0.21.2/PRIVACY.md).
