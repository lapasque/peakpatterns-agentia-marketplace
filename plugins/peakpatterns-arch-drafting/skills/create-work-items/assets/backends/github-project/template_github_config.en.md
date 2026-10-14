# ⚙️ GitHub creation settings

> Complete this file after the Portfolio, Macro-feature, or User requirement draft has been validated.
> Each target creates an issue in a repository, then adds it to an existing GitHub Projects board.
> Issue properties and Project fields are distinct.
> **General settings** are defaults applied to every target.
> **Targets**: provide the owner/repository and target Project, then any overrides.
> An absent or blank field inherits the general value; enter `(none)` to omit it for a target.

## 📄 Source work item

* **Validated work-item file**: [path/to/work-item.md]
* **Requested generic level**: [Portfolio | Macro-feature | User requirement | Defect]
* **Issue title**: [xxx]
* **Requested GitHub type**: [exact type, if configured in the organization; otherwise leave blank]
* **Portfolio grouping**: [repository milestone or existing Project view; no direct GitHub type]

## 🌐 General settings

### Repository issue properties

| Attribute | Value | Required |
|---|---|---|
| Assignees | [exact GitHub logins, if applicable] | No |
| Labels | [names existing in each repository, if applicable] | No |
| Milestone | [exact name existing in the repository, if applicable] | No |
| Parent issue | [URL or owner/repo#number, if applicable] | No |

### GitHub Project fields

| Attribute | Value | Required |
|---|---|---|
| Status | [exact Project option, if applicable] | No |
| Priority | [exact field name and value, if applicable] | No |
| Other fields | [exact field name and value, if applicable] | No |

## 🗂️ Targets

<!-- One block per target: create the issue in the repository, then add it to the existing Project -->
### Target 1

| Attribute | Value |
|---|---|
| GitHub owner | [organization or user] |
| Repository | [repository name] |
| Existing Project | [Project URL or owner/number] |
| Portfolio grouping | [existing repository milestone or existing Project view] |
| GitHub type | [exact type, override, or (none)] |
| Parent issue / parent-child role | [URL or owner/repo#number; specify Feature parent or child] |

### Target 2

| Attribute | Value |
|---|---|
| GitHub owner | [organization or user] |
| Repository | [repository name] |
| Existing Project | [Project URL or owner/number] |
| GitHub type | [exact type, override, or (none)] |
| Labels | [override] |
| Status | [override, exact Project option] |

## 🎚️ Type and field validation

| Jira | GitHub | Use in GitHub Projects |
|---|---|---|
| Initiative | No direct type | Existing repository milestone or existing Project view whose filters include the issue; neither creates an Initiative hierarchy. |
| Epic | Feature | Parent issue containing multiple sub-issues. |
| User Story | Feature | Feature issue nested under its parent, when applicable. |
| Task | Task | Technical work, maintenance, or refactoring. |
| Bug | Bug | Defect to track and correct. |
| Sub-task | Task | Sub-issue nested under a Feature or Task. |

GitHub issue types are organization-defined and may be changed or disabled. The skill checks available types through the GitHub integration. Parent/sub-issue relationships are separate from issue types and are not enforced by GitHub.

A Project view is a grouping/filter, not a property assigned to an issue. Use only existing milestones or views unless the integration can create or modify them and the user confirms.

Labels, assignees, milestones, and parent issues belong to the repository/issue. Status and custom fields belong to the Project. GitHub does not provide a standard issue due-date or component field.

## 🔐 Access and confirmation

Creating and updating an issue requires write access to the repository. Adding the issue to a Project or updating Project fields requires Project write access. The skill checks access and summarizes effective values before creating anything.