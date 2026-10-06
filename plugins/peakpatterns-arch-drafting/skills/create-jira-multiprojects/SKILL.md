---
name: create-jira-multiprojects
description: "Draft, validate, and create Jira Epics or User Stories across multiple projects using project-specific fields and explicit user confirmation. Créer une Epic ou une User Story Jira, la faire valider et la dupliquer sur plusieurs projets. Use when drafting Jira issues, configuring project-specific fields, or creating validated issues in multiple projects."
argument-hint: "Need to describe, context, and target Jira projects if known"
---

# Create Jira issues across projects

## Output language

Write the issue and user-facing summary in the language explicitly requested by the user; otherwise use the language of their request. Select the matching localized templates below. Keep Jira field names, workflow values, priorities, and option values exactly as returned by the target Jira instance; never translate or invent canonical values.

Le processus se déroule en deux temps séparés :
1. **Rédaction** de la fiche à partir d'un template **agnostique de Jira**.
2. **Création** dans Jira à partir d'un fichier de paramètres propre à l'environnement.

Templates: use the `.en.md` variant for English and the existing `.md` file for French.
- [Epic template, French](./assets/template_epic.md) / [English](./assets/template_epic.en.md)
- [User Story template, French](./assets/template_userstory.md) / [English](./assets/template_userstory.en.md)
- [Jira settings template, French](./assets/template_jira_config.md) / [English](./assets/template_jira_config.en.md)

## Step 1 - Choose the issue type

Always ask the user to choose **Epic** or **User Story** using the available question mechanism. Do not infer the type from the request. Select the localized template that matches the output language.

## Step 2 - Draft the issue

1. Gather the request and attached documents. If essential information is missing (who, what, why), ask the user.
2. Fill in the selected template while preserving its headings, emojis, and section order. You may add useful sections (for example, a User Story breakdown or Definition of Done), but do not remove template sections.
3. Do not include Jira-specific data in the issue draft (project key, priority, labels, or custom fields).
4. Do not invent links, dates, or tickets; use `[To be completed]` or `[À compléter]` in the requested language.
5. Add an H1 title as the first line; it will become the Jira summary.
6. Save the issue as a `.md` file. Ask where to save it if unspecified; otherwise propose the current directory. Ask the user to review and explicitly validate it. The user may edit the file, so always reread it before proceeding.

## Step 3 - Configure Jira

Only after the issue draft is validated:

1. Copy the localized Jira settings template beside the issue (for example, `<issue>_jira.md`). Pre-fill known values (source file, type, and summary), then ask the user to complete the **general settings** and one block per target project. Also accept settings supplied directly in chat.
2. Resolve effective settings for each project: start with the general settings, then replace each value supplied in that project's block. Labels and components are replaced, not merged. A missing or blank project value inherits the general value; `(none)` or `(aucun)` means omit that field for the project.
3. After merging, **project key** and **priority** are required for each project. Everything else is optional; omit blank fields.
4. Check that the priority is among the values listed in the settings file. If not, ask the user to correct it.
5. Summarize the issues and their **effective values** in a table (project × attributes, highlighting overrides) and obtain explicit confirmation before any Jira write.

## Step 4 - Create Jira issues

For each project, in order:

1. **Issue type**: call `jira_get_project_issue_types` and confirm that `Epic` or `Story` is available. If not, suggest the closest available type (for example, `Récit Technique`) and ask the user.
2. **Fields**: call `jira_get_create_fields` with the issue type ID. Resolve field IDs **by field name** (`Team`, `Equipe produit`, `Demandeur`, `Composants`, `Date d'échéance`, etc.). Never hard-code a `customfield_xxxxx`; IDs may differ by instance. If a requested field is unavailable in a project, report it and continue without that field.
3. **Resolve field values**:
   - **Assignee**: use the `assignee` parameter (email, display name, or accountId). Check with `jira_search_assignable_users` for the project first. If there are zero or multiple matches, ask the user to clarify.
   - **Priority**: use `{"priority": {"name": "<value>"}}`. If rejected, search with JQL for a project issue to see actual priorities and suggest the closest one.
   - **Equipe produit** (dropdown): use `{"<id>": {"value": "<value>"}}`. If `jira_get_field_options` returns nothing, verify the exact value on an existing issue (`jira_search` with `"Equipe produit[Dropdown]" is not EMPTY AND project = <KEY>`).
   - **Team** (Atlassian team field): it requires the team's **UUID**, not its name. Retrieve it from an existing project issue (`jira_search` with `"Team[Team]" is not EMPTY AND project = <KEY>`, field `Team`) and verify that the name matches.
   - **Demandeur** (text): use `{"<id>": "<value>"}`.
   - **Labels**: use `{"labels": ["..."]}` with no spaces (replace spaces with `_`).
   - **Components**: use the `components` parameter (comma-separated names). Verify they exist with `jira_get_project_components`; report missing components but do not create them.
   - **Due date**: use `{"duedate": "YYYY-MM-DD"}`.
   - **Parent Epic** (Story): use `{"parent": "<KEY>"}`.
4. **Create**: call `jira_create_issue` with `summary` = H1 title, `description` = Markdown issue body without the H1, `issue_type`, `assignee`, `components`, and `additional_fields` (JSON).
5. **Target status** (if supplied and different from the initial status): status cannot be set at creation. Call `jira_get_transitions` for the created issue, select the transition to the requested status (case- and accent-insensitive comparison), then call `jira_transition_issue`. If the status cannot be reached directly, list available transitions and ask the user. Do not chain multiple transitions without approval.
6. **Verify**: call `jira_get_issue` for the created key, requesting only fields that were supplied, then compare the result with the expected settings.
7. If a project fails, record the error and continue with the remaining projects.

## Step 5 - Report results

Finish with a table containing project, issue key linked as `https://<instance>/browse/<KEY>`, applied fields, and discrepancies or errors. Clearly distinguish created issues from remaining manual work.

## Safeguards

- Never create an issue without both validation of the draft and explicit confirmation of the settings summary.
- Never infer a project key from other context; it must come from the user.
- Prevent duplicates: before creation, search each project for an issue with the same summary (`summary ~ "..."`). If one exists, ask the user what to do.