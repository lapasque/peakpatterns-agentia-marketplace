---
name: create-work-items
description: "Configure a user template directory, or draft and validate Portfolio, Macro-feature, User requirement, and Defect work items for Jira or GitHub with explicit confirmation. Use when configuring work-item templates or creating work items, including bug reports."
argument-hint: "Need to describe, context, and target Jira projects or GitHub repositories/Projects if known"
---

# Create work items across projects

## Output language

Write the issue and user-facing summary in the language explicitly requested by the user; otherwise use the language of their request. Select the matching localized templates below. Keep backend field names, workflow values, and option values exactly as returned by the target system; never translate or invent canonical values.

## Persistent configuration

The skill stores the user's default backend and optional template directory in a private user-level profile, outside the repository and plugin. Do not store credentials, tokens, template contents, or secrets in the profile.

The default profile is `~/.peakpatterns/create-work-items.yaml` (on Windows: `%USERPROFILE%/.peakpatterns/create-work-items.yaml`). Do not search other locations. The profile schema is shown in [work-items-config.example.yaml](./assets/work-items-config.example.yaml).

`backend.type` is `jira`, `github-project`, or `custom`. When `custom` is selected, the profile identifies the user's MCP server or plugin/skill adapter and records the exact available operation tool names. A custom backend is usable only through operations that the client exposes; do not invent tools or assume that another plugin is installed.

The configured directory contains these first-level files. Names follow the **Generic Level** column in the hierarchy mapping, not either backend's issue type; Macro-feature and User requirement therefore remain separate templates even though both map to GitHub `Feature`.
- `template_portfolio.md`, `template_macro_feature.md`, `template_user_requirement.md`, and `template_defect.md` for French.
- `template_portfolio.en.md`, `template_macro_feature.en.md`, `template_user_requirement.en.md`, and `template_defect.en.md` for English; these are optional until an English template is requested.

When the user asks to configure work items or change persistent settings:
1. Explain the default profile path. Ask which default backend to save: **Jira**, **GitHub Projects**, or **custom backend**. Also ask for the template directory, or let the user explicitly select the bundled templates. Installation has no setup hook, so setup happens on first launch or when requested. When updating a profile that already contains a valid template directory, preserve it unless the user asks to change it.
2. For a custom backend, ask for its display name, exact MCP server alias or installed plugin/skill adapter, and exact available tool names for searching duplicates, inspecting target types/fields, creating an item, updating fields/relations, and verifying the result. Validate required operations (search, inspect, create, verify) against tools exposed by the client when possible. Update and parent-link operations may be omitted only if the user accepts those limitations. Never invent an adapter or tool name.
3. If a template directory is supplied, validate that it can be listed and report which expected files are present. Require the four French template files for a complete setup; English files are optional until requested. If the user selects bundled templates, store `templates.directory: null`. Do not copy, rewrite, or modify user templates during setup.
4. Show the complete proposed YAML profile and ask for confirmation before creating or replacing it. Use a client-supported file-writing tool when available, creating the `.peakpatterns` parent directory if needed. If the client cannot write to the profile path, provide the YAML and ask the user to place it there.
5. Never request or save credentials.

At the start of every new session, read only the default profile. Reuse its configured backend without asking again. An explicit backend in the current request overrides the profile for that request only and does not change saved settings. If an existing profile has no `backend.type`, preserve its other valid settings, ask for the preferred backend once, and offer to save the completed profile. If the profile is otherwise missing or invalid, offer setup; do not repeatedly ask which backend to use after a valid preference is saved. If the configured adapter is unavailable, report the missing integration and stop or offer manual steps; do not silently fall back to another backend.

A request-specific template directory overrides the profile for that request only and does not change saved settings. If `templates.directory` is `null`, use the bundled templates. If the profile is missing or invalid, offer setup; do not silently select a directory or backend. If the configured directory is inaccessible or the selected language's file is missing, explain which file is unavailable and ask whether to use that bundled template for this request or pause for the user to fix the directory. A client that cannot access the user's home directory cannot use this profile; explain the limitation instead of searching elsewhere.

The workflow has two distinct phases:
1. **Drafting** a backend-independent work item.
2. **Creating** it through one explicitly selected backend, using that backend's settings.

For each category, use the matching file from the configured directory when available; otherwise use the bundled template only with the user's explicit choice.
- [Bundled Macro-feature template, French](./assets/work-items/template_macro_feature.md) / [English](./assets/work-items/template_macro_feature.en.md)
- [Bundled User requirement template, French](./assets/work-items/template_user_requirement.md) / [English](./assets/work-items/template_user_requirement.en.md)
- [Bundled Portfolio template, French](./assets/work-items/template_portfolio.md) / [English](./assets/work-items/template_portfolio.en.md)
- [Bundled Defect template, French](./assets/work-items/template_defect.md) / [English](./assets/work-items/template_defect.en.md)
- [Jira settings template, French](./assets/backends/jira/template_jira_config.md) / [English](./assets/backends/jira/template_jira_config.en.md)
- [GitHub settings template, French](./assets/backends/github-project/template_github_config.md) / [English](./assets/backends/github-project/template_github_config.en.md)

## Step 1 - Choose the destination and work-item category

Use the valid `backend.type` from the persistent profile as the default and do not ask for it again in each session. Ask the user to choose a backend only when the profile is absent/unconfigured, invalid, or the user explicitly requests a different backend. For a custom backend, confirm its configured adapter is currently available before proceeding. Then ask for the work-item level **Portfolio**, **Macro-feature**, **User requirement**, or **Defect** if it was not specified. Use one backend per run; multiple targets for that backend are supported within that run.

The generic level selects a writing template. It is not a backend issue type. Resolve it through the mapping below and verify backend support; never present the generic label as a native Jira or GitHub type.

## Jira-to-GitHub hierarchy mapping

Use this as the default semantic mapping when creating corresponding work items in GitHub. It is guidance, not a claim that Jira and GitHub have identical hierarchy semantics.

| Generic Level | Jira type | GitHub issue type | Organization in GitHub Projects |
|---|---|---|---|
| Portfolio | Initiative | No direct type | Use an existing repository milestone for repository-scoped grouping, or an existing Project view whose filters include the tracking issue. Neither creates an Initiative entity or cross-repository hierarchy. |
| Macro-feature | Epic | Feature | Use a Feature issue as the parent of its sub-issues. |
| User requirement | User Story | Feature | Use a Feature issue as a deliverable child of its parent Feature when applicable. |
| Technical task | Task | Task | Use a Task issue for technical work, maintenance, or refactoring. |
| Defect | Bug | Bug | Use a Bug issue to track a malfunction and its correction. |
| Sub-item | Sub-task | Task | Use a Task issue as a sub-issue nested under a Feature or Task. |

GitHub organizations can change or disable their issue types, so verify that each mapped type is available before using it. Parent/sub-issue links are separate from issue types, and GitHub does not enforce that a parent Feature can only contain Feature or Task children. Preserve the intended parent relationship explicitly. Bundled drafting templates cover Portfolio, Macro-feature, User requirement, and Defect; Task and Sub-task remain Jira types that can be mapped when handling existing work items, but have no bundled drafting template.

## Step 2 - Draft the work item

1. Gather the request and attached documents. If essential information is missing, ask the user. For Portfolios, clarify the problem or opportunity, strategic alignment, expected outcomes, and how value will be measured; for Macro-features and User requirements, clarify who, what, and why. For Defects, gather the expected and observed behavior, concrete reproduction steps and preconditions, affected version/environment, frequency, impact, and available sanitized evidence.
2. Fill in the selected template while preserving its headings, emojis, and section order. You may add useful sections (for example, a User Story breakdown or Definition of Done), but do not remove template sections.
3. Do not include destination-specific data in the draft (project/repository identifiers, priority, labels, or custom fields).
4. Do not invent links, dates, or tickets; use the placeholder in the selected template's language.
5. Add an H1 title as the first line; it will become the issue title/summary.
6. Save the issue as a `.md` file. Ask where to save it if unspecified; otherwise propose the current directory. Ask the user to review and explicitly validate it. The user may edit the file, so always reread it before proceeding.

## Step 3 - Configure the selected backend

Only after the draft is validated, configure the selected backend. For Jira or GitHub, use the matching localized settings template. For a custom backend, use its configured inspect operation to discover required fields and allowed values. Pre-fill the source file, generic level, mapped native type where applicable, and title. Discover required fields and allowed values from the target system; do not guess. Summarize effective values for every target and obtain explicit confirmation before any write.

### Jira configuration

1. Copy the localized Jira settings template beside the issue (for example, `<issue>_jira.md`). Ask the user to complete the **general settings** and one block per target project. Also accept settings supplied directly in chat.
2. Map Portfolio to Jira Initiative, Macro-feature to Jira Epic, User requirement to Jira Story, and Defect to Jira Bug as the default. For each target project, inspect the available issue types with `jira_get_project_issue_types` and confirm the exact native type before proceeding. Inspect the Jira schema with `jira_get_create_fields` and `jira_get_field_options` where available to identify required fields and valid option values.
3. Resolve effective settings for each project: start with the general settings, then replace each value supplied in that project's block. Labels and components are replaced, not merged. A missing or blank project value inherits the general value; use the omission marker shown in the selected settings template to omit a field for that project.
4. The **project key** and all fields marked required by the target Jira schema are mandatory. Priority is required only if Jira marks it as required or the user requests it. Omit other blank fields.
5. Check supplied option values against the target project's schema. If Jira does not expose its allowed values, do not infer or translate them; ask the user to provide an exact value or clarify how to resolve it.
6. Summarize the issues and their **effective values** in a table (project × attributes, highlighting overrides) and obtain explicit confirmation before any Jira write.

### GitHub configuration

1. Copy the localized GitHub settings template beside the issue (for example, `<issue>_github.md`). Ask the user to complete one block per repository and existing GitHub Projects (Project V2) target. Also accept settings supplied directly in chat.
2. Check repository and Project access through the configured GitHub integration, API, or authenticated `gh` CLI. Discover available organization issue types and Project fields/options when supported. Apply the hierarchy mapping above, then use only an exact available type that the user accepts. A Portfolio has no direct GitHub issue type: ask whether to group it with an existing repository milestone or rely on an existing Project view whose filters include the issue. A Defect maps to GitHub `Bug` when that issue type is available. A view is not assigned to an issue; do not create or reconfigure a milestone, board, or view unless the integration explicitly supports it and the user confirms. If a mapped type is unavailable, leave it unset and disclose this; do not substitute another type or emulate it with a label.
3. Resolve repository issue properties (assignees, labels, milestone, parent issue) separately from Project fields (status, priority, dates, and custom fields). Use only values/options exposed by the target. GitHub has no standard issue due-date or component field. For Macro-features and User requirements mapped to `Feature`, preserve their different parent/child roles using an explicit sub-issue relationship; the type alone does not establish the hierarchy. Defects map to the `Bug` issue type when available. Summarize effective values per target and obtain explicit confirmation before any GitHub write. If the available integration cannot perform writes, stop before creation and provide the manual steps/access requirement.

### Custom backend configuration

Use only the exact adapter and operation names saved in the user profile. Ask for each target identifier and any fields not discoverable through the configured inspect operation. Validate all values against that operation's results or explicit user input. If required adapter operations are unavailable, stop before writing and explain which integration capability must be enabled.

## Step 4 - Create through the selected backend

### Jira

For each project, in order:

1. **Issue type**: call `jira_get_project_issue_types` for each project and resolve Portfolio, Macro-feature, User requirement, or Defect to its mapped Jira type (Initiative, Epic, Story, or Bug), then to an exact issue type available in that project. Jira type names and hierarchy levels are instance-specific; never assume an exact type exists or translate a type name. If the mapped type is unavailable, suggest an available alternative and ask the user before proceeding.
2. **Fields**: call `jira_get_create_fields` with the issue type ID. Resolve field IDs **by the display names and schema returned by that project**. Never assume an organization-specific field exists or hard-code a `customfield_xxxxx`; IDs and fields differ by instance. If a requested field is unavailable, report it and ask whether to continue without it when it was required by the user.
3. **Resolve field values**:
   - **Assignee**: use the `assignee` parameter (email, display name, or accountId). Check with `jira_search_assignable_users` for the project first. If there are zero or multiple matches, ask the user to clarify.
   - **Priority and option fields**: use only exact option values exposed by the Jira schema or confirmed by the user. For select fields, inspect options with `jira_get_field_options`; if values remain unknown, ask rather than searching for a hard-coded field name or guessing.
   - **Other custom fields**: use the field ID and value shape returned by the project schema. Do not assume a field type or reuse an ID from another project.
   - **Labels**: use `{"labels": ["..."]}` and follow Jira's validation rules for each label.
   - **Components**: use the `components` parameter with exact names. Verify they exist with `jira_get_project_components`; report missing components but do not create them.
   - **Due date**: use `{"duedate": "YYYY-MM-DD"}` when this field is available and requested.
   - **Parent issue**: use `{"parent": "<KEY>"}` only when a parent is requested and the target project's schema and issue hierarchy support that relationship. Do not assume that Portfolio, Macro-feature, or User requirement levels can be parented in the same way across projects.
4. **Create**: call `jira_create_issue` with `summary` = H1 title, `description` = Markdown issue body without the H1, `issue_type`, `assignee`, `components`, and `additional_fields` (JSON).
5. **Target status** (if supplied and different from the initial status): status cannot be set at creation. Call `jira_get_transitions` for the created issue, select the transition to the requested status (case- and accent-insensitive comparison), then call `jira_transition_issue`. If the status cannot be reached directly, list available transitions and ask the user. Do not chain multiple transitions without approval.
6. **Verify**: call `jira_get_issue` for the created key, requesting only fields that were supplied, then compare the result with the expected settings.
7. If a project fails, record the error and continue with the remaining projects.

### GitHub

The GitHub target is an issue in a repository, then added to an existing GitHub Projects board. Do not create a Project board.

For each target, in order:

1. Search the repository for a likely duplicate title. If a match exists, show it and ask the user what to do.
2. Create the repository issue with the validated H1 title and Markdown body without the H1. Apply requested assignees, labels, milestone, parent, or issue type only when supported by the available integration and confirmed settings.
3. Add the issue to the specified existing Project, then update requested Project fields. These are separate operations. If adding it to the Project or setting a field fails after issue creation, report the partial result; do not silently retry or create a duplicate.
4. Verify the issue URL and body, requested issue properties, presence in the intended Project, and each Project field that was set. Report parent relationships or types as unverified/manual if the integration cannot query or set them.

### Custom backend

Use only the configured custom adapter operations. Search for likely duplicates before creation; create only after the draft and effective settings have been explicitly confirmed. Update requested fields and parent relationships only through configured operations. Verify the created item and report its URL/identifier and any unsupported or partial operations. If the adapter or any required operation is unavailable, do not write and do not switch backends silently.

## Step 5 - Report results

Finish with a table containing backend, target project/repository, created issue URL or Jira key, applied fields, and discrepancies or errors. Clearly distinguish completed operations, partial creation, and remaining manual work.

## Safeguards

- Never create a work item without both validation of the draft and explicit confirmation of the effective settings summary.
- Never assume that a category maps to an issue type or parent/child hierarchy. Verify the exact support for the selected backend and target.
- Never infer a Jira project key, GitHub repository, or Project from other context; ask the user when a target is unclear.
- Prevent duplicates before writes. If a target fails, record the error and continue only when doing so cannot create a duplicate or inconsistent parent/child relationship.