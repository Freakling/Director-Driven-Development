# I'm using OpenClaw. Where do I start?

<div class="kicker">From an empty folder to an agent that knows your project</div>

> Check that you have what you need, send one message to an agent in OpenClaw, and answer its questions. At the end your project has an agent of its own, and it knows what to build first.

This guide takes you through the whole onboarding, with the message to send at each step and pictures of what you get back. The example is a game called [PKSEI](../examples/pksei.md), set up with [Godot-Director](../frameworks/godot-director.md). For an app or a SaaS the steps are the same, but the questions about the design are different.

## Before you start

### An AI model that is large enough

The model does all the work, so this matters most. You can use a paid model online, or run one on your own graphics card.

| For a model on your own card | At least | What we used for this guide |
|---|---|---|
| Model size | 27B | Qwen3.8 27B, compressed to 3 bits (a file of 10.9 GB) |
| Context window, which is how much the model can keep in mind | 64K tokens | 100K tokens |
| Memory on the graphics card | 16 GB | 16 GB |

This is the smallest setup we recommend. A larger model, a larger context window or a faster card makes it better: fewer mistakes, fewer pauses and shorter waits.

- **Why 27B?** We let two models redo the same four tasks from a real game. The 27B solved all four, and a 9B solved one.
- **Why 64K?** The rules and the task have to fit, with room left for the work. With 100K, OpenClaw doesn't have to shorten the conversation as often, which takes a few minutes each time.
- **How does 100K fit in 16 GB?** The context is stored at 4 bits instead of 8. In llama.cpp the settings are `--cache-type-k q4_0` and `--cache-type-v q4_0`.

**Set the size in two places:** in the program that runs the model, and in OpenClaw. OpenClaw has two settings for it, `contextWindow` and `contextTokens`. Give both the same number.

### Programs

- **OpenClaw,** set up so that you can chat with an agent that uses your model. We have tested this on Windows. It is made for Mac and Linux too, but we haven't tried it there yet.
- **git and bash.** On Windows, both come with Git for Windows. Mac and Linux usually have bash already.
- **Godot 4.5 or newer,** for a game. For [an app](start.md#what-to-have-installed) or [a SaaS](start-saas.md#what-to-have-installed) you need other tools.
- **gitleaks,** which looks for passwords before each commit. It's optional for a game, but install it if you plan to share the code.

### Your idea, written down

Describe what you want to make in your own words. It doesn't have to be complete. Each framework has a template with headings to fill in:

| You're making | Template to fill in | What the agent writes from it |
|---|---|---|
| A game | [Game design](https://github.com/Freakling/Godot-Director/blob/v4.13.1/project/design/director-gdd.md) | The [game design document](https://github.com/Freakling/Godot-Director/blob/v4.13.1/project/design/gdd.md) (GDD) |
| An app | [Product brief](https://github.com/Freakling/App-Director/blob/v1.19.1/project/product/director-brief.md) | The [brief](https://github.com/Freakling/App-Director/blob/v1.19.1/project/product/brief.md) that the app is built from |
| A SaaS | [Product brief](https://github.com/Freakling/SaaSAllTheThings/blob/v0.20.1/project/product/director-brief.md) | The [product requirements document](https://github.com/Freakling/SaaSAllTheThings/blob/v0.20.1/project/product/prd.md) (PRD) |

The more you write, the fewer questions you get. You can also start without a template, and the agent will interview you.

When you start, your document is all there needs to be in the folder:

![A folder with one file in it, my-design.md](../assets/images/follow-along/folder-before.png){ loading=lazy }

**Is it a SaaS that several people have a say in?** SaaSAllTheThings can help you work it out together in workshops, for example about the vision, the customers or the systems to connect. The agent prepares the agenda and takes notes, and you and your colleagues decide. There are [nine workshops to choose from](https://github.com/Freakling/SaaSAllTheThings/blob/v0.20.1/framework/.satt/workshops/README.md), and [you can use them before you install anything](../frameworks/saasallthethings.md#skills-you-can-use-without-installing).

## 1. Send the first message

Open a chat with an agent you already have in OpenClaw and choose your model in the box where you write. Then send this, with your own folder, name and paths:

``` { .text .message }
Create the folder C:\games\pksei and set up Godot Director there for a new game called PKSEI. Clone https://github.com/Freakling/Godot-Director to a temporary folder and follow its ONBOARDING.md step by step. OpenClaw is the only assistant. My own design document is C:\games\my-design.md: copy it to design/director-gdd.md in the project after the install. Godot is C:\Tools\Godot_console.exe. Ask me whenever something is my decision. Don't push or publish anything.
```

Leave out the sentence about the design document if you don't have one.

The agent downloads the framework, reads its instructions and your document, and installs the files. You only watch. If a command fails on the way, give it a moment, because it often finds the mistake by itself.

![The agent downloads the framework, reads the instructions and the design document, and gets ready to install](../assets/images/follow-along/follow-01-first-steps.png){ loading=lazy }

## 2. Answer the questions about your project

The agent first repeats what it understood from your document. Then it asks about what is missing.

![The agent repeats what it read in the document and asks two questions: user stories on or off, and which renderer](../assets/images/follow-along/follow-02-questions.png){ loading=lazy }

Correct anything it got wrong. A short answer is enough:

``` { .text .message }
User stories: off. Renderer: gl_compatibility
```

- **[User stories](../concept/user-stories.md)** are short notes about who a feature is for and why. They're optional for a game.
- **The renderer** is how Godot draws the game. Choose `gl_compatibility` if it should run in a browser.

## 3. Read the summary before you approve it

The agent shows everything it wants to write: the design, one line for each decision, the questions that are still open and the first tasks. Nothing has been written yet.

![Part of the summary: the changes to the design document, the decisions line by line and the open questions](../assets/images/follow-along/follow-03-summary.png){ loading=lazy }

Take your time here, because the agents will build from this text:

- **Is anything missing or changed?** The agent should list each change it made to your text.
- **Are the open questions right?** If something in your document wasn't decided, it should be a question here, not a guess.
- **Is each decision yours?** If you don't recognise one, say so.

## 4. Choose how you want to work

The last settings come in one list below the summary:

![Seven settings: bugs, ownership, drawing screens, the dev menu, exports, the director folder and approval words](../assets/images/follow-along/follow-04-settings.png){ loading=lazy }

| Setting | What it means | A good first choice |
|---|---|---|
| Bugs | Which bugs the agent may add to the task list without asking you | `cited`: only when your design already says how it should work |
| Ownership | Who makes what. For what you own, the agent uses a placeholder and waits for you | Give the agent everything you don't plan to make yourself |
| Drawing screens | Whether you want to design screens by drawing on screenshots | Off, unless you like to sketch |
| Dev menu | A menu for testing, opened inside the game | F12, only in test versions |
| Exports | How the game is packed for players | Skip it until there is something to play |
| `director/` folder | A folder for your own sketches and notes, which the agent only reads | Yes |
| Approval words | More words that count as a yes | None |

!!! note "Look at who owns art and sound"
    You own them unless you say otherwise. If you don't plan to make them yourself, give them to the agent here, or you'll get grey boxes and silence.

You can approve the summary and answer the list in one message:

``` { .text .message }
Approved. 1: cited. 2: the agent owns art and audio, the rest as you suggest. 3: off. 4: confirmed. 5: skip for now. 6: yes, committed. 7: nothing to add.
```

## 5. Approve the first commit

The agent writes the files, runs the check and shows what it wants to commit. A commit is a saved version that you can always go back to.

![The list of files and the message of the first commit, with the question Approve this commit?](../assets/images/follow-along/follow-05-commit.png){ loading=lazy }

If something should be different, say so in the same message as your yes:

``` { .text .message }
Yes, approved. Also set the window size to 640x360 in project.godot. Run the check again before you commit.
```

If git doesn't know who you are, the agent asks for a name and an email. They are saved in every commit, and others can see them if you share the code.

``` { .text .message }
Name <your name>, email <your email>. Set it for this project only, then commit.
```

## 6. Give your project its own agent

Your project's files are ready. Next, OpenClaw gets four agents for it: the orchestrator, which you talk to, and the builder, reviewer and researcher, which it starts itself. The agent asks what the orchestrator should be called.

![The agent proposes to use main as the name of the project's agent](../assets/images/follow-along/follow-06-name.png){ loading=lazy }

**Choose a new name, such as your project's.** The agent may suggest itself, as in the picture. Say no if you also use it for other things, because the setup ties the agent to your project's folder and turns off its memory search.

``` { .text .message }
Use a new agent id: pksei. Don't use main, that's my general assistant. Keep the temporary folder until the OpenClaw setup is finished, since you still need its instructions. Yes to the README. Then run step 2 and show me the output.
```

## 7. Look through the changes and apply them

The agent lists the programs it found and what it will change in OpenClaw. Nothing has changed yet. Check that Godot is the right one, and that only optional programs are missing.

![The programs the setup found: Godot, git, bash, Node and gh, with gitleaks and python missing but optional](../assets/images/follow-along/follow-07-programs.png){ loading=lazy }

![The agent asks whether to apply the changes itself or print the commands](../assets/images/follow-along/follow-07b-apply.png){ loading=lazy }

"Apply" lets the agent do it, and "print" gives you the commands to run yourself.

``` { .text .message }
Apply. Skip the optional programs for now.
```

## 8. Restart OpenClaw

Wait until the agent says that everything went through. A restart stops whatever your other agents are doing, so check them first. Then run this in a terminal:

```
openclaw gateway restart
```

The conversation is still there afterwards, so continue in the same chat.

## 9. Choose the model for the new agents

They start with OpenClaw's standard model. If you want them to use another one, say so, with the name as OpenClaw shows it:

``` { .text .message }
The gateway is restarted. Run the doctor and show me the result. Use <provider>/<model> for all task sizes, and make it the model of the four pksei agents too.
```

The doctor is a script that goes through the setup and says what is missing. At this point it should only complain that the model hasn't been tested and that the new agent hasn't had its first chat.

All four agents may be called "Assistant" in OpenClaw's agent menu. Give them names in a terminal:

```
openclaw agents set-identity --agent pksei --name "PKSEI"
openclaw agents set-identity --agent pksei-builder --name "PKSEI Builder"
openclaw agents set-identity --agent pksei-reviewer --name "PKSEI Reviewer"
openclaw agents set-identity --agent pksei-researcher --name "PKSEI Researcher"
```

## 10. Test the model

The test shows whether the model can follow the rules. Until it has passed, the agents can read and answer, but not build. It takes a while with a local model.

Run it yourself in a terminal, in your project's folder. If OpenClaw has its own Windows account, use that account:

```
node .openclaw/doctor.mjs --models
```

If the agent runs it for you, it can stop with "Agent exec cleanup failed". That says nothing about the model: OpenClaw couldn't delete its own temporary files.

You can also let a model build without the test, with the command below and a restart of OpenClaw. We did that for this guide, because the model had already solved the four tasks. The doctor then keeps a warning about it.

```
node .openclaw/doctor.mjs --build-anyway <provider>/<model>
```

## 11. Say hello to your project's agent

Choose the new agent in OpenClaw's agent menu and ask:

``` { .text .message }
What's next?
```

![PKSEI answers with the five first tasks in order, the question that is still open, and a note that its model hasn't been tested](../assets/images/follow-along/follow-09-first-chat.png){ loading=lazy }

It should name the first tasks and wait for you. This is the agent you'll talk to from now on.

Skills such as `/design` may be missing from the menu that opens when you type `/`. The agent knows them anyway, so ask in plain words: "Do the next task", or "I want to change how the paddling works".

## 12. Run the last check

Go back to the chat where you did the setup, and send:

``` { .text .message }
The new agent has had its first chat. Run the doctor again and show me the result.
```

![The doctor's result: All good, 1 to know about](../assets/images/follow-along/follow-10-all-good.png){ loading=lazy }

When it ends with "All good", the onboarding is done. It can still list things to know about, such as a model that builds without having passed the test. If there is something to fix, the doctor says how.

Now you can let the agent delete the temporary folder with the framework.

## What you have now

This is the game's folder after the onboarding:

![The game's folder: the folders design, director, playtesting and tools, the files AGENTS.md, README.md, TASKS.md and project.godot, and a number of names that begin with a dot](../assets/images/follow-along/folder-after.png){ loading=lazy }

- **`design`** holds your own document and the game design document that the agent wrote from it. It also has the list of decisions you made.
- **`TASKS.md`** lists what will be built, in order.
- **`AGENTS.md`** is what the agent reads first: facts about your project and how you want to work.
- **`director`** is yours. The agent can read what you put there, but never changes it.
- **`playtesting`** has the form for your notes when you try the game.
- **`tools`** has the check that every change must pass.
- **`project.godot`** is the game itself, which you open in Godot.

The names that begin with a dot belong to git, Godot and the framework. You can leave them alone.

## Where to go next

- **Build the first task:** say "Do the next task" to your project's agent. [How do I get things built?](build.md) tells you what it will ask.
- **Plan the rest:** the first tasks only cover the foundation. [How do I decide what gets built, or change how something works?](decide.md)
- **How OpenClaw differs in daily work:** [Day to day in OpenClaw](../openclaw/day-to-day.md).
- **The same steps as a short list:** [Set up OpenClaw](../openclaw/setup.md).
- **Something doesn't work:** [Troubleshooting with OpenClaw](../openclaw/trouble.md).

<div class="takeaway"><span>One message, a few answers, one restart, and your project has its own agent.</span><span class="url"><a href="index.md">All questions</a></span></div>
