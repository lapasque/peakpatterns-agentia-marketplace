# PeakPatterns AgentIA Marketplace

Marketplace of AI plugins for engineering teams / Marketplace de plugins IA pour les equipes techniques. Each plugin follows [Agent Plugins 1.0](https://agent-plugins.org/specification): a root `plugin.json`, skills under `skills/<name>/SKILL.md`, and an optional `mcp.json`. The `.claude-plugin/marketplace.json` catalog handles distribution and is not part of the portable specification.

## Languages / Langues

Skills support French and English where localized templates are provided. A skill uses the language explicitly requested by the user, or otherwise the language of the request. Official Jira and Confluence field names, statuses, and option values remain unchanged. The skill instructions may be in English while preserving French-specific business terminology.

Les skills prennent en charge le français et l'anglais lorsqu'un gabarit localisé est disponible. Ils utilisent la langue explicitement demandée, ou à défaut celle de la demande. Les noms de champs, statuts et valeurs officiels Jira/Confluence restent inchangés.

## Catalogue

| Plugin | Skill | Usage |
| --- | --- | --- |
| [marketplace-maintenance](plugins/marketplace-maintenance/) | [publish-portable-skill](plugins/marketplace-maintenance/skills/publish-portable-skill/SKILL.md) | Concevoir, verifier et publier un nouveau skill portable dans ce registre. |
| [peakpatterns-arch-drafting](plugins/peakpatterns-arch-drafting/) | [adr-drafting](plugins/peakpatterns-arch-drafting/skills/adr-drafting/SKILL.md), [create-jira-multiprojects](plugins/peakpatterns-arch-drafting/skills/create-jira-multiprojects/SKILL.md) | Draft U TECH ADRs and multi-project Jira issues / Rediger des ADR U TECH et des fiches Jira multi-projets. |

## Installer

- **VS Code / GitHub Copilot** : ajouter `lapasque/peakpatterns-agentia-marketplace` au parametre `chat.plugins.marketplaces`, puis chercher `@agentPlugins` dans la vue Extensions et installer le plugin souhaite. Activer `chat.plugins.enabled` si besoin. L'acces au depot prive necessite une authentification GitHub.
- **GitHub Copilot CLI** : `copilot plugin marketplace add lapasque/peakpatterns-agentia-marketplace`, puis `copilot plugin install peakpatterns-arch-drafting@peakpatterns-agentia-marketplace`.
- **Claude Code** : `/plugin marketplace add lapasque/peakpatterns-agentia-marketplace`, puis `/plugin install peakpatterns-arch-drafting@peakpatterns-agentia-marketplace`. Le catalogue et le manifeste Claude du plugin sont distincts du manifeste Agent Plugins 1.0.
- **Copilot cloud agent**: repository skills are discovered from `.github/skills/`, `.claude/skills/`, or `.agents/skills/`. Marketplace plugin installation and cloud-agent skill discovery are separate; copy a skill to a supported location if the plugin is not installed for that experience.

Les fonctions portables sont les skills et les serveurs MCP. L'installation et la decouverte des marketplaces dependent du client ; ne supposez pas que les autres composants d'un client sont portables.

## Structure

```text
.claude-plugin/marketplace.json
plugins/
  marketplace-maintenance/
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
        references/patterns-echanges-v3.6.pdf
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

Pour ajouter un plugin ou un skill, voir [CONTRIBUTING.md](CONTRIBUTING.md). Aucun skill personnel n'est publie sans une verification de ses dependances, secrets et droits de redistribution.
