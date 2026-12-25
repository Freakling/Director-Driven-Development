---
hide:
  - toc
---

<div class="kicker">Director-Driven Development</div>

# You direct. Agents build. A check proves every task.

Director-Driven Development is a framework for agentic development: AI agents plan, build and test, and you direct. It isn't vibe coding, where you accept what the AI writes and hope it holds. Here you make the design decisions, and every task has to pass a check. It runs on top of an agent harness, such as Claude Code or OpenClaw.

An agent harness is the program that runs the AI model and lets it read files, change them and run commands. Director-Driven Development (DDD) adds what the harness leaves open: who does what, which rules they follow, and what counts as done.

## Elevator pitch

1. **Who it is for.** Director-Driven Development is for anyone who wants to use AI coding agents to build software and stay in control of what gets built.
2. **The problem.** The first prompt is easy. The second is where it breaks: context fills up, the agent quietly decides things nobody agreed to, and every new session reinterprets the project from scratch. Before you know it, the product that was built is no longer the product you ordered.
3. **The solution.** DDD puts you in the director's seat. Every task is small and handed to a fresh agent that reads only what it needs. Design decisions come to you as options, and only your choice is recorded. One automatic check decides when a task is done. The agent never guesses intent.
4. **Why it is different.** Most AI workflows guide the agent with prompts, and prompts can be ignored. DDD enforces the architecture through a check that fails the build: a rule in the wrong layer, a tenant ID read from a request, logic where it does not belong. Directing scales by turning repeated judgement into checks.
5. **Try it.** Pick the framework that fits your stack, install it in your own repo, and run `/next-task`. All three frameworks are free, MIT licensed, and designed to work with any AI coding assistant that reads `AGENTS.md`.

## The roles

<div class="ddd-cards" markdown>
<div class="ddd-card ddd-card--highlight" markdown>
<span class="tag tag--primary">You · the director</span>

### Director
Design, priorities, acceptance. Final say.
</div>
<div class="ddd-card" markdown>
<span class="tag tag--tertiary">Main session</span>

### Orchestrator
Picks tasks, records decisions, hands off builds. Never reads the code being changed.
</div>
<div class="ddd-card" markdown>
<span class="tag tag--tertiary">Subagent</span>

### Builder
Builds one task in a fresh context and returns a short report.
</div>
<div class="ddd-card" markdown>
<span class="tag tag--tertiary">Subagent, read-only</span>

### Reviewer
Reviews large and risky changes in a fresh context, before the commit.
</div>
<div class="ddd-card" markdown>
<span class="tag tag--tertiary">Subagent, read-only</span>

### Researcher
Researches one question and returns options. It informs, the director decides.
</div>
</div>

More in [Roles](concept/roles.md).

## The loop

<div class="ddd-cards" markdown>
<div class="ddd-card" markdown>
<span class="step">01</span>

### Decide
The agent proposes options. The director decides.
</div>
<div class="ddd-card" markdown>
<span class="step">02</span>

### Build
One sized task, one fresh builder.
</div>
<div class="ddd-card" markdown>
<span class="step">03</span>

### Prove
The check passes, or the task isn't done.
</div>
<div class="ddd-card ddd-card--highlight" markdown>
<span class="step">04</span>

### Commit
One task, one commit.
</div>
</div>

More in [Agent development flow](concept/agent-flow.md).

## Three frameworks, one model

The same loop runs all three. Only the rules the check enforces change.

<div class="ddd-cards" markdown>
<div class="ddd-card" markdown>
### [App-Director](frameworks/app-director.md)
Web, mobile and desktop apps, on TypeScript, Flutter or Python.
</div>
<div class="ddd-card" markdown>
### [Godot-Director](frameworks/godot-director.md)
Games in Godot 4. The check fails when a screen script holds game rules.
</div>
<div class="ddd-card" markdown>
### [SaaSAllTheThings](frameworks/saasallthethings.md)
Multi-tenant B2B SaaS on Azure, with an architecture the check enforces.
</div>
</div>

All three are MIT licensed, run locally, and designed to work with any AI coding assistant that reads `AGENTS.md`. They are built and tested on Claude Code, and [App-Director also on OpenClaw](openclaw/index.md), on Windows; other assistants are untested.

## Built with the frameworks

Each framework has an [example](examples/index.md). [PKSEI](examples/pksei.md), a rage game you can play in the browser, was built with Godot-Director. This site is built with App-Director: every change is a task in its [`TASKS.md`](https://github.com/Freakling/Director-Driven-Development/blob/main/TASKS.md), design decisions are recorded in [`product/`](https://github.com/Freakling/Director-Driven-Development/tree/main/product), and one check passes before every commit. [Build a B2B SaaS on Azure](https://saemundsson.se/2026/10/09/build-a-b2b-saas-on-azure-with-director-driven-development/) is the worked example for SaaSAllTheThings. The repository that holds this site also develops the three frameworks: see [how framework work runs](https://github.com/Freakling/Director-Driven-Development/blob/main/product/framework-workflow.md) on GitHub.

## Read more

- The idea behind it: [Director-Driven Development](https://saemundsson.se/2026/10/07/director-driven-development/) on saemundsson.se.
- Answers to the questions a director asks, in the order they come up, such as where do I start with an [app](how-to/start.md), a [game](how-to/start-game.md) or a [SaaS](how-to/start-saas.md): the [How-to](how-to/index.md) section.
- Where the tokens go, and how the frameworks keep the bill down: [Built-in cost savings](concept/cost-built-in.md) and [Cost tuning for developers](concept/cost-tuning.md).
- What it costs, measured on three projects: [What directing AI agents costs](https://saemundsson.se/2026/10/19/what-directing-ai-agents-costs/) on saemundsson.se.

<div class="takeaway"><span>The agent proposes. The director decides.</span><span class="url">saemundsson.se</span></div>
