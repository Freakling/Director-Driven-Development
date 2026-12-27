# Set up OpenClaw

An agent does most of the setup, and you answer its questions. You do it once for each app, and again if you move to another computer. The steps are the same for App-Director, Godot-Director and SaaSAllTheThings.

To see it done for a real game, with pictures, read [I'm using OpenClaw. Where do I start?](../how-to/start-openclaw.md)

## What you need before you start

The frameworks are tested with OpenClaw on Windows. They are made for Mac and Linux too, but haven't been tested with OpenClaw there yet.

- **OpenClaw,** installed and working, so that you can chat with an agent in it.
- **An AI model with a context window of at least 64K tokens.** With less, it runs out of room in the middle of a task ([why](why.md#a-model-needs-a-context-window-of-64k)). A model that runs on your own graphics card should be 27B or larger, which takes a card with [at least 16 GB](../how-to/start-openclaw.md#an-ai-model-that-is-large-enough). If the model runs on your own computer, set the size both in the program that runs it and as `contextWindow` in OpenClaw. If the model also has a `contextTokens` setting there, give it the same number: OpenClaw stops at that one, even when the model has more room.
- **Git, bash** and the tools for what you're building. It's the same list as for Claude Code: [for an app](../how-to/start.md#what-to-have-installed), [for a game](../how-to/start-game.md#what-to-have-installed) or [for a SaaS](../how-to/start-saas.md#what-to-have-installed).
- **A folder for your app,** new or existing.

## Set it up

Start with an agent you already have, either Claude Code or one in OpenClaw. The table calls it the installing agent. In step 5 it creates your app's own agents, and one of them is the orchestrator, which is the one you'll talk to from then on.

| Step | You | The installing agent |
|---|---|---|
| 1. Install | Ask it to set up the framework in your app's folder, and answer its questions about your app | Adds the framework's files to the folder and shows you what it wants to commit |
| 2. Commit | Say yes, or say what to change | Commits the files |
| 3. Name and model | Choose a new name for the orchestrator, and the model that the four agents use. The app's name works well | Suggests a name |
| 4. Preview | Read what will change in OpenClaw, and look through the list of programs it found | Runs `node .openclaw/setup.mjs --agent <name> --model <provider/model>`, which only shows the changes |
| 5. Connect | Say that it can go ahead, or run the commands yourself | Runs the same line with `--apply`, which creates the four agents and installs the plugin. If the plugin already guards the installing agent, it isn't allowed to do this, so it gives you the command to run |
| 6. Restart | Run `openclaw gateway restart`. It interrupts what your other agents are doing, so pick a good moment | Leaves this to you |
| 7. Models | Choose which models should do small, medium and large tasks, and approve the commit | Saves your choice in `AGENTS.md` |
| 8. Model test | Choose another model if one fails | Runs `node .openclaw/doctor.mjs --models`. This can take a while on your own computer, and costs tokens with a paid model |
| 9. First message | Send the orchestrator a message in OpenClaw, such as "What's next?" | |
| 10. Last check | Fix what only you can fix | Runs `node .openclaw/doctor.mjs`, which goes through the whole setup and says how to fix what's wrong. When it says "All good", you're done |

### If a program is missing in step 4

Claude Code finds programs such as bash, grep and Python by itself. OpenClaw often doesn't, because it doesn't look in all the folders your terminal does. So the setup finds the ones your app needs and saves where they are.

If one is missing, install it and run step 4 again. If your app needs a program that isn't on the list, add it with `--also`, for example `--also ffmpeg`.

For a game, the list also shows Godot. If it's the wrong one, run `bash tools/setup-clone.sh "<path to Godot>"` and then step 4 again.

### If OpenClaw has its own Windows account

Then the installing agent can't reach it. Log in to that account, run the commands in steps 4, 5, 8 and 10 in your app's folder, and tell the agent what they printed.

### If something stops working later

Run the command in step 10 again, or look at [Troubleshooting with OpenClaw](trouble.md).
