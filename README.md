# claude-skills

Reusable Claude skills for SaaS documentation, product work, and advisory workflows. Each skill is self-contained and works with Claude Desktop, claude.ai, Claude Code, or any Claude harness that reads `SKILL.md` files.

## Skills in this collection

| Skill | What it does |
| --- | --- |
| [`saas-docs-improve`](./saas-docs-improve/) | Audits and rewrites SaaS product documentation to the voice, structure, and information architecture of Adyen, Stripe, Fivetran, Linear, Snowflake, and Runn. Produces four meta-artefacts (style contract, IA proposal, gap analysis, changelog) plus rewritten pages. |

More skills will be added over time. Each arrives independently versioned.

## Install

### Claude Desktop or claude.ai

1. Download the skill folder as a ZIP (either from the [releases page](https://github.com/orendi84/claude-skills/releases) or by zipping the skill folder after cloning)
2. Open Claude settings → Capabilities → Skills → **Upload skill**
3. Select the ZIP

### Claude Code (CLI)

Copy the skill folder into your Claude skills directory:

```bash
git clone https://github.com/orendi84/claude-skills.git
cp -r claude-skills/saas-docs-improve ~/.claude/skills/
```

Claude Code auto-discovers the skill on the next session.

### Any other Claude harness

Point the harness at the skill's `SKILL.md`. The frontmatter `description` field is the trigger rule; the body and `references/` drive the workflow.

## How this repo works

This is a **curated public mirror**. Each skill here:

- Is fully self-contained (no hidden dependencies on private infrastructure)
- Has its own `SKILL.md`, `README.md`, and `references/` folder
- Has been scrubbed for client names, personal paths, third-party content, and private-infra references before publication
- Is versioned independently via git tags (e.g. `saas-docs-improve-v1.0.0` for skill-scoped tags, `v1.0.0` for collection-wide releases)

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the sync model, how to propose changes, and the scrub checklist applied to every skill.

## License

MIT. See [LICENSE](./LICENSE). Free to use, modify, and redistribute.

## Author

Gary Orendi - fintech strategic advisor, [waiti.tech](https://waiti.tech). These skills are extracted from advisory work with SaaS and fintech clients.

For engagement on documentation audits, product work, or fintech expansion strategy, contact via waiti.tech. The skills here are the framework; hiring me gets adaptation, prioritisation, org alignment, and rollout.

## Mirror policy

This is a manual mirror of a privately maintained baseline. Content is reviewed and de-personalized before every publish - there is no auto-sync, so the last-updated date below is intentional, not neglect.

Last synced: 2026-07-02
