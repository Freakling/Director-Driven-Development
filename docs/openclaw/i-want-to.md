# I want to...

Short answers for when OpenClaw is already set up. The steps they mention are the ones in [Set it up](setup.md#set-it-up).

## I want to use another model

Tell the orchestrator which model, and for which size of task. It saves your choice in `AGENTS.md` and asks you to approve the commit. Then run the model test in your app's folder:

```
node .openclaw/doctor.mjs --models
```

The model may build once it has passed.

## I want to use a model that failed the test

You can let it build anyway. Run this yourself in your app's folder:

```
node .openclaw/doctor.mjs --build-anyway <provider/model>
```

Then restart OpenClaw with `openclaw gateway restart`.

Look closely at what it builds, since you already know it breaks some of the rules. A pass isn't a guarantee either: it shows that the model can follow the rules, not that it writes good code.

## I want to be asked less often

OpenClaw asks before each command it doesn't know. Click Allow Always for the ones you trust. What App-Director asks about, such as pushing to main, is asked each time.

## I want the agents to use another program

Install the program, and then run this in your app's folder, with the program's name instead of `ffmpeg`:

```
node .openclaw/setup.mjs --also ffmpeg --apply
```

It saves where the program is, for these four agents only. Then restart OpenClaw with `openclaw gateway restart`.

## I want to use both Claude Code and OpenClaw

You can use both on the same app. If it already uses Claude Code, run the installer from the App-Director folder with `--tools claude,openclaw`, and then follow [the setup](setup.md#set-it-up) from step 2. The agent's own version of them is in [`ONBOARDING.md`](https://github.com/Freakling/App-Director/blob/v1.18.0/ONBOARDING.md).

## I want to upgrade App-Director

1. Ask the agent to upgrade App-Director. It updates the files in your app, and you approve the commit.
2. Run `node .openclaw/setup.mjs` in your app's folder to see what will change, and then the same line with `--apply`. It updates the agents' settings and installs the plugin again, since OpenClaw uses a copy of it outside your app.
3. Restart OpenClaw with `openclaw gateway restart`.
4. Run `node .openclaw/doctor.mjs`, and fix what it names.

All your App-Director apps on the same computer share that copy of the plugin, so upgrade them together.

## I want to move to a new computer

1. Copy the app there with git.
2. Run `bash tools/setup-clone.sh` in its folder, or ask an agent to. It turns on the checks for commits.
3. Do steps 3 to 10 of [the setup](setup.md#set-it-up), since OpenClaw's part is stored on each computer and not in git.

## I want to see the exact settings

Run this in your app's folder. It prints them and changes nothing:

```
node .openclaw/setup.mjs
```

[What we change from OpenClaw's defaults](files.md#what-we-change-from-openclaws-defaults) explains each one.

## I want to know if the setup is still right

Run `node .openclaw/doctor.mjs` in your app's folder. It looks through the whole setup and says what is wrong and how to fix it. [Something is wrong in OpenClaw](../how-to/trouble.md#something-is-wrong-in-openclaw) has more.

## I want to take it away again

1. Run `openclaw plugins uninstall app-director`.
2. Delete the `app-director/` folder in the folder where OpenClaw keeps its data.
3. Remove the four agents from OpenClaw's settings.
4. Delete their four `workspace-` folders in the same place.

Your app and its git history stay as they are. What the setup stores on your computer is listed in [`PRIVACY.md`](https://github.com/Freakling/App-Director/blob/v1.18.0/PRIVACY.md).
