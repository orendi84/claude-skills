# Contributing to claude-skills

## How this repo works (read this first)

This repo is a **scrubbed public mirror**. The source of truth for each skill lives in a private workspace where it is tested and iterated. Changes land there first, then a scrubbed copy is published here.

This is deliberate. Manual sync (not git-linked mirroring) forces a scrub review at every publish, which is the only reliable way to prevent client data, personal paths, or private infrastructure details from leaking into a public artefact.

## Sync model

```
Private workspace (source of truth)           This repo (public mirror)
  ├── build / iterate / test    ───scrub──►     ├── scrubbed copy
  └── judge ready to publish                    └── tag + release
```

**Flow for updates:**

1. Changes to a skill happen in the private workspace first
2. Author runs the scrub checklist (below)
3. Scrubbed files copied into this repo
4. Commit, bump version, tag, push
5. GitHub auto-generates a downloadable ZIP on the [releases page](https://github.com/orendi84/claude-skills/releases)

## Scrub checklist

Applied before every publish. If any of these fail, the change is not ready for public mirror:

- [ ] No client names or project identifiers (including generalisations that could be reverse-engineered)
- [ ] No personal filesystem paths (`/Users/...`, home directory references)
- [ ] No third-party skills or content redistributed without the original author's permission
- [ ] No references to private infrastructure (specific tools, databases, bot setups, scheduled jobs, private endpoints)
- [ ] No personal communication preferences, quirks, or decision patterns
- [ ] No API keys, tokens, or references to which specific services are used
- [ ] Terminology and examples in the skill are generic (not lifted verbatim from a specific client engagement)
- [ ] The skill's description and README are written for a general audience, not addressed to the author

## Proposing changes

**Issues:** welcome. File them on [GitHub issues](https://github.com/orendi84/claude-skills/issues) for bugs, improvement suggestions, or new-skill requests.

**Pull requests:** accepted, but note that changes ultimately land in the private workspace first and are mirrored back here. A PR is a proposal; the maintainer will adapt it upstream and re-sync. This keeps the sync model one-directional and preserves scrub discipline.

**New skills:** if you want to add a skill to this collection, open an issue first to discuss fit. This collection has a narrow scope (SaaS documentation, product work, advisory workflows) and stays curated.

## Skill structure

Every skill in this repo follows the same shape:

```
skill-name/
  SKILL.md                    Main entry with YAML frontmatter (name + description)
  README.md                   Installation, usage, handoffs
  references/                 Progressive-disclosure content loaded on demand
    <topic>.md
    ...
```

Skills are self-contained. A skill must not depend on files outside its own folder.

## Versioning

- Collection-wide tags: `v1.0.0`, `v1.1.0`, etc. Used for release snapshots of the whole repo.
- Skill-scoped tags: `<skill-name>-v1.0.0` (e.g. `saas-docs-improve-v1.1.0`) when a single skill changes without affecting others.

Most releases bump a single skill. Use skill-scoped tags for those.

## License

MIT. See [LICENSE](./LICENSE). Contributions are accepted under the same license.
