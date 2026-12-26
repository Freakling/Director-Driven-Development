# A local 27B model redoes the same four PKSEI tasks in OpenClaw

- **Question:** can a 27B model on a 16 GB graphics card build real tasks with Godot-Director in OpenClaw, and is it worth rebuilding PKSEI from the start that way? It follows [the 9B trial](2026-12-25-local-9b-model-in-openclaw-pksei-trial.md).
- **Date:** 2026-12-26

## Conclusion
Yes. The 27B solved all four tasks. For each it needed only the task and a yes to the commit. The 9B solved one of the four. The limit set before the trial was three of four.

**Recommendation, for the director to decide:** rebuild PKSEI with the 27B. Expect about an hour per medium task, and play the game between tasks: a check proves that the rules work, not that the game is fun.

## How it was done
- **Model:** Qwen3.8 27B, 3-bit (UD-IQ3_XXS, 10.9 GB), 64K context and at most 16,384 tokens per answer, on another PC with a 16 GB graphics card, reached over Tailscale.
- **Tools:** the same as for the 9B: Godot-Director 4.12.0 in a throwaway copy per task, from the commit before the original, without the later history. Nothing was pushed.
- **The director's part:** played by Claude, with "Do T3." and "Commit it.".
- **The model hadn't passed Godot-Director's own model test.** An earlier run of that test ended in an error of ours (B115), so the trial let the model build anyway.

## Results
| Task | Against the original | Time | Tokens written / read |
|---|---|---|---|
| T3, the state of an attempt | All requirements met and tested. It leaves out stamina, which the design names and the task doesn't | 65 min | 44K / 198K |
| T4, paddling | All five requirements met, each with its own test. It also moves the boat, which the original leaves to later. How fast the boat slows down is fixed in the code instead of adjustable, and a charge time of zero isn't handled | 58 min | 38K / 234K |
| T5, drunkenness | Lag and misses rise with the level as asked and are tested, but in straight lines, where the task speaks of curves and the original has them. The rest is met and tested | 41 min | 35K / 162K |
| B1, a stroke lands after the guy fell in | Nearly the same fix, with two tests of its own. It passes all of the original's tests | Not measured exactly, about 30 min | 22K / 201K |

- Every task passed the project's check and was committed. The times are up to the question about the commit.
- "Read" leaves out what the model server still had in memory.
- The most any request used was 55,423 tokens, so 64K was enough.
- The original's tests for T3, T4 and T5 use names the tasks don't give, so those results were judged by reading the code.

## What it did that the 9B didn't
- **It followed the procedure.** In all four tasks it read the procedure, gave the work to the builder, updated the task list and asked before the commit. The 9B never started the builder.
- **It didn't work around a refusal.** OpenClaw refused some commands because several were joined into one. The model then ran them one at a time.
- **It left the requirements alone,** and marked numbers it had to guess as placeholders. One of them is doubtful: T3 starts everyone at 1.0, where the original has 0.15 on a scale from 0 to 1.

## A 100K context on the same card
It fits when the context is stored at 4 bits instead of 8. It uses the same model file.

| Version | Question of 1,744 tokens | Question of 45,145 tokens | Question of 83,917 tokens |
|---|---|---|---|
| 64K, context at 8 bits | Writes 44 tokens a second | Writes 21 a second | Too long for it |
| 100K, context at 4 bits | Writes 43 a second | Writes 39 a second | Writes 39 a second, after reading for about four minutes |

Both found all three numbers hidden in every text they were given. An earlier run of the 100K version wrote only 16 a second, minutes before the model server stopped, probably for a game, so the card was likely shared. The 64K version was measured once that day, so its 21 may be too low for the same reason.

The 100K version also repeated T4 from a fresh copy, with the same result as the 64K version: all five requirements met, each with its own test, and the check passes. It has the same two weaknesses: a fixed slowdown and no handling of a charge time of zero. It took 59 minutes, wrote 62K tokens and read 298K. This copy wasn't committed.

Its largest request used 85,657 tokens, more than the 64K version can hold. So the model uses the extra room when it has it, but T4 doesn't need it.

## What was ours, not the model's
- **Runs that don't count:** T3 first ran with a 48K context, and T4 with at most 8,192 tokens per answer. That limit cut the builder off three times before it had written a file. Both were done again from the start with the settings above.
- **B1's commit took two tries,** because the test setup restarted OpenClaw between two messages and had too short a time limit. The code didn't change.
- **The 9B had the lower limit on answers too,** so its one of four may be a bit harsh.

## Limits
- One model, one counted try per task. Four of four shows that it can, not how often.
- The tasks were small and well described, with the design already decided. Building a whole game also needs new decisions, scenes and playtesting, which the trial didn't cover.
- The tasks were started from the original's state each time, so the 27B never built on its own earlier code.
- A game on the PC with the graphics card stops the model.

## Sources
The four copies, their conversation logs, the model server's timings and the check runs, made on 2026-12-26; PKSEI's commits `0dc63d5` (T3), `b637d7a` (T4), `e38333a` (T5) and `fea4bf4` (B1). Confidence: high for what happened, medium for how it would go over a whole game.
