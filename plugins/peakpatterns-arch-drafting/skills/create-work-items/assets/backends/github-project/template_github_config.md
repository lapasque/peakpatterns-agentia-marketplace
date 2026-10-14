# ⚙️ Paramètres de création GitHub

> Compléter ce fichier après validation de la fiche (Portfolio, Macro-feature ou User requirement).
> Chaque cible crée une issue dans un dépôt puis l'ajoute à un GitHub Projects existant.
> Les champs d'une issue et les champs du Project sont distincts.
> **Configuration générale** : valeurs par défaut appliquées à toutes les cibles.
> **Cibles** : renseigner propriétaire/dépôt et Project cible, puis les éventuelles surcharges.
> Un champ absent ou vide reprend la valeur générale ; indiquer `(aucun)` pour l'omettre sur une cible.

## 📄 Fiche source

* **Fichier de la fiche validée** : [chemin/vers/fiche.md]
* **Niveau générique demandé** : [Portfolio | Macro-feature | User requirement | Defect]
* **Titre de l'issue** : [xxx]
* **Type GitHub souhaité** : [type exact, si configuré dans l'organisation ; sinon laisser vide]
* **Regroupement Portfolio** : [jalon du dépôt ou vue existante du Project ; sans type GitHub direct]

## 🌐 Configuration générale

### Propriétés de l'issue (dépôt)

| Attribut | Valeur | Obligatoire |
|---|---|---|
| Assigné(e)s | [identifiants GitHub exacts, si applicable] | Non |
| Étiquettes | [noms existants dans chaque dépôt, si applicable] | Non |
| Milestone | [nom exact existant dans le dépôt, si applicable] | Non |
| Issue parente | [URL ou owner/repo#numéro, si applicable] | Non |

### Champs du GitHub Project

| Attribut | Valeur | Obligatoire |
|---|---|---|
| Statut | [option exacte du Project, si applicable] | Non |
| Priorité | [nom du champ et valeur exacte, si applicable] | Non |
| Autres champs | [nom exact du champ et valeur exacte, si applicable] | Non |

## 🗂️ Cibles

<!-- Un bloc par cible : issue créée dans le dépôt, puis ajoutée au Project existant -->
### Cible 1

| Attribut | Valeur |
|---|---|
| Propriétaire GitHub | [organisation ou utilisateur] |
| Dépôt | [nom du dépôt] |
| Project existant | [URL ou propriétaire/numéro du Project] |
| Regroupement Portfolio | [jalon existant du dépôt ou vue existante du Project] |
| Type GitHub | [type exact, surcharge ou (aucun)] |
| Issue parente / rôle parent-enfant | [URL ou owner/repo#numéro ; à préciser pour Feature parent ou enfant] |

### Cible 2

| Attribut | Valeur |
|---|---|
| Propriétaire GitHub | [organisation ou utilisateur] |
| Dépôt | [nom du dépôt] |
| Project existant | [URL ou propriétaire/numéro du Project] |
| Type GitHub | [type exact, surcharge ou (aucun)] |
| Étiquettes | [surcharge] |
| Statut | [surcharge, option exacte du Project] |

## 🎚️ Vérification des types et champs

| Jira | GitHub | Utilisation dans GitHub Projects |
|---|---|---|
| Initiative | Aucun type direct | Jalon existant du dépôt ou vue existante d'un Project dont les filtres incluent l'issue ; aucun ne crée de hiérarchie Initiative. |
| Epic | Feature | Issue parente de plusieurs sous-issues. |
| User Story | Feature | Issue Feature enfant de son parent, si applicable. |
| Task | Task | Tâche technique, maintenance ou refactorisation. |
| Bug | Bug | Anomalie à corriger. |
| Sub-task | Task | Sous-issue imbriquée sous une Feature ou une Task. |

Les types GitHub sont définis au niveau de l'organisation et peuvent être modifiés ou désactivés. Le skill vérifie les types disponibles avec l'intégration GitHub accessible. La relation parent/sous-issue est distincte du type et n'est pas imposée par GitHub.

Une vue de Project est un regroupement/filtre, pas une propriété assignée à l'issue. Utiliser uniquement un jalon ou une vue existants, sauf si l'intégration sait les créer ou les modifier et que l'utilisateur l'a confirmé.

Les étiquettes, assigné(e)s, milestones et issues parentes relèvent du dépôt/de l'issue. Le statut et les champs personnalisés relèvent du Project. GitHub ne fournit pas de champ standard de date d'échéance ou de composant d'issue.

## 🔐 Accès et confirmation

La création d'une issue et sa mise à jour nécessitent un accès d'écriture au dépôt. Ajouter l'issue au Project ou mettre à jour ses champs nécessite un accès en écriture au Project. Le skill vérifie ces accès et récapitule les valeurs effectives avant toute création.