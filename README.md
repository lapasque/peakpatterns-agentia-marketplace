# PeakPatterns AgentIA Marketplace

Marketplace of AI plugins for engineering teams / Marketplace de plugins IA pour les equipes techniques. Each plugin follows [Agent Plugins 1.0](https://agent-plugins.org/specification): a root `plugin.json`, skills under `skills/<name>/SKILL.md`, and an optional `mcp.json`. The `.claude-plugin/marketplace.json` catalog handles distribution and is not part of the portable specification.

## Languages / Langues

Skills support French and English where localized templates are provided. A skill uses the language explicitly requested by the user, or otherwise the language of the request. Official field names, statuses, and option values returned by each target system remain unchanged. The skill instructions may be in English while preserving French-specific business terminology.

Les skills prennent en charge le français et l'anglais lorsqu'un gabarit localisé est disponible. Ils utilisent la langue explicitement demandée, ou à défaut celle de la demande. Les noms de champs, statuts et valeurs officiels des outils restent inchangés.

## Configure the ADR skill

After installing the architecture plugin, ask the agent to **configure ADR** once. The skill will collect the preferred Confluence instance and template, plus any reference sources to reuse. It stores the confirmed profile outside the repository at `~/.peakpatterns/adr-drafting.yaml` (Windows: `%USERPROFILE%/.peakpatterns/adr-drafting.yaml`). See the [example profile](plugins/peakpatterns-arch-drafting/skills/adr-drafting/assets/adr-config.example.yaml).

Reference sources can be local file paths or MCP resources/locators. MCP servers and authentication must already be configured in the agent client; the profile stores no credentials. The agent may need filesystem access to create the profile. If it cannot write there, it will provide the YAML for the user to place at the documented path.

The profile is private to the user's environment and is not part of the plugin. To change the saved template or references, ask the agent to configure ADR again. Requests that specify a different template or reference apply only to that request. Some cloud-agent contexts cannot read a user's home directory, so the profile may need to be configured separately for those clients.

## Configure work-item templates

On first use of `create-work-items`, ask the skill to **configure work items**. Choose a default backend (Jira, GitHub Projects, or a custom adapter) and either provide a template directory or explicitly select the bundled templates. The skill stores these preferences in the private profile `~/.peakpatterns/create-work-items.yaml` (Windows: `%USERPROFILE%/.peakpatterns/create-work-items.yaml`). It reuses the configured backend in later sessions instead of asking each time. See the [example profile](plugins/peakpatterns-arch-drafting/skills/create-work-items/assets/work-items-config.example.yaml).

The directory must contain `template_portfolio.md`, `template_macro_feature.md`, `template_user_requirement.md`, and `template_defect.md`. English variants use the corresponding `.en.md` filenames. For a custom backend, configure the exact MCP server or installed plugin/skill adapter and its available operation tool names; the skill verifies that the adapter is connected and will not silently choose another backend. Credentials and tokens remain in the agent client, not the profile. Explicit per-request backend choices override the saved default for that request without changing it.

## Catalogue

| Plugin | Skill | Usage |
| --- | --- | --- |
| [peakpatterns-marketplace-maintenance](plugins/peakpatterns-marketplace-maintenance/) | [publish-portable-skill](plugins/peakpatterns-marketplace-maintenance/skills/publish-portable-skill/SKILL.md) | Concevoir, verifier et publier un nouveau skill portable dans ce registre. |
| [peakpatterns-arch-drafting](plugins/peakpatterns-arch-drafting/) | [adr-drafting](plugins/peakpatterns-arch-drafting/skills/adr-drafting/SKILL.md), [analyze-renovate-pr](plugins/peakpatterns-arch-drafting/skills/analyze-renovate-pr/SKILL.md), [create-work-items](plugins/peakpatterns-arch-drafting/skills/create-work-items/SKILL.md) | Draft architecture decision records, explain Renovate dependency updates, and draft multi-project work items for Jira and GitHub / Rédiger des décisions d'architecture, expliquer les mises à jour Renovate et préparer des fiches de travail multi-projets. |

- **VS Code / GitHub Copilot**: add `lapasque/peakpatterns-agentia-marketplace` to the `chat.plugins.marketplaces` setting, then search for `@agentPlugins` in the Extensions view and install the desired plugin. Enable `chat.plugins.enabled` if needed. Access to the private repository requires GitHub authentication.
- **GitHub Copilot CLI**: run `copilot plugin marketplace add lapasque/peakpatterns-agentia-marketplace`, then `copilot plugin install peakpatterns-arch-drafting@peakpatterns-agentia-marketplace`.
- **Claude Code**: run `/plugin marketplace add lapasque/peakpatterns-agentia-marketplace`, then `/plugin install peakpatterns-arch-drafting@peakpatterns-agentia-marketplace`. The Claude catalog and plugin manifest are separate from the Agent Plugins 1.0 manifest.
- **Copilot cloud agent**: repository skills are discovered from `.github/skills/`, `.claude/skills/`, or `.agents/skills/`. Marketplace plugin installation and cloud-agent skill discovery are separate; copy a skill to a supported location if the plugin is not installed for that experience.

The portable components are skills and MCP servers. Marketplace installation and discovery depend on the client; do not assume that other client components are portable.

## Structure

```text
.claude-plugin/marketplace.json
plugins/
  peakpatterns-marketplace-maintenance/
    plugin.json
    .claude-plugin/plugin.json
    skills/
      publish-portable-skill/
        SKILL.md
  peakpatterns-arch-drafting/
    plugin.json
    .claude-plugin/plugin.json
    skills/
      adr-drafting/
        SKILL.md
        assets/template.md
        assets/template.en.md
        assets/adr-config.example.yaml
      analyze-renovate-pr/
        SKILL.md
        assets/renovate-context.example.yaml
      create-work-items/
        SKILL.md
        assets/
          template_portfolio.md
          template_portfolio.en.md
          template_macro_feature.md
          template_macro_feature.en.md
          template_user_requirement.md
          template_user_requirement.en.md
          work-items-config.example.yaml
          work-items/
            template_portfolio.md
            template_portfolio.en.md
            template_macro_feature.md
            template_macro_feature.en.md
            template_user_requirement.md
            template_user_requirement.en.md
            template_defect.md
            template_defect.en.md
          backends/
            jira/
              template_jira_config.md
              template_jira_config.en.md
            github-project/
              template_github_config.md
              template_github_config.en.md
```

To add a plugin or skill, see [CONTRIBUTING.md](CONTRIBUTING.md). Before publishing a personal skill, check its dependencies, secrets, and redistribution rights.
