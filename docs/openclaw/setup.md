# Set up OpenClaw

You do this once for each app and computer. Most of it is done by an agent, and you answer its questions.

## What you need before you start

- **OpenClaw,** installed and working, so that you can chat with an agent in it.
- **At least one AI model** in OpenClaw with a context window of 64K tokens or more. The rules, OpenClaw's own tools and the instructions for a task take about 23K before any work is done, and your code has to fit in the rest ([how it's used](why.md#a-model-needs-a-context-window-of-64k)). Set the size in two places: where the model runs, and as `contextWindow` for that model in OpenClaw.
- **The same programs as for Claude Code:** git, bash and gitleaks, and the tools for the kind of app you build. They're listed in [What to have installed](../how-to/start.md#what-to-have-installed).
- **A folder for your app,** new or existing.

## Set it up

This is who does what, in order. The installing agent is the one you ask to set up App-Director: Claude Code, or an agent you already have in OpenClaw. The orchestrator doesn't exist until step 5.

| Step | You | The installing agent |
|---|---|---|
| 1. Install | Ask it to set up App-Director in your app's folder, and answer its questions about your app | Puts App-Director's files in the folder and shows you what it wants to commit |
| 2. Commit | Say yes, or say what to change | Commits the files. Nothing has changed in OpenClaw yet |
| 3. Name | Choose what your app's orchestrator will be called in OpenClaw. The app's name works well | Suggests a name |
| 4. Preview | Check the list of programs it found, read what will change, and say if the agent should do it or if you'd rather run the commands yourself | Runs `node .openclaw/setup.mjs --agent <name>`, which lists the programs and shows the changes, and does nothing yet |
| 5. Connect | Nothing, unless you chose to run the commands | Runs the same line with `--apply`. It creates the four agents, with a folder each for temporary files, and installs the plugin |
| 6. Restart | Run `openclaw gateway restart`. It interrupts what your other agents are doing, so pick a good moment | Waits. It never restarts OpenClaw itself |
| 7. Models | Say which of your models should do small, medium and large tasks, and say yes to the commit | Saves your choice in `AGENTS.md` |
| 8. Model test | Choose another model if one fails | Runs `node .openclaw/doctor.mjs --models`. It takes a while on your own computer, and a paid model costs tokens |
| 9. First message | Open OpenClaw and send your new orchestrator a message, such as "What's next?" | Waits for you |
| 10. Last check | Do the fixes that only you can do | Runs `node .openclaw/doctor.mjs`, which looks through the whole setup and says what is wrong and how to fix it. You're done when it says "All good" |

From then on you talk to the orchestrator, and the installing agent isn't needed any more.

**About the list of programs in step 4.** Claude Code finds programs such as bash, grep and Python by itself. OpenClaw often doesn't, since it starts without the folders your terminal knows about. So setup looks for the ones your app needs, shows you where it found each, and saves those folders for the four agents. If one is missing, install it and run step 4 again. If your app uses another program, add it with `--also`, such as `--also ffmpeg`.

**If OpenClaw runs under a Windows account of its own,** the installing agent can't reach it. Then you run the commands in steps 4, 5, 8 and 10 in that account, in your app's folder, and tell the installing agent what they printed.

**If something doesn't work later on,** run the command in step 10 again, or look at [Something is wrong in OpenClaw](../how-to/trouble.md#something-is-wrong-in-openclaw).

When you're done, read [Day to day](day-to-day.md) for what is different from Claude Code.
