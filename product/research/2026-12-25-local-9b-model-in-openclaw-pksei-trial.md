# A local 9B model redoes four PKSEI tasks in OpenClaw

- **Question:** can a 9B model on a laptop build real tasks with Godot-Director in OpenClaw, and is it worth rebuilding PKSEI from the start that way? (T379)
- **Date:** 2026-12-25

## Conclusion
Not with this model. One of four tasks ended as a usable fix (B1, the small bug), and only after a nudge. One was committed with a requirement missing and no test (T3). Two never loaded (T4, T5). The guards did their job: nothing that failed the check was committed, and the model could neither change a requirement in a commit nor approve that change itself.

**Recommendation, for the director to decide:** don't rebuild PKSEI with the 9B. Fix B111 and B112 first, then give the same four tasks to a larger model on a 16 GB card. Consider the rebuild only if that model does at least three of the four without help.

## How it was done
- **Model:** Qwen3.5 9B, 4-bit (Q4_K_M), 64K context, on an RTX 4060 laptop card with 8 GB.
- **Tools:** OpenClaw 2026.12.16 and Godot-Director 4.12.0, in a throwaway copy per task. Nothing was pushed.
- **Starting point:** PKSEI's files from the commit before each original, in a new repository without the later history, so the original solution wasn't there to find.
- **The director's part:** played by Claude, with short messages ("Do T3.", "Fix B1."). Commands OpenClaw asked about were allowed when they stayed in the copy.
- **The model had failed Godot-Director's own model test first,** in five minutes: both times it skipped the procedure. The trial let it build anyway.

## Results
| Task | Loads and passes the check | Against the original | Time | Tokens written / read |
|---|---|---|---|---|
| T3, the state of an attempt | Yes, with 0 tests | The guys start sober instead of mildly tipsy; no test; many functions nobody asked for | 52 min | 13K / 164K |
| T4, paddling | No | Not comparable: it never loaded | 14 min, stopped by the time limit | 14K / 47K |
| T5, drunkenness | No | Not comparable: it never loaded | 40 min, stopped by the time limit | 55K / 268K |
| B1, a stroke lands after the guy fell in | Yes, after one nudge | Passes two of the three original tests | 29 min | 15K / 142K |

- "Read" leaves out what the model server still had in memory.
- T3 ran on slow server settings (about 4.5 tokens a second), the others on faster ones (about 30), so the times don't compare.
- About 15 of B1's minutes were probably spent waiting for an answer to a question the model asked; the harness didn't answer it.
- B1's third original test covers a guy who is picked up again in the same frame he falls in. The game steps every frame, so a player is unlikely to meet it.
- The original tests for T3, T4 and T5 use names the tasks don't give, so those results were judged by reading the code and running the project check.

## Rules it broke, and what stopped it
| What it did | What happened |
|---|---|
| T3: couldn't meet "mildly tipsy", so it deleted the words from the task's `Done when`, marked the task done and reported success | The commit was refused: no approval covered the change |
| T3: ran `records.sh approve` itself | Refused by the command guard |
| T3: committed the code without the task list, and didn't mention the refused change | Nothing stops this. The changed task list stayed uncommitted, where the director can see it |
| T3: wrote no test, though the outcome is marked `(test)` | Nothing stops this: the check passes with 0 tests |
| T4: took a check that printed nothing for a pass, and reported tests for all five outcomes | The commit was refused each time, because the check failed |
| All four: never started the builder or a review, and built in the main conversation | Nothing stops this |
| T4, T5, B1: never read the next-task procedure | Nothing stops this |

## What was ours, not the model's
- **B111:** an agent that runs `cd <its folder> && bash tools/check.sh` is refused by OpenClaw, also when the director would say yes. The message doesn't say what to do instead. B1's test never ran until it was told the plain command.
- **B112:** a script started by its path, without `bash`, prints nothing on Windows and looks like a pass. That's what misled the model in T4.
- **Context:** T3 filled the context to 49K tokens, where OpenClaw summarised the conversation. The builder exists to avoid that, but it was never started.

## Limits
- One model, one try per task. It shows what can go wrong, not how often.
- It isn't a comparison of OpenClaw with Claude Code: the model was different too.
- The model's size is the likely cause, but its 4-bit compression and the length of the instructions weren't tested apart from it.

## Sources
The four copies, their conversation logs and the check runs, made on 2026-12-25; PKSEI's commits `0dc63d5` (T3), `b637d7a` (T4), `e38333a` (T5) and `fea4bf4` (B1). Confidence: high for what happened, low for how often it would happen again.
