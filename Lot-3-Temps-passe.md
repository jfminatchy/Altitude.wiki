# Lot 3 — Temps passé

Saisir le temps passé sur les tâches, le retrouver dans une feuille de temps hebdomadaire, faire valider ses semaines par les administrateurs du projet et exporter les temps en CSV ou en Excel.

> Applications à activer : `plane_plus.worklogs` et `plane_plus.exports` (la file d'export, réutilisée par les lots 8 et 11). Voir [Mise en route](Mise-en-route).

## Ce que vous pouvez faire

| # | Fonctionnalité | Où la trouver | Ce qu'elle fait |
| --- | --- | --- | --- |
| 3.1 | Suivi du temps | Détail d'une tâche (page et aperçu) > Propriétés > **Temps passé** | La ligne affiche le total de la tâche. Un clic ouvre la saisie : durée libre (« 1h30 », « 45 min », « 1,5 » = 1 h 30, « 90 »), date (aujourd'hui par défaut, jamais dans le futur), description. Chaque saisie se modifie ou se supprime par son auteur, ou par un administrateur du projet. Une journée ne peut pas dépasser 24 h pour une personne (tous projets confondus). |
| 3.1 | Feuilles de temps | Barre latérale > **Temps passé** : onglets **Mon temps** et **Par projet** | **Mon temps** : la semaine (lundi → dimanche), une ligne par tâche, un total par jour, navigation de semaine en semaine. **Par projet** (administrateurs du projet) : une ligne par personne, avec l'état de validation de sa semaine. |
| 3.2 | Validation des feuilles de temps | **Mon temps** (soumettre, retirer) et onglet **Validation** (administrateurs) | Une personne soumet sa semaine, en entier ou projet par projet. Un administrateur du projet la valide ou la refuse ; le refus demande un motif, que la personne voit. Une semaine **soumise ou validée** n'est plus modifiable ; une semaine soumise peut être **retirée** tant qu'elle n'est pas traitée ; une semaine **refusée** redevient modifiable et se resoumet. Un administrateur peut **rouvrir** une semaine validée. Toutes les décisions sont gardées (historique visible dans le détail). |
| 3.6 | Exports avancés | Onglet **Exports** de la page Temps passé | Deux exports, en CSV (point-virgule, UTF-8 avec BOM pour Excel) ou XLSX : **Temps passés** (une ligne par saisie : date, semaine, projet, tâche, personne, durée en minutes et en heures, description, état de validation) et **Tâches avec leurs temps** (une ligne par tâche : état, priorité, responsables, dates, temps total, nombre de saisies et de personnes, dernière saisie ; tâches sans temps en option). Filtres : projets, période (et personnes par l'API). Le fichier est produit en arrière-plan puis téléchargeable 7 jours. |

### Qui voit quoi

| Donnée | Administrateur du projet¹ | Membre du projet | Invité |
| --- | --- | --- | --- |
| Saisies d'une tâche | Toutes | Toutes | Non |
| Saisir du temps | Pour soi ou pour un membre (API) | Pour soi | Non |
| Modifier, supprimer une saisie | Toutes (semaine non verrouillée) | Les siennes | Non |
| Feuille de temps d'une personne, exports | Tous les temps du projet | Les siens seulement | Non |
| Feuille de temps du projet, file de validation, décisions | Oui | Non | Non |

¹ Comme dans Plane : rôle administrateur du projet, ou administrateur de l'espace membre du projet.

**Pas d'auto-validation** : un administrateur ne peut pas valider ou refuser sa propre semaine s'il existe un autre administrateur du projet (il le peut s'il est le seul).

## Pas à pas

### Saisir du temps sur une tâche

1. Ouvrez une tâche : la propriété **Temps passé** affiche le total déjà saisi.

![Détail d'une tâche](images/lot3-01-tache-temps-passe.png)

*Figure 1. Détail d'une tâche : la propriété « Temps passé » affiche le total saisi.*

2. Cliquez dessus : la fenêtre de saisie s'ouvre.
3. Indiquez la durée (« 1h30 », « 45 min », « 1,5 »…), la date et une description, puis **Ajouter**.
4. La liste en dessous montre les saisies de la tâche ; chacune se modifie ou se supprime tant que sa semaine n'est pas soumise.

![Saisie du temps passé](images/lot3-02-saisie-du-temps.png)

*Figure 2. Saisie du temps passé : durée libre (1h30, 45 min, 1,5), date et description ; chaque saisie peut être modifiée ou supprimée tant que sa semaine n'est pas soumise.*

### Consulter et soumettre sa semaine

1. Dans la barre latérale, ouvrez **Temps passé**, onglet **Mon temps** : une ligne par tâche, un total par jour. Passez d'une semaine à l'autre avec **Précédente** / **Suivante**.
2. Dans **Validation par projet**, cliquez sur **Soumettre** pour un projet, ou sur **Soumettre la semaine** pour tout soumettre. Tant que personne ne l'a traitée, une semaine soumise peut être retirée.

![« Temps passé » dans la barre latérale](images/lot3-03-mon-temps.png)

*Figure 3. « Temps passé » dans la barre latérale : la feuille de temps de la semaine, une ligne par tâche, un total par jour.*

### Suivre le temps d'un projet (administrateurs)

L'onglet **Par projet** montre, pour la semaine et le projet choisis, le temps de chaque personne jour par jour et l'état de validation de sa semaine.

![Vue par projet (administrateurs)](images/lot3-04-feuille-du-projet.png)

*Figure 4. Vue par projet (administrateurs) : le temps de chaque personne sur la semaine et l'état de sa validation.*

### Valider ou refuser une semaine (administrateurs)

1. Onglet **Validation** : les semaines **en attente** sont listées, avec le détail des saisies et l'historique des décisions.
2. Cliquez sur **Valider**, ou sur **Refuser**.

![Validation des feuilles de temps](images/lot3-05-validation.png)

*Figure 5. Validation des feuilles de temps : chaque semaine soumise se valide ou se refuse ; le détail montre les saisies et l'historique des décisions.*

3. Un refus demande un motif : la personne le verra et pourra corriger puis resoumettre sa semaine.

![Refuser une semaine demande un motif, que la personne verra.](images/lot3-06-refus-avec-motif.png)

*Figure 6. Refuser une semaine demande un motif, que la personne verra.*

4. Les filtres **Validées**, **Refusées** et **Toutes** retrouvent les décisions passées ; une semaine refusée garde son motif.

![Historique](images/lot3-07-semaines-refusees.png)

*Figure 7. Historique : les semaines refusées gardent leur motif.*

### Exporter les temps

1. Onglet **Exports** : choisissez **Temps passés** (une ligne par saisie) ou **Tâches avec leurs temps** (une ligne par tâche).
2. Choisissez la période, les projets (aucun = tous ceux auxquels vous avez accès) et le format (CSV ou Excel).
3. **Lancer l'export** : le fichier est préparé en arrière-plan, puis **Télécharger** apparaît dans **Mes exports**. Il reste disponible 7 jours.

![Exports](images/lot3-08-exports.png)

*Figure 8. Exports : le fichier XLSX est produit en tâche de fond puis téléchargeable 7 jours.*

## Utiliser par l'API

Toutes les routes acceptent la clé d'API (`X-API-Key`). Erreurs métier : 400 `{"error": "message"}` ; 403 pour un refus de droits.

### Routes compatibles avec le SDK `plane-sdk`

| Méthode | Chemin | Droits | SDK / outil MCP officiel |
| --- | --- | --- | --- |
| GET, POST | `api/v1/workspaces/<slug>/projects/<id>/work-items/<id>/worklogs/` (et `issues/<id>/`) | Admin, membre | `client.work_items.work_logs.list/create` ; `work_log` list/create |
| GET, PATCH, DELETE | `…/work-items/<id>/worklogs/<id>/` | Admin, membre (modifier : auteur ou admin) | `work_logs.update/delete` ; `work_log` update/delete |
| GET | `api/v1/workspaces/<slug>/projects/<id>/total-worklogs/` | Admin, membre | `client.projects.get_worklog_summary` ; `project` action `worklog_summary` |
| GET, POST | `api/v2/workspaces/<slug>/projects/<id>/work-items/<id>/worklogs/` | Admin, membre | `client.v2.workspaces.projects.work_items.worklogs.list/iterate/create` |
| GET, PATCH, DELETE | `api/v2/…/work-items/<id>/worklogs/<id>/` | Admin, membre | `…worklogs.retrieve/update/delete` |
| GET | `api/v2/workspaces/<slug>/projects/<id>/worklogs/summary/` | Admin, membre | `client.v2.workspaces.projects.worklogs.summary` |

v2 : pagination `per_page` (20, max 100), `offset` ou `cursor` (`?paginate=cursor`), `order_by` (`created_at`, `-created_at`, `id`, `-id`), filtres `duration__gte`, `duration__lte`, `logged_by_id`, `search`. Corps de création (v1 et v2) : `{"duration": 90, "description": "…", "date": "2026-12-01", "logged_by": "<id>"}` ; seul `duration` (en minutes) est obligatoire, `logged_by` est réservé aux administrateurs.

### Routes propres à Altitude

Préfixe : `/api/plus/worklogs/workspaces/<slug>/`.

| Méthode | Chemin | Droits | Rôle |
| --- | --- | --- | --- |
| GET, POST | `projects/<id>/issues/<id>/worklogs/` | Admin, membre du projet | Saisies d'une tâche avec `total`, `can_log` ; POST comme ci-dessus |
| PATCH, DELETE | `projects/<id>/issues/<id>/worklogs/<id>/` | Auteur ou admin | `{"duration": 60, "date": "2026-12-02", "description": "…"}` |
| GET | `access/` | Admin, membre de l'espace | Projets où l'on saisit, nombre de semaines à valider |
| GET | `timesheet/?week=2026-11-30&user=<id>` | Soi ; un autre : admin de ses projets | Semaine d'une personne |
| POST | `timesheet/submit/` | Membre de l'espace | `{"week": "2026-11-30", "project_id": "<id facultatif>"}` |
| POST | `timesheet/withdraw/` | Membre de l'espace | idem |
| GET | `projects/<id>/timesheet/?week=…` | Admin du projet | Semaine du projet, une ligne par personne |
| GET | `approvals/?status=submitted&project_id=&user=&week=` | Admin (ses projets) | `status` : `submitted` (défaut), `approved`, `rejected`, `draft`, `all` |
| GET | `submissions/<id>/` | La personne ou un admin du projet | Semaine soumise : saisies, total, historique |
| POST | `submissions/<id>/approve/`, `reject/`, `reopen/` | Admin du projet | `{"reason": "…"}` (obligatoire pour `reject`) |

### File d'export

Préfixe : `/api/plus/exports/workspaces/<slug>/` (commune aux lots 3, 8 et 11).

| Méthode | Chemin | Rôle |
| --- | --- | --- |
| GET | `kinds/` | Types d'export disponibles et leurs formats |
| GET, POST | `jobs/` | Mes exports / demande : `{"kind": "worklogs", "format": "xlsx", "params": {"project_ids": [], "user_ids": [], "date_from": "2026-11-01", "date_to": "2026-11-30"}}` ; le type `work_items_time` accepte aussi `include_without_time` |
| GET | `jobs/<id>/` | État : `queued`, `processing`, `completed`, `failed`, `expired` |
| GET | `jobs/<id>/download/` | Lien de téléchargement signé, valable 15 minutes |

## Utiliser par le MCP

| Besoin | Outil | Actions |
| --- | --- | --- |
| Saisir, lister, modifier, supprimer du temps | **`work_log`** (officiel) | `list`, `create`, `update`, `delete` |
| Total par tâche d'un projet | **`project`** (officiel) | `worklog_summary` |
| Saisir à une date ou pour un membre, semaines, validation | `plus_work` | `timesheet_issue_logs`, `timesheet_log`, `timesheet_week`, `timesheet_project_week`, `timesheet_submit`, `timesheet_withdraw`, `timesheet_approvals`, `timesheet_submission`, `timesheet_approve`, `timesheet_reject`, `timesheet_reopen` |
| Exports (tous les types) | `plus_work` | `export_kinds`, `export_create`, `export_list`, `export_status`, `export_download` |

## Limites connues

- **Pas de minuteur** (démarrer / arrêter un chronomètre) : saisie de durées seulement.
- **L'interface ne propose pas de saisir pour un autre membre** : l'API le permet aux administrateurs (`logged_by`).
- **Une tâche déplacée vers un autre projet garde ses saisies sur l'ancien projet** (le projet est enregistré dans la saisie, pour les feuilles et la validation).
- **Le lien de téléchargement pointe vers l'adresse du stockage vue par le serveur**, comme les exports de Plane : le stockage doit être joignable depuis le navigateur.
- Textes en français uniquement (voir [Mise en route](Mise-en-route#limites-communes-à-tous-les-lots)).
