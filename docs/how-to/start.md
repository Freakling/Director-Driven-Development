# Where do I start with an app?

<div class="kicker">From an app idea to a first built task, with App-Director</div>

> Install App-Director in the app's folder and let onboarding interview you about the app. It ends with one commit for you to approve. Then restart Claude Code (with OpenClaw, [finish its setup](#set-it-up-for-openclaw)) and say "Do the next task".

This page is for someone with a web, mobile or desktop app idea and no project yet. [App-Director](../frameworks/app-director.md) is the framework for small apps. For a game, see [Where do I start with a game?](start-game.md). For a multi-tenant B2B SaaS on Azure, see [Where do I start with a SaaS?](start-saas.md) If the app already exists, go to [I already have a project. Can I use this?](existing.md#an-existing-app-app-director)

## Short answer

1. **Have four things installed:** git, bash, gitleaks, and the tools for your stack (Node.js for TypeScript, Flutter, or Python).
2. **Write it down first,** in your own words, in the product brief template.
3. **Install the framework** in your app's folder with one command.
4. **Answer onboarding.** It asks about the app, the stack, who owns what, and how you want to work, and writes the answers into your project.
5. **Approve the install commit,** restart Claude Code, and ask for the first task. With OpenClaw, [set it up](#set-it-up-for-openclaw) first.

## What to have installed

- **Claude Code or OpenClaw,** or both, in which you run everything. App-Director is built and tested on Claude Code, and on OpenClaw on Windows. Other AI assistants that read `AGENTS.md` can use the framework's core, and are untested.
- **git.** Your app lives in its own git repository. If the folder is not one yet, onboarding offers to run `git init`.
- **bash.** On Windows it comes with Git for Windows, and every command runs in Git Bash.
- **gitleaks 8.18.0 or newer, except 8.19.0,** which cannot scan. The check uses it to look for secrets. On macOS run `brew install gitleaks`, on Windows `winget install gitleaks`. If it is missing, onboarding stops and tells you the command for your system.
- **The tools of your stack.** Onboarding asks which stack the app uses, and the check runs that stack's own tools:

| Stack | Have installed | The check runs |
|---|---|---|
| TypeScript (React, React Native, Node) | Node.js and npm | `tsc`, `eslint`, and `vitest` or `jest` |
| Flutter | Flutter | `flutter analyze` and `flutter test` |
| Python | Python, `pytest`, and `pyright` or `mypy` | the type checker and `pytest` |
| None or other | Nothing extra | Only the layer and secrets checks; you add your own steps in `tools/check.local.sh` |

- **Node.js,** if you install with the skill, because that command uses `npx`.

Make a folder for the app and open your assistant in it. The tree has to be clean: an empty folder, or one with only an initial commit, is a fresh start.

## Write it down first

Before you install, describe the app in your own words in the product brief template. Open the [template](https://github.com/Freakling/App-Director/blob/v1.17.2/project/product/director-brief.md) at the latest release and choose Raw to download it, fill in what you know (the pitch, the core flows, the platforms and the stack), and leave out what you have not decided. Keep it in the app's folder at `product/director-brief.md`, the path onboarding offers. The App-Director README opens its install with this same "Start here" step.

Why first: a written brief gives the agent your intent and the context behind it, which a chat interview doesn't. When you install, the agent reads it before it asks anything. You can also fill it during onboarding (the agent waits) or after it.

## Install the framework

Pick one of three paths. Each installs the latest release.

| Path | What you run | Then |
|---|---|---|
| Skill | `npx skills add Freakling/App-Director` in the app's folder, choosing your assistant in the prompt | Run `/app-director` in Claude Code |
| Claude Code plugin (Claude Code only) | `/plugin marketplace add Freakling/App-Director`, then `/plugin install app-director@app-director` | Open a new session in the app's folder (or run `/reload-plugins`) and run `/app-director:app-director` |
| Manual | Clone the release next to the app as a folder named `App-Director` | Ask: "Read App-Director/ONBOARDING.md and follow it to install App Director into this project." |

The skill is the shortest path. The full commands, including the manual clone, are in the [install section](../frameworks/app-director.md#install). The installer only runs onboarding; the workflow itself is committed into your app, so it keeps working without the skill.

## Steps: what onboarding asks

Onboarding is the agent following the framework's `ONBOARDING.md`. You decide everything about the design and who owns what. The agent gathers, proposes and writes. Most questions come as choices, with a recommendation.

### 1. Getting ready

- **Confirm the mode.** The agent tells you what it detected and asks you to confirm. With no code, that is a fresh start.
- **Confirm the assistants.** The agent says whether it finds Claude Code and OpenClaw on this machine, and you choose which work on the app: `claude`, `openclaw`, both, or `none` for other assistants only.
- **Install the files and check the toolchain.** The agent copies the framework into the app, then runs `bash tools/setup-clone.sh`. That checks the tool for your stack and the gitleaks version, and tells you what to install if something is missing. If you put the `App-Director` folder inside the app, the agent keeps it out of git for you.

### 2. The product interview

The agent interviews you in short rounds. Each question comes with options and a recommendation. Pick one, or answer in your own words.

**Your product brief comes first.** If you wrote it (see [Write it down first](#write-it-down-first)), the agent reads it before the interview, takes the interview's answers from it marked `(from your brief)`, and asks only what it leaves open. What it works out itself is marked `(inferred, please confirm)`. If you did not, onboarding offers `product/director-brief.md` before the interview, and the interview works without it. The agent never edits your brief or fills it in for you; `product/brief.md` stays the design record it maintains.

| It asks about | A sensible first answer | What it changes |
|---|---|---|
| The pitch: what the app does, who it is for, and the feeling it should give | One or two sentences. Say who the user is | The brief's Pitch |
| Core flows: the three to five things a user actually does | Actions with an outcome, such as "add a task and tick it off", not screen names | The brief's Core Flows, the first screen, and the acceptance template |
| Platforms and constraints: web, mobile, desktop or a mix; offline support; whether sign-in is required | Where you want to ship first. Leave out what you have not decided | The brief, and the project facts in `AGENTS.md` |
| The stack: TypeScript, Flutter, Python, or none | The one you or your team already know | `tools/check.cfg`, and which tools the check runs |

Anything you answer is written into `product/brief.md` as the current design. Anything you leave undecided becomes an open question (`Q1`, `Q2` and so on). The agent never answers one itself. "I don't know yet" is a fine answer and costs nothing.

From the pitch and the core flows the agent also drafts the first user stories, a role for each kind of user and a story for each thing they do, and puts them to you with the brief to confirm, correct or drop. The ones you confirm are dated, and the rest wait as `unconfirmed` for a later validation ([User stories](../concept/user-stories.md)).

### 3. Project facts and folders

The agent fills in `AGENTS.md` with the name, pitch, stack, platforms, storage and API. It writes the Layout table from your real folders, in three layers: the UI layer (screens, pages, components), the logic layer (services, hooks, stores) and the data layer (api, repositories, storage). It lists the UI and data folders in `tools/check.cfg`, and the check fails when a screen imports from the data layer directly.

### 4. Who owns what

For each work area the agent states the default and asks whether you want to own it. An area you own is never generated: the agent builds a labelled placeholder instead and waits for your real thing.

| Area | Default | If you own it, the agent leaves |
|---|---|---|
| Frontend and UI code | agent | A minimal working component, commented for redesign |
| Business logic and services | agent | A stub service returning hard-coded data, marked `PLACEHOLDER` |
| Backend and API | agent | A stub endpoint returning mock data, documented |
| Database schema and migrations | agent | A schema with `PLACEHOLDER` on new fields, and a migration stub |
| Visual design and assets | you | An image tag labelled `[PLACEHOLDER: describe asset]` |
| Copy and user-facing text | agent | A `"[PLACEHOLDER: describe the text]"` string |
| Testing | agent | Tests for every outcome the task list marks as a test |
| Infrastructure and deployment | you | A config stub with `PLACEHOLDER` on the values you must set |

For a first app the defaults work: the agent writes the code and the tests, and you keep the look and the infrastructure. The result goes into the Ownership table in `AGENTS.md`. The idea is explained in [Ownership](../concept/ownership.md).

If you own any area, or want a folder the agent never touches, onboarding offers `director/`. The agent reads it for context (mockups, brand assets, reference images, notes, third-party API specs) and never creates, changes or deletes anything in it. You choose whether to gitignore it (large binary assets) or commit it (design notes).

Onboarding also asks once whether you want to design screens by drawing over screenshots of the running app (free Excalidraw, no account). Say yes and the ownership table gets a `UI / screen layout` row, `director designs (director/ui/), agent builds`, and `director/ui/` is offered for your drawings. Say no and nothing changes; drawing is never required. For a web app it also asks for the address of the app running on this machine, which capture opens, and offers the one-time Playwright install. See [How do I work with UI changes?](ui.md)

### 5. How you want to work

- **Commits and pushes** need no answer. The agent proposes each commit and you approve it. It pushes only when you ask.
- **Model sizing.** The agent recommends it on and shows the mapping. In Claude Code the defaults are Haiku for XS and S, Sonnet for M, Opus for L and XL, and OpenClaw gets [its own block](#set-it-up-for-openclaw). Say whether any size should differ. Take the recommendation if unsure; the cost effects are in [It's costing more than I'd like](cost.md).
- **Reviews** are stated rather than asked: an independent review after L and XL items, and after M items that change stored data schemas or public API contracts. See [Reviews](../concept/reviews.md).
- **The security baseline.** Onboarding tells you about the OWASP baseline every app meets, and about the `[security] every` setting in `tools/check.cfg`, which sets how many built items pass before `/next-task` proposes a [`/security`](../skills/security.md) assessment.

### 6. The acceptance template

If your core flows are decided, the agent turns each into a section of `validation/TEMPLATE.md`, usually three to five, each with a Works and a Broken box and a notes line. If the flows are not decided yet, it leaves the placeholders and adds an item to fill them in later.

### 7. Approve the install commit

The agent runs `bash tools/check.sh`, walks through the consistency checks of `/align`, and lists every file it created or changed. It then asks you to approve one commit, `chore: install App Director <version>`. Read the list; nothing is committed before you say yes.

After the commit:

- If the check passes, the agent installs the git pre-commit hook, so every later commit that touches code runs the check. If it fails, the hook stays off and an item is added to install it once the check passes.
- It tells you what still needs your confirmation and which phrases to use.

## What your app gets

The files below are yours and are never overwritten. The framework's own files (`.app-director/`, `.claude/` with Claude Code, and `.agents/skills/` and `.openclaw/` with OpenClaw) belong to the framework.

| File | Holds |
|---|---|
| `AGENTS.md` | Project facts, layout, architecture, ownership and project rules, for every assistant |
| `TASKS.md` | Milestones and the queue of tasks, bugs and research |
| `product/brief.md` | The current design, and the open questions |
| `product/user-stories.md` | The roles the app serves and why each feature is built, as stories with the date you confirmed each |
| `product/decisions.md` | Why: one line per decision |
| `validation/TEMPLATE.md` | The acceptance template, one section per core flow |
| `tools/check.cfg` | Settings for the check: the stack, and the UI and data folders |

The concepts behind these files are in [Records in files](../concept/records.md).

## Set it up for OpenClaw

Skip this if you only use Claude Code. The agent that installed App-Director goes through these steps with you.

Run the commands in your app's folder. If OpenClaw runs under a Windows account of its own, run them in that account.

1. **Pick a name.** Your app gets its own agent in OpenClaw, and this is the name you'll see there. The app's name works well.
2. **Add your app to OpenClaw.** Run this, with the name you picked:

    ```
    node .openclaw/setup.mjs --agent <name>
    ```

    It only shows what it would change. When you're happy with it, run the same line again with `--apply` at the end, or ask the agent to. You then have four new agents: the one you talk to, and three helpers it calls on to build, review and research. It also installs a plugin, which gives them App-Director's rules, stops commands they aren't allowed to run, and reads your messages to them so that it can see when you approve something. Your other agents stay as they were.

3. **Restart OpenClaw,** so that it notices the new agents: `openclaw gateway restart`. This interrupts anything your other agents are doing, so pick a good moment.
4. **Choose which AI models do the work.** Tell the agent which of your models to use for small, medium and large tasks. Each needs room for at least 64K tokens, which is how much text it can keep in mind at once. With less, the rules alone fill it up. Set that size in two places: where the model runs, and as `contextWindow` for that model in OpenClaw. The agent saves your choice in `AGENTS.md`, and asks you before it commits.
5. **Give the models a test.** Not every model manages to follow the rules, least of all a small one. This command has each one do five small jobs in a practice app, such as building a task, admitting that a check failed, and leaving your `director/` folder alone:

    ```
    node .openclaw/doctor.mjs --models
    ```

    It can take a while on your own computer, and a paid model costs tokens. A model that fails can still answer questions, but it can't change your files. Pick another one, or see [using a model that failed](#use-a-model-that-failed-the-test).

6. **Check that everything works.** Send your new agent a message, such as "What's next?". Then run:

    ```
    node .openclaw/doctor.mjs
    ```

    It looks through the whole setup and tells you what is wrong and how to fix it. Fix what it lists and run it again. When it says "All good", you're done.

### Use a model that failed the test

You can let it build anyway. Run this yourself, then restart OpenClaw:

```
node .openclaw/doctor.mjs --build-anyway <provider/model>
```

Look closely at what it builds, since you already know it breaks some of the rules. A pass isn't a guarantee either: it shows that the model can follow the rules, not that it writes good code.

### Add OpenClaw to an app that already uses Claude Code

Run the installer from the App-Director folder with `--tools claude,openclaw`, and then follow the steps above. The agent's own version of them is in [`ONBOARDING.md`](https://github.com/Freakling/App-Director/blob/v1.17.2/ONBOARDING.md).

## Your first task

1. **Restart Claude Code,** so the new commands, hooks and permissions load. In OpenClaw, finish [its setup](#set-it-up-for-openclaw) and talk to the project's agent.
2. **Look at `TASKS.md`.** For a new app the queue starts with the folder layout, the first passing check and the first working screen for your main flow. The order in the file is your priority order; move an item up to build it sooner.
3. **Say "Do the next task"** (or type `/next-task`). The agent builds the first ready item in a fresh context, proves it with the check, updates the records and asks you to approve the commit. Use this one-at-a-time mode while you learn what the agent builds. [How do I get things built?](build.md) covers the questions it can ask, and how to ask for a run.
4. **Run `/clear`** before the next task. The records hold everything the next session needs.

## What can go wrong

- **The commands are missing.** See [Something isn't there, or doesn't work](trouble.md).
- **gitleaks is missing, too old, or 8.19.0.** The check cannot run and exits with 3. Install a supported version and run `bash tools/setup-clone.sh` again.
- **The tool for your stack is missing.** Onboarding says which one. Install it, then run `bash tools/setup-clone.sh`.
- **A new clone of the app.** Every new clone needs `bash tools/setup-clone.sh` once; it checks the tools and installs the hook.
- **Another assistant.** Only the core is the same everywhere: rules, procedures, the check and the pre-commit hook. Fresh-context builds, the reviewer, model sizing and the hooks that block risky commands depend on your assistant supporting subagents and hooks, which App-Director wires up for Claude Code and OpenClaw.

## Where to go next

- **Settle what the open questions leave:** [How do I decide what gets built, or change how something works?](decide.md). `/design questions` ranks them by what they unblock.
- **Need facts first:** [I need facts before I decide](facts.md).
- **Try it and check it:** [How do I check that what was built works?](check.md)
- **Ship it:** [How do I ship it?](ship.md)
- **See it in use:** [this site](../examples/index.md) is built with App-Director.

## Related

- The [App-Director page](../frameworks/app-director.md), its [install section](../frameworks/app-director.md#install), and the skill pages [`/next-task`](../skills/next-task.md) and [`/design`](../skills/design.md).
- The concepts [Roles](../concept/roles.md) and [Agent development flow](../concept/agent-flow.md).
- The onboarding steps in full: [`ONBOARDING.md`](https://github.com/Freakling/App-Director/blob/v1.17.2/ONBOARDING.md).

<div class="takeaway"><span>Install, answer the interview, approve one commit, then ask for the next task.</span><span class="url"><a href="index.md">All questions</a></span></div>
