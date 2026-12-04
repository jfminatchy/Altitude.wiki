# Lot 5 — Opérations sur les tâches

Modifier plusieurs tâches d'un coup sur toutes leurs propriétés, et voir les dépendances entre tâches dans le diagramme de Gantt, avec une alerte quand les dates ne les respectent pas.

> Application à activer : `plane_plus.bulk` (voir [Mise en route](Mise-en-route)).

## Ce que vous pouvez faire

| # | Fonctionnalité | Où la trouver | Ce qu'elle fait |
| --- | --- | --- | --- |
| 1.8 | Modifications en masse sur toutes les propriétés | Liste, tableur et Gantt d'un projet (et de ses cycles, modules, vues) : cocher des tâches | Cocher une ou plusieurs tâches (case au survol de la ligne, ou celle du groupe) fait apparaître une barre en bas, à la place de l'appel à passer à la version payante de Plane. On y **compose** les changements : état, priorité, début, échéance (ou les effacer), cycle (ou retirer du cycle), estimation, tâche parente (ou la retirer) ; responsables, libellés et modules à **ajouter**, **retirer** ou **remplacer**. « Appliquer à N tâche(s) » envoie tout en une fois. **Archiver** (tâches terminées ou annulées seulement) et **Supprimer** demandent une confirmation. Chaque tâche est traitée à part : une tâche refusée (date de début après l'échéance, membre non autorisé…) est signalée avec son motif sans bloquer les autres. |
| 1.11 | Dépendances dans le diagramme de Gantt | Disposition « chronologie » (Gantt) d'un projet | Les relations de Plane « bloque / bloqué par », « commence avant » et « finit avant » sont dessinées en flèches entre les barres. Une dépendance **non respectée** est en rouge pointillé, avec un point rouge au début de la tâche en cause ; le contrôle se refait en direct quand on déplace ou étire une barre. Un clic sur une flèche explique la contrainte et permet de la supprimer. Pour en créer une, on tire la poignée ronde au bout d'une barre jusqu'à une autre : « cette tâche bloque l'autre ». Une boucle (A bloque B… qui bloque A) ou un lien en double est refusé avec un message clair. |

### Règles de dates des dépendances

Les dates de Plane sont des jours entiers : une tâche qui finit le 5 occupe toute la journée du 5.

| Relation (Plane) | Contrainte | Non respectée si |
| --- | --- | --- |
| A bloque B | B commence après la fin de A | B commence le jour où A finit, ou avant |
| A commence avant B | B ne commence pas avant A | B commence avant A |
| A finit avant B | B ne finit pas avant A | B finit avant A |

Une date manquante : pas de contrôle (ni conflit, ni flèche dans le Gantt, qui ne dessine que les barres datées).

## Pas à pas

### Modifier plusieurs tâches à la fois

1. Dans la liste des tâches d'un projet, cochez les tâches à modifier (la case apparaît au survol de la ligne ; celle de l'en-tête coche tout le groupe). La barre de modification en masse apparaît en bas.

![Liste des tâches](images/lot5-01-liste-selection.png)

*Figure 1. Liste des tâches : cocher plusieurs tâches fait apparaître la barre de modification en masse (à la place de l'appel à passer à la version payante).*

2. Composez les changements : état, priorité, dates, cycle, estimation, parente ; pour les responsables, libellés et modules, choisissez **Ajouter**, **Retirer** ou **Remplacer**.
3. Cliquez sur **Appliquer à N tâche(s)**. Chaque tâche est modifiée comme à la main, avec la même trace dans son activité ; une tâche refusée est signalée avec son motif.

![On compose les changements (état, priorité, dates, cycle, estimation, parente ; responsables, libellés et modules à ajouter, retirer ou remplacer), puis « Appliquer » les envoie en une fois](images/lot5-02-composer-les-changements.png)

*Figure 2. On compose les changements (état, priorité, dates, cycle, estimation, parente ; responsables, libellés et modules à ajouter, retirer ou remplacer), puis « Appliquer » les envoie en une fois. Chaque tâche est modifiée comme à la main, avec la même trace dans son activité ; une tâche refusée est signalée avec son motif sans bloquer les autres.*

4. **Archiver** et **Supprimer** demandent une confirmation : seules les tâches terminées ou annulées sont archivées, et un membre ne supprime que les tâches qu'il a créées.

![« Archiver » et « Supprimer » demandent une confirmation](images/lot5-03-confirmation-archivage.png)

*Figure 3. « Archiver » et « Supprimer » demandent une confirmation. Seules les tâches terminées ou annulées sont archivées ; un membre ne supprime que les tâches qu'il a créées.*

La même barre est disponible dans le tableur :

![Dans le tableur, la même barre de modification en masse.](images/lot5-04-tableur.png)

*Figure 4. Dans le tableur, la même barre de modification en masse.*

### Voir et gérer les dépendances dans le Gantt

1. Passez la disposition du projet en **chronologie** (Gantt) : les dépendances sont des flèches entre les barres ; une dépendance non respectée est en rouge pointillé.

![Gantt](images/lot5-05-gantt-dependances.png)

*Figure 5. Gantt : les dépendances « bloque », « commence avant » et « finit avant » sont des flèches entre les barres ; en rouge pointillé, une tâche qui commence avant la fin de celle qui la bloque.*

2. Cliquez sur une flèche : une bulle explique la contrainte (par exemple, la recette commence avant la fin de l'intégration qui la bloque) et propose **Supprimer la dépendance**. Déplacez ou étirez une barre : le contrôle se refait aussitôt.

![Un clic sur une flèche explique la contrainte (ici](images/lot5-06-dependance-non-respectee.png)

*Figure 6. Un clic sur une flèche explique la contrainte (ici : la recette commence avant la fin de l'intégration) et permet de supprimer la dépendance. Le contrôle se refait en direct quand on déplace une barre.*

3. Pour créer une dépendance, tirez la poignée ronde au bout d'une barre jusqu'à la tâche qu'elle bloque. Une boucle est refusée.

![Pour créer une dépendance, on tire la poignée au bout d'une barre jusqu'à la tâche qu'elle bloque](images/lot5-07-tirer-une-dependance.png)

*Figure 7. Pour créer une dépendance, on tire la poignée au bout d'une barre jusqu'à la tâche qu'elle bloque. Une boucle (A bloque B qui bloque A) est refusée.*

## Qui peut faire quoi

| Action | Rôles du projet¹ |
| --- | --- |
| Modifier, archiver en masse ; créer, supprimer une dépendance | Administrateur, membre |
| Supprimer en masse | Administrateur : toutes ; membre : celles qu'il a créées |
| Voir le graphe des dépendances | Administrateur, membre |

¹ Comme dans Plane : rôle du projet, ou administrateur de l'espace membre du projet. Les invités voient le Gantt de Plane sans les flèches ; la barre leur indique qu'ils ne peuvent pas modifier.

## Utiliser par l'API

Toutes les routes acceptent la clé d'API (`X-API-Key`). Erreurs métier : 400 `{"error": "message"}` (403 droits, 404 introuvable).

### Routes propres à Altitude

Préfixe : `/api/plus/bulk/workspaces/<slug>/projects/<id>/`.

| Méthode | Chemin | Droits | Corps / rôle |
| --- | --- | --- | --- |
| POST | `issues/bulk-update/` | Admin, membre | `{"issue_ids": [...], "set": {"state_id": "…", "priority": "high", "target_date": null}, "add": {"label_ids": [...]}, "remove": {"assignee_ids": [...]}, "all_or_none": false}` |
| POST | `issues/bulk-archive/` | Admin, membre | `{"issue_ids": [...], "all_or_none": false}` — terminées ou annulées seulement |
| POST | `issues/bulk-delete/` | Admin, membre (les siennes) | `{"issue_ids": [...], "all_or_none": false}` |
| GET | `dependencies/?conflicts_only=true` | Admin, membre | Dépendances touchant le projet : `predecessor`, `successor`, `kind`, `conflict`, `message` ; `conflict_count` |
| POST | `issues/<id>/dependencies/` | Admin, membre | `{"relation_type": "blocking", "work_item_ids": [...]}` |
| DELETE | `issues/<id>/dependencies/<id de l'autre>/` | Admin, membre | Supprime la dépendance entre les deux tâches |

`set` accepte : `name`, `state_id`, `priority` (`urgent`, `high`, `medium`, `low`, `none`), `start_date`, `target_date` (AAAA-MM-JJ, `null` efface), `estimate_point`, `parent_id`, `cycle_id` (`null` retire du cycle), et les listes complètes `assignee_ids`, `label_ids`, `module_ids` (remplacement). `add` / `remove` : ces trois listes. Au plus 500 tâches. Réponse : une ligne par tâche (`updated`, `unchanged`, `archived`, `deleted` ou `failed` avec le motif), plus `succeeded` et `failed` ; avec `all_or_none`, le premier refus annule tout.

L'action en masse du front de Plane (`api/workspaces/<slug>/projects/<id>/bulk-operation-issues/`) est aussi servie.

### Routes compatibles avec le SDK `plane-sdk`

| Méthode | Chemin | SDK / outil MCP officiel |
| --- | --- | --- |
| GET, POST | `api/v1/workspaces/<slug>/projects/<id>/work-items/<id>/dependencies/` | `client.work_items.dependencies.list/create` ; `workitem_relation` list/create |
| DELETE | `…/work-items/<id>/dependencies/<id de l'autre>/` | `dependencies.remove` ; `workitem_relation` delete (`is_dependency=true`) |
| GET, POST | `api/v1/…/work-items/<id>/work-item-relations/` | `client.work_items.custom_relations.list` (« relates_to » et « duplicate » de Plane) ; création refusée avec explication |
| DELETE | `…/work-item-relations/<id de l'autre>/` | `custom_relations.remove` ; `workitem_relation` delete (`is_dependency=false`) |
| GET | `api/v1/workspaces/<slug>/work-item-relation-definitions/` | Liste vide (pas de types personnalisés) |
| GET, POST | `api/v2/workspaces/<slug>/projects/<id>/work-items/<id>/dependencies/` | `client.v2.workspaces.projects.work_items.dependencies.list/create` |
| DELETE | `api/v2/…/work-items/<id>/dependencies/<id de l'autre>/` | `…dependencies.delete` |
| POST | `api/v2/workspaces/<slug>/projects/<id>/work-items/bulk-update/` | `…work_items.bulk_update` : `{"items": [{"id": …, champs}], "all_or_none": false}` |
| POST | `api/v2/…/work-items/bulk-delete/` | `…work_items.bulk_delete` : `{"ids": [...], "all_or_none": false}` |

En v2, au plus 50 éléments par appel ; les listes **remplacent** (comme un PATCH). `relation_type` se lit depuis la tâche de l'URL : `blocking`, `blocked_by`, `start_before`, `start_after`, `finish_before`, `finish_after`. Les dépendances sont enregistrées comme les relations de Plane (visibles dans le détail de la tâche).

## Utiliser par le MCP

| Besoin | Outil | Actions |
| --- | --- | --- |
| Lister, créer, supprimer une dépendance | **`workitem_relation`** (officiel) | `list`, `create` (`relation_type`), `delete` (`is_dependency`), `list_definitions` |
| Modifier, archiver, supprimer des tâches en masse | `plus_work` | `bulk_update` (`changes`, `add`, `remove` en JSON, `all_or_none`), `bulk_archive`, `bulk_delete` |
| Dépendances d'un projet et conflits de dates | `plus_work` | `dependency_graph` (`conflicts_only`) |

## Limites connues

- **La barre agit projet par projet** : dans une vue qui mélange plusieurs projets, seuls la priorité, les dates, l'archivage et la suppression sont proposés.
- **Le Gantt ne dessine que les barres datées et affichées** : une dépendance vers une tâche d'un autre projet, sans dates ou pas encore chargée n'a pas de flèche ; elle reste visible par l'API (`dependency_graph`).
- **Tirer une dépendance crée toujours « bloque »** ; « commence avant » et « finit avant » se créent par l'API ou le MCP.
- **Pas de décalage automatique des tâches suivantes** quand on déplace une barre : la dépendance non respectée est signalée, à chacun de décaler.
- **Pas de relations personnalisées** (types définis par l'espace).
- Le détail d'une tâche déjà ouverte n'est pas rafraîchi quand on crée une dépendance depuis le Gantt (il l'est en rouvrant la tâche).
- Les libellés de l'activité restent ceux de Plane (en anglais) ; textes d'Altitude en français uniquement.
