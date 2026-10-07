---
name: publish-portable-skill
description: 'Create, adapt, and publish an Agent Skills skill in a portable Agent Plugins 1.0 plugin. Use to add a skill to the marketplace, turn an existing SKILL.md into a plugin, check a manifest, and prepare a multi-client release.'
---

# Publish a portable skill

## When to use

When a user asks to create or add a skill to the registry, or to make an existing skill installable from the marketplace.

## Procedure

1. Clarify the expected outcome, the target audience, and whether the source can be shared. If the content comes from a personal profile or a private repository, explicitly confirm publication before copying it into a public repository.
2. Find an existing plugin for a related topic; otherwise create `plugins/<plugin>/plugin.json` with the canonical `$schema` `https://agent-plugins.org/schemas/1.0.0/plugin.schema.json`, a valid `name`, and a semantic version. Keep a single coherent responsibility per plugin.
3. Place each skill in `plugins/<plugin>/skills/<skill>/SKILL.md`. The frontmatter `name` must match the folder name; the `description` must state the outcome and when to activate the skill. Describe the steps, branching points, and completion checks. Put long examples in `references/` and templates in `assets/`.
4. If Claude Code is a target, maintain `plugins/<plugin>/.claude-plugin/plugin.json` with the same name and version. Register the plugin in `.claude-plugin/marketplace.json` with `source: ./plugins/<plugin>`. Do not add client-specific fields at the root of the Agent Plugins manifest; keep client-specific extensions under a namespace.
5. Validate the JSON, paths, name uniqueness, and frontmatter. Test the skill workflow on a representative example; check that it does not depend on personal paths, secrets, files outside the plugin, or undocumented tools.
6. Update the catalog row in `README.md`. Bump the plugin version only when the user asks; then keep `plugin.json`, `.claude-plugin/plugin.json`, and the marketplace entry consistent. Have the content reviewed before publication.

## Completion criteria

The plugin is listed in the catalog, its `plugin.json` targets Agent Plugins 1.0, each skill is discovered under `skills/`, and the same skill works without client-specific instructions in both Copilot and Claude Code. If a client does not accept the format, report the limitation and test its native installation separately.
