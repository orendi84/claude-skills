---
name: saas-docs-improve
description: Use when auditing, rewriting, or restructuring a SaaS product's documentation. Trigger phrases include "improve product docs", "rewrite documentation", "docs audit", "docs style guide", "information architecture for docs", "docs gap analysis", "Adyen/Stripe/Fivetran/Linear/Snowflake/Runn style docs", or when user shares a folder of existing product docs to improve. Not for single PRDs or RFCs (use doc-coauthoring). Not for live UX review of a deployed docs site (use devex-review).
---

# SaaS Docs Improvement

Audit and rewrite a SaaS product's documentation to the voice, structure, and information architecture of Adyen, Stripe, Fivetran, Linear, Snowflake, and Runn. Produces four meta-artefacts (`_STYLE.md`, `_NEW-STRUCTURE.md`, `_GAPS.md`, `_CHANGES.md`) plus rewritten pages in a consistent house voice.

## Gotchas

- **Don't rewrite before producing the style contract.** The `_STYLE.md` is the contract every page is judged against. Writing pages first produces inconsistent output and you will re-do the work.
- **Terminology must come from the product, not from you.** Extract exact UI labels, product nouns, replication mode names, destination/source names from the existing docs or UI before rewriting. Inventing or paraphrasing terminology is the top failure mode. When in doubt, ask the user for the exact UI string.
- **Gap analysis is research, not invention.** `_GAPS.md` lists what's missing with priority and benchmarks. Do not write the new content pages unless the user provides product input - they need real facts you do not have.
- **The first rewrite pass leaks marketing language.** Always run a second reduction pass looking for `we/us/our`, hedge words, heading-label drift, and any word from the style contract's banned lists. The first pass always misses some.

## Workflow

Only one ordering constraint is non-negotiable: produce `_STYLE.md` and get user agreement on it before rewriting any content pages. Everything else is shaped by what the existing docs need.

**Intake first.** Read every page in the input folder. Extract the product's **exact** terminology (product name, concept nouns, UI labels in **bold**, mode names, source/destination names, persona names) into a working list. You will drop this list into `_STYLE.md`'s terminology table - if you skip this, the whole rewrite uses invented terms. Ask the user which benchmark products to model on (default: Adyen, Stripe, Fivetran, Linear, Snowflake, Runn), British or American spelling, and whether to write the new pages surfaced by the gap analysis or only list them.

**Deliverables and the reference that drives each:**

| File | Source of rules |
| --- | --- |
| `_STYLE.md` | `references/style-contract-template.md` (fill `{{ProductName}}` and the terminology table, keep the rest verbatim) |
| `_NEW-STRUCTURE.md` | `references/ia-patterns.md` (role-based folders, map every existing page with `from: old-file.md`, mark new pages `(NEW)`) |
| `_GAPS.md` | `references/gap-analysis-framework.md` (Priority 1-4 grouping, `Current state / What best-in-class looks like (benchmark name) / Recommendation` per entry, end with top-5 build-out order) |
| Rewritten pages | `_STYLE.md` (the contract you produced) + `references/page-templates.md` (concept / tutorial / reference / admin shapes) |
| `_CHANGES.md` | One line per rewritten page, rationale for the change |

**Two passes, always.** The first rewrite leaks marketing language, heading-label drift, and `we/us/our` mentions even when you think it doesn't. Run a reduction pass specifically hunting the banned lists in `_STYLE.md`. A codex review of the first pass is a cheap way to force the second pass to be honest.

## Quality checklist

Read three random rewritten pages cold. In 15 seconds, can you tell (1) what the page is for, (2) whether you are on the right page, (3) where to go next if not? If any page fails, it is not done.

For granular per-page checks, use the checklist in `references/style-contract-template.md` - that file is the contract, this skill does not re-state its rules.

## Handoff to other skills

- Single PRD, RFC, decision doc, technical spec: `doc-coauthoring`
- Live UX audit of a deployed docs site (design, navigation, search, feedback widgets): `devex-review`
- New or edited marketing copy: hand off to a `copywriting`/`copy-editing` skill only if one is installed on this machine; otherwise handle the copy work directly

## References

- `references/style-contract-template.md` - the adaptable `_STYLE.md` template plus per-page checklist
- `references/ia-patterns.md` - role-based IA patterns from Stripe, Fivetran, Snowflake, Adyen
- `references/gap-analysis-framework.md` - Priority 1-4 grouping, 10 standard gap categories, annotated benchmarks (Adyen, Stripe, Fivetran, Linear, Runn, Snowflake, dbt, Databricks, Atlan, Airbyte)
- `references/page-templates.md` - concept / tutorial / reference / admin page templates with approved heading vocabulary
