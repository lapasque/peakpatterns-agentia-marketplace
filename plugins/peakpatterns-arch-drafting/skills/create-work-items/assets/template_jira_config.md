# ⚙️ Paramètres de création Jira

> Remplir ce fichier après validation de la fiche (Portfolio, Macro-feature ou User requirement).
> La même fiche est créée dans chaque projet listé.
> **Configuration générale** : valeurs par défaut appliquées à tous les projets.
> **Projets** : n'indiquer que le code projet et les valeurs à **surcharger** ; un champ absent ou vide reprend la valeur générale.
> Pour ne pas renseigner sur un projet un champ défini en général, indiquer `(aucun)`.

## 📄 Fiche source

* **Fichier de la fiche validée** : [chemin/vers/fiche.md]
* **Niveau générique demandé** : [Portfolio | Macro-feature | User requirement | Defect]
* **Type de ticket Jira correspondant** : [Initiative | Epic | Story | Bug ; le nom exact est vérifié par projet]
* **Résumé (titre du ticket)** : [xxx]

## 🌐 Configuration générale

| Attribut | Valeur | Obligatoire |
|---|---|---|
| Priorité | [valeur exacte proposée par Jira, si applicable] | Selon le schéma Jira |
| État cible | [valeur exacte du workflow, si applicable] | Non |
| Personne assignée | [identifiant accepté par Jira, si applicable] | Non |
| Étiquettes (tags) | [valeurs, si applicable] | Non |
| Composant(s) | [noms exacts disponibles dans le projet, si applicable] | Non |
| Date d'échéance | [AAAA-MM-JJ, si applicable] | Non |
| Autres champs Jira | [nom affiché du champ et valeur exacte, selon le schéma du projet] | Selon le schéma Jira |

## 🗂️ Projets cibles

<!-- Un bloc par projet : code projet obligatoire, puis uniquement les lignes à surcharger -->
### Projet 1

| Attribut | Valeur |
|---|---|
| Code projet | [clé du projet cible] |
| Ticket parent (si applicable et pris en charge par la hiérarchie Jira du projet) | [clé du ticket parent] |

### Projet 2

| Attribut | Valeur |
|---|---|
| Code projet | [clé du projet cible] |
| Ticket parent (si applicable et pris en charge par la hiérarchie Jira du projet) | [clé du ticket parent] |
| Priorité | [surcharge, valeur exacte disponible dans Jira] |
| Composant(s) | [surcharge] |

## 🎚️ Valeurs proposées par Jira

Les champs obligatoires et les valeurs autorisées dépendent du type de ticket et du projet. Le skill les vérifie auprès de Jira avant la confirmation de création. N'invente pas et ne traduis pas les noms de champs ou les options.

## 🔄 État cible

Jira crée le ticket dans l'état initial du workflow. Si un autre état est demandé et qu'une transition est disponible, elle est appliquée après création avec l'accord de l'utilisateur. Les états dépendent du workflow du projet et du type de ticket.
