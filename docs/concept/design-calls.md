# Design calls

Every feature, fix or change starts with a decision. The agent proposes; the director decides.

## How a design call works

When the agent reaches a decision the brief does not settle, it stops and presents 2 to 4 options with a recommendation. The director picks one, writes their own answer, or defers it. [How do I decide what gets built, or change how something works?](../how-to/decide.md) walks through a session of these calls.

Only the director's choice is recorded. The design document holds what was decided; the decision log holds one line on why.

Nothing is written while the session runs: the answers stay in the conversation. A chat message or an "Other" answer during it is a scope change, not an answer to record, and it re-opens the options it touches. Once every question is answered, the agent shows one summary of everything it will write, and writes and commits it only after the director approves that summary. In App-Director, in Claude Code and OpenClaw alike, the summary is registered first, and the commit refuses decision and brief lines no approval covers ([the records gate](records.md#the-records-gate)).

When an option depends on facts nobody has checked, such as a service's limits, a licence or a store requirement, the agent first runs a read-only research item. Its note gives the options, the sources with their confidence and a recommendation, and the call is made with the note in front of the director. The note informs the call and never makes it (see [/research](../skills/research.md), and [I need facts before I decide](../how-to/facts.md) for the steps).

## What happens to undecided questions

Anything the director has not answered goes on the open-questions list. The agent never answers an open question itself. Values the director has not set yet are marked `PLACEHOLDER` in the code and config, so the project compiles and checks can run, but nothing real is in their place.

## From decision to task

Each decision the director makes becomes one or more task items in `TASKS.md`. Each item is sized and names the files it touches, so the builder knows exactly what to read and what to change. A feature item also names the user stories it serves, which the design drafts for the director to confirm ([User stories](user-stories.md)). See [Task and model sizing](sizing.md).

## During a build

A builder that runs into a decision its task does not settle stops and reports the task as blocked, with options and a recommendation. The question comes to the director, the answer is recorded like any other design call, after the director approves the summary of what it writes, and the task is rebuilt with it.

<div class="takeaway" markdown><span>The agent proposes. The director decides.</span><span class="url" markdown="span">[Agent development flow](agent-flow.md)</span></div>
