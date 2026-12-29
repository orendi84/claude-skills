# AGENTS.md: claude-skills

Instructions for any coding agent (Claude Code, Codex, Cursor, Gemini, Perplexity) working in this repo.

## Purpose

Public collection of reusable Claude skills (`SKILL.md` packages) for SaaS documentation, product work and advisory workflows. Today it holds `saas-docs-improve/`. It is a scrubbed public mirror: the source of truth for each skill lives in a private workspace, and a scrubbed copy is published here manually. See `CONTRIBUTING.md`.

## Layout

- `saas-docs-improve/SKILL.md`, `saas-docs-improve/README.md`, `saas-docs-improve/references/`.
- `CONTRIBUTING.md`: sync model and scrub checklist. `README.md`: install instructions.

## Commands and gates

There is no build or test suite. Before merge, check that `SKILL.md` frontmatter (`name`, `description`) is valid YAML, that referenced files exist, and get a clean `codex review --base origin/main`.

## Guardrails

- This repo is public. Apply the scrub checklist in `CONTRIBUTING.md` before any change: no client names or project identifiers, no personal filesystem paths, no private infrastructure details, no secrets.
- Prefer making skill changes in the private source first, then publishing the scrubbed copy.
- Keep each skill self-contained.

## Standing rules

- Rust is the default language for new tools, CLIs and backends whenever it makes sense. Write efficient, well-tested code.
- Security and performance are very important in every plan, change and review.
- Coding loop: Gemini 4 Neon plans, Claude Code builds, Codex reviews read-only with `codex review --base origin/main`. Squash-merge through a pull request only after the Codex review is clean and the local gates pass. GitHub Actions is currently blocked by billing, so local gates plus the Codex review are the merge gate.
- Dependabot pull requests are merged only with Gary's explicit yes.
- Never force-push, and never push directly to `main`. Work on a branch and open a pull request.
- No secrets (keys, tokens, passwords, credentials) in code, commits, command lines or logs.
- Never use the em dash character (U+2014) in anything written. Use commas, colons or hyphens.

## Keeping this file current

Any pull request that changes commands, structure, dependencies, workflow or rules must update `AGENTS.md` in the same pull request.
