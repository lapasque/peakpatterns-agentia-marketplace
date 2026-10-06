# Contribuer

## International and Agent Skills conventions

Use one skill per capability, not separate language-specific copies. Write discoverability metadata in English and include important French keywords when relevant. Skills should use the explicitly requested output language, or the request language by default; add localized assets only where the output template needs translation. Keep canonical Jira/Confluence field names and values unchanged.

The `name` frontmatter value must match its skill directory and use lowercase ASCII letters, numbers, and hyphens only. Keep optional client-specific fields to those supported by the target clients. A portable skill does not guarantee that its MCP servers or tools are available in every host.

Test discovery and a representative workflow in every target client. In particular, plugin marketplace installation and repository-skill discovery in Copilot cloud agent use different mechanisms.

## Conventions en français

Un plugin correspond a un dossier `plugins/<nom>/`. Chaque plugin embarque son propre `plugin.json` conforme a [Agent Plugins 1.0](https://agent-plugins.org/specification) et au moins un skill sous `skills/<nom>/SKILL.md`. Ne pas mettre les skills directement a la racine du registre : l'unite installable est le plugin.

1. Choisir un nom de plugin unique (lettres minuscules, chiffres et tirets) et un nom de skill identique a son dossier.
2. Ecrire un `SKILL.md` avec frontmatter YAML (`name`, `description`) et une procedure testable. Separer les ressources volumineuses dans `references/`, `scripts/` ou `assets/` du meme skill.
3. Ajouter `plugins/<nom>/plugin.json` avec le `$schema` canonique 1.0.0. Ajouter `plugins/<nom>/.claude-plugin/plugin.json` pour l'installation Claude Code ; synchroniser `name` et `version`.
4. Referencer le plugin dans `.claude-plugin/marketplace.json` via `source: ./plugins/<nom>` et renseigner la version identique. Ajouter une ligne au catalogue du `README.md`.
5. Avant publication, valider les JSON et le frontmatter, tester la decouverte et l'execution dans les clients vises, verifier les droits de redistribution et l'absence de secrets ou de dependances vers des fichiers locaux.

La compatibilite du contenu des skills relève du standard Agent Skills et celle des manifestes du format Agent Plugins 1.0. Le catalogue et le manifeste `.claude-plugin/plugin.json` sont des conventions de distribution propres aux clients, pas des champs supplémentaires du manifeste portable.
