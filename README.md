# Director-Driven Development

Documentation for Director-Driven Development, a framework for agentic development: AI agents plan, build and test, you direct, and every task has to pass a check. It isn't vibe coding, and it runs on top of an agent harness: the program that runs the AI model and its tools, such as Claude Code or OpenClaw.

Site: https://freakling.github.io/Director-Driven-Development/

The blog explains why: https://saemundsson.se/2026/10/07/director-driven-development/. The docs explain how. The three frameworks keep their own README and procedures as the source of truth, and the docs link to them:

- [Godot-Director](https://github.com/Freakling/Godot-Director): games in Godot 4
- [App-Director](https://github.com/Freakling/App-Director): web, mobile and desktop apps
- [SaaSAllTheThings](https://github.com/Freakling/SaaSAllTheThings): multi-tenant B2B SaaS on Azure

## Built with App-Director

This repository is built with [App-Director](https://github.com/Freakling/App-Director): every change is a task in `TASKS.md`, design decisions live in `product/`, and `bash tools/check.sh` passes before every commit. That makes it a public example of the framework in use, and a running test that it works.

Later, the repository also becomes the orchestrator that keeps the three frameworks aligned, App-Director included, so the tool that builds this repo is aligned from it.

## Working on the docs

The site is built with [MkDocs](https://www.mkdocs.org/) and the Material theme. Pages are Markdown in `docs/`; the navigation is in `mkdocs.yml`; the look follows the graphical profile in `docs/assets/stylesheets/ddd.css`.

```
pip install -r requirements.txt
mkdocs serve          # preview at http://127.0.0.1:8000
bash selftest.sh      # before every push
```

`selftest.sh` fails on:

- en or em dashes in the sources;
- any command or skill a framework ships that its framework page doesn't mention (it keeps a copy of each repo at its latest release in `.app-director/state/frameworks`, moves it to a newer release when online and reuses the cached copy offline; set `FRAMEWORKS_DIR` to use other clones);
- broken internal links and anchors (`mkdocs build --strict`).

The docs follow each framework's latest release, not `main`, so a page that describes a command only `main` ships gets a warning.

GitHub Actions runs the selftest on every push and pull request, and deploys `main` to GitHub Pages.

## License

© 2026 Vikingur Saemundsson. The code and content are MIT licensed, see [LICENSE](LICENSE). The bundled fonts, Archivo and IBM Plex Mono, are under the SIL Open Font License (`docs/assets/fonts/`).
