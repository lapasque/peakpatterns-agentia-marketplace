---
name: create_jira_multiprojects
description: "Rédige une fiche Jira (Epic ou User Story) en Markdown à partir d'un template agnostique, la fait valider, puis la crée dans un ou plusieurs projets Jira avec les attributs spécifiques (code projet, priorité, état, personne assignée, étiquettes, Equipe produit, Team, Demandeur, composant, date d'échéance). À utiliser pour : créer une epic, créer une user story, créer une fiche Jira, dupliquer une fiche dans plusieurs projets Jira."
argument-hint: "Besoin à décrire (contexte, demande) et, si connus, les projets Jira cibles"
---

# Création de fiches Jira multi-projets

Le processus se déroule en deux temps séparés :
1. **Rédaction** de la fiche à partir d'un template **agnostique de Jira**.
2. **Création** dans Jira à partir d'un fichier de paramètres propre à l'environnement.

Fichiers du skill :
- [template_epic.md](./assets/template_epic.md) : gabarit d'une Epic
- [template_userstory.md](./assets/template_userstory.md) : gabarit d'une User Story
- [template_jira_config.md](./assets/template_jira_config.md) : paramètres Jira (projets, priorité, étiquettes, champs spécifiques, avec la liste des priorités autorisées)

## Étape 1 - Choix du type de fiche

Demande systématiquement à l'utilisateur, via l'outil de questions, le type de fiche : **Epic** (template_epic.md) ou **User Story** (template_userstory.md). Ne le déduis pas de la demande.

## Étape 2 - Rédaction de la fiche

1. Recueille le besoin fourni et les documents joints. Si l'essentiel manque (qui, quoi, pourquoi), pose la question.
2. Remplis le template choisi en conservant ses titres, emojis et ordre de sections. Tu peux ajouter des sections pertinentes (ex. découpage en US, DoD) sans retirer celles du template.
3. Ne mets **aucune** donnée spécifique à Jira dans la fiche (pas de code projet, priorité, étiquette, champ personnalisé).
4. N'invente ni lien, ni date, ni ticket : laisse `[À compléter]` à la place.
5. Ajoute en première ligne un titre H1 qui servira de résumé du ticket.
6. Enregistre la fiche dans un fichier `.md` (demande l'emplacement si non précisé, sinon propose le dossier courant) et demande à l'utilisateur de la relire et de la **valider**. L'utilisateur peut modifier le fichier : relis-le toujours avant de poursuivre.

## Étape 3 - Paramètres Jira

Après validation seulement :
1. Copie [template_jira_config.md](./assets/template_jira_config.md) à côté de la fiche (ex. `<fiche>_jira.md`), pré-remplis ce qui est connu (fiche source, type, résumé) et demande à l'utilisateur de compléter la **configuration générale** puis un bloc par projet cible. Accepte aussi les valeurs données directement dans le chat.
2. Calcule les paramètres effectifs de chaque projet : on part de la configuration générale, puis chaque valeur renseignée dans le bloc projet la **remplace** (y compris les étiquettes et composants, qui ne s'additionnent pas). Une valeur absente ou vide reprend la valeur générale ; `(aucun)` signifie que le champ n'est pas envoyé pour ce projet.
3. Obligatoire par projet après fusion : **code projet** et **priorité**. Tout le reste est optionnel ; un champ vide n'est pas envoyé.
4. Vérifie que la priorité fait partie des valeurs listées dans le fichier de paramètres. Sinon, demande une correction.
5. Récapitule dans un tableau les tickets à créer avec leurs **valeurs effectives** (projet × attributs, en signalant les surcharges) et obtiens une **confirmation explicite** avant toute écriture dans Jira.

## Étape 4 - Création dans Jira

Pour chaque projet, dans l'ordre :

1. **Type de ticket** : `jira_get_project_issue_types` → vérifie que `Epic` ou `Story` existe (sinon propose le type le plus proche, ex. `Récit Technique`, et demande).
2. **Champs** : `jira_get_create_fields` avec l'id du type. Résous les identifiants des champs **par leur nom** (`Team`, `Equipe produit`, `Demandeur`, `Composants`, `Date d'échéance`…). Ne code jamais un `customfield_xxxxx` en dur : il peut différer selon l'instance. Si un champ demandé n'existe pas dans le projet, signale-le et continue sans lui.
3. **Valeurs à résoudre** :
   - **Personne assignée** : paramètre `assignee` (email, nom affiché ou accountId). Vérifie au préalable avec `jira_search_assignable_users` sur le projet ; si plusieurs ou aucun résultat, demande une précision.
   - **Priorité** : `{"priority": {"name": "<valeur>"}}`. Si elle est refusée, cherche via JQL un ticket du projet pour voir les priorités réellement utilisées et propose la plus proche.
   - **Equipe produit** (liste déroulante) : `{"<id>": {"value": "<valeur>"}}`. Si `jira_get_field_options` ne renvoie rien, vérifie la valeur exacte sur un ticket existant (`jira_search` avec `"Equipe produit[Dropdown]" is not EMPTY AND project = <CODE>`).
   - **Team** (champ équipe Atlassian) : il attend l'**UUID** de l'équipe, pas son nom. Récupère-le sur un ticket existant du projet (`jira_search` avec `"Team[Team]" is not EMPTY AND project = <CODE>`, champ `Team`) et vérifie que le nom correspond.
   - **Demandeur** (texte) : `{"<id>": "<valeur>"}`.
   - **Étiquettes** : `{"labels": ["..."]}`, sans espaces (remplacés par `_`).
   - **Composant(s)** : paramètre `components` (noms séparés par des virgules). Vérifie qu'ils existent (`jira_get_project_components`) ; sinon, signale-le sans le créer.
   - **Date d'échéance** : `{"duedate": "AAAA-MM-JJ"}`.
   - **Epic parente** (Story) : `{"parent": "<CLE>"}`.
4. **Création** : `jira_create_issue` avec `summary` = titre H1, `description` = contenu de la fiche **sans** le titre H1 (Markdown), `issue_type`, `assignee`, `components` et `additional_fields` (JSON).
5. **État cible** (si renseigné et différent de l'état initial) : l'état ne peut pas être fixé à la création. Appelle `jira_get_transitions` sur la clé créée, choisis la transition menant à l'état demandé (comparaison insensible à la casse et aux accents), puis `jira_transition_issue`. Si l'état n'est pas atteignable directement, liste les transitions disponibles et demande à l'utilisateur ; n'enchaîne pas plusieurs transitions sans accord.
6. **Vérification** : `jira_get_issue` sur la clé créée, en ne demandant que les champs renseignés, puis compare avec les paramètres attendus.
7. En cas d'erreur sur un projet, ne bloque pas les autres : note l'erreur et continue.

## Étape 5 - Compte rendu

Termine par un tableau : projet, clé du ticket avec lien `https://<instance>/browse/<CLE>`, champs appliqués, écarts ou erreurs. Distingue clairement ce qui a été créé de ce qui reste à faire à la main.

## Règles

- Ne crée jamais de ticket sans validation de la fiche **et** confirmation du récapitulatif.
- Ne déduis jamais un code projet d'un autre contexte : il doit venir de l'utilisateur.
- Ne crée pas de doublon : avant création, recherche dans chaque projet un ticket ayant le même résumé (`summary ~ "..."`) et, s'il existe, demande quoi faire.