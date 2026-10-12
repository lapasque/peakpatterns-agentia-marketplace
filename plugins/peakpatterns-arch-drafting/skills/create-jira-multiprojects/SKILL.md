---
name: create-jira-multiprojects
description: "Draft, validate, and create Jira Initiatives, Epics, or User Stories across multiple projects using project-specific fields and explicit user confirmation. Use when drafting Jira issues, configuring project-specific fields, or creating validated issues in multiple projects."
argument-hint: "Need to describe, context, and target Jira projects if known"
---

# Create Jira issues across projects

## Output language

Write the issue and user-facing summary in the language explicitly requested by the user; otherwise use the language of their request. Select the matching localized templates below. Keep Jira field names, workflow values, priorities, and option values exactly as returned by the target Jira instance; never translate or invent canonical values.

The workflow has two distinct phases:
1. **Drafting** the issue from a Jira-agnostic template.
2. **Creating** the Jira issue using environment-specific settings.

Templates: use the `.en.md` variant for English and the existing `.md` file for French.
- [Epic template, French](./assets/template_epic.md) / [English](./assets/template_epic.en.md)
- [User Story template, French](./assets/template_userstory.md) / [English](./assets/template_userstory.en.md)
- [Initiative template, French](./assets/template_initiative.md) / [English](./assets/template_initiative.en.md)
- [Jira settings template, French](./assets/template_jira_config.md) / [English](./assets/template_jira_config.en.md)

## Step 1 - Choose the issue type

Always ask the user to choose **Initiative**, **Epic**, or **User Story** using the available question mechanism. Do not infer the type from the request. Select the localized template that matches the output language. The selected type is a drafting choice; its availability as a Jira issue type must be verified separately for every target project before creation.

## Step 2 - Draft the issue

1. Gather the request and attached documents. If essential information is missing, ask the user. For Initiatives, clarify the problem or opportunity, strategic alignment, expected outcomes, and how value will be measured; for Epics and User Stories, clarify who, what, and why.
2. Fill in the selected template while preserving its headings, emojis, and section order. You may add useful sections (for example, a User Story breakdown or Definition of Done), but do not remove template sections.
3. Do not include Jira-specific data in the issue draft (project key, priority, labels, or custom fields).
4. Do not invent links, dates, or tickets; use the placeholder in the selected template's language.
5. Add an H1 title as the first line; it will become the Jira summary.
6. Save the issue as a `.md` file. Ask where to save it if unspecified; otherwise propose the current directory. Ask the user to review and explicitly validate it. The user may edit the file, so always reread it before proceeding.

## Step 3 - Configure Jira

Only after the issue draft is validated:

1. Copy the localized Jira settings template beside the issue (for example, `<issue>_jira.md`). Pre-fill known values (source file, requested type, and summary), then ask the user to complete the **general settings** and one block per target project. Also accept settings supplied directly in chat.
2. For each target project and issue type, inspect the Jira schema with `jira_get_project_issue_types`, `jira_get_create_fields`, and `jira_get_field_options` where available. Use it to identify required fields and valid option values before finalizing the settings.
3. Resolve effective settings for each project: start with the general settings, then replace each value supplied in that project's block. Labels and components are replaced, not merged. A missing or blank project value inherits the general value; use the omission marker shown in the selected settings template to omit a field for that project.
4. The **project key** and all fields marked required by the target Jira schema are mandatory. Priority is required only if Jira marks it as required or the user requests it. Omit other blank fields.
5. Check supplied option values against the target project's schema. If Jira does not expose its allowed values, do not infer or translate them; ask the user to provide an exact value or clarify how to resolve it.
6. Summarize the issues and their **effective values** in a table (project × attributes, highlighting overrides) and obtain explicit confirmation before any Jira write.

## Step 4 - Create Jira issues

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

## Step 5 - Report results

Finish with a table containing project, issue key linked as `https://<instance>/browse/<KEY>`, applied fields, and discrepancies or errors. Clearly distinguish created issues from remaining manual work.

## Safeguards

- Never create an issue without both validation of the draft and explicit confirmation of the settings summary.
- Never create an Initiative unless its exact Jira issue type is available in the target project and the user has confirmed any required hierarchy relationship.
- Never infer a project key from other context; it must come from the user.
- Prevent duplicates: before creation, search each project for an issue with the same summary (`summary ~ "..."`). If one exists, ask the user what to do.