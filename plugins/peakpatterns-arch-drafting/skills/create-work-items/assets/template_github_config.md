# ⚙️ Paramètres de création GitHub

> Compléter ce fichier après validation de la fiche (Initiative, Epic ou User Story).
> Chaque cible crée une issue dans un dépôt puis l'ajoute à un GitHub Projects existant.
> Les champs d'une issue et les champs du Project sont distincts.
> **Configuration générale** : valeurs par défaut appliquées à toutes les cibles.
> **Cibles** : renseigner propriétaire/dépôt et Project cible, puis les éventuelles surcharges.
> Un champ absent ou vide reprend la valeur générale ; indiquer `(aucun)` pour l'omettre sur une cible.

## 📄 Fiche source

* **Fichier de la fiche validée** : [chemin/vers/fiche.md]
* **Catégorie demandée** : [Initiative | Epic | User Story]
* **Titre de l'issue** : [xxx]
* **Type GitHub souhaité** : [type exact, si configuré dans l'organisation ; sinon laisser vide]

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
| Type GitHub | [type exact, surcharge ou (aucun)] |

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

Les types d'issue sont définis au niveau de l'organisation et peuvent différer d'une organisation à l'autre. Le skill vérifie les types disponibles et les options des champs du Project avec l'intégration GitHub accessible. Initiative, Epic et User Story restent des catégories de rédaction : ne pas supposer qu'un type équivalent existe.

Les étiquettes, assigné(e)s, milestones et issues parentes relèvent du dépôt/de l'issue. Le statut et les champs personnalisés relèvent du Project. GitHub ne fournit pas de champ standard de date d'échéance ou de composant d'issue.

## 🔐 Accès et confirmation

La création d'une issue et sa mise à jour nécessitent un accès d'écriture au dépôt. Ajouter l'issue au Project ou mettre à jour ses champs nécessite un accès en écriture au Project. Le skill vérifie ces accès et récapitule les valeurs effectives avant toute création.