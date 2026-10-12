---
name: create-work-items
description: "Configure a user template directory, or draft and validate Initiatives, Epics, or User Stories and create them in Jira or GitHub with explicit confirmation. Use when configuring work-item templates or creating work items."
argument-hint: "Need to describe, context, and target Jira projects or GitHub repositories/Projects if known"
---

# Create work items across projects

## Output language

Write the issue and user-facing summary in the language explicitly requested by the user; otherwise use the language of their request. Select the matching localized templates below. Keep backend field names, workflow values, and option values exactly as returned by the target system; never translate or invent canonical values.

## Persistent template setup

The skill can use a user-managed directory of work-item templates. Store only its path in a private user-level profile, outside the repository and plugin. Do not store template contents, credentials, or tokens in the profile.

The default profile is `~/.peakpatterns/create-work-items.yaml` (on Windows: `%USERPROFILE%/.peakpatterns/create-work-items.yaml`). Do not search other locations. The profile schema is shown in [work-items-config.example.yaml](./assets/work-items-config.example.yaml).

The configured directory contains these first-level files:
- `template_epic.md`, `template_initiative.md`, and `template_userstory.md` for French.
- `template_epic.en.md`, `template_initiative.en.md`, and `template_userstory.en.md` for English; these are optional until an English template is requested.

When the user asks to configure or change work-item templates:
1. Explain the default profile path and ask for the absolute path to the template directory. Installation has no setup hook in this skill, so configuration happens on first launch or when requested.
2. Validate that the directory can be listed and report which expected files are present. Require the three French template files for a complete setup. Do not copy, rewrite, or modify user templates during setup.
3. Show the complete proposed YAML profile and ask for confirmation before creating or replacing it. Use a client-supported file-writing tool when available, creating the `.peakpatterns` parent directory if needed. If the client cannot write to the profile path, provide the YAML and ask the user to place it there.
4. Never request or save credentials.

For a normal drafting request, read only the default profile. A request-specific directory overrides the profile for that request only and does not change saved settings. If the profile is missing or invalid, offer setup; do not silently select a directory. The user may explicitly choose the bundled templates for the current request without saving a profile. If the configured directory is inaccessible or the selected language's file is missing, explain which file is unavailable and ask whether to use that bundled template for this request or pause for the user to fix the directory. A client that cannot access the user's home directory cannot use this profile; explain the limitation instead of searching elsewhere.

The workflow has two distinct phases:
1. **Drafting** a backend-independent work item.
2. **Creating** it through one explicitly selected backend, using that backend's settings.

For each category, use the matching file from the configured directory when available; otherwise use the bundled template only with the user's explicit choice.
- [Bundled Epic template, French](./assets/template_epic.md) / [English](./assets/template_epic.en.md)
- [Bundled User Story template, French](./assets/template_userstory.md) / [English](./assets/template_userstory.en.md)
- [Bundled Initiative template, French](./assets/template_initiative.md) / [English](./assets/template_initiative.en.md)
- [Jira settings template, French](./assets/template_jira_config.md) / [English](./assets/template_jira_config.en.md)
- [GitHub settings template, French](./assets/template_github_config.md) / [English](./assets/template_github_config.en.md)

## Step 1 - Choose the destination and work-item category

Ask the user to choose **Jira** or **GitHub** as the backend and **Initiative**, **Epic**, or **User Story** as the work-item category. Do not infer either choice from the request. Use one backend per run; multiple Jira projects or multiple GitHub repository/Project targets are supported within that run.

The category selects a writing template; it is not a promise that the backend has a matching issue type or hierarchy. Resolve any backend type mapping separately and never invent one. For GitHub, issue types are organization-configured; do not assume that `Initiative`, `Epic`, or `User Story` exists.

## Step 2 - Draft the work item

1. Gather the request and attached documents. If essential information is missing, ask the user. For Initiatives, clarify the problem or opportunity, strategic alignment, expected outcomes, and how value will be measured; for Epics and User Stories, clarify who, what, and why.
2. Fill in the selected template while preserving its headings, emojis, and section order. You may add useful sections (for example, a User Story breakdown or Definition of Done), but do not remove template sections.
3. Do not include destination-specific data in the draft (project/repository identifiers, priority, labels, or custom fields).
4. Do not invent links, dates, or tickets; use the placeholder in the selected template's language.
5. Add an H1 title as the first line; it will become the issue title/summary.
6. Save the issue as a `.md` file. Ask where to save it if unspecified; otherwise propose the current directory. Ask the user to review and explicitly validate it. The user may edit the file, so always reread it before proceeding.

## Step 3 - Configure the selected backend

Only after the draft is validated, use the matching localized settings template. For Jira, follow the steps below. For GitHub, follow the GitHub configuration section. Pre-fill the source file, category, and title. Resolve general defaults and per-target overrides as described in the selected template. Discover required fields and allowed values from the target system; do not guess. Summarize effective values for every target and obtain explicit confirmation before any write.

### Jira configuration

1. Copy the localized Jira settings template beside the issue (for example, `<issue>_jira.md`). Ask the user to complete the **general settings** and one block per target project. Also accept settings supplied directly in chat.
2. For each target project and issue type, inspect the Jira schema with `jira_get_project_issue_types`, `jira_get_create_fields`, and `jira_get_field_options` where available. Use it to identify required fields and valid option values before finalizing the settings.
3. Resolve effective settings for each project: start with the general settings, then replace each value supplied in that project's block. Labels and components are replaced, not merged. A missing or blank project value inherits the general value; use the omission marker shown in the selected settings template to omit a field for that project.
4. The **project key** and all fields marked required by the target Jira schema are mandatory. Priority is required only if Jira marks it as required or the user requests it. Omit other blank fields.
5. Check supplied option values against the target project's schema. If Jira does not expose its allowed values, do not infer or translate them; ask the user to provide an exact value or clarify how to resolve it.
6. Summarize the issues and their **effective values** in a table (project × attributes, highlighting overrides) and obtain explicit confirmation before any Jira write.

### GitHub configuration

1. Copy the localized GitHub settings template beside the issue (for example, `<issue>_github.md`). Ask the user to complete one block per repository and existing GitHub Projects (Project V2) target. Also accept settings supplied directly in chat.
2. Check repository and Project access through the configured GitHub integration, API, or authenticated `gh` CLI. Discover available organization issue types and Project fields/options when supported. Map the requested category only to an exact available type that the user accepts. If no matching type or setter is available, leave the type unset and disclose this; do not emulate it with a label.
3. Resolve repository issue properties (assignees, labels, milestone, parent issue) separately from Project fields (status, priority, dates, and custom fields). Use only values/options exposed by the target. GitHub has no standard issue due-date or component field. Summarize effective values per target and obtain explicit confirmation before any GitHub write. If the available integration cannot perform writes, stop before creation and provide the manual steps/access requirement.

## Step 4 - Create through the selected backend

### Jira

For each project, in order:

1. **Issue type**: call `jira_get_project_issue_types` for each project and resolve the requested Initiative, Epic, or User Story to an exact issue type available in that project. Jira type names and hierarchy levels are instance-specific; never assume an Initiative type exists or translate a type name. If the requested type is unavailable, suggest an available alternative and ask the user before proceeding.
2. **Fields**: call `jira_get_create_fields` with the issue type ID. Resolve field IDs **by the display names and schema returned by that project**. Never assume an organization-specific field exists or hard-code a `customfield_xxxxx`; IDs and fields differ by instance. If a requested field is unavailable, report it and ask whether to continue without it when it was required by the user.
3. **Resolve field values**:
   - **Assignee**: use the `assignee` parameter (email, display name, or accountId). Check with `jira_search_assignable_users` for the project first. If there are zero or multiple matches, ask the user to clarify.
   - **Priority and option fields**: use only exact option values exposed by the Jira schema or confirmed by the user. For select fields, inspect options with `jira_get_field_options`; if values remain unknown, ask rather than searching for a hard-coded field name or guessing.
   - **Other custom fields**: use the field ID and value shape returned by the project schema. Do not assume a field type or reuse an ID from another project.
   - **Labels**: use `{"labels": ["..."]}` and follow Jira's validation rules for each label.
   - **Components**: use the `components` parameter with exact names. Verify they exist with `jira_get_project_components`; report missing components but do not create them.
   - **Due date**: use `{"duedate": "YYYY-MM-DD"}` when this field is available and requested.
   - **Parent issue**: use `{"parent": "<KEY>"}` only when a parent is requested and the target project's schema and issue hierarchy support that relationship. Do not assume that an Initiative, Epic, or Story can be parented in the same way across projects.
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

## Step 5 - Report results

Finish with a table containing backend, target project/repository, created issue URL or Jira key, applied fields, and discrepancies or errors. Clearly distinguish completed operations, partial creation, and remaining manual work.

## Safeguards

- Never create a work item without both validation of the draft and explicit confirmation of the effective settings summary.
- Never assume that a category maps to an issue type or parent/child hierarchy. Verify the exact support for the selected backend and target.
- Never infer a Jira project key, GitHub repository, or Project from other context; ask the user when a target is unclear.
- Prevent duplicates before writes. If a target fails, record the error and continue only when doing so cannot create a duplicate or inconsistent parent/child relationship.