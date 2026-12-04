# Lot 4 — Pilotage des projets

Donner un état à chaque projet (planifié, en cours, en pause…), voir un projet ou un module d'un seul coup d'œil, publier des mises à jour de statut (en bonne voie, à risque, en retard) et suivre des jalons.

> Application à activer : `plane_plus.pilotage` (voir [Mise en route](Mise-en-route)).

## Ce que vous pouvez faire

| # | Fonctionnalité | Où la trouver | Ce qu'elle fait |
| --- | --- | --- | --- |
| 1.15 | États de projet | Liste des projets (pastille sur chaque carte, bouton « État ») ; vue d'ensemble du projet (Propriétés > État) | Chaque projet a un état choisi parmi ceux de l'espace. À la première consultation, l'espace reçoit cinq états : Planifié, **En cours** (par défaut), En pause, Terminé, Annulé. Les administrateurs de l'espace les renomment, les recolorent, en ajoutent (« Gérer les états » dans le filtre) et changent l'état par défaut. Chaque état appartient à un groupe fixe (planifié, en cours, en pause, terminé, annulé) qui dit ce qu'il veut dire. Un projet sans état choisi est dans l'état par défaut ; supprimer un état y renvoie ses projets. Le bouton « État » filtre la liste des projets (plusieurs états cochés possibles). |
| 1.12 | Vue d'ensemble du projet | Navigation du projet > **Vue d'ensemble** | Une page : état, santé (statut de la dernière mise à jour), responsable, date de début et date cible (modifiables par un administrateur du projet), avancement des tâches par groupe d'état (tâches annulées exclues du pourcentage), cycle en cours (ou prochain cycle) avec son avancement, modules par statut, jalons, fil des mises à jour, membres et leur rôle. |
| 1.13 | Vue d'ensemble du module | Menu « … » d'un module > **Vue d'ensemble** | Statut, santé (dernière mise à jour du module), responsable, membres, dates, avancement par groupe d'état, tâches par personne (terminées / total, plus « Sans responsable »), fil des mises à jour du module. |
| 1.16 | Mises à jour | Vue d'ensemble du projet ; vue d'ensemble du module ; menu « … » d'un module ou d'un cycle > **Mises à jour** | Une mise à jour = un statut (**en bonne voie**, **à risque**, **en retard**), un texte, un auteur, une date ; sur le projet, un cycle ou un module. Le fil du projet montre tout (une étiquette signale celles d'un cycle ou d'un module). Commentaires sous chaque mise à jour. L'auteur modifie sa mise à jour (marquée « modifiée ») ; l'auteur ou un administrateur du projet supprime une mise à jour ou un commentaire. Désactivable par projet. |
| 1.17 | Jalons | Vue d'ensemble du projet > **Jalons** | Un jalon : nom, date cible, tâches rattachées. Avancement = tâches terminées / tâches non annulées ; « En retard » si la date est passée et le jalon pas atteint ; « Atteint » à 100 %. « Ajouter des tâches » ouvre la recherche de tâches de Plane ; une tâche appartient à **un seul** jalon (la rattacher ailleurs la déplace). Supprimer un jalon ne supprime pas ses tâches. |

## Pas à pas

### Filtrer les projets par état

1. Ouvrez la liste des **Projets** : chaque carte montre l'état du projet.
2. Le bouton **État** affiche le nombre de projets de chaque état ; cochez un ou plusieurs états pour filtrer la liste.

![Liste des projets](images/lot4-01-liste-projets-etats.png)

*Figure 1. Liste des projets : chaque carte montre l'état du projet (En cours, Planifié…). Le bouton « État » filtre la liste ; le nombre de projets de chaque état est affiché.*

### Gérer les états de projet (administrateurs de l'espace)

1. Dans le filtre **État**, cliquez sur **Gérer les états**.
2. Pour chaque état : nom, couleur, groupe et état par défaut ; **Supprimer** renvoie ses projets à l'état par défaut.
3. Ajoutez un état en bas de la liste (par exemple « En recette », groupe « En cours »).

![États de projet de l'espace (administrateurs, depuis le filtre « État »)](images/lot4-02-gerer-etats.png)

*Figure 2. États de projet de l'espace (administrateurs, depuis le filtre « État ») : nom, couleur, groupe et état par défaut. On peut en ajouter, par exemple « En recette ».*

### Voir un projet d'un coup d'œil

1. Dans la navigation du projet, cliquez sur **Vue d'ensemble**.
2. La page montre l'avancement des tâches, le cycle en cours, les jalons et les mises à jour ; à droite, l'état, la santé, le responsable, les dates et les membres. Un administrateur du projet change l'état et les dates directement dans **Propriétés**.

![Vue d'ensemble d'un projet (entrée « Vue d'ensemble » de la navigation du projet)](images/lot4-03-vue-ensemble-projet.png)

*Figure 3. Vue d'ensemble d'un projet (entrée « Vue d'ensemble » de la navigation du projet) : avancement des tâches par groupe d'état, cycle en cours, jalons, mises à jour ; à droite l'état, la santé (statut de la dernière mise à jour), le responsable, les dates et les membres.*

### Suivre des jalons

1. Dans la vue d'ensemble, section **Jalons**, cliquez sur **Nouveau jalon** (nom et date cible).
2. **Ajouter des tâches** ouvre la recherche de tâches de Plane ; un clic sur le nom du jalon déplie ses tâches (chacune peut être retirée).
3. L'avancement se met à jour avec l'état des tâches ; un jalon dont la date est passée est marqué « En retard ».

![Jalons](images/lot4-04-jalons.png)

*Figure 4. Jalons : date cible, avancement de leurs tâches, « En retard » si la date est passée. Un clic sur le nom déplie les tâches rattachées ; « Ajouter des tâches » ouvre la recherche de tâches de Plane.*

### Publier une mise à jour

1. Dans la vue d'ensemble, section **Mises à jour**, choisissez un statut (**En bonne voie**, **À risque**, **En retard**) et écrivez où en est le projet.
2. **Publier la mise à jour** : elle prend place dans le fil, avec son auteur et sa date ; chacun peut la commenter. La plus récente donne la « santé » du projet.

![Mises à jour](images/lot4-05-mises-a-jour.png)

*Figure 5. Mises à jour : chaque publication a un statut (en bonne voie, à risque, en retard), un auteur, une date et ses commentaires. Celles d'un cycle ou d'un module sont repérées par une étiquette.*

### Voir un module d'un coup d'œil

Ouvrez le menu **« … »** d'un module > **Vue d'ensemble** : statut, santé, avancement, tâches par personne et mises à jour propres au module.

![Vue d'ensemble d'un module (menu « … » du module > Vue d'ensemble)](images/lot4-06-vue-ensemble-module.png)

*Figure 6. Vue d'ensemble d'un module (menu « … » du module > Vue d'ensemble) : statut, santé, avancement, tâches par personne et mises à jour propres au module.*

Le même menu propose aussi **Mises à jour** ; celui d'un cycle aussi.

![Menu « … » d'un module](images/lot4-07-menu-module.png)

*Figure 7. Menu « … » d'un module : « Vue d'ensemble » et « Mises à jour ». Le menu d'un cycle propose aussi « Mises à jour ».*

## Qui peut faire quoi

| Action | Qui |
| --- | --- |
| Voir les états de projet, l'état et les dates des projets | Membres et invités de l'espace (projets qu'ils voient) |
| Créer, modifier, supprimer un état ; choisir l'état par défaut | Administrateurs de l'espace |
| Changer l'état et les dates d'un projet ; activer ou non les mises à jour | Administrateurs du projet |
| Voir les vues d'ensemble, les jalons, les mises à jour | Administrateurs et membres du projet |
| Créer, modifier un jalon ; y rattacher des tâches | Administrateurs et membres du projet |
| Supprimer un jalon | Son auteur, un administrateur du projet |
| Publier une mise à jour, commenter | Administrateurs et membres du projet |
| Modifier une mise à jour | Son auteur seulement |
| Supprimer une mise à jour ou un commentaire | Son auteur, un administrateur du projet |

Les invités du projet n'ont pas accès à la vue d'ensemble : elle donne des comptes globaux (comme le détail d'un cycle dans Plane).

## Utiliser par l'API

Toutes les routes acceptent la clé d'API (`X-API-Key`). Erreurs métier : 400 `{"error": "message en français"}` ; objet introuvable : 404.

### Routes compatibles avec le SDK `plane-sdk` 0.3.3

Préfixe : `/api/v1/workspaces/<slug>/`. Plane open source ne sert aucun de ces chemins.

| Méthode | Chemin | Droits / effet |
| --- | --- | --- |
| GET / POST | `project-states/` | Liste (avec `project_count`) / crée `{"name", "group"?, "color"?, "default"?, "description"?, "sequence"?}` (admin de l'espace) |
| GET / PATCH / DELETE | `project-states/<state_id>/` | PATCH : mêmes champs (`"default": true` en fait l'état par défaut). DELETE refusé pour l'état par défaut |
| GET / PATCH | `projects/<project_id>/features/` | Fonctions du projet ; PATCH (admin du projet) : `{"project_updates": false}` désactive les mises à jour. `epics`, `work_item_types`, `workflows`, `parallel_cycles` : toujours `false` |
| GET / POST | `projects/<project_id>/milestones/` | Jalons paginés / crée `{"title", "target_date"?: "AAAA-MM-JJ", "description"?}` |
| GET / PATCH / DELETE | `projects/<project_id>/milestones/<milestone_id>/` | Réponse avec `progress`, `is_overdue` |
| GET / POST / DELETE | `projects/<project_id>/milestones/<id>/work-items/` | Tâches du jalon / rattache / détache : `{"issues": ["<id>", …]}` |

### Routes propres à Altitude

Préfixe : `/api/plus/pilotage/workspaces/<slug>/`.

| Méthode | Chemin | Rôle |
| --- | --- | --- |
| GET / POST, … | `project-states/`, `project-states/<id>/` | Comme en v1 |
| GET | `projects-pilotage/?state_id=&group=` | État et dates de chaque projet visible |
| GET / PATCH | `projects/<id>/pilotage/` | État et dates d'un projet. PATCH (admin du projet) : `{"state_id", "start_date", "target_date", "updates_enabled"}` (`null` ou `""` efface) |
| GET | `projects/<id>/overview/` | Vue d'ensemble du projet |
| GET | `projects/<id>/modules/<module_id>/overview/` | Vue d'ensemble du module |
| … | `projects/<id>/milestones/…` | Comme en v1 |
| GET / POST | `projects/<id>/updates/?cycle_id=&module_id=&scope=project&limit=` | Fil (le plus récent d'abord, 50 par défaut, 200 au plus) / publie `{"status": "on_track"\|"at_risk"\|"off_track", "description", "cycle_id"? ou "module_id"?}` |
| GET / PATCH / DELETE | `projects/<id>/updates/<update_id>/` | PATCH (auteur) : `{"status"?, "description"?}` |
| GET / POST | `projects/<id>/updates/<update_id>/comments/` | Commentaires / ajoute `{"description"}` |
| DELETE | `projects/<id>/updates/<update_id>/comments/<id>/` | Auteur ou admin du projet |

## Utiliser par le MCP

- **Outil officiel `milestone`** : `list`, `retrieve`, `create`, `update`, `delete`, `list_workitems`, `manage_workitems`.
- **Outil officiel `project`** : `get_features` et `update_features` (`project_updates`).
- **Outil `plus_project`** : `states`, `state_create`, `state_update`, `state_delete`, `projects`, `project_set`, `overview` (projet, ou module avec `module_id`), `updates`, `update_post`, `update_edit`, `update_delete`, `comments`, `comment_add`, `comment_delete`.

Exemple : `plus_project` avec `{"action": "update_post", "project_id": "<projet>", "status": "at_risk", "text": "Le prestataire a décalé sa livraison"}`.

## Limites connues

- **Jalons absents du Gantt** : la vue chronologique de Plane n'a pas de point d'extension ; les jalons sont dans la vue d'ensemble seulement.
- **Texte brut** pour les mises à jour et les commentaires (pas l'éditeur riche de Plane, ni mentions, ni réactions).
- **Pas de notification** à la publication d'une mise à jour.
- **L'état d'un projet se choisit dans sa vue d'ensemble**, pas depuis la carte de la liste (la carte est un lien).
- **Le filtre par état** n'est pas enregistré dans les filtres de Plane (il se perd au rechargement de la page).
- **Pas de vue d'ensemble pour les invités** du projet.
- Textes en français uniquement (voir [Mise en route](Mise-en-route#limites-communes-à-tous-les-lots)).
