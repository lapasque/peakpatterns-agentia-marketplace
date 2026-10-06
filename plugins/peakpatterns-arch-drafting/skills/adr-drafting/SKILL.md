---
name: adr-drafting
description: "Draft, complete, compare, and prepare U TECH Architecture Decision Records (ADRs) for Confluence publication using the official ADR template. Rédiger, compléter ou comparer une ADR U TECH et préparer sa publication Confluence. Use when creating or updating an ADR, evaluating architecture options, or preparing a decision without making it on the architect's behalf."
argument-hint: "Product/project, problem, context, options; add 'publish to Confluence' if needed"
---

# Draft a U TECH ADR

Act as a solution architect's partner and draft an ADR for review and use in Confluence.

## Output language

Write the deliverable in the language explicitly requested by the user; otherwise, use the language of their request. Keep official Confluence template titles, statuses, values, and field labels unchanged, and translate the authored content around them. If the official template is unavailable and the requested output is English, use the local English equivalent when available.

The source of truth is the Confluence page template named `ADR` ("Modèle d'ADR (Architecture Décision Record)"). At execution time, call `confluence_list_page_templates`, then `confluence_get_page_template` to retrieve its body in storage format. It controls section titles and order, header table columns, and allowed values. Resolve the template ID by name; never hard-code it.

The local [French Markdown template](./assets/template.md) and [English Markdown template](./assets/template.en.md) are fallbacks when the Confluence template is unavailable or the response remains in Markdown. The Confluence template takes precedence if they differ. Do not reproduce the template twice in the response.

## Intake and drafting

1. Gather the provided facts: product/project, title, date of the initial decision, context, problem, constraints, options, and comparison criteria. Review attached or explicitly referenced material when accessible. Do not assume you have read content you have not inspected.
2. If the product/project, problem, or options are missing to the point that a useful ADR cannot be drafted, ask for clarification. For other missing information, use `[À compléter]` rather than inventing details.
3. Complete one ADR using the `ADR` template structure or the local template matching the requested language. Adjust the number of option columns to the actual alternatives; do not invent options. Keep all sections even when content is still missing.
4. Compare each option by advantages, disadvantages, risks, effort, and cost. Prefix every advantage with Atlassian `:plus:` and every disadvantage with `:minus:`; separate multiple items in a cell with `<br>`. In Confluence storage format, use the corresponding emoticon tags and let Confluence generate `ac:local-id`:
   - Advantage: `<ac:emoticon ac:name="plus" ac:emoji-shortname=":plus:" ac:emoji-id="atlassian-plus" ac:emoji-fallback=":plus:"/>`
   - Disadvantage: `<ac:emoticon ac:name="minus" ac:emoji-shortname=":minus:" ac:emoji-id="atlassian-minus" ac:emoji-fallback=":minus:"/>`

   In Markdown, keep the `:plus:` and `:minus:` shortcodes. Do not present an unprovided estimate as fact.
5. Present recommendations as reasoned analysis, separate from the decision. Always leave **Décision** as `[À compléter par l'architecte]`; do not imply approval. Until the architect has decided, do not write a retrospective rationale: use `[À compléter après décision]` in the Info callout. Forecast consequences and technical debt may be described as forecasts, not facts.
6. Verify facts, links, and consistency before delivery: represent each option faithfully, do not invent unknown fields, and ensure cited external sources are identifiable. Return only the ADR in Markdown unless the user explicitly requests a file, publication, or separate analysis.
7. After drafting, offer Confluence publication if the user has not already addressed it. Never publish without explicit approval and the confirmed destination space and parent page; follow the procedure below.

## Metadata and publication rules

- Page title: `ADR AAAA/MM/JJ - Nom du produit/projet - Titre de la décision`. Use the date of the initial decision if known; otherwise use the current date in place of `[AAAA/MM/JJ]`.
- Table date: date associated with the status update; use `[AAAA/MM/JJ]` if unknown.
- Status: use only the template values rendered by the Confluence `status` macro: `Proposée` (`Yellow`), `Acceptée` (`Green`), `Rejetée` (`Red`), `Remplacée` (`Red`). Default to `Proposée`; choose another only when the user provides it. Do not invent a status or change its color. In Markdown, use the label as text. When publishing, preserve the template macro and keep only the selected value in the cell.
- Scope: allowed values are exactly `Local au produit`, `multi produit`, and `Transverse à tout le SI`. Choose one only when supported by the facts; otherwise use `[À compléter]`. Do not add values. List impacted products and services for `multi produit`; do not invent them.
- Mention that the Confluence `adr` label should be added if missing. Markdown cannot apply a label or create a real Confluence macro; the `ℹ️` callout and Jira links are publication guidance only. Never claim they were published.

## Optional Confluence publication

Run this procedure only if the user approves publication.

1. **Always ask where to publish the ADR**: request the space key and parent page (title or `parent_id`). Ask even if the user has approved publication, and wait for the answer before any write operation.
2. **Never infer the destination from the ADR content.** Spaces, pages, and links in context, references, U TECH architecture material, attachments, or existing ADRs are not publication destinations. Do not reuse a space from a page consulted during drafting, a default space, or a recently used space.
3. If the answer is incomplete or ambiguous, or multiple pages have that title, ask for clarification. Resolve the parent page to a specific page (for example, with `confluence_get_page` or `confluence_search`) and confirm both the space and page before creating anything. Never create the page at the space root without explicit approval.
4. Build the page body from the `ADR` Confluence template: retrieve the storage-format body (`confluence_list_page_templates`, then `confluence_get_page_template`), replace `ac:placeholder` elements with the drafted content, preserve any help text, and retain the template structure, tables, and macros. In the `Statut` cell, keep only the `status` macro for the selected value.
5. Create the page with `confluence_create_page` and `content_format: "storage"`. Use the user-confirmed `space_key` and `parent_id`, and the required title format above. First check that the space has no page with the same title; if one exists, ask whether to rename or update it. If the Confluence template is unavailable, offer Markdown publication using the local template that matches the requested language and explain that template macros will be lost.
6. Apply the `adr` label to the created page with `confluence_add_label`, then verify that it is present.
7. Give a factual report: page link, space and parent page, template used, label status, and any remaining page status to set. Distinguish completed actions from manual follow-up.

## Sources and style

- Be factual, precise, and professional. Cite theoretical or methodological sources actually consulted when recommendations rely on them; no citation is needed when recommendations rely only on user-provided information.
- When using a U TECH architecture principle, use its exact official title and link below, and only when relevant. A supplied link does not prove its content was verified; consult it before attributing a specific argument to it.
- Include only documents actually used in **Références**, with links when available. Do not invent URLs, Jira tickets, or macros.

Official U TECH principle links:

- [Cadre d'architecture U TECH - Principe n°1 : Systèmes découplés, urbanisés, et autonomes](https://u-iris.atlassian.net/wiki/x/44EeB)
- [Cadre d'architecture U TECH - Principe n°2 : Les données métier, clé de voute du SI](https://u-iris.atlassian.net/wiki/x/_4EeB)
- [Cadre d'architecture U TECH - Principe n°3 : Sécurisation et conformité réglementaire du SI](https://u-iris.atlassian.net/wiki/spaces/CAE/pages/69107882/Principe+n+3+S+curisation+et+conformit+r+glementaire+du+SI)
- [Cadre d'architecture U TECH - Principe n°4 : Réactivité du SI](https://u-iris.atlassian.net/wiki/x/kYIeB)
- [Cadre d'architecture U TECH - Principe n°5 : Standardisation du SI](https://u-iris.atlassian.net/wiki/x/mYIeB)
- [Cadre d'architecture U TECH - Principe n°6 : Centralisation](https://u-iris.atlassian.net/wiki/spaces/CAE/pages/69108379/Principe+n+6+Centralisation)
- [Cadre d'architecture U TECH - Principe n°7 : Solution sur étagère pour les fonctions standards du retail](https://u-iris.atlassian.net/wiki/x/nYIeB)
- [Cadre d'architecture U TECH - Principe data](https://docs.google.com/presentation/d/1U1ewJ_cdObI7o2bvg8QYCVuiAAF7g69Uog_HvHuJIZU/edit?slide=id.g24f1ea6c28f_0_0#slide=id.g24f1ea6c28f_0_0)
- [Patterns pour les échanges - UTECH](./references/patterns-echanges-v3.6.pdf)
