# PeakPatterns AgentIA Marketplace

Marketplace de plugins IA pour les equipes techniques. Chaque plugin publie ici suit [Agent Plugins 1.0](https://agent-plugins.org/specification) : un `plugin.json` a sa racine, des skills dans `skills/<nom>/SKILL.md` et, si necessaire, un `mcp.json`. Le catalogue `.claude-plugin/marketplace.json` sert a la distribution ; il ne fait pas partie de la specification portable.

## Catalogue

| Plugin | Skill | Usage |
| --- | --- | --- |
| [marketplace-maintenance](plugins/marketplace-maintenance/) | [publish-portable-skill](plugins/marketplace-maintenance/skills/publish-portable-skill/SKILL.md) | Concevoir, verifier et publier un nouveau skill portable dans ce registre. |
| [peakpatterns-arch-drafting](plugins/peakpatterns-arch-drafting/) | [adr-drafting](plugins/peakpatterns-arch-drafting/skills/adr-drafting/SKILL.md), [create_jira_multiprojects](plugins/peakpatterns-arch-drafting/skills/create_jira_multiprojects/SKILL.md) | Rediger des ADR U TECH et des fiches Jira multi-projets. |

## Installer

- **VS Code / GitHub Copilot** : ajouter `lapasque/peakpatterns-agentia-marketplace` au parametre `chat.plugins.marketplaces`, puis chercher `@agentPlugins` dans la vue Extensions et installer le plugin souhaite. Activer `chat.plugins.enabled` si besoin. L'acces au depot prive necessite une authentification GitHub.
- **GitHub Copilot CLI** : `copilot plugin marketplace add lapasque/peakpatterns-agentia-marketplace`, puis `copilot plugin install peakpatterns-arch-drafting@peakpatterns-agentia-marketplace`.
- **Claude Code** : `/plugin marketplace add lapasque/peakpatterns-agentia-marketplace`, puis `/plugin install peakpatterns-arch-drafting@peakpatterns-agentia-marketplace`. Le catalogue et le manifeste Claude du plugin sont distincts du manifeste Agent Plugins 1.0.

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
        references/patterns-echanges-v3.6.pdf
      create_jira_multiprojects/
        SKILL.md
        assets/
          template_epic.md
          template_jira_config.md
          template_userstory.md
```

Pour ajouter un plugin ou un skill, voir [CONTRIBUTING.md](CONTRIBUTING.md). Aucun skill personnel n'est publie sans une verification de ses dependances, secrets et droits de redistribution.
