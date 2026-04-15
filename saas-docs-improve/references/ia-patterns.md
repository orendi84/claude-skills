# Information Architecture Patterns for SaaS Docs

The IA patterns used by Stripe, Fivetran, Snowflake, Adyen, and Linear. Use these when producing `_NEW-STRUCTURE.md` for a product.

## The core principle

**Organise by role and task, not by document type.**

The common anti-pattern is "Introduction / Getting Started / User Guide / Deployments / Enterprise Support / Security / Release Notes". This mixes three different audiences on the same top-level nav: prospects, admins, and practitioners. It forces every audience to hunt.

Best-in-class docs use role-based top-level sections. A practitioner lands on "Pipelines" or "Catalog"; an admin lands on "Administration"; a developer lands on "Developers"; a prospect lands on "What is X" or "Architecture".

## Standard top-level sections for a SaaS product

Adapt these to the product's actual surface. Drop sections that do not apply.

```
/
  index.md                     Home - role-based entry points

  get-started/                 Prospects and new users
    what-is-<product>.md
    architecture.md
    quickstart.md              15-minute first-task tutorial
    key-concepts.md

  <primary-domain-1>/          e.g. connectors/, integrations/, apps/
    overview.md
    <one page per connector or integration>

  <primary-domain-2>/          e.g. pipelines/, workflows/, models/
    overview.md
    <operational pages>

  <primary-domain-3>/          e.g. catalog/, discovery/, search/

  governance/                  If product has access control
    overview.md
    roles-and-permissions.md
    access-rules.md
    pii-handling.md
    audit-logs.md

  administration/              Tenant / workspace operations
    overview.md
    user-management.md
    organization-settings.md

  security/                    Security-curious buyers and SOC teams
    overview.md
    encryption.md
    network-security.md
    credential-management.md
    sso/
      overview.md
      configure-<idp-1>.md
      configure-<idp-2>.md
      troubleshooting.md
    compliance.md
    responsible-disclosure.md

  deployment/                  Self-hosted / BYOC products
    overview.md
    prerequisites.md
    <deploy-method>.md
    configuration-parameters.md
    upgrade.md
    backup-and-recovery.md

  developers/                  API and SDK users
    overview.md
    authentication.md          PATs, OAuth, API keys
    api-reference/
      <resource-1>.md
      <resource-2>.md
    rate-limits.md
    error-codes.md
    webhooks.md

  operations/                  Monitoring the product in production
    monitoring.md
    alerting.md
    audit-logs.md
    limits-and-quotas.md

  troubleshooting/             Runbooks keyed by symptom
    overview.md
    <symptom-based pages>

  support/                     Commercial support info
    overview.md
    sla.md
    contact.md

  reference/                   Pure reference, no narrative
    glossary.md
    data-types.md
    <matrix pages>

  releases/                    Release notes and deprecations
    index.md
    <version>.md
    deprecations.md
```

## Cross-cutting conventions

These apply to every page in the doc set, regardless of section.

**Every page includes at the top**:
- A one-sentence summary below the title (the opener)
- "On this page" sidebar generated from H2s
- "Last updated" date
- A breadcrumb

**Every page ends with**:
- A `## See also` section with 2 to 4 related links
- A "Was this page helpful?" feedback widget
- An "Edit on GitHub" link

**Every how-to page follows the structure**:
1. What you will accomplish (the opener)
2. Prerequisites (permissions, IAM, network)
3. Steps (numbered, with screenshots)
4. Verify it worked
5. Troubleshooting (collapsed by default)
6. Next steps

**Every reference page follows the structure**:
1. Summary table
2. Detailed specification
3. Examples (at least one end-to-end)
4. Related concepts

**Every concept page follows the structure**:
1. What is X (the opener)
2. How it works
3. Key capabilities (if applicable)
4. Limits (if applicable)
5. See also

## Mapping existing pages to the new structure

In `_NEW-STRUCTURE.md`, show every existing page's new location using this form:

```
pipelines/
  overview.md                  (from: data-ingestion.md)
  replication-modes.md         (NEW)
  scheduling.md                (NEW)
```

Do not delete pages from the mapping. If a page should be killed, move it to a `deprecated/` section in the mapping with a note, but never silently drop it - the user needs to see the decision.

## What to look for in the existing docs

Before proposing the new IA, audit the existing docs for these signals that the current structure is wrong:

- **Orphan pages**: pages linked only from the index, never cross-linked from sibling pages
- **Mixed audiences on one page**: e.g. SSO technical setup mixed with OIDC concept explanation (split into overview + per-IdP config)
- **Link-list pages with no narrative**: usually indicates a missing concept page
- **Pages that only exist because of how the source was scraped**: e.g. a separate page for a UI screenshot
- **Long single pages that cover concept + tutorial + reference**: split into three pages
- **Missing cross-links to obviously related pages**: signals the IA is too flat

## Benchmarks to reference

- **Stripe**: role-based top-level (Get started, Payments, Checkout, Billing, Connect, APIs, Tools). Every page has a clear role target.
- **Fivetran**: connector catalogue pattern - one page per source, identical structure across the catalogue.
- **Snowflake**: deep "Concepts" section separate from how-tos. Concept pages explain the model; how-tos show the actions.
- **Adyen**: "our libraries" used sparingly; placeholder values in `{{curlies}}`; strict IA with explicit role mode switches.
- **Linear**: crisp opener on every page, short sentences, no marketing voice.
- **Runn**: task-oriented how-to organisation, tight "In this article" blocks at the top of every page.
