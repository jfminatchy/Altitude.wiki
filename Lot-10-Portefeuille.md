# Lot 10 — Portefeuille

Piloter plusieurs projets à la fois : des **équipes** qui regroupent personnes et projets, des **initiatives** qui suivent un objectif sur plusieurs projets, des **tableaux de bord** à widgets et des **versions** (releases) avec leur liste de changements et leurs notes.

> Application à activer : `plane_plus.portfolio` (voir [Mise en route](Mise-en-route)).

Règle commune : une personne ne voit les comptes et les tâches que des projets dont elle est membre actif ; un projet rattaché à une équipe, une initiative, un tableau ou une version qu'elle ne voit pas reste invisible pour elle (avancement compris).

## Ce que vous pouvez faire

| # | Fonctionnalité | Où la trouver | Ce qu'elle fait |
| --- | --- | --- | --- |
| 2.7 | Équipes (teamspaces) | Barre latérale > **Équipes** | Une équipe : nom, description, responsable, membres, projets. Sa page : avancement de l'équipe et de chaque projet, **cycles en cours** des projets, **charge des membres** (tâches ouvertes, en cours, en retard, terminées sur 30 jours), **tâches ouvertes** assignées aux membres dans les projets de l'équipe (les plus urgentes d'abord, 50 au plus), nombre de tâches en retard. Le responsable est toujours membre et ne peut pas être retiré (changer d'abord de responsable). |
| 1.19 | Initiatives | Barre latérale > **Initiatives** | Un objectif qui regroupe des **projets** et des **tâches** de n'importe quel projet (Plane Community n'a pas d'épopées). Responsable, dates de début et de fin, état (Brouillon, Planifiée, En cours, Terminée, Clôturée), étiquettes d'initiative. **Avancement agrégé** = tâches des projets + tâches rattachées, sans doublon, annulées exclues du pourcentage ; avancement par projet. **Mises à jour** (en bonne voie / à risque / en retard + texte) : la dernière donne la « santé ». |
| 2.8 | Tableaux de bord à widgets | Barre latérale > **Tableaux de bord** | Un tableau = une grille de 12 colonnes de widgets. **Portée** : projets choisis et/ou projets d'une **équipe** (aucun = tous vos projets), filtres (priorités ; par l'API, bien d'autres). **Partage** : public (tout l'espace), privé, ou partagé avec des membres choisis ; seul le propriétaire le modifie ; « Copier » en fait une copie à soi. Widgets : compteurs (ouvertes, terminées, en cours, échéance cette semaine / aujourd'hui, bloquées), répartitions en barres / anneau / camembert / courbe par groupe d'état, état, priorité, responsable, étiquette, projet, cycle, module, auteur ou date, avec un second regroupement (empilé), **avancement des cycles**, **listes de tâches** (en retard, échéance cette semaine, ouvertes, mes tâches), statistiques, **temps passé** ([lot 3](Lot-3-Temps-passe)) et **mises à jour des projets** ([lot 4](Lot-4-Pilotage-des-projets)). |
| 1.20 | Versions (releases) | Barre latérale > **Versions** | Une version : nom, état (À venir, Publiée, Annulée), date de version, date cible, **numéro** (`v1.0.0`, tag git, commit), « dernière version » (une seule par espace), préversion, responsable, **étiquettes**, **projets** (un ou plusieurs ; rattacher une tâche ajoute son projet), **tâches incluses**. Sa page : avancement, **liste des changements** (livrés / restant à livrer), **notes de version** (brouillon généré depuis les tâches terminées, regroupées par étiquette, puis modifiable), liens et commentaires. Passer à « Publiée » sans date la date du jour. |

Les entrées de la barre latérale n'apparaissent que pour les administrateurs et membres de l'espace, et seulement si la fonctionnalité est activée pour l'espace (toutes le sont par défaut).

## Pas à pas

### Créer et suivre une équipe

1. Dans la barre latérale, cliquez sur **Équipes** (les entrées **Initiatives**, **Tableaux de bord** et **Versions** sont juste en dessous). La liste montre les membres, les projets et le responsable de chaque équipe ; **Nouvelle équipe** en crée une (administrateurs de l'espace).

![« Équipes », « Initiatives », « Tableaux de bord » et « Versions » dans la barre latérale](images/lot10-01-equipes.png)

*Figure 1. « Équipes », « Initiatives », « Tableaux de bord » et « Versions » dans la barre latérale. La liste des équipes : membres, projets et responsable de chacune.*

2. Ouvrez une équipe : avancement de ses projets, cycles en cours, charge de chaque membre et tâches ouvertes de l'équipe. **Modifier** change ses membres et ses projets.

![La page d'une équipe](images/lot10-02-page-equipe.png)

*Figure 2. La page d'une équipe : avancement de ses projets, cycles en cours, charge de chaque membre (tâches ouvertes, en cours, en retard, terminées sur 30 jours) et tâches ouvertes de l'équipe.*

### Suivre une initiative

1. **Initiatives** liste les initiatives de l'espace : état, responsable, dates, nombre de projets et avancement agrégé. **Nouvelle initiative** en crée une.

![Les initiatives de l'espace](images/lot10-03-initiatives.png)

*Figure 3. Les initiatives de l'espace : état, responsable, dates, nombre de projets et avancement agrégé.*

2. Ouvrez une initiative : avancement sur ses projets et ses tâches rattachées, santé, étiquettes, avancement par projet. **Ajouter des tâches** rattache des tâches de n'importe quel projet ; publiez une mise à jour (statut + texte) dans **Mises à jour**.

![Une initiative](images/lot10-04-initiative.png)

*Figure 4. Une initiative : avancement sur ses projets et ses tâches rattachées, santé (dernière mise à jour), étiquettes, avancement par projet et fil des mises à jour.*

### Construire un tableau de bord

1. **Tableaux de bord** > ouvrez ou créez un tableau. Chaque widget se **modifie** ou se **retire** ; **Copier** fait une copie à vous.

![Le tableau de bord « Pilotage du portefeuille », limité aux projets de l'équipe produit](images/lot10-05-tableau-de-bord.png)

*Figure 5. Le tableau de bord « Pilotage du portefeuille », limité aux projets de l'équipe produit : compteurs, répartition par état, par priorité, par responsable, cycles en cours, tâches en retard, temps passé et dernières mises à jour des projets.*

2. **Ajouter un widget** : choisissez le type (compteur, barres, anneau, liste de tâches, cycles, temps passé…), la présentation, le regroupement, les tâches comptées et la taille dans la grille (largeur de 1 à 12, hauteur en lignes).

![Ajouter un widget](images/lot10-06-nouveau-widget.png)

*Figure 6. Ajouter un widget : type (compteur, barres, anneau, liste de tâches, cycles, temps passé…), regroupement, tâches comptées et taille dans la grille.*

3. **Réglages et partage** : nom, visibilité (public ou privé), équipe et projets couverts, priorités retenues et personnes avec qui le partager.

![Réglages d'un tableau](images/lot10-07-reglages-tableau.png)

*Figure 7. Réglages d'un tableau : visibilité (public ou privé), équipe et projets couverts, priorités retenues et personnes avec qui le partager.*

### Préparer une version

1. **Versions** liste les versions : numéro, état (à venir, publiée, annulée ; dernière version, préversion), date, projets couverts et avancement des tâches incluses. **Nouvelle version** en crée une.

![Les versions](images/lot10-08-versions.png)

*Figure 8. Les versions : numéro, état (à venir, publiée, annulée ; dernière version, préversion), date, projets couverts et avancement des tâches incluses.*

2. Ouvrez une version : avancement, **Changements** (livrés et restant à livrer, **Ajouter des tâches**), puis **Notes de version** : **Générer un brouillon** les rédige depuis les tâches terminées, **Modifier** permet de les retoucher. Plus bas, les liens et les commentaires.

![Une version](images/lot10-09-version.png)

*Figure 9. Une version : avancement, liste des changements (livrés et restant à livrer), notes de version générées depuis les tâches terminées, liens et commentaires.*

## Qui peut faire quoi

| Action | Qui |
| --- | --- |
| Voir équipes, initiatives, versions, tableaux publics | Administrateurs et membres de l'espace (pas les invités) |
| Activer / désactiver une fonctionnalité pour l'espace | Administrateurs de l'espace |
| Créer, supprimer une équipe | Administrateurs de l'espace |
| Modifier une équipe, ses membres et projets | Son responsable, les administrateurs de l'espace |
| Créer, modifier une initiative, y rattacher projets, tâches, étiquettes ; publier une mise à jour | Administrateurs et membres |
| Supprimer une initiative | Son auteur, son responsable, les administrateurs de l'espace |
| Modifier / supprimer une mise à jour d'initiative | Modifier : l'auteur ; supprimer : l'auteur ou un administrateur de l'espace |
| Voir un tableau de bord | Son propriétaire ; tout l'espace s'il est public ; les membres avec qui il est partagé |
| Modifier un tableau, ses widgets, son partage | Son propriétaire |
| Supprimer un tableau | Son propriétaire, les administrateurs de l'espace |
| Copier un tableau | Toute personne qui le voit (la copie est à elle, sans le partage) |
| Créer, modifier une version, ses tâches, étiquettes, notes ; commenter ; ajouter un lien | Administrateurs et membres |
| Supprimer une version, un numéro, une étiquette, un lien, un commentaire | Son auteur, les administrateurs de l'espace (le texte d'un commentaire : son auteur seulement) |

## Utiliser par l'API

Toutes les routes acceptent la clé d'API (`X-API-Key`). Erreurs métier : 400 `{"error": "…", "detail": "…"}` ; objet introuvable ou fonctionnalité désactivée : 404.

### Routes compatibles avec le SDK `plane-sdk` 0.3.3

Chemins sous `/api/v1/workspaces/<slug>/` et/ou `/api/v2/workspaces/<slug>/` ; Plane open source ne les sert pas. Les réponses portent les champs des modèles v1 **et** v2. Listes : v1 = pagination par curseur de Plane ; v2 = pagination par décalage, ou par curseur avec `?paginate=cursor`, avec les filtres du SDK (`search`, `name`, `lead_id`, `state__in`, `status__in`, `is_latest`…, `order_by`). Rattachements : v1 `POST/DELETE {"project_ids" | "work_item_ids" | "label_ids" | "member_ids": [...]}` ; v2 `POST {"add": [...], "remove": [...]}`.

| Méthode | Chemin | v1 | v2 | Remarques |
| --- | --- | :-: | :-: | --- |
| GET / PATCH | `features/` | ✔ | | Fonctionnalités de l'espace ; PATCH (admin) : `teams`, `initiatives`, `releases`, `dashboards` |
| GET / POST | `teamspaces/` | ✔ | ✔ | `{"name", "description_html"?, "lead"/"lead_id"?, "member_ids"?, "project_ids"?}` (admin de l'espace) |
| GET / PATCH / DELETE | `teamspaces/<id>/` | ✔ | ✔ | PATCH : responsable ou admin ; `member_ids` / `project_ids` remplacent la liste |
| GET / POST / DELETE | `teamspaces/<id>/members/`, `…/projects/` | ✔ | | |
| GET / POST | `initiatives/` | ✔ | ✔ | `{"name", "description_html"?, "start_date"?, "end_date"?, "state"?, "lead"/"lead_id"?, "project_ids"?, "label_ids"?}` |
| GET / PATCH / DELETE | `initiatives/<id>/` | ✔ | ✔ | |
| GET / POST / DELETE | `initiatives/<id>/projects/`, `…/work-items/`, `…/labels/` | ✔ | ✔ (POST) | |
| GET / POST | `initiatives/<id>/epics/` | ✔ | | Liste vide ; création refusée (pas d'épopées) |
| GET / POST / PATCH / DELETE | `initiatives/labels/`, `initiatives/labels/<id>/` | ✔ | ✔ | Catalogue d'étiquettes d'initiative |
| GET / POST | `dashboards/` | | ✔ | `{"name", "access"?: 0\|1, "project_ids"?, "filters"?, "pql_filters"?: {"stripped": "<PQL>"}}` + `teamspace_id`, `shared_member_ids` |
| GET / PATCH / DELETE | `dashboards/<id>/` | | ✔ | Réponse avec `can_edit`, `teamspace_id`, `shared_member_ids` |
| POST | `dashboards/<id>/copy/` | | ✔ | Nom par défaut « <nom> (copie) » |
| GET | `dashboards/widget-types/` | | ✔ | Types de widgets et disponibilité |
| GET / POST / PATCH / DELETE | `dashboards/<id>/widgets/`, `…/widgets/<id>/` | | ✔ | Un widget qui ne peut rien afficher est refusé (400) ; `null` efface un axe |
| GET | `dashboards/<id>/widgets/<id>/chart/?page=` | | ✔ | Données calculées du widget |
| GET | `dashboards/<id>/widgets/charts/?widget_ids=` | | ✔ | Plusieurs widgets d'un coup (50 au plus) |
| GET / POST / PATCH / DELETE | `releases/`, `releases/<id>/` | ✔ | ✔ | `{"name", "status"?, "description_html"?, "release_date"?, "target_date"?, "is_latest"?, "is_prerelease"?, "lead"/"lead_id"?, "tag"/"tag_id"?}` + `project_ids`, `label_ids` |
| GET / PATCH | `releases/<id>/changelog/` | ✔ | ✔ | Notes de version |
| GET / POST / DELETE | `releases/<id>/work-items/`, `releases/<id>/labels/` | ✔ | ✔ (POST) | |
| GET / POST / PATCH / DELETE | `releases/<id>/comments/…`, `releases/<id>/links/…` | ✔ | ✔ | Commentaires `{"comment_html", "parent_id"?, "is_resolved"?}` ; liens `{"url", "title"?}` |
| GET / POST / PATCH / DELETE | `releases/tags/…` (par identifiant ou `version:v1.0.0`), `releases/labels/…` | ✔ | ✔ | Numéro unique dans l'espace |

**Types de widgets calculés** : `NUMBER`, `BAR_CHART`, `LINE_CHART`, `AREA_CHART`, `PIE_CHART`, `DONUT_CHART` (axes `STATE_GROUPS`, `STATES`, `PRIORITY`, `ASSIGNEES`, `LABELS`, `PROJECTS`, `CYCLES`, `MODULES`, `CREATED_BY`, et dates `CREATED_AT`, `START_DATE`, `TARGET_DATE`, `COMPLETED_AT` regroupées par jour, semaine, mois ou année), `WORK_ITEMS_TABLE` (`open`, `overdue`, `due_this_week`, `all`) et `ASSIGNED_WORK_ITEMS_TABLE`, `WORK_ITEMS_STATISTICS`, `CYCLE_PROGRESS_BAR` et `ACTIVE_CYCLE_PROGRESS_BAR`, plus deux types d'Altitude : `PLUS_TIME_SPENT` (temps passé par personne ou par projet sur N jours) et `PLUS_PROJECT_UPDATES` (dernières mises à jour des projets).

**Filtres** : objet `filters` (`priority`, `state_group`, `state_id`, `assignee_id`, `label_id`, `project_id`, `cycle_id`, `module_id`, `created_by_id`, avec ou sans `__in` ; `is_overdue`, `target_date__lt/__gte/__lte`, `start_date__gte/__lte`), et un sous-ensemble du langage **PQL** : clauses reliées par `AND` ; champs `priority`, `stateGroup`, `state`, `label`, `assignee`, `project`, `cycle`, `module`, `createdBy`, `title` (`~`), `dueDate`, `startDate` ; opérateurs `=`, `!=`, `IN`, `NOT IN`, `~`, `<`, `<=`, `>`, `>=` ; fonctions `currentUser()`, `openStates()`, `closedStates()`, `activeCycle()`, `today()`, `isOverdue()`. Le reste est refusé avec un message qui dit ce qui est pris en charge.

### Routes propres à Altitude

Préfixe : `/api/plus/portfolio/workspaces/<slug>/` : mêmes routes que ci-dessus, plus :

| Méthode | Chemin | Rôle |
| --- | --- | --- |
| GET | `teamspaces/<id>/overview/` | Page d'une équipe : projets, avancement, cycles, charge, tâches, retards |
| GET | `initiatives/<id>/overview/` | Page d'une initiative : avancement, projets, tâches, santé, dernière mise à jour |
| GET / POST | `initiatives/<id>/updates/` | Fil / publie `{"status": "on_track"\|"at_risk"\|"off_track", "description"}` |
| PATCH / DELETE | `initiatives/<id>/updates/<id>/` | Auteur (supprimer : auteur ou admin) |
| GET | `releases/<id>/work-items/` | Liste des changements |
| POST | `releases/<id>/changelog/` | Brouillon des notes de version (rien n'est enregistré) |

## Utiliser par le MCP

- **Outils officiels**, qui fonctionnent tels quels : `initiative` (initiatives, projets, tâches), `dashboard` (tableaux et widgets), `release` (versions, notes, tâches), `release_label`, `release_tag`, `workspace` (`get_features`, `update_features`).
- **Outil `plus_project`** : `team_list`, `team_get` (page d'équipe), `team_create`, `team_update`, `team_delete` (aucun outil officiel pour les équipes), `initiative_overview`, `initiative_update_post`, `dashboard_share` (membres, équipe), `release_changes`, `release_notes_draft`, `release_set_projects`, `release_comment`, `release_link`.

Exemple : `dashboard` avec `{"action": "create_widget", "dashboard_id": "<id>", "name": "Par priorité", "chart_type": "BAR_CHART", "chart_model": "BASIC", "x_axis_property": "PRIORITY", "y_axis_metric": "WORK_ITEM_COUNT", "pql": "stateGroup IN openStates()"}`.

## Limites connues

- **Pas d'épopées** (Plane Community) : une initiative regroupe des projets et des tâches.
- **PQL partiel** : seulement les clauses reliées par `AND` et les champs listés plus haut.
- **Graphiques dessinés simplement** (barres, anneau, courbe), sans infobulles riches ; positions et tailles des widgets réglées dans la fenêtre du widget (pas de glisser-déposer sur la grille).
- **Types de widgets de la version payante non calculés** (`TABLE_CHART`, `WORK_ITEM_TYPE_PROGRESS`, `WORK_ITEMS_SMART_*`, `INTAKE_*`) ni la mesure en points d'estimation.
- **Pas de lien public** pour un tableau de bord.
- **Notes de version et descriptions en texte simple** dans l'interface (« ## » pour un titre, « - » pour une liste), pas l'éditeur riche de Plane ; l'API accepte du HTML (nettoyé).
- **Pas de notification** (mise à jour d'initiative, commentaire de version).
- **Filtres de l'interface limités** aux projets, à l'équipe et aux priorités ; les autres filtres passent par l'API ou le MCP.
- Textes en français uniquement (voir [Mise en route](Mise-en-route#limites-communes-à-tous-les-lots)).
