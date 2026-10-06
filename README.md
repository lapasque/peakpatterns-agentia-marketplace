# PeakPatterns AgentIA Marketplace

Marketplace of AI plugins for engineering teams / Marketplace de plugins IA pour les equipes techniques. Each plugin follows [Agent Plugins 1.0](https://agent-plugins.org/specification): a root `plugin.json`, skills under `skills/<name>/SKILL.md`, and an optional `mcp.json`. The `.claude-plugin/marketplace.json` catalog handles distribution and is not part of the portable specification.

## Languages / Langues

Skills support French and English where localized templates are provided. A skill uses the language explicitly requested by the user, or otherwise the language of the request. Official Jira and Confluence field names, statuses, and option values remain unchanged. The skill instructions may be in English while preserving French-specific business terminology.

Les skills prennent en charge le français et l'anglais lorsqu'un gabarit localisé est disponible. Ils utilisent la langue explicitement demandée, ou à défaut celle de la demande. Les noms de champs, statuts et valeurs officiels Jira/Confluence restent inchangés.

## Catalogue

| Plugin | Skill | Usage |
| --- | --- | --- |
| [peakpatterns-marketplace-maintenance](plugins/peakpatterns-marketplace-maintenance/) | [publish-portable-skill](plugins/peakpatterns-marketplace-maintenance/skills/publish-portable-skill/SKILL.md) | Concevoir, verifier et publier un nouveau skill portable dans ce registre. |
| [peakpatterns-arch-drafting](plugins/peakpatterns-arch-drafting/) | [adr-drafting](plugins/peakpatterns-arch-drafting/skills/adr-drafting/SKILL.md), [create-jira-multiprojects](plugins/peakpatterns-arch-drafting/skills/create-jira-multiprojects/SKILL.md) | Draft architecture decision records and multi-project Jira issues / Rediger des décisions d'architecture et des fiches Jira multi-projets. |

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
      create-jira-multiprojects/
        SKILL.md
        assets/
          template_epic.md
          template_epic.en.md
          template_jira_config.md
          template_jira_config.en.md
          template_userstory.md
          template_userstory.en.md
```

To add a plugin or skill, see [CONTRIBUTING.md](CONTRIBUTING.md). Before publishing a personal skill, check its dependencies, secrets, and redistribution rights.
