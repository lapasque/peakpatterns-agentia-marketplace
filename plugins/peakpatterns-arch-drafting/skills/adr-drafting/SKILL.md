---
name: adr-drafting
description: "Configure persistent ADR references and a preferred Confluence template, or draft, compare, and prepare architecture decision records (ADRs). Configurer les références ADR persistantes ou rédiger une décision d'architecture. Use when setting up ADR references, selecting a Confluence template, evaluating architecture options, or preparing a decision without making it on the decision-maker's behalf."
argument-hint: "configure, or product/project, problem, context, and options; add 'publish to Confluence' if needed"
---

# Draft an Architecture Decision Record

Act as a solution architect's partner and draft an ADR for review and use in Confluence.

## Output language

Write the deliverable in the language explicitly requested by the user; otherwise, use the language of their request. Keep the selected Confluence template's titles, values, and field labels unchanged, and translate the authored content around them. If no Confluence template is available, ask the user before using a local Markdown fallback; select its language to match the requested output.

## Persistent setup

The skill can store a user's preferred Confluence template and reference sources in a private, user-level profile outside the plugin and repository. Workspace profiles are not supported in this version. Do not store credentials, tokens, or reference contents in the profile.

The default profile path is `~/.peakpatterns/adr-drafting.yaml` (on Windows: `%USERPROFILE%/.peakpatterns/adr-drafting.yaml`). Do not search other locations.

When the user asks to configure or update ADR settings:

1. Confirm the default profile path and collect the preferred Confluence MCP server/instance, the exact template name or Atlassian gallery URL, and any reference sources. Each reference must be an explicit local file path, an explicit local directory, or an MCP server plus a resource URI or documented locator/query.
2. Validate that configured local paths can be read and that configured MCP servers and resources can be resolved, when the current client provides access. For a local directory, check that it can be listed and show the first-level files it currently selects, for information only; do not save that file list in the profile. Do not claim validation for sources that are unavailable in the current client.
3. Show the complete proposed YAML profile and ask the user to confirm before creating or replacing it. Use a client-supported file-writing tool if available. If the client cannot write to the profile path, provide the YAML and ask the user to place it at that path.
4. Never request or save credentials. Authentication and MCP server configuration belong to the agent client.

The profile must use the supported `version` value and the schema shown in [adr-config.example.yaml](./assets/adr-config.example.yaml). A local reference requires exactly one of an explicit `path` (file) or `directory`; `include` (a list of file extensions) is allowed only with `directory`. An MCP reference requires a configured `server` and exactly one of `resource_uri` or `locator`. `required: true` means drafting must pause if that source cannot be read; for a directory, this means the directory is missing, unreadable, or selects no file, while an individual unreadable file is reported without pausing. For `required: false`, report the unavailable source and continue without claiming to have consulted it.

For a local `directory` reference, list its contents at drafting time; never rely on a previously listed set of files. Select only first-level regular files: do not recurse into subdirectories, and skip hidden files and, when `include` is set, files whose extension (case-insensitive) is not listed. Read the selected files in name order and state which files were actually consulted. If the files are too many or too large to read fully, read them selectively and say so; never claim to have read a file you did not open.

For MCP references, use the configured server's available resource-reading operation for `resource_uri`, or its available search/retrieval operation for `locator`. MCP tool names vary by client; never assume or invent an operation. If no compatible operation is available, treat the source as inaccessible.

For a normal drafting request, read only the default user profile. Do not ask again for settings that are present and accessible. An explicit request in the current conversation overrides the profile for that request only and does not change the saved profile. If the profile is missing or invalid, offer setup; do not silently invent defaults. A client that cannot access the user's home directory cannot use the user profile; explain this limitation instead of searching arbitrary paths.

## Select the template

Use the template specified in the current request first, then the configured profile. Ask which template to use only when neither provides one or when the saved choice cannot be resolved.

1. If given a template name, call `confluence_list_page_templates` and find an exact name match (case-insensitive). If there is no exact match, or multiple templates share the name, show the available matches and ask the user to choose. Never silently substitute a similarly named template.
2. If given an Atlassian template-gallery URL, use it to identify the intended template name or blueprint only. A public gallery page is not the installed template body. Verify that the template is available in the connected Confluence instance using `confluence_list_page_templates`; if it is not, explain that it must be installed or ask the user for an available alternative. Do not treat marketing-page content as the Confluence template.
3. If no template is specified in the request or profile, list the templates available in the configured Confluence instance and ask the user to select one or configure a persistent default. If multiple instances are connected and the target is unclear, ask which instance to use.
4. Once selected, retrieve the exact template body with `confluence_get_page_template`, resolving its ID from the listing rather than hard-coding it. Use the retrieved structure, section order, fields, macros, and allowed values as the source of truth.
5. Check whether the selected template can represent an architecture decision. If it is a design or another decision template, ask whether to use it as-is or adapt its sections while preserving required fields and macros. Do not assume that every template named "decision" is an ADR template.

The local [French Markdown template](./assets/template.md) and [English Markdown template](./assets/template.en.md) are generic fallbacks only when the user agrees to use them or requests a Markdown response without a Confluence template. They do not define organization-specific statuses, scope values, labels, or publication conventions. Do not reproduce the template twice in the response.

## Intake and drafting

1. Gather the provided facts: product/project, title, date of the initial decision, context, problem, constraints, options, and comparison criteria (decision drivers). Review attached or explicitly referenced material when accessible. Do not assume you have read content you have not inspected.
2. If the product/project, problem, or options are missing to the point that a useful ADR cannot be drafted, ask for clarification. For other missing information, use `[To be completed]` rather than inventing details.
3. Complete one ADR using the selected template's structure, or the agreed local fallback matching the requested language. Adjust repeated option columns to the actual alternatives when the template allows it; do not invent options. Keep required sections even when content is still missing. When using a local fallback, add one Context subsection per option containing either a link to a provided detailed option document or a detailed description, including architecture diagrams when the user supplies them; never invent links or diagrams.
4. Compare each option by advantages, disadvantages, risks, effort, and cost. Break advantages and disadvantages down by decision driver: one sub-row per driver provided or confirmed by the user, with each option's advantages and disadvantages for that driver; never invent drivers, and use `[To be completed]` when none are known. Separate multiple items in a cell with `<br>`. In Confluence storage format, use the corresponding emoticon tags and let Confluence generate `ac:local-id`:
   - Advantage: `<ac:emoticon ac:name="plus" ac:emoji-shortname=":plus:" ac:emoji-id="atlassian-plus" ac:emoji-fallback=":plus:"/>`
   - Disadvantage: `<ac:emoticon ac:name="minus" ac:emoji-shortname=":minus:" ac:emoji-id="atlassian-minus" ac:emoji-fallback=":minus:"/>`

   In Markdown, prefix advantages with ➕ and disadvantages with ➖. Do not present an unprovided estimate as fact.
5. Present recommendations as reasoned analysis, separate from the decision. Always leave **Décision** as `[To be completed by the architect]`; do not imply approval. Until the architect has decided, do not write a retrospective rationale: use `[To be completed after the decision]` in the Info callout. Forecast consequences and technical debt may be described as forecasts, not facts.
6. Verify facts, links, and consistency before delivery: represent each option faithfully, do not invent unknown fields, and ensure cited external sources are identifiable. Return only the ADR in Markdown unless the user explicitly requests a file, publication, or separate analysis.
7. After drafting, offer Confluence publication if the user has not already addressed it. Never publish without explicit approval and the confirmed destination space and parent page; follow the procedure below.

## Metadata and publication rules

- Follow the selected template for the page title, date, status, scope, labels, and other metadata. Use only values and formats provided by the selected template or confirmed by the user. Do not impose a title pattern, status taxonomy, scope vocabulary, or label that the template does not require.
- If a required value is not supplied and cannot be retrieved from the selected template, ask the user or leave a clear placeholder; do not invent an organization-wide convention.
- Preserve the selected template's macros and field labels when publishing. A Markdown response cannot apply Confluence labels or create real Confluence macros; never claim those actions were completed unless the corresponding tool confirms them.

## Optional Confluence publication

Run this procedure only if the user approves publication.

1. **Always ask where to publish the ADR**: request the space key and parent page (title or `parent_id`). Ask even if the user has approved publication, and wait for the answer before any write operation.
2. **Never infer the destination from the ADR content.** Spaces, pages, and links in context, references, attachments, or existing ADRs are not publication destinations. Do not reuse a space from a page consulted during drafting, a default space, or a recently used space.
3. If the answer is incomplete or ambiguous, or multiple pages have that title, ask for clarification. Resolve the parent page to a specific page (for example, with `confluence_get_page` or `confluence_search`) and confirm both the space and page before creating anything. Never create the page at the space root without explicit approval.
4. Build the page body from the selected Confluence template. Replace placeholders where present; otherwise populate the matching sections. Preserve required structure, help text, tables, and macros; do not inject fields, statuses, or labels from another template.
5. Create the page with `confluence_create_page` and `content_format: "storage"`, using the user-confirmed destination and the selected template's title convention. First check that the destination has no page with the same title; if one exists, ask whether to rename or update it. If the template is unavailable, offer the agreed Markdown fallback and explain that template macros and formatting may not carry over.
6. Apply labels only when required by the selected template or explicitly requested by the user; verify them if applied.
7. Give a factual report: page link, space and parent page, selected template, labels applied (if any), and remaining manual follow-up. Distinguish completed actions from actions that were not possible.

## Sources and style

- Be factual, precise, and professional. Cite theoretical or methodological sources actually consulted when recommendations rely on them; no citation is needed when recommendations rely only on user-provided information.
- Include only sources actually consulted in **References**, with links where available. Do not invent URLs, tickets, or macros.
