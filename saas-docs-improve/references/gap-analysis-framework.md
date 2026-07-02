# Gap Analysis Framework

How to produce `_GAPS.md` for a SaaS product's documentation. Modelled on the Acme Pipelines gap analysis.

## Purpose

A gap analysis is **research, not invention**. It tells the product team what content is missing against best-in-class benchmarks, with a prioritised build-out order. It does not write the missing content - that requires product input the docs writer does not have.

## Benchmark set

Compare against these products. Pick the closest 3-5 depending on product category. Call the specific benchmark by name when describing what "best-in-class looks like" for a gap - vague benchmarks ("industry standard") are not useful.

**Stripe** (`stripe.com/docs`) - role-based top-level (Get started, Payments, Checkout, Billing, Connect, APIs, Tools). API reference is the gold standard: every resource has request/response schema, real examples, error codes. Use as reference for: top-level IA, API reference structure, error code page.

**Adyen** (`docs.adyen.com`) - strict placeholder convention (`{{curlies}}`), sparing use of "our libraries", role-switcher at the top of many pages. Configuration pages split per IdP / integration, each standing alone. Use as reference for: placeholder values, IdP configuration pages, disciplined voice.

**Fivetran** (`fivetran.com/docs`) - connector catalogue pattern. Every connector page follows the same structure: Setup guide, Sync overview, Schema, Columns, Data types, Troubleshooting, Changelog. Use as reference for: connector / integration page template, repeated-structure catalogues.

**Snowflake** (`docs.snowflake.com`) - strong separation of Concepts from How-tos. Concept pages explain the model (micro-partitions, time travel, secure views) without UI steps. How-tos cite back to the concept page via `See also`. Use as reference for: when to split a page into concept + how-to, architecture depth.

**Linear** (`linear.app/docs`) - crisp opener on every page, short sentences, no marketing framing. Tight information density. Use as reference for: voice, sentence economy, opener style.

**Runn** (`help.runn.io`) - task-oriented how-tos. Tight "In this article" block at the top of every article (2-4 bullets). Consistent article length, most fit on one screen. Use as reference for: article-level structure, verification screenshots, scannable how-tos.

**Atlan / Collibra** - governance depth: classification taxonomies, custom tags, lineage graphs, stewardship workflows. Use as reference for: governance pages, classification tier documentation, lineage explainers.

**Airbyte** - open-source connector documentation with per-connector prerequisites, IAM policies, firewall rules, type mappings. Use as reference for: connector prerequisites, self-serve troubleshooting depth.

**dbt Cloud** (`docs.getdbt.com`) - developer-first docs, clean separation between concept, how-to, and reference. `Quickstarts` land new users on a working result in under 30 minutes. Use as reference for: quickstart structure, developer docs.

**Databricks** (`docs.databricks.com`) - depth on medallion architecture, Delta Lake, Unity Catalog. Concept pages link down to operational pages systematically. Use as reference for: medallion architecture explainer pattern.

When describing a gap, name the specific benchmark and its pattern: "What best-in-class looks like (Fivetran): one page per connector with Setup / Sync overview / Schema / Columns / Data types / Troubleshooting / Changelog." Borrow the shape, not the content - the voice and terminology must come from the product being documented.

## Priority structure

Group gaps into four priorities. The first three are content; the fourth is quality.

### Priority 1 - Missing core content that users cannot do their job without

Users hit these gaps and open a support ticket or abandon the evaluation.

Standard Priority 1 categories for most SaaS products:

1. **Connector / integration / source catalogue** - one page per integration with prereqs, auth, sync modes, type mapping, limits, troubleshooting (Fivetran pattern)
2. **Destination / output reference** - if the product writes to external systems, each destination gets its own reference page
3. **Core workflow / orchestration** - if the product has DAGs, workflows, or automations, each concept needs overview + how-to + triggers + environment promotion
4. **API reference and developer tools** - authentication, resource reference, quickstart, error codes, webhooks, rate limits
5. **Troubleshooting runbook** - symptom to cause to fix to escalation, one page per common symptom
6. **Concepts / Architecture** - how the product is built, fundamental models (medallion zones, data classes, object hierarchy)
7. **Operational depth on the primary workflow** - the product's main operation (ingestion, deploy, match, sync) needs depth: modes, checkpointing, idempotency, schema handling, scheduling, error behaviour
8. **Workspace / tenant administration** - user management, org settings, environments, audit log export
9. **Governance deep-dives** - access rules, role vs user level, PII handling, classification, request-access workflow, lineage
10. **Monitoring, observability, alerting** - where to see status, what metrics exist, how alerts are configured, quotas and limits

### Priority 2 - Thin sections that exist but need substantial expansion

Pages exist but are so shallow that readers still cannot act. Common culprits:

- **Glossary** - exists with 5-10 terms, should have 30+ covering the full product surface
- **Release notes** - copy-pasted Jira IDs, should be customer-facing narrative with links to new docs
- **Roles and permissions** - matrix exists but has placeholder glyphs or missing role descriptions
- **SSO integration** - one long flat page, should be split into overview + per-IdP configuration + troubleshooting
- **Analytics / consumption** - 3-line page, should be per-tool integration guides
- **Catalog / search / discovery** - overview only, should cover search, facets, ownership, previews
- **Deployment configuration** - parameter table without upgrade / rollback / backup / DR runbooks

### Priority 3 - Standard enterprise SaaS pages that are simply absent

These pages exist on every mature SaaS platform. Their absence signals immaturity to buyers.

- Pricing and packaging (public editions, not pricing numbers if the product is sales-led)
- Limits and quotas
- Data retention
- Backup and disaster recovery (RTO, RPO, restore procedure)
- Data residency
- Subprocessor list (GDPR / PDPA requirement)
- Responsible disclosure / `security.txt`
- Status page link
- Changelog (separate from release notes) - API changes, deprecations
- Deprecation policy
- Migration guides from named competitors
- Terminology comparison ("X vs competitor-A / competitor-B")
- FAQ
- Uptime / SLA document (distinct from support response SLA)
- Data processing agreement (DPA)
- Video library / product tour

### Priority 4 - Quality issues across existing docs

Cross-cutting problems that affect many pages at once:

- Broken asset links and generic SVG callout icons that should be proper admonitions
- Placeholder text leaked from scraping ("x" at page ends, empty table rows)
- Inconsistent capitalisation of the product name
- Second-person vs third-person drift ("users will..." instead of "you")
- No "Last updated" or "On this page" on long pages
- No search, dark mode, copy-code buttons, language switcher
- No "Edit this page on GitHub" or feedback widget
- Release-note formatting artefacts (asterisks, middle dots from the export)

## Entry template

Every Priority 1 and 2 gap entry follows this template:

```
### N. <Gap title>

**Current state**: <One or two sentences. What the existing docs have.>

**What best-in-class looks like** (<Benchmark name>): <One or two sentences. Bullet list of the sections the benchmark covers.>

**Recommendation**: <The concrete page(s) to create or expand, with proposed paths.>
```

Priority 3 entries can be terser - a bulleted list with one-line descriptions works because the gaps are standard.

Priority 4 entries are a bulleted list.

## Recommended build-out order

End `_GAPS.md` with a "Recommended build-out order" section. Pick the top 5 gaps in priority order and write one sentence per gap explaining why it comes first. Typical winners:

1. Connector / integration catalogue - unblocks every sales POC
2. API reference + auth docs - unblocks every developer integration
3. Operational depth on the primary workflow - the single most common pre-sales question
4. Troubleshooting runbook - slashes support tickets
5. Concepts / Architecture - lets prospects self-serve understanding

Order depends on the product's biggest bleed. If support tickets dominate, troubleshooting comes first. If sales cycles are stuck on POC, connector docs come first.

## Inputs the docs writer does not have

Mark these explicitly in `_GAPS.md` as "requires product input":

- Exact rate limits
- Exact type mappings per connector
- IAM policies and firewall allowlists
- DR numbers (RTO, RPO, retention windows)
- SLA availability targets
- Subprocessor list
- Pricing and edition differences
- Deprecation windows

These are commercial or engineering facts, not writing problems. Listing the gap with "requires product input" signals the user needs to supply them before pages can be written.
