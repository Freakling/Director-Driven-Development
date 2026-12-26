# Frameworks

Three frameworks put Director-Driven Development to work. The same loop runs all three; only the rules the check enforces change. Each repository's README and procedures are the source of truth, and these pages link to them.

| | [App-Director](app-director.md) | [Godot-Director](godot-director.md) | [SaaSAllTheThings](saasallthethings.md) |
|---|---|---|---|
| For | Web, mobile and desktop apps | Games in Godot 4 | Multi-tenant B2B SaaS on Azure |
| Stacks | TypeScript, Flutter, Python | GDScript | .NET by default; TypeScript and Python |
| Built and tested on | Claude Code, and [OpenClaw](../openclaw/index.md) on Windows | The same | The same |
| The director owns | Product vision and design | Design, balance, art direction | The product; the framework owns the architecture |
| The check fails on | UI importing the data layer, secrets, failing types, lint or tests | Game rules in screen scripts, secrets (when gitleaks is installed), load errors, failing tests, layout lint findings on the screens it enforces, smoke autoplay findings once the game's adapter is wired | Architecture rules (layers, tenancy, secrets, sizes, cost SKUs), failing build or tests |
| Security baseline | OWASP Top 10 (2025), assessed by `/security` | `/security` isn't shipped | OWASP Top 10 (2025), assessed by `/security` |
| Control framework | | | The compliance questions, and `compliance/mapping.md` |
| Human rounds | `/acceptance` | `/playtest`, `/function-check` | `/acceptance`, `/feedback` |
| User stories | Always kept, in `product/user-stories.md` | Optional, asked once in onboarding, in `design/user-stories.md` | Always kept, in `product/user-stories.md`, with the PRD's personas as the roles |
| In your project | `.app-director/` | `.godot-director/` | `.satt/` |

## Shared by all three

- The loop through `/next-task`, design sessions through `/design`, and the records: `AGENTS.md`, `TASKS.md`, a design document and a decision log.
- [`/release`](../skills/release.md), each to its own kind of target, `/align`, `/drift-reset`, `/prune`, `/refresh-model-sizing`, [`/research`](../skills/research.md), [`/ui-design`](../skills/ui-design.md) and [`/prototype`](../skills/prototype.md), which tries a change in a worktree of its own before it is built.
- [User stories](../concept/user-stories.md) that say why each item is built, and that you confirm in design sessions, in the human round and in align.
- A builder, a read-only reviewer and a read-only researcher, as subagents in Claude Code and as agents of their own in [OpenClaw](../openclaw/index.md).
- [The records gate](../concept/records.md#the-records-gate): a commit is refused if it writes down a decision you haven't approved.
- `bash tools/check.sh` with result caching (`--if-changed`), and a git pre-commit hook that runs it when a commit touches code.
- Hooks in Claude Code that run the check before the agent ends its turn, but only for a session that changed code itself, so a design session beside a build session isn't held up by the other's code. A guard hook blocks work-destroying git commands in both the Bash and the PowerShell tool, with the deny rules mirrored for PowerShell. It also blocks the git flags that write a file, read a file outside the repository or run a configured command, and a Python that reads its script from a heredoc or has nothing to run. The hooks also keep the agent out of the gh, git credential and SSH stores.
- Two session-start hooks in Claude Code. One tells you, at most once a day, when the project is behind the latest release, by reading GitHub's public list of the framework's release tags. The other lists Python, node, shell, Godot and headless browser processes over an hour old whose parent shell is gone, and stops nothing. Each has an environment variable that turns it off, named in the framework's `PRIVACY.md`.
- Installation as a skill (`npx skills add`), as a Claude Code plugin, or by hand, each taking the latest release, followed by onboarding that ends in one commit for you to approve.
- MIT licence. Each framework runs on your machine and sends no project data anywhere. What leaves the machine is the web searches its researcher makes and the release check's request for GitHub's list of release tags.

## What asks you first

In Claude Code and in OpenClaw, the agent has to ask you every time before it:

- pushes to main, master or the remote's default branch;
- merges a pull request, sets one to merge by itself, or merges a branch on GitHub in another way;
- creates, moves, deletes or pushes a tag;
- creates, changes or deletes a GitHub release;
- releases to production;
- changes git's settings.

Without your yes, the command doesn't run. Each framework adds a little:

- **App-Director** also asks before a push to `gh-pages`. A release to production is `vercel --prod` or `netlify deploy --prod`.
- **Godot-Director** asks when `tools/release.sh` releases to production, and not for the UAT stage.
- **SaaSAllTheThings** asks before Azure commands, such as `az deployment`, `az functionapp`, `azd` and `func azure`, and before `git restore` and `git checkout --`, which throw away changes. You can let [code go to your dev environment](saasallthethings.md#deploys-to-your-dev-environment) without a question.

The agent also can't write, move or delete anything in `director/`, your own folder, or in `.git`. This catches mistakes, and it isn't a lock.

<div class="takeaway"><span>Directing scales by turning repeated judgement into checks.</span><span class="url"><a href="https://github.com/Freakling">github.com/Freakling</a></span></div>
