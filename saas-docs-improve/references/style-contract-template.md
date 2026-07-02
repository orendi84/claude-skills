# {{ProductName}} Documentation Style Guide

The contract every {{ProductName}} doc page follows. Modelled on Adyen, Stripe, Linear.

The goal: a reader can pick any page in any order and feel like they are reading one voice, one product, one author.

## Adapt for your product

Before using this template as-is, fill in these slots with the real product values:

- `{{ProductName}}` - exact capitalisation of the product name as it appears in UI and marketing (e.g. Acme Pipelines, Stripe, Adyen, Runn)
- Terminology table - extract concept nouns, UI labels, personas from the product
- Replication / operating modes - if the product has named modes, list them exactly as the UI shows
- Destinations and sources - if the product connects to external systems, list canonical names
- Personas - exact role names used in the product (e.g. Domain Owner, Data User, Admin)

## Opener

Every page opens with **one or two sentences** that state what the page is for, in the reader's terms.

- **Do**: `{{ProductName}} runs entirely in your AWS account. This page explains what that means and how the data flow works.`
- **Do**: `Ingest a CSV file into the data lake and query it.`
- **Don't**: `{{ProductName}} is an end-to-end platform that helps teams take control of their data...`
- **Don't**: `This page covers:` (followed by a bullet list)
- **Don't**: `In this tutorial, we will walk through...`

First sentence states the capability or purpose. If a second sentence is needed, it adds the one piece of context the reader needs to decide whether to stay on the page.

## Voice and person

- Address the reader as **you**.
- Refer to the product as **{{ProductName}}**.
- Do not use **we**, **us**, **our**, **the platform**, or **the system** as the subject of a sentence describing product behaviour. Adyen uses "our libraries" sparingly; avoid it completely because it muddles who does what.
- Write in **active voice**. "{{ProductName}} validates the credentials" beats "The credentials are validated".
- Prefer **imperative** for instructions. "Select the target domain" beats "The user should select the target domain".

## Heading vocabulary

Use exactly these H2 headings. Pick the ones that apply. Do not invent new labels.

**For concept / feature pages** (block-list, not allow-list):
- **Required frame**: `## How it works` after the opener, `## See also` at the end.
- **Optional standard H2s**: `## Key capabilities` (only if genuinely categorising features), `## Limits` (only for non-obvious limits).
- **Topic-specific H2s are required for the concept's real sub-areas.** Name them by what they are, using Sentence case and product terminology (e.g. `Search and discovery`, `Classification Tags`, `Replication modes`, `PII handling`, `Supported sources`). A concept page with only the standard H2s is under-structured.

**For tutorial pages:**
- `## Prerequisites`
- `## Step 1 - <short imperative>` (one H2 per step)
- `## Verify`
- `## Troubleshooting`
- `## Next steps`
- `## See also`

**For reference pages:**
- `## <Topic> reference` (optional lead table)
- `## Parameters`
- `## Responses`
- `## See also`

**For admin / how-to pages** (short operational tasks):
- `## Before you start` (lighter than Prerequisites)
- `## Steps`
- `## Rules and constraints` (if any)
- `## See also`

**Never use** as H2s:
- `Related` (use `See also`)
- `Where to next` (use `Next steps`)
- `What happens under the hood` (use `How it works` or a concrete name like `Pipeline run flow`)
- `Why X` (if the reason is important, weave it into prose; if it isn't, cut it)
- `Introduction`, `Overview` as sub-headings on a page (the opener is the overview)
- `Key Features` as a marketing label (use `Key capabilities` only when it genuinely categorises concrete features)

## Terminology

Product terms are capitalised. Always. Fill this table with the real values for your product.

| Term | Capitalisation |
| --- | --- |
| {{ProductName}} | always |
| {{ConceptNoun1}} (e.g. Data Catalog) | always |
| {{ConceptNoun2}} (e.g. Data Lake) | always |
| {{PersonaRole1}} (e.g. Domain Owner) | always |
| {{PersonaRole2}} (e.g. Data User) | always |
| {{ObjectNoun1}} (e.g. Dataset) | always |
| {{ObjectNoun2}} (e.g. Pipeline) | lowercase in prose, capitalised only in UI labels |

Expand acronyms on first use per page, then abbreviate:
- Personally Identifiable Information (PII)
- Single Sign-On (SSO)
- Change Data Capture (CDC)
- Add product-specific acronyms as needed

**Operating / replication modes**: name them exactly as they appear in the UI. For a data ingestion product this might be: `Full`, `Incremental Append`, `Truncate & Reload`, `CDC`. Never paraphrase these.

**Destinations and sources**: spell out on first use per page. `Amazon Athena`, `Snowflake`, `Amazon S3`, `Microsoft Azure AD`, `Google Workspace`.

## Cross-links

Cross-links follow one phrasing pattern: `See [Link Title] for <one-sentence what the reader will get>.`

- **Do**: `See Data Governance for the full classification taxonomy.`
- **Don't**: `For more information about classification, please refer to Data Governance.`
- **Don't**: `Learn more about classification here.` (never "here" as link text)

At the bottom of every page, `## See also` lists 2 to 4 related pages, one per line, in the form `- [Page Title](slug.md)`. Do not annotate.

## Sentence economy

Target sentence length: 10 to 20 words. Cut anything longer unless it genuinely needs to be one sentence.

Cut these word classes on sight:

- **Fillers**: `easily`, `simply`, `just`, `quickly`, `readily`, `conveniently`
- **Intensifiers**: `very`, `highly`, `truly`, `really`, `massively`, `heavily`, `extremely`
- **Marketing adjectives**: `robust`, `comprehensive`, `modern`, `powerful`, `flexible`, `seamless`, `world-class`, `enterprise-grade`, `best-in-class`, `cutting-edge`, `purpose-built`, `unified`, `tightly integrated`
- **AI-tell phrases**: `end-to-end`, `under the hood`, `on an ongoing basis`, `a rich set of`, `a suite of`, `empowering`, `unlocking`, `democratising`, `fostering`, `leveraging`
- **Softeners that hedge**: `generally`, `typically`, `usually`, `often` (only keep if the statement is genuinely conditional)

Replace passive throat-clearing with concrete action:
- **Before**: `{{ProductName}} is committed to providing high-quality support.`
- **After**: `{{ProductName}} Support responds to Severity 1 cases within 2 hours.`

## Numbered steps

Each step starts with an **imperative verb**. The first word tells the reader what to do, not what they will see.

- **Do**: `1. Click **Add Domain** at the top right of the Domains list.`
- **Don't**: `1. You will see a button labelled Add Domain. Click it.`

One step per atomic action. Do not pack three clicks into one step.

If a step has a sub-choice (e.g. "pick Full or Incremental"), use a nested bullet under the step, not a new step.

Step 1 does **not** say "Log in". Assume the reader is already logged in unless login is specifically non-obvious.

## Tables

Use a table when three or more parallel items share the same fields. Do not table two-item comparisons - write them as prose.

Every table has a descriptive sentence directly above it, not inside it.

- **Do**:
  > {{ProductName}} supports four replication modes. The right mode depends on data volume, source capability, and how often the data changes.
  >
  > | Mode | What it does | When to use |
  > | --- | --- | --- |
  > | ... | ... | ... |

Table columns are **Sentence case**. Table cells are full sentences only if the cell contains a description - one-word cells stay one word.

## Code and UI references

- UI labels: **bold**. `Click **Save**.`
- Filenames, paths, CLI flags, parameter names, credentials, environment variables: `code`.
- Cron expressions, JSON keys: `code`.
- Placeholder values: `{{placeholder}}` (Adyen convention).
- Do not say "the button labelled X" when you can say "**X**".

## Tone

Write like a senior engineer explaining the product to a peer. Confident, concrete, no hedging, no selling.

- Never apologise for the product.
- Never apologise for the reader.
- Never write `unfortunately` in a doc.
- Never write `please` unless it is genuinely a polite imperative in a dialog box ("Please enter your email").

## What good looks like

After a rewrite, read the first 15 seconds of any three random pages. The reader should be able to tell:

1. What this page is for, in one sentence.
2. Whether they are on the right page for their current task.
3. Where to go next if this isn't the page they need.

If any of those three tests fails, the page is not done.
