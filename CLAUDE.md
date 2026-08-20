# CLAUDE.md

Guidance for AI assistants (and human contributors) working in this repository.

## Repository status: bootstrap / empty

As of the last update to this file, **this repository is in an initial, pre-code state.** It contains only:

- `README.md` — a placeholder with the project title.
- `CLAUDE.md` — this file.

There is **no application code, build tooling, dependency manifest, test suite, or CI configuration yet.** Do not assume a tech stack, framework, directory layout, or command set — none has been chosen. Any claim about "the architecture" or "how to build/test" would be fabricated until real code lands.

> **When you add the first real code, update this file.** Replace the sections below with the actual project structure, setup steps, build/test/lint commands, and conventions. Keep CLAUDE.md accurate to what is truly in the repo — an outdated or invented CLAUDE.md is worse than none.

## What this project is

`Workload-Management` — the name suggests a system for tracking, distributing, or planning work/capacity. The concrete scope, domain model, and technology are **not yet defined in the repository.** Confirm the intended direction with the maintainer before scaffolding, rather than guessing.

## Git workflow & conventions

These reflect the conventions currently observable in the repository and its remote setup.

- **Remote:** `origin` → `https://github.com/tassoseleto/Workload-Management`
- **Default branch:** `main`
- **Feature work happens on dedicated branches**, not directly on `main`. Create a descriptively named branch, commit there, and open a pull request into `main`.
- **Commits:** use clear, imperative, descriptive messages (e.g. `Add task assignment API`, not `wip`).
- **Pull requests:** do not create a PR unless explicitly requested. When you do, describe the actual changes in the diff.
- **Pushing:** `git push -u origin <branch-name>`.

## Guidance for AI assistants

- **Do not invent structure.** This repo is empty; if asked to document, build, or test "the codebase," first verify what actually exists (`git ls-files`) rather than assuming.
- **Keep this file truthful.** Whenever the repository gains real code, config, or tooling, update the sections above to match reality — including a project-structure map, setup/install steps, and the exact commands to build, run, test, and lint.
- **Scaffold deliberately.** Before introducing a language, framework, or major dependency, confirm the choice with the maintainer, since none is established yet.
- **Prefer the repository's own conventions** once they exist over generic defaults.

## Template to fill in once code exists

When real code is added, expand this file with sections like:

- **Overview** — what the project does and its high-level architecture.
- **Project structure** — key directories and what lives in each.
- **Setup** — prerequisites and how to install dependencies.
- **Common commands** — build, run/dev server, test, lint, format, typecheck.
- **Conventions** — code style, naming, module boundaries, error handling, testing expectations.
- **Key concepts / domain model** — the core entities and how they relate.
