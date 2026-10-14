# ⚙️ Jira creation settings

> Complete this file after the Portfolio, Macro-feature, or User requirement has been validated.
> The same issue will be created in every project listed below.
> **General settings** are defaults applied to every project.
> **Projects**: provide the project key and only the overrides; an absent or blank field inherits the general value.
> To omit a field for a project when a general value is set, enter `(none)`.

## 📄 Source issue

* **Validated issue file**: [path/to/issue.md]
* **Requested generic level**: [Portfolio | Macro-feature | User requirement | Defect]
* **Mapped Jira issue type**: [Initiative | Epic | Story | Bug; exact Jira name verified per project]
* **Summary (issue title)**: [xxx]

## 🌐 General settings

| Attribute | Value | Required |
|---|---|---|
| Priority | [exact value exposed by Jira, if applicable] | Per Jira schema |
| Target status | [exact workflow value, if applicable] | No |
| Assignee | [identifier accepted by Jira, if applicable] | No |
| Labels | [values, if applicable] | No |
| Component(s) | [exact names available in the project, if applicable] | No |
| Due date | [YYYY-MM-DD, if applicable] | No |
| Other Jira fields | [display name and exact value, according to the project schema] | Per Jira schema |

## 🗂️ Target projects

<!-- One block per project: project key is required; add only values to override -->
### Project 1

| Attribute | Value |
|---|---|
| Project key | [target project key] |
| Parent issue (if applicable and supported by the project's Jira hierarchy) | [parent issue key] |

### Project 2

| Attribute | Value |
|---|---|
| Project key | [target project key] |
| Parent issue (if applicable and supported by the project's Jira hierarchy) | [parent issue key] |
| Priority | [override, exact value available in Jira] |
| Component(s) | [override] |

## 🎚️ Values exposed by Jira

Required fields and allowed values depend on the issue type and project. The skill checks them with Jira before asking for creation confirmation. Never invent or translate field names or option values.

## 🔄 Target status

Jira creates issues in the workflow's initial status. If another status is requested and a transition is available, apply it after creation with the user's approval. Statuses depend on the project's workflow and issue type.