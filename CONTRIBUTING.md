# Contribuer

Un plugin correspond a un dossier `plugins/<nom>/`. Chaque plugin embarque son propre `plugin.json` conforme a [Agent Plugins 1.0](https://agent-plugins.org/specification) et au moins un skill sous `skills/<nom>/SKILL.md`. Ne pas mettre les skills directement a la racine du registre : l'unite installable est le plugin.

1. Choisir un nom de plugin unique (lettres minuscules, chiffres et tirets) et un nom de skill identique a son dossier.
2. Ecrire un `SKILL.md` avec frontmatter YAML (`name`, `description`) et une procedure testable. Separer les ressources volumineuses dans `references/`, `scripts/` ou `assets/` du meme skill.
3. Ajouter `plugins/<nom>/plugin.json` avec le `$schema` canonique 1.0.0. Ajouter `plugins/<nom>/.claude-plugin/plugin.json` pour l'installation Claude Code ; synchroniser `name` et `version`.
4. Referencer le plugin dans `.claude-plugin/marketplace.json` via `source: ./plugins/<nom>` et renseigner la version identique. Ajouter une ligne au catalogue du `README.md`.
5. Avant publication, valider les JSON et le frontmatter, tester la decouverte et l'execution dans les clients vises, verifier les droits de redistribution et l'absence de secrets ou de dependances vers des fichiers locaux.

La compatibilite des skills et de MCP releve d'Agent Plugins 1.0. Le fichier du catalogue et le manifeste `.claude-plugin/plugin.json` sont des conventions de distribution propres aux clients, pas des champs supplementaires du manifeste portable.
