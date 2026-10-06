# ⚙️ Jira creation settings

> Complete this file after the Epic or User Story has been validated.
> The same issue will be created in every project listed below.
> **General settings** are defaults applied to every project.
> **Projects**: provide the project key and only the overrides; an absent or blank field inherits the general value.
> To omit a field for a project when a general value is set, enter `(none)`.

## 📄 Source issue

* **Validated issue file**: [path/to/issue.md]
* **Issue type**: [Epic | Story]
* **Summary (issue title)**: [xxx]

## 🌐 General settings

| Attribute | Value | Required |
|---|---|---|
| Priority | [see allowed values] | Yes (here or per project) |
| Target status | [e.g. To Do, In Progress] | No |
| Assignee | [email or display name] | No |
| Labels | [e.g. Renovation_technique] | No |
| Product team | [e.g. 410730 - Transport et Emballage] | No |
| Team | [e.g. Transport&Emballages] | No |
| Requester | [e.g. SSI] | No |
| Component(s) | [e.g. Component name] | No |
| Due date | [YYYY-MM-DD] | No |

## 🗂️ Target projects

<!-- One block per project: project key is required; add only values to override -->
### Project 1

| Attribute | Value |
|---|---|
| Project key | [e.g. TRANSEMB] |
| Parent Epic (Story only) | [e.g. TRANSEMB-1234] |

### Project 2

| Attribute | Value |
|---|---|
| Project key | [e.g. MSI] |
| Parent Epic (Story only) | [xxx] |
| Priority | [override, e.g. 4 - Normale] |
| Component(s) | [override] |

## 🎚️ Allowed priority values

Priority values depend on the Jira project's priority scheme. Preserve the exact value returned by Jira; do not translate or infer values.

| Numbered scheme | Simplified scheme |
|---|---|
| 1 - Immediate | Immediate |
| 2 - Urgente | Urgente |
| 3 - Elevee | Elevee |
| 4 - Normale | Normale |
| 5 - Basse | |
| 6 - Mineure | |
| 7 - Négligeable | |
| 8 - A definir | |
| Critique | |
| Bloqueur | |

## 🔄 Target status

Jira always creates an issue in the workflow's initial status. If another status is requested, apply a transition immediately after creation. Available statuses depend on the project's workflow and issue type.