# SaaSAllTheThings

<div class="kicker">Multi-tenant B2B SaaS on Azure</div>

Build a B2B SaaS from scratch, or turn a working proof of concept or an existing app into a mature, multi-tenant SaaS, with an AI assistant doing the building. You own the product: what it does, for whom and in what order. The framework owns the architecture and enforces it. The AI builds within that architecture, tests and keeps the records.

The architecture: an event-driven Azure Functions backend, separate Windows and mobile clients, OIDC sign-in with Entra ID and federated identity, pooled multi-tenancy that can move a customer to its own deployment later, and enterprise integrations starting with Navision (Dynamics NAV and Business Central). The product is anchored in the customer's own security framework: architecture sessions read the security and compliance requirements kept in the app's `compliance/` folder, and weigh every option against them.

[Repository](https://github.com/Freakling/SaaSAllTheThings){ .md-button .md-button--primary } [README](https://github.com/Freakling/SaaSAllTheThings#readme){ .md-button } [Procedures](https://github.com/Freakling/SaaSAllTheThings/tree/v0.19.0/framework/.satt/procedures){ .md-button } [Reference architecture](https://github.com/Freakling/SaaSAllTheThings/tree/v0.19.0/framework/.satt/reference){ .md-button }

## What the check enforces

`bash tools/check.sh` runs four steps over the whole project, which is the full tier:

1. The architecture rules (`tools/archcheck.awk`), which include the secrets rule.
2. The backend stack's build and tests (`dotnet`, `typescript`, `python` or `none`).
3. The Bicep files in `infra/`, when the Bicep CLI is installed.
4. `tools/check.local.sh`, if the app has one (client builds, emulator tests).

`bash tools/check.sh --architecture` runs step 1 alone in seconds, with no toolchain. The check never calls Azure, the network or an external system.

### Steps side by side

With `parallel = on` under `[tests]` in `tools/check.cfg`, which new apps get, steps 2 to 4 run side by side once step 1 is done. Each step keeps its own time limit, and the steps' lines are printed in order. An app without the key runs the steps one after the other; leave it off when `tools/check.local.sh` needs the backend's build output, since it would start before the build is done. Every run ends with a line giving each step's seconds and the total.

### The fast and the full tier

`bash tools/check.sh --fast` runs the architecture rules and the secrets scan over the whole project, then only the steps the change touches. `--full`, or no argument, runs everything. The build, the commit and the Stop hook use the fast tier, and the pre-commit hook runs the full tier instead when it is due. A push, a release and the end of a run of several items use the full tier. `bash tools/check.sh --due` says whether the full tier is due and why: no full pass recorded yet, `[tests] full-every` commits since the last one (10 by default), or a changed dependency, toolchain setting, file under `tools/` or `[tests] full-when` path. Those same changes make a fast request run as the full tier, and the check says so. `--if-changed` reuses a recorded pass of the same files on a tier that covers the request, and a fast pass never stands for the full tier.

- **By area.** The fast tier runs the Bicep compile only for a change under `infra/`, and the backend stack unless the change is only infra, client or documentation. `tools/check.local.sh` always runs, and gets `CHECK_TIER` and `CHECK_CHANGED` (the path of a file listing the changed paths), so the app's own steps can leave out what the change doesn't touch.
- **By package, TypeScript.** In an app with npm workspaces the fast tier tests the changed packages and the packages that depend on them: through a root `test:fast` script that reads `CHECK_PACKAGES`, else each package's own `test` script, else the whole `test`.
- **By project, .NET.** The fast tier tests the changed projects and the test projects that reference them, and falls back to the whole test whenever it can't be sure.
- **Python.** It runs whole in both tiers.
- **A push of documentation only.** The pre-push hook asks `bash tools/check.sh --unignored` which of the paths a push changes the check counts: everything but Markdown, and Markdown in `adr/` and under `[tests] full-when`. When it counts none, the hook says that no check runs and the push goes through, so a clone without the stack's toolchain can push documentation. When the hook can't tell what a push changes, it runs the check.
- **One check at a time.** In a checkout one check runs at a time: a second waits for the running one, for up to 30 minutes. `CHECK_WAIT` caps the wait, as a number of seconds, or `fast` or `full` for that tier's limit; past it the run prints a `check: busy:` line that names the running check, exits 3 and starts no second one. The Stop hook asks with `CHECK_WAIT=fast`: on the busy line it ends the turn with a note that the work is unchecked, and the next turn checks again. A failing check still blocks the turn.
- **A prototype.** The pre-push hook refuses a push that sends commits from a prototype's checkout, whatever the branch: the check reads the checkout's files, which there are the prototype's. Push from the main checkout, where the check reads the files the push sends.
- **Settings.** `[tests]` in [`tools/check.cfg`](https://github.com/Freakling/SaaSAllTheThings/blob/v0.19.0/project/tools/check.cfg) holds `timeout-fast`, `timeout-full`, `full-every`, `full-when` and `parallel`. More in [Running the check](https://github.com/Freakling/SaaSAllTheThings/blob/v0.19.0/framework/.satt/rules.md) and [the stack profiles](https://github.com/Freakling/SaaSAllTheThings/blob/v0.19.0/framework/.satt/reference/stacks.md).

| Rule | Fails when |
|---|---|
| `layers` | A layer depends on a layer it may not, or the domain or contracts take an external package |
| `domain-purity` | Domain code reads the clock, makes ids or random numbers, reads the environment, or does I/O |
| `tenant-source` | A host reads the tenant from a header, query, route or form, or an API contract carries a tenant id |
| `tenant-branching` | Code compares a tenant with a literal |
| `secrets` | A file holds something that looks like a key, password, connection secret or private key |
| `file-size` | A source file is longer than `max_lines` (300 by default) |
| `host-size` | A host or platform file is longer than `host_max_lines` (80 by default) |
| `message-version` | An event or command type isn't named `…V<n>` |
| `cost-sku` | Bicep asks for a premium, isolated or dedicated SKU, or provisioned Cosmos DB throughput |
| `network-public` | Bicep for a Service Bus namespace, Cosmos DB account, Key Vault or Storage account leaves public network access enabled or local authentication on (Service Bus Standard: local authentication only) |

`network-public` runs when `tools/check.cfg` has `network-public = on` under `[rules]`, which new apps get. It reads the Bicep text: it doesn't prove that a private endpoint, private DNS zone or virtual network exists, and it doesn't look at egress control or Azure Policy, which stay with the customer's platform. More in the [network reference](https://github.com/Freakling/SaaSAllTheThings/blob/v0.19.0/framework/.satt/reference/network.md).

Each tier has its own limit for each test command and for the .NET build, `[tests] timeout-fast` (300 seconds by default) and `[tests] timeout-full` (600 by default); a run past it exits 3.

### The guard and Azure deletes

The commands the guard keeps for you include Azure deletes. Besides `az ... delete` and `azd down`, it blocks the Az PowerShell module's `Remove-Az*` cmdlets, such as `Remove-AzResourceGroup` and `Remove-AzResource`, in the Bash and the PowerShell tool. The `Get-Az` reads pass.

### CI workflow and compliance mapping

Onboarding offers a [GitHub Actions workflow](https://github.com/Freakling/SaaSAllTheThings/blob/v0.19.0/framework/.satt/templates/check-workflow.yml) that runs the check on every pull request and every push to main, and keeps its output as an artifact. Every action in it is pinned by commit. It has two more jobs: a dependency review on pull requests, which fails one that adds a dependency with a high or critical advisory, and an SBOM per push to main, exported from GitHub's dependency graph. They don't cover your code, container images, Azure resources or the dependencies the graph can't see, and vulnerability response stays your process. More in [Dependencies and the SBOM](https://github.com/Freakling/SaaSAllTheThings/blob/v0.19.0/framework/.satt/reference/infra.md).

The [compliance mapping table](https://github.com/Freakling/SaaSAllTheThings/blob/v0.19.0/project/compliance/mapping.md) maps each requirement of your control framework to what meets it: a rule, an ADR or a test, with a label and where the evidence is. You fill in the control and the requirement, and architecture sessions fill in the rest as ADRs are accepted. A framework's name never marks a control met; a row is a claim a reviewer checks.

### The OWASP baseline

The OWASP Top 10 (2025), and the OWASP API Security Top 10 (2023) for anything that serves an API, is the security baseline every app meets. It is framework-owned: no setting or `tools/check.cfg` key switches it off, and no ADR removes it as a whole. An accepted ADR may deviate from a single item, naming the item and why; review reports any other deviation as a finding. [`/security`](../skills/security.md) assesses what is built against it. The rule is in [`rules.md`](https://github.com/Freakling/SaaSAllTheThings/blob/v0.19.0/framework/.satt/rules.md), and the checklist in [`owasp.md`](https://github.com/Freakling/SaaSAllTheThings/blob/v0.19.0/framework/.satt/reference/owasp.md).

The [mapping table](https://github.com/Freakling/SaaSAllTheThings/blob/v0.19.0/project/compliance/mapping.md) starts with ten baseline rows, `OWASP A01` to `OWASP A10`, that no setting removes. Their labels are honest about how little a rule covers: `unverified` until a reviewer has read the code for the category, `partial` or `interpretive` where that holds, and never `direct` from a tool alone. The security assessment fills them in; the rows of your own control framework stay yours.

### The compliance questions

When section 10 of your product brief is blank or vague, onboarding and the assessment ask a short set of questions instead of moving on: which security framework you or your customer work to, the markets and whose data the app holds, which regulations those could touch (it asks about each, and assumes none applies), who audits and what evidence they expect, and whether the customer's own control list can go in `compliance/`. A filled section is confirmed in one line. A control reaches the mapping table only from you or a document you provide, never from the agent's memory. Naming a framework marks nothing met. The questions are in [`compliance-questions.md`](https://github.com/Freakling/SaaSAllTheThings/blob/v0.19.0/framework/.satt/reference/compliance-questions.md).

### Deviation is an ADR

The only way past a rule is an architecture decision record that you accept. An exception is one line in an accepted ADR, naming a rule and a path pattern:

```
- Exception: domain-purity src/OrderDesk.Domain/Legacy/**
```

`/architect` runs the session that produces the ADR, with "comply" always as the first option. A hook asks you before an ADR is marked accepted or a framework file changes.

## Claude Code and OpenClaw

Onboarding finds the assistants on your computer and asks which of them will work on the app: Claude Code, OpenClaw or both. Claude Code needs nothing more. OpenClaw does, and [Working in OpenClaw](../openclaw/index.md) shows how.

In both, a commit is refused if it writes down a decision you haven't approved, accepted ADRs included ([the records gate](../concept/records.md#the-records-gate)). The agent also has to ask before it pushes to main, publishes something or runs an Azure command ([what asks you first](index.md#what-asks-you-first)).

### Deploys to your dev environment

You're asked before every deploy. If that gets tedious while you're trying things out, name the function apps of your dev environment in [`tools/check.cfg`](https://github.com/Freakling/SaaSAllTheThings/blob/v0.19.0/project/tools/check.cfg):

```
[deploy]
dev-apps = func-orders-dev
```

New code then goes to those apps without a question. The name has to contain `dev` as a word of its own. Test, staging and production still ask, and so does everything that changes the infrastructure, such as `az deployment` and `azd`. The setting counts once it's committed, and changing it needs your approval.

## What the records show

The check fails the build when an architecture or security rule breaks, and the exceptions are the ADRs above. Your requirements and your customer's control framework live in the repository, and every architecture session reads them. The CI run's artifact is where a reviewer finds the check's result for a commit. Every decision and change leaves a record a reviewer can read: a line in `product/decisions.md`, an ADR, a TASKS.md item or a commit message, as the [records table](https://github.com/Freakling/SaaSAllTheThings/blob/v0.19.0/framework/.satt/rules.md) sets out. The running system, not the repository, provides the operating evidence, through the logs, traces and alerts that the [observability reference](https://github.com/Freakling/SaaSAllTheThings/blob/v0.19.0/framework/.satt/reference/observability.md) sets up.

## User stories

`product/user-stories.md` keeps the value for each persona and a story for each thing they do, each with the date you confirmed it. The roles are the personas in the PRD, by the same names, and each PRD capability names the stories it serves. Every feature item names its stories in `Stories:`, or says `none` for foundation, tooling and infrastructure. A product session drafts the new stories for you to confirm. For an existing app, the assessment writes them from the code with their evidence, and the workshops and onboarding take them on, `unconfirmed` until you confirm them. More in [User stories](../concept/user-stories.md).

## Install

**Start here: write your product brief.** The README opens its how-to-use section with this step. Before you install, describe the product in your own words in a copy of the [product brief template](https://github.com/Freakling/SaaSAllTheThings/blob/v0.19.0/project/product/director-brief.md), saved as `product/director-brief.md` in your app, and fill in what you know. It also carries your enterprise architecture, requirements, security requirements and control frameworks. Then install: onboarding reads your brief and asks only what you left open. More in [write it down first](../how-to/start-saas.md#write-it-down-first).

You need git with no uncommitted changes, bash (on Windows it comes with Git for Windows), and the toolchain of your backend stack: the .NET SDK 8 or newer for the default. Every option installs the latest release, tagged `v` followed by its version, not `main`.

=== "Claude Code plugin"

    ```
    /plugin marketplace add Freakling/SaaSAllTheThings
    /plugin install saasallthethings@saasallthethings
    ```

    Then open a new session in the app's folder and run `/saasallthethings:saas-all-the-things`.

=== "Manual"

    Clone the latest release into the app's root folder as `SaaSAllTheThings`, using the release's tag from the [Releases page](https://github.com/Freakling/SaaSAllTheThings/releases):

    ```
    git clone --branch <tag> --depth 1 https://github.com/Freakling/SaaSAllTheThings.git SaaSAllTheThings
    ```

    Then ask your assistant:

    > Read SaaSAllTheThings/ONBOARDING.md and follow it to install SaaSAllTheThings into this project.

=== "Skill"

    ```
    npx skills add Freakling/SaaSAllTheThings
    ```

    Then ask your assistant to "SaaS all the things" in the app's folder.

Onboarding works out whether this is a new app, an existing app or an upgrade, settles the backend stack with you, interviews you or reads the app (including its single-tenant habits and secrets; it reads your product brief first, if you wrote one, and offers the template if you didn't, so that the sessions, the assessment and the builds that follow are anchored in the customer's security framework), writes the first stages of the roadmap into `TASKS.md`, and ends with one commit for you to approve. Restart Claude Code afterwards so the commands load. Each new clone later needs `bash tools/setup-clone.sh`. Step by step, with what onboarding asks: [where do I start with a SaaS?](../how-to/start-saas.md), or [I already have a project](../how-to/existing.md#an-existing-saas-or-proof-of-concept-saasallthethings) for an existing app or proof of concept, which starts with an assessment.

## Skills you can use without installing

| Skill | What it does |
|---|---|
| `saas-all-the-things` | Installs or upgrades SaaSAllTheThings in the app open in the session |
| `saas-assessment` | Analyses an existing app without changing it: readiness with evidence, the user stories it serves today, the roadmap by stage with rough effort, and the workshops to hold |
| `saas-design-session` | Runs architecture and product sessions, integration contracts and workshops in Claude Code, Cowork or the Claude apps, with or without the repository |

## Commands

| Command | What it does |
|---|---|
| `/next-task` | Builds the next ready item in a fresh context within the reference architecture, proves it with the check, updates the records and commits it once you approve. A run you ask for, such as "grab tasks until you're blocked", commits each item without pausing. Two sessions that build at once each get [their own git worktree](../how-to/build.md#two-sessions-that-build-at-once). Step by step: [how do I get things built?](../how-to/build.md) |
| `/assess` | A read-only assessment report, with the user stories the app serves today written from the code and left `unconfirmed`; "process the workshop notes" turns a workshop's decisions into records |
| `/roadmap` | Plans the next stage of the move to SaaS as small items |
| `/design` | A product design session on a topic, or `/design questions` to rank the open questions. Step by step: [how do I decide what gets built?](../how-to/decide.md) |
| `/research` | A read-only researcher answers one question in a fresh context and writes a dated note with its sources to `product/research/`. It informs; you decide. Procedure: [`research.md`](https://github.com/Freakling/SaaSAllTheThings/tree/v0.19.0/framework/.satt/procedures/research.md). Step by step: [I need facts before I decide](../how-to/facts.md) |
| `/ui-design` | Captures your web client's screens, those behind sign-in as a test user of a seeded test tenant, for you to draw over, turns your drawing into a screen spec, and checks the built screen against that spec. Capture opens this machine, or the dev environment you name, never production; it uses Node and Playwright, installed once in `tools/ui/`. Your drawings go in `director/ui/`, the protected workspace the agent never writes to. Shared behaviour and this repo's section: [`/ui-design`](../skills/ui-design.md). Procedure: [`ui-design.md`](https://github.com/Freakling/SaaSAllTheThings/tree/v0.19.0/framework/.satt/procedures/ui-design.md). Step by step: [how do I work with UI changes?](../how-to/ui.md) |
| `/prototype` | Tries a change before it's built against the product, on this machine only. A git worktree beside the app, on a `proto/<name>` branch, gets a session of its own outside the build loop: no items, records or check gate, the guard and the secrets scan still on, nothing pushed or merged, and no deploy to any Azure environment, dev included. `/prototype list` shows the prototypes, `/prototype harvest <name>` turns one into decisions, user stories, ADRs and items that are built from main, and `/prototype remove <name>` removes one. Shared behaviour and this repo's section: [`/prototype`](../skills/prototype.md). Procedure: [`prototype.md`](https://github.com/Freakling/SaaSAllTheThings/tree/v0.19.0/framework/.satt/procedures/prototype.md). Step by step: [how do I try a change before it's built?](../how-to/prototype.md) |
| `/architect` | An architecture session that ends in an ADR you accept |
| `/integrate` | Works out an integration contract with you (direction, system of record, conflicts), then plans it in stages |
| `/tenant` | Checks readiness for a new customer and hands you the consent and setup steps |
| `/acceptance` | Prepares or processes a checklist of built behaviour for you to tick Works or Broken, and whether the user stories behind each item are still right. Step by step: [how do I check that what was built works?](../how-to/check.md) |
| `/feedback` | Turns a customer or pilot session into bugs, score trends and product proposals |
| `/security` | A security assessment against the OWASP baseline: the tools first, each skipped when absent, then a fresh-context review through the checklist. Findings become bug items with the OWASP item and a proposed fix, the people and process items come to you, and a dated report goes in `assessment/security/`, with the OWASP rows of the mapping table updated. It never calls Azure. It runs on request, before a release is proposed and when `/next-task` finds one due. A clean run doesn't prove the app secure. Shared behaviour and this repo's section: [`/security`](../skills/security.md). Procedure: [`security.md`](https://github.com/Freakling/SaaSAllTheThings/tree/v0.19.0/framework/.satt/procedures/security.md) |
| `/release` | Check, what-if, deploy and smoke test, each Azure step with your approval. Production is yours to run. Shared behaviour and this repo's section: [`/release`](../skills/release.md). Step by step: [how do I ship it?](../how-to/ship.md) |
| `/align` | Consistency pass across the PRD, decisions, ADRs, integration contracts, tasks, `AGENTS.md`, settings and code. Step by step: [the records and the code don't agree](../how-to/align.md) |
| `/drift-reset` | Product design drift reset, started only by you; `/drift-reset postmortem` after the rebuild. Step by step: [the system was not built as I intended](../how-to/drift.md) |
| `/prune` | Moves done items to `TASKS-archive.md`. Step by step: [the task list is getting long](../how-to/prune.md) |
| `/refresh-model-sizing` | Sets or updates the model for each task size. Every subagent launch passes that model explicitly ([how sizing works](../concept/sizing.md#the-model-map)). Step by step: [it's costing more than I'd like](../how-to/cost.md) |

## Read more

- In use: the [Azure SaaS worked example](../examples/index.md)
- [Build a B2B SaaS on Azure with Director-Driven Development](https://saemundsson.se/2026/10/09/build-a-b2b-saas-on-azure-with-director-driven-development/), the step-by-step guide
- [The concept](../concept/index.md) and [agent development flow](../concept/agent-flow.md)

<div class="takeaway"><span>You own the product. The framework owns the architecture.</span><span class="url"><a href="https://github.com/Freakling/SaaSAllTheThings">Freakling/SaaSAllTheThings</a></span></div>
