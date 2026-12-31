# Godot-Director

<div class="kicker">Games in Godot 4</div>

Make the game you designed, with AI doing the building and you staying the director. Godot-Director works for new games and games already in development. You decide the design, the balance and the priorities; the AI builds, tests and keeps the records.

[Repository](https://github.com/Freakling/Godot-Director){ .md-button .md-button--primary } [README](https://github.com/Freakling/Godot-Director#readme){ .md-button } [Procedures](https://github.com/Freakling/Godot-Director/tree/v4.15.0/framework/.godot-director/procedures){ .md-button }

## What the check enforces

`bash tools/check.sh` runs six steps:

1. Scans the game for secrets when gitleaks is installed; without it, the check and the pre-commit hook print a note and go on, except in a [prototype](../how-to/prototype.md), which needs it. A new game's `.gitleaks.toml` excludes Godot's `.godot/` cache from the scan.
2. Godot's import pass, skipped when nothing it depends on has changed since the last passing run (`bash tools/check.sh --import` forces it).
3. Loads every script, scene and resource, checks screen scripts for game rules, and runs `tests/**/test_*.gd` in parallel.
4. Scans Godot's output for errors.
5. Runs the layout lint of the screens and plays the smoke scenario headless, each when switched on: `[lint]` in `tools/ui_capture.cfg` and `[autoplay]` in `tools/check.cfg`. A new game starts with both on.
6. Runs `tools/check.local.sh`, if the game has one (for example an existing GUT suite).

`bash tools/check.sh --only tests/<file>.gd` runs just the named test files under the check's time limit, and the full check still decides whether the project passes.

A screen script fails the check when it rolls random numbers or writes to an autoload's state. Game rules live in plain classes that tests build directly, and screens only display them. The screen folders and any accepted exceptions are set in `tools/check.cfg`.

The tests run in several headless Godot processes at once: one per CPU core by default, set by `[tests] jobs` in `tools/check.cfg` (`"auto"` or a number), or `--jobs N` for one run. Each process takes a contiguous group of the test files, in file order, and has its own timeout, `[tests] timeout` in `tools/check.cfg`, 600 seconds by default. Where GNU `timeout` is installed, a process that hits its timeout makes the check exit 3, which means it couldn't run; the report names the test file it was in. A real failure in another process still makes it exit 1. The check times every test file and ends each run with the ten slowest, with their share of the test time, so you know which test to speed up. Balancing the jobs by the last run's times and splitting a slow file by test method are opt-in (`[tests] balance` and `split_over` in `tools/check.cfg`), and the [check how-to](../how-to/check.md) says how to measure them.

With `[autoplay] check_in_check` on, a parallel run plays the autoplay scenarios beside the tests, so their time overlaps the tests instead of coming after them. They start once the import and load passes come back clean, in one process of their own, so the tests get one process fewer than the count above, and the report says `playing the autoplay scenarios beside the tests`. `--jobs 1`, a machine with one CPU and a game without test files play them after the tests.

When a Godot process the check starts (the import pass, the load pass, a test group or the layout lint) exits non-zero and its log has no error line, the check prints one line before the FAIL that names the process, its exit status and its log, such as `check: the load pass (tools/check.gd --no-tests) exited with 139 (segmentation fault) and printed no error; see .godot/godot-director/check.log`. The statuses 134, 136, 137 and 139 also name their signal. Start with that log. A failing test or a parse error is still reported by its own error line.

Test files run side by side, so each one isolates its own state: it sets up the autoload and `user://` state it reads, rather than relying on what another file left behind. Two test files must not write the same `user://` file, so give each one its own name.

## The play log and autoplay

Every game gets a play log: a plain-text line for you and a JSON line for tools, for each event of each run, in every build. Autoplay plays the game through its main scene with real clicks and key presses, and reads that log, so an assistant can playtest a change before you do.

What it plays is called a scenario, a short list of steps the agent writes for you. A scenario can:

- press a button or a key, or hold a key down
- let game time pass
- skip a step that isn't possible at that moment
- repeat steps until something happens, such as "keep paddling until somebody is sick", with a limit on how many times it tries

That works for games in real time as well as games in turns. When the player can do nothing for a moment, autoplay waits, and reports it only after 10 seconds of game time. A game with longer pauses can raise that limit.

Each game also gets the base of a dev menu, an overlay with a tab per system and an inspector for values only the code can see. Controls drawn in a SubViewport, such as a letter on a desk or a terminal, are left out of the element map unless the game opts in per SubViewport with a provider, `set_meta(&"godot_director_screen_rect", callable)`, that maps the page's canvas to where it shows on screen. Autoplay can then click those controls and the layout lint reads them in the SubViewport's own canvas; a SubViewport with no provider is left out as before. The game owns the seeds that wire these in, and onboarding asks whether the game should have the dev menu and how it opens (F12 in debug builds, a setting, a command-line flag, or none). The procedure is in the [repository](https://github.com/Freakling/Godot-Director/tree/v4.15.0/framework/.godot-director/procedures/autoplay.md).

## Claude Code and OpenClaw

Onboarding finds the assistants on your computer and asks which of them will work on the game: Claude Code, OpenClaw or both. Claude Code needs nothing more. OpenClaw does, and [Working in OpenClaw](../openclaw/index.md) shows how.

In both, a commit is refused if it writes down a design decision you haven't approved ([the records gate](../concept/records.md#the-records-gate)), and the agent has to ask before it pushes to main or publishes something ([what asks you first](index.md#what-asks-you-first)). It can't read `.env` files, key files or `export_credentials.cfg`, where Godot keeps the passwords for your exports.

## User stories

User stories are optional. Onboarding asks once whether the game uses them, says what they are for and recommends neither, and records your answer in `AGENTS.md` › Project rules as `User stories: on` or `off`. With them off nothing changes: there is no file, no item has `Stories:`, and nothing asks. With them on, `design/user-stories.md` keeps a story for each thing a player does, such as "As a player I sell my catch at the dock at sunset, so each evening ends with a clear result", under the Design Pillar or system it belongs to, each with the date you confirmed it. Every feature item names its stories. An existing game's are written from the code, `unconfirmed`, and each playtest and function check asks whether the stories behind what was built are still right. You can turn them on later by asking. More in [User stories](../concept/user-stories.md).

## Install

You need git with no uncommitted changes, Godot 4.5 or newer, and bash (on Windows it comes with Git for Windows). Every option installs the latest release, tagged `v` followed by its version, not `main`.

=== "Skill"

    In the game's folder:

    ```
    npx skills add Freakling/Godot-Director
    ```

    In Claude Code it becomes the `/godot-director` command. The skill fetches the latest release outside your game and runs onboarding.

=== "Claude Code plugin"

    ```
    /plugin marketplace add Freakling/Godot-Director
    /plugin install godot-director@godot-director
    ```

    Then open a new session in the game's folder and run `/godot-director:godot-director`.

=== "Manual"

    Clone the latest release into the game's root folder, next to `project.godot`, as `Godot-Director`, using the release's tag from the [Releases page](https://github.com/Freakling/Godot-Director/releases):

    ```
    git clone --branch <tag> --depth 1 https://github.com/Freakling/Godot-Director.git Godot-Director
    ```

    Then ask your assistant:

    > Read Godot-Director/ONBOARDING.md and follow it to install Godot Director into this project.

Onboarding works out whether this is a new game, an existing game or an upgrade, interviews you or reads the game (and offers a Game Design Document template, `design/director-gdd.md`, to fill in first, in your own words, which gives the agent your intent and context for the sessions and builds that follow), agrees who owns what, and ends with one commit for you to approve. It also asks for the export settings: the target platforms, and where exports run (this machine, a build container or a hosted service such as GitHub Actions). You can skip that step; a skip adds an open question and a setup item that wait for a design session. Restart Claude Code afterwards so the commands load. Each new clone later needs `bash tools/setup-clone.sh`. Step by step, with what onboarding asks: [where do I start with a game?](../how-to/start-game.md), or [I already have a project](../how-to/existing.md#an-existing-game-godot-director) for an existing game.

## Commands

| Command | What it does |
|---|---|
| `/next-task` | Builds the next ready item in a fresh context, proves it with the check, updates the records and commits it once you approve. A run you ask for, such as "grab tasks until you're blocked", commits each item without pausing. Also takes an item ID, a number of items, or `queue`. Step by step: [how do I get things built?](../how-to/build.md) |
| `/design` | A design session on a topic, or `/design questions` to rank the open questions by what they unblock. Step by step: [how do I decide what gets built?](../how-to/decide.md) |
| `/research` | A read-only researcher answers one question in a fresh context and writes a dated note with its sources to `design/research/`. It informs; you decide. Procedure: [`research.md`](https://github.com/Freakling/Godot-Director/tree/v4.15.0/framework/.godot-director/procedures/research.md). Step by step: [I need facts before I decide](../how-to/facts.md) |
| `/export` | Exports the game with Godot's export presets into `builds/`, one folder per preset, and reports the files. It changes no source file. Procedure: [`export.md`](https://github.com/Freakling/Godot-Director/tree/v4.15.0/framework/.godot-director/procedures/export.md). Step by step: [how do I ship it?](../how-to/ship.md) |
| `/ui-design` | Captures the game's screens for you to draw over, turns your drawing into a screen spec, and checks the built screen against that spec. Shared behaviour and this repo's section: [`/ui-design`](../skills/ui-design.md). Procedure: [`ui-design.md`](https://github.com/Freakling/Godot-Director/tree/v4.15.0/framework/.godot-director/procedures/ui-design.md). Step by step: [how do I work with UI changes?](../how-to/ui.md) |
| `/prototype` | Tries a change, such as a mechanic, a feel or a screen, before it's built against the design. A git worktree beside the game, on a `proto/<name>` branch, gets a session of its own outside the build loop: no items, records or check gate, the guard and the secrets scan still on, and nothing pushed, merged or released. The game can run there, so you can play it. `/prototype list` shows the prototypes, `/prototype harvest <name>` turns one into GDD changes, decisions, user stories and items that are built from main, and `/prototype remove <name>` removes one. Shared behaviour and this repo's section: [`/prototype`](../skills/prototype.md). Procedure: [`prototype.md`](https://github.com/Freakling/Godot-Director/tree/v4.15.0/framework/.godot-director/procedures/prototype.md). Step by step: [how do I try a change before it's built?](../how-to/prototype.md) |
| `/release` | Checks the build, exports it with `/export`, and uploads it to the UAT stage. Production only when you ask and say yes. Shared behaviour and this repo's section: [`/release`](../skills/release.md). Procedure: [`release.md`](https://github.com/Freakling/Godot-Director/tree/v4.15.0/framework/.godot-director/procedures/release.md). Step by step: [how do I ship it?](../how-to/ship.md) |
| `/autoplay` | Plays the game through its real main scene and reviews the play log into findings, each with a signature, a step, a screenshot or element map and a repro command. `/autoplay <scenario>` or `--all` plays those, several scenarios in one call side by side, `--replay <run folder>` plays a failure again, and `--player` reviews the newest session you played. Procedure: [`autoplay.md`](https://github.com/Freakling/Godot-Director/tree/v4.15.0/framework/.godot-director/procedures/autoplay.md). Step by step: [how do I check that what was built works?](../how-to/check.md) |
| `/playtest` | Starts a playtest report, or turns a filled-in one into bugs, score trends and design proposals. In a game that uses user stories, it also asks whether the stories behind what was built are still right. Step by step: [how do I check that what was built works?](../how-to/check.md) |
| `/function-check` | Prepares or processes a checklist of built features for you to tick Works or Broken, and, in a game that uses user stories, whether the stories behind them are still right. Step by step: [how do I check that what was built works?](../how-to/check.md) |
| `/align` | Consistency pass across the GDD, decisions, tasks, `AGENTS.md`, settings and code. Step by step: [the records and the code don't agree](../how-to/align.md) |
| `/drift-reset` | Design drift reset, started only by you; `/drift-reset postmortem` after the rebuild. Step by step: [the system was not built as I intended](../how-to/drift.md) |
| `/prune` | Moves done items to `TASKS-archive.md`. Step by step: [the task list is getting long](../how-to/prune.md) |
| `/refresh-model-sizing` | Sets or updates the model for each task size. Every subagent launch passes that model explicitly ([how sizing works](../concept/sizing.md#the-model-map)). Step by step: [it's costing more than I'd like](../how-to/cost.md) |

To design a screen by drawing, you draw annotated boxes over screenshots of the running game in [Excalidraw](https://excalidraw.com), which is free, runs in the browser and needs no account, and save each drawing in `director/ui/`. The agent captures the screens, reads your drawing, records the layout in `design/ui/`, builds the screen to it and verifies the result. A layout lint catches squeezed text, controls running off the screen, overlapping and unreachable controls.

## Release and CI export

Exports can run in CI on every change. If you use GitHub Actions, the workflow template in `.godot-director/templates/release-workflow.yml` exports every preset on each push and pull request, with every action pinned by commit, uploads to UAT on `main`, and has a production job that you start by hand and that waits for approval in a protected GitHub Environment. Onboarding can set up the upload commands in `release.cfg`, which name the secrets they read. The secrets are CI secrets only, never values in the repository or the chat. The [release page](../skills/release.md) covers `/release` in detail.

## Read more

- In use: [PKSEI](../examples/pksei.md), a game built with Godot-Director, with its loop, numbers and recipe
- [The concept](../concept/index.md) and [agent development flow](../concept/agent-flow.md)
- [Director-Driven Development](https://saemundsson.se/2026/10/07/director-driven-development/) on saemundsson.se

<div class="takeaway"><span>Rules live in systems, not screens.</span><span class="url"><a href="https://github.com/Freakling/Godot-Director">Freakling/Godot-Director</a></span></div>
