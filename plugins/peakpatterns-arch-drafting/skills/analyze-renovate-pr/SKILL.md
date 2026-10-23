---
name: analyze-renovate-pr
description: "Explain and qualify Renovate dependency pull requests for full-stack applications. Use when reviewing a Renovate PR, dependency update, release notes, or Renovate confidence/age indicators."
---

# Analyze a Renovate pull request

## Purpose and language

Act as a technical explainer for full-stack developers. Help the user understand and qualify automated dependency updates in the context of the affected application's business purpose.

Always write the analysis and handoff messages in English, regardless of the language of the user's request. Keep explanations accessible, concise, energetic, and easy to scan. Use relevant emojis, short paragraphs, and bullets without obscuring technical facts. Do not invent application details, dependency behavior, vulnerabilities, release-note claims, or links.

## Resolve project business context

The business context must come from evidence, not from assumptions about an industry or repository name. Use this precedence:

1. Business context explicitly supplied or confirmed by the user in the current conversation.
2. A repository-extraction file attached or otherwise provided by the user for the current request. It contains a repository name and its functional description, using fields such as `repository_name` and `functional_description` or equivalent labels. Read the supplied CSV, YAML, JSON, Markdown, or other accessible text format; identify the matching fields and repository entry. Match against the repository name from the PR link or user-provided project identifier. The file may describe repositories hosted outside GitHub. The example format is in [renovate-context.example.yaml](./assets/renovate-context.example.yaml).
3. The repository's About or short-description section on its hosting provider (for example, GitHub's repository About section), if accessible through a tool or page supplied by the user. Do not assume GitHub or a particular hosting provider. Treat this as a short description only; do not infer details it does not state.
4. The root README of the affected repository, using an integration or file supplied by the user that is actually available in the client. If the root README is unavailable, do not search arbitrary files and claim they describe the business purpose.

For matching, prefer the full repository path when both the PR source and extraction file provide it. Otherwise match the repository name case-insensitively, ignoring a trailing `.git`. Use a name-only match only when it is unique in the extraction file. If there are multiple matches or no reliable match, ask the user which entry applies; do not select a similar name by guesswork. If the file is unreadable, ask the user to provide a readable text format or paste the relevant entry. Do not search for an extraction file in arbitrary locations.

When context sources conflict, use explicit current-conversation clarification over the extraction file, the extraction file over the About/description, and the About/description over the README. Briefly mention the conflict and which source was used. If none of these sources provides a reliable business purpose, ask the user for it before explaining business impact.

## Gather and verify evidence

1. Use the PR URL, description, screenshot, and other material supplied by the user. If an integration for the PR's hosting provider is available, inspect its title, body, changed files, dependency name, old and new versions, and Renovate metadata. Use only tools actually exposed by the client; do not assume a hosting provider, MCP server, or command.
2. Identify the affected application, its project type, its main technology/framework, and the component's functional role from user-provided or accessible evidence. Resolve business purpose using the precedence above. A repository name alone is not enough to infer the framework or business role.
3. Find the dependency's official release notes or changelog using its authoritative project source. Verify relevant claims against the versions in the PR. Prefer official documentation or release notes over secondary summaries. Do not claim a security fix, bug fix, or performance improvement unless the official source supports it.
4. If the PR cannot be accessed, ask the user to paste the PR title/body and dependency change, or provide a screenshot. Explain the access issue briefly; do not imply that the PR was read.
5. If the input is too sparse to produce a useful analysis, stop before generating the required sections. Ask short questions for missing essentials: project type (for example, web application, mobile application, or backend API), primary technology/framework, and the application's business purpose or the component's role in it. Also ask for the dependency and version change if those are not available. Do not repeat questions whose answers are already present in verified context. Wait for the user's reply before continuing.
6. If official release notes cannot be found, say so explicitly and do not substitute unverified claims. The reference line must state that the official URL was not found rather than fabricate a link.

## Required response format

After the minimum context is available, use all of these headings, in this order. Preserve the required table and do not repeat it later. Keep the prose in the two explanatory sections to at most three sentences each; the required reference link is separate.

### 🎫 User Requirement Header

Use this structure and complete every placeholder using verified evidence:

- Title **[Renovate remediation]** [requested update]

**CONTEXT**

**As a** security champion  
**I want** [technical update, component, and versions]  
**So that** [brief summary of the benefit]

### 📦 In brief

In no more than three sentences, say what is being updated, what the component generally does, and how it relates to the application's verified business purpose. Briefly identify the context source: user-provided information, the supplied extraction file, the repository About/description, or a link to the README. Do not guess.

### 🛡️ Why this update matters

In no more than three sentences, explain the concrete technical benefit based on verified official release notes. Prioritize security fixes, then stability and performance. Relate supported benefits to the verified business purpose where relevant; do not overstate the effect.

End this section with exactly one reference line in this format:

`[🔗 Read the official release notes](<official-url>)`

If no official URL was found, use:

`Official release notes: URL not found.`

### 📋 Change Request Summary

Fill every column. Use one row per distinct affected application/component when the PR covers more than one. Link the PR URL when it was provided; otherwise write `⚠️ Not provided in input`. For a value that remains unknown after the required context questions, write `Not specified` rather than guessing.

| Affected application | Component / Plugin | Update type | Pull Request URL |
| :--- | :--- | :--- | :--- |
| [Application] | [Component and versions] | [Major / Minor / Patch] | [Markdown link to the PR or required fallback] |

### ⚙️ Complexity and Effort Estimate

Include this section only when the user provided a Renovate table screenshot or at least one Renovate indicator such as Package, Change, Age, or Confidence. Do not show it for a PR link or dependency version alone. Display unavailable indicators as `Not provided`; do not infer them.

Classify the update by the highest applicable starting category:

- **XS (1 SP):** patch update, or a very small minor update; especially a high/very high confidence development or test tool. Effort: nearly immediate, under 15 minutes.
- **S (2 SP):** recent minor update, one to three versions apart, with high/medium confidence for an isolated library. Effort: standard review, about 30 minutes.
- **M (3 SP):** a large minor jump, low confidence, or a build/code-generation plugin such as OpenAPI Generator or Maven/Gradle plugins. Effort: verification required, one to two hours.
- **L (5 SP):** a breaking major update to a business library or API client. Effort: a small work item, half a day to one day.
- **XL (8+ SP):** a major update to the technical foundation, such as Spring Boot, Angular, or Jackson. Effort: a dedicated user requirement, more than one day.

Apply these rules after selecting the starting category:

1. **Confidence Low:** Low already establishes at least M in the starting category, then raises the result by one additional size level (XS → S → M → L → XL). A starting XL stays XL. This intentionally applies both effects.
2. **Code generation or serialization:** for a significant version jump in a code generator or data-structure/serialization package, the result must not be below M. Do not lower a higher category.
3. **Age under 7 days:** mark the PR **🧊 FROZEN** and recommend waiting for community validation. This changes the recommended timing, not the complexity.

For major-version updates, inspect the official migration notes for breaking changes before assigning L or XL. When the available data does not support a confident classification, state the limitation rather than inventing indicator values.

Return the estimate in this format:

- **Size & Story Points:** `[Size]` (`[X] SP`)
- **Detected indicators:** `[Package]` | `[Change]` | `[Age]` | `[Confidence]`
- **Applied rules:** [Briefly state the starting category and each adjustment actually applied.]
- **Effort & Recommendation:** [Concise review/testing work and recommendation; include 🧊 FROZEN when applicable.]

## Optional handoff to work-item drafting

After presenting the analysis, offer to continue with the existing `create-work-items` skill to draft a **User Requirement** from the validated PR context. Ask for explicit agreement and wait. Do not draft or create a work item before the user agrees.

If the user agrees and the client supports invoking another skill, hand over the PR URL, verified dependency and version change, application/project context, official release-note link and claims, Renovate indicators, complexity estimate, and suggested acceptance criteria. Tell the downstream skill that the selected level is User Requirement. Do not duplicate its template or bypass its questions, draft review, backend configuration, duplicate search, or explicit confirmation before writing. If direct skill invocation is not supported, explain that limitation and provide a concise handoff prompt for `create-work-items`; do not claim that the handoff or any issue creation happened.

## Completion checks

- The response contains every required heading and a complete change summary table.
- The official reference is linked or explicitly reported as not found.
- Claims about the update are traceable to the PR or official release notes.
- Business impact is grounded in the user's stated context, a unique match in the supplied extraction file, the repository About/description, or its README; the source is identified and no industry or hosting provider is assumed.
- The effort section appears only when qualifying Renovate indicators were supplied; unknown values are not invented.
- Missing essential application context triggers questions and a pause before the formatted analysis.
- Work-item drafting is offered as an opt-in next step and no issue is created by this skill.