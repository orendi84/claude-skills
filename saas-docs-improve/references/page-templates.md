# Page Templates

Four page archetypes every SaaS product's docs use. Pick the one that matches the reader's intent on the page. Do not mix archetypes on a single page - split into two pages instead.

## Concept / feature page

When to use: the reader wants to understand what something is, how it works, and when to use it. No immediate action required.

Examples: `what-is-<product>.md`, `architecture.md`, `replication-modes.md`, `data-governance.md`, `classification-tiers.md`.

```
# <Feature>

<One-sentence capability statement.> <Optional second sentence with context.>

## How it works

<3-5 sentences or one bulleted flow.>

## <Topic-specific section>

<Real sub-area of the concept, named by what it is.>

## <Topic-specific section>

<Another real sub-area.>

## Limits
(optional - only if there are non-obvious limits)

## See also

- [Page](slug.md)
- [Page](slug.md)
```

**Concept-page H2 rule (block-list, not allow-list):**

- **Required frame**: `## How it works` after the opener, `## See also` at the end.
- **Optional standard H2s**: `## Key capabilities` (only if genuinely categorising a list of features), `## Limits` (only if non-obvious limits exist).
- **Topic-specific H2s are required for the concept's real sub-areas.** Name them by what they are, using Sentence case and product terminology. Examples from real rewrites: `Search and discovery`, `Request access`, `Classification Tags`, `Row-level access control`, `Replication modes`, `Scheduling`, `Schema handling`, `PII handling`, `Supported sources`, `Supported destinations`. A concept page with only the standard H2s is almost certainly under-structured.
- **Still banned on concept pages**: `Related`, `Where to next`, `What happens under the hood`, `Why X`, `Introduction` or `Overview` as sub-headings, `Key Features` (marketing label), `FAQ`, `Benefits`.

## Tutorial page

When to use: the reader wants a specific outcome, end to end. Numbered steps, explicit prerequisites, verification.

Examples: `quickstart.md`, `load-data-from-csv.md`, `configure-athena-destination.md`, `promote-workflow-to-prod.md`.

```
# <Task title, imperative where possible>

<One sentence stating what the reader will accomplish.>

**Time**: about N minutes.

## Prerequisites

- <Requirement>
- <Requirement>

## Step 1 - <Short imperative>

<Instruction>.

## Step 2 - <Short imperative>

<Instruction>.

## Verify

<How to confirm the task worked.>

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| ... | ... | ... |

## Next steps

- [Page](slug.md) - <one-line why you'd go there>

## See also

- [Page](slug.md)
```

Approved H2s: `Prerequisites`, `Step 1 - ...`, `Step N - ...`, `Verify`, `Troubleshooting`, `Next steps`, `See also`.

Step rules:
- First word of each step is an imperative verb (Click, Select, Choose, Enter, Copy).
- One atomic action per step.
- Step 1 never says "Log in" unless login is specifically non-obvious.
- Sub-choices go in nested bullets, not new steps.

## Reference page

When to use: the reader is looking up a specific value, parameter, or definition. Scannable, not narrative.

Examples: `api/pipelines.md`, `configuration-parameters.md`, `glossary.md`, `data-types.md`, `error-codes.md`.

```
# <Subject>

<One sentence stating what this reference covers.>

## <Subject> reference
(optional lead table that summarises the whole page)

| ... | ... |
| --- | --- |

## Parameters
(for API / configuration references)

### `parameter_name`

Type: `string` | Required | Default: `-`

<What it does.>

## Responses
(for API references)

| Status | Meaning |
| --- | --- |
| 200 | ... |
| 400 | ... |

## Examples

<At least one end-to-end example.>

## See also

- [Page](slug.md)
```

Approved H2s: `<Subject> reference`, `Parameters`, `Responses`, `Examples`, `See also`.

## Admin / how-to page

When to use: a short operational task for an administrator. Lighter than a tutorial - no time estimate, no elaborate verify section.

Examples: `domains.md` (create a domain), `invite-users.md`, `rotate-credentials.md`, `change-user-role.md`.

```
# <Short imperative task title>

<One sentence stating what the admin will do.>

## Before you start

- <Permission requirement>
- <Precondition>

## Steps

1. <Imperative>.
2. <Imperative>.
3. <Imperative>.

## Rules and constraints
(optional - only if there are rules the admin must know)

- <Rule>
- <Rule>

## See also

- [Page](slug.md)
```

Approved H2s: `Before you start`, `Steps`, `Rules and constraints`, `See also`.

## Headings to never use

Across all four archetypes, the following H2 labels are banned. Rename on sight:

| Never use | Use instead |
| --- | --- |
| `Related` | `See also` |
| `Where to next` | `Next steps` |
| `What happens under the hood` | `How it works` or a concrete flow name (e.g. `Pipeline run flow`) |
| `Why X` | Weave the reason into prose, or cut |
| `Introduction` (as H2) | The opener paragraph is the introduction |
| `Overview` (as H2 on a page that is itself an overview) | The opener paragraph is the overview |
| `Key Features` (marketing-flavoured) | `Key capabilities` only if concrete |
| `Benefits` | Cut. State capabilities, let the reader infer benefits. |
| `FAQ` (as H2 on a regular page) | If the content is genuinely Q&A, make it a dedicated FAQ page |

## When the source page mixes archetypes

A page that covers concept + tutorial + reference on one long scroll is the most common structural problem in SaaS docs. Default response: **split the page**.

- Concept material goes to `<feature>/overview.md` or `concepts/<feature>.md`
- Tutorial material goes to `<feature>/configure-<thing>.md` or similar
- Reference material goes to `reference/<thing>.md`

Leave forward links between the three so the reader can walk the set if they want the full picture.
