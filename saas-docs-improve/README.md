# saas-docs-improve

A Claude skill that audits and rewrites SaaS product documentation to the voice, structure, and information architecture of Adyen, Stripe, Fivetran, Linear, Snowflake, and Runn.

## What it produces

Given a folder of existing product documentation, the skill produces:

- `_STYLE.md` - a page-level style contract adapted to the product's exact terminology, UI labels, and personas
- `_NEW-STRUCTURE.md` - a proposed role-based information architecture (every existing page mapped to a new location, missing pages marked `(NEW)`)
- `_GAPS.md` - gap analysis grouped by Priority 1-4 with benchmark references and a top-5 build-out order
- `_CHANGES.md` - one-line rationale per rewritten page
- Rewritten pages in a consistent house voice

## Installation

### Claude Desktop or claude.ai

1. Open Claude settings → Capabilities → Skills
2. Click **Upload skill** and select this ZIP (or re-zip the `saas-docs-improve/` folder if you already unpacked it)
3. The skill is auto-registered. Trigger it by mentioning "improve product docs", "rewrite documentation", "docs audit", or similar.

### Claude Code (CLI)

Unzip and drop the `saas-docs-improve/` folder into your Claude skills directory:

```bash
unzip saas-docs-improve.zip -d ~/.claude/skills/
```

Claude Code auto-discovers the skill on the next session. No restart of the CLI required for new skills.

### Manual / any Claude harness

Point Claude at `SKILL.md`. The frontmatter `description` field is the trigger rule; the body tells Claude how to run the workflow. All references live in `references/` and are loaded on demand.

## Usage

Invoke by saying any of:

- "Improve the product docs at `/path/to/docs-folder`"
- "Do a docs audit on this folder"
- "Rewrite these docs in Adyen / Stripe / Linear style"
- "Information architecture review for these product docs"

The skill will intake the folder, extract product terminology, produce the four meta-artefacts, and (if you agree) rewrite the pages. It asks for your benchmark products, spelling preference (British/American), and whether to also generate pages flagged in the gap analysis.

## What's in this folder

```
saas-docs-improve/
  SKILL.md                                  Main entry - triggers, workflow, gotchas, handoffs
  README.md                                 This file
  references/
    style-contract-template.md              Adaptable _STYLE.md template with per-page checklist
    ia-patterns.md                          Role-based IA patterns from Stripe, Fivetran, Snowflake
    gap-analysis-framework.md               Priority 1-4 gap grouping, 10 standard categories, benchmarks
    page-templates.md                       Concept / tutorial / reference / admin page shapes
```

## Handoffs

This skill is NOT for:

- Writing a single PRD, RFC, or design doc - use a doc-authoring workflow instead
- Reviewing the live UX of a deployed docs site (visuals, navigation, search) - use a browser-based DX review tool
- New marketing copy for a landing or pricing page - use a copywriting workflow

## Origin

Packaged from the Data Pipes documentation rewrite playbook (2026). Benchmarks referenced: Adyen, Stripe, Fivetran, Linear, Snowflake, Runn, dbt Cloud, Databricks, Atlan, Airbyte.

## License

Free to use, modify, and redistribute.
