# Contributing

## Internationalization and Agent Skills conventions

Use one skill per capability, not separate language-specific copies. Write discoverability metadata in English and include important French keywords when relevant. Skills should use the explicitly requested output language, or the request language by default; add localized assets only where the output template needs translation. Keep canonical field names and values from each target system unchanged.

The `name` frontmatter value must match its skill directory and use lowercase ASCII letters, numbers, and hyphens only. Keep optional client-specific fields to those supported by the target clients. A portable skill does not guarantee that its MCP servers or tools are available in every host.

Test discovery and a representative workflow in every target client. In particular, plugin marketplace installation and repository-skill discovery in Copilot cloud agent use different mechanisms.

## Plugin contribution workflow

A plugin lives in a `plugins/<name>/` directory. Each plugin includes its own `plugin.json`, compliant with [Agent Plugins 1.0](https://agent-plugins.org/specification), and at least one skill under `skills/<name>/SKILL.md`. Do not place skills directly at the registry root: the plugin is the installable unit.

1. Name every plugin with the `peakpatterns-` prefix, followed by a unique name using lowercase letters, numbers, and hyphens. The skill name must match its directory name.
2. Write a `SKILL.md` with YAML frontmatter (`name`, `description`) and a testable procedure. Keep large resources alongside the skill in `references/`, `scripts/`, or `assets/`.
3. Add `plugins/<name>/plugin.json` with the canonical 1.0.0 `$schema`. Add `plugins/<name>/.claude-plugin/plugin.json` for Claude Code installation, keeping `name` and `version` in sync.
4. Register the plugin in `.claude-plugin/marketplace.json` with `source: ./plugins/<name>` and the same version. Add an entry to the `README.md` catalog.
5. Before publishing, validate the JSON and frontmatter, test discovery and execution in the target clients, verify redistribution rights, and check for secrets or dependencies on local files.

Skill content compatibility follows the Agent Skills standard, while plugin manifest compatibility follows Agent Plugins 1.0. The catalog and `.claude-plugin/plugin.json` are client-specific distribution conventions, not additional fields in the portable manifest.
