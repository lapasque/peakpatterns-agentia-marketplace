---
name: publish-portable-skill
description: 'Creer, adapter et publier un skill Agent Skills dans un plugin portable Agent Plugins 1.0. Utiliser pour ajouter un skill au marketplace, transformer un SKILL.md existant en plugin, verifier un manifeste et preparer une publication multi-clients.'
---

# Publier un skill portable

## Quand l'utiliser

Lorsqu'un utilisateur demande de creer ou d'ajouter un skill au registre, ou de rendre un skill existant installable depuis le marketplace.

## Procedure

1. Clarifier le resultat attendu, le public cible et si la source est partageable. Si le contenu vient d'un profil personnel ou d'un depot prive, confirmer explicitement la publication avant de le copier dans un depot public.
2. Identifier un plugin existant pour un sujet proche ; sinon creer `plugins/<plugin>/plugin.json` avec le `$schema` canonique `https://agent-plugins.org/schemas/1.0.0/plugin.schema.json`, un `name` valide et une version semantique. Garder une seule responsabilite coherente par plugin.
3. Placer chaque skill dans `plugins/<plugin>/skills/<skill>/SKILL.md`. Le champ `name` du frontmatter doit etre identique au dossier ; la `description` doit indiquer le resultat et les situations ou activer le skill. Decrire les etapes, les bifurcations et les controles de fin. Mettre les longs exemples dans `references/` et les modeles dans `assets/`.
4. Si l'objectif comprend Claude Code, maintenir `plugins/<plugin>/.claude-plugin/plugin.json` avec le meme nom et la meme version. Enregistrer le plugin dans `.claude-plugin/marketplace.json` avec `source: ./plugins/<plugin>`. Ne pas ajouter de champs client au niveau racine du manifeste Agent Plugins ; reserver les extensions specifiques a un namespace.
5. Verifier le JSON, les chemins, l'unicite des noms et le frontmatter. Tester le workflow du skill sur un exemple representatif ; verifier qu'il ne depend pas de chemins personnels, de secrets, de fichiers hors plugin ou d'outils non documentes.
6. Mettre a jour la ligne du catalogue dans `README.md`, augmenter la version du plugin et celle de son entree marketplace lors des mises a jour, puis faire relire le contenu avant publication.

## Critere de fin

Le plugin est trouvable dans le catalogue, son `plugin.json` cible Agent Plugins 1.0, chaque skill est decouvert sous `skills/`, et le meme skill fonctionne sans instruction propre a un client dans Copilot et dans Claude Code. Si un client n'accepte pas le format, signaler la limite et tester son installation native separement.
