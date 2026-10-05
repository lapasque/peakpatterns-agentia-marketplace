# ⚙️ Paramètres de création Jira

> Remplir ce fichier après validation de la fiche (Epic ou User Story).
> La même fiche est créée dans chaque projet listé.
> **Configuration générale** : valeurs par défaut appliquées à tous les projets.
> **Projets** : n'indiquer que le code projet et les valeurs à **surcharger** ; un champ absent ou vide reprend la valeur générale.
> Pour ne pas renseigner sur un projet un champ défini en général, indiquer `(aucun)`.

## 📄 Fiche source

* **Fichier de la fiche validée** : [chemin/vers/fiche.md]
* **Type de ticket** : [Epic | Story]
* **Résumé (titre du ticket)** : [xxx]

## 🌐 Configuration générale

| Attribut | Valeur | Obligatoire |
|---|---|---|
| Priorité | [voir valeurs autorisées] | Oui (ici ou par projet) |
| État cible | [ex. À faire, En cours] | Non |
| Personne assignée | [email ou nom affiché] | Non |
| Étiquettes (tags) | [ex. Renovation_technique] | Non |
| Equipe produit | [ex. 410730 - Transport et Emballage] | Non |
| Team | [ex. Transport&Emballages] | Non |
| Demandeur | [ex. SSI] | Non |
| Composant(s) | [ex. Nom du composant] | Non |
| Date d'échéance | [AAAA-MM-JJ] | Non |

## 🗂️ Projets cibles

<!-- Un bloc par projet : code projet obligatoire, puis uniquement les lignes à surcharger -->
### Projet 1

| Attribut | Valeur |
|---|---|
| Code projet | [ex. TRANSEMB] |
| Epic parente (Story uniquement) | [ex. TRANSEMB-1234] |

### Projet 2

| Attribut | Valeur |
|---|---|
| Code projet | [ex. MSI] |
| Epic parente (Story uniquement) | [xxx] |
| Priorité | [surcharge, ex. 4 - Normale] |
| Composant(s) | [surcharge] |

## 🎚️ Valeurs de priorité autorisées

Les valeurs disponibles dépendent du schéma de priorités du projet Jira.

| Schéma numéroté | Schéma simplifié |
|---|---|
| 1 - Immediate | Immediate |
| 2 - Urgente | Urgente |
| 3 - Elevee | Elevee |
| 4 - Normale | Normale |
| 5 - Basse | |
| 6 - Mineure | |
| 7 - Négligeable | |
| 8 - A definir | |
| Critique | |
| Bloqueur | |

## 🔄 État cible

Jira crée toujours le ticket dans l'état initial de son workflow. Si un autre état est demandé, une transition est appliquée juste après la création. Les états disponibles dépendent du workflow du projet et du type de ticket.
