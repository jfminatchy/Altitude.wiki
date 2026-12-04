# Lot 2 — Modèles et tâches récurrentes

Préparer des tâches, des pages et des projets types, prêts à l'emploi, et faire créer automatiquement une tâche selon un calendrier (chaque jour, certains jours de la semaine, chaque mois…). Un même moteur sert l'interface, l'API, le MCP et les tâches récurrentes : un modèle crée toujours la même chose, d'où que vienne la demande.

> Application à activer : `plane_plus.templates` (voir [Mise en route](Mise-en-route)).

## Ce que vous pouvez faire

| # | Fonctionnalité | Où la trouver | Ce qu'elle fait |
| --- | --- | --- | --- |
| 2.5 | Modèles de tâches | Réglages du projet > **Modèles** ; Réglages de l'espace > **Modèles** ; fenêtre « Nouvelle tâche » (liste « Modèle ») ; menu « … » d'une tâche > **Enregistrer comme modèle** | Un modèle reprend titre, description, priorité, état, libellés, responsables, estimation, modules et sous-tâches (un niveau). Dans la fenêtre de création de Plane, choisir un modèle remplit le formulaire ; à l'enregistrement, ses sous-tâches sont créées sous la nouvelle tâche. Les modèles de l'espace sont proposés dans tous les projets (état et libellés désignés par leur nom). |
| 2.6 | Modèles de projets | Réglages de l'espace > **Modèles** (« Enregistrer un projet comme modèle », « Utiliser ») ; fenêtre « Nouveau projet » (« Créer depuis un modèle ») | Le projet est créé comme par Plane (créateur et chef de projet administrateurs), puis reçoit les états du modèle, les libellés (avec leurs parents), les fonctions activées, la visibilité, le fuseau horaire, les modules, les tâches et les pages de départ. Sans états dans le modèle, il reçoit ceux de Plane. |
| 4.3 | Modèles de pages | Réglages du projet > **Modèles** ; Réglages de l'espace > **Modèles** ; liste des pages > **Depuis un modèle** ; menu « … » d'une page > **Enregistrer comme modèle** | La page est créée avec le titre, le contenu et l'accès (publique ou privée) du modèle, puis s'ouvre. |
| 1.18 | Tâches récurrentes | Réglages du projet > **Tâches récurrentes** ; menu « … » d'une tâche > **Répéter cette tâche** | Un contenu de tâche (saisi ou repris d'un modèle) et un calendrier : quotidien, hebdomadaire (jours choisis), mensuel (jour du mois, ramené au dernier jour pour les mois courts), tous les N jours / semaines / mois, avec une fin éventuelle (date ou nombre de fois) et une échéance éventuelle (N jours après). `{date}` dans le titre devient la date de l'occurrence. Pause, reprise, suppression. |

Bon à savoir :

- **Le contenu mis en forme se prépare dans Plane, pas dans le formulaire du modèle.** Les fenêtres de modèle proposent un texte simple (un paragraphe par ligne) ; pour un modèle mis en forme, partez d'une tâche ou d'une page existante et utilisez « Enregistrer comme modèle ». Un contenu riche déjà enregistré n'est pas touché tant que le champ n'est pas modifié.
- **Une référence disparue n'est pas bloquante** : si l'état, un libellé ou un responsable du modèle n'existe plus, la tâche est quand même créée (état par défaut du projet, sans le libellé ou la personne). Un modèle ancien reste utilisable.
- **Les modèles de projets n'existent qu'au niveau de l'espace.**
- **Créer une tâche récurrente crée tout de suite la tâche du jour** si la première occurrence tombe aujourd'hui.
- **Rattrapage** : si le serveur a été arrêté plusieurs jours, seule l'occurrence la plus récente crée une tâche ; les autres sont notées « sautées » (pas d'avalanche de tâches en retard).
- **Auteur des tâches récurrentes** : la personne qui a enregistré la récurrence en dernier. Si elle n'est plus membre du projet, la récurrence se met en pause (jamais de tâche au nom d'un ancien membre) ; la réenregistrer la relance au nom de la personne qui le fait.

## Pas à pas

### Gérer les modèles d'un projet

1. Ouvrez **Réglages du projet > Modèles**.
2. **Nouveau modèle** crée un modèle de tâche ou de page ; chaque modèle peut être **utilisé**, **modifié** ou **supprimé**. Les modèles de l'espace sont aussi proposés dans le projet.

![Réglages du projet > Modèles](images/lot2-01-modeles-du-projet.png)

*Figure 1. Réglages du projet > Modèles : les modèles de tâches et de pages du projet, à utiliser, modifier ou supprimer. Les modèles de l'espace de travail y sont aussi proposés.*

3. Un modèle de tâche contient le titre, la description, la priorité, l'état, les libellés, les responsables et les sous-tâches (une par ligne). Dans le titre, `{date}` sera remplacé par la date de l'occurrence pour une tâche récurrente.

![Un modèle de tâche](images/lot2-02-modele-de-tache.png)

*Figure 2. Un modèle de tâche : titre, description, priorité, état, libellés, responsables et sous-tâches.*

### Créer une tâche depuis un modèle

1. Ouvrez la fenêtre de création d'une tâche de Plane.
2. Choisissez un modèle dans la liste **Modèle** : le formulaire se remplit.
3. Complétez si besoin, puis **Enregistrer** : les sous-tâches du modèle sont créées sous la nouvelle tâche.

![Fenêtre « Nouvelle tâche » de Plane](images/lot2-03-nouvelle-tache-depuis-un-modele.png)

*Figure 3. Fenêtre « Nouvelle tâche » de Plane : la liste « Modèle » remplit le formulaire ; les sous-tâches du modèle sont créées à l'enregistrement.*

### Créer une page depuis un modèle

Dans la liste des pages d'un projet, cliquez sur **Depuis un modèle** et choisissez le modèle : la page est créée avec son contenu et s'ouvre.

![Pages du projet](images/lot2-04-page-depuis-un-modele.png)

*Figure 4. Pages du projet : « Depuis un modèle » crée la page avec le contenu du modèle et l'ouvre.*

### Programmer une tâche récurrente

1. Ouvrez **Réglages du projet > Tâches récurrentes**. Chaque récurrence affiche son calendrier en clair, la prochaine date et les dernières tâches créées ; elle se met en pause, se modifie ou se supprime.

![Réglages du projet > Tâches récurrentes](images/lot2-05-taches-recurrentes.png)

*Figure 5. Réglages du projet > Tâches récurrentes : le calendrier en clair, la prochaine date et les dernières tâches créées. Chaque occurrence n'est créée qu'une fois, dans le fuseau du projet.*

2. **Nouvelle tâche récurrente** : choisissez le contenu (saisi dans la fenêtre ou repris d'un modèle), le titre (avec `{date}` au besoin), la priorité et l'état.
3. Choisissez la fréquence (quotidienne, hebdomadaire avec les jours, mensuelle avec le jour du mois), l'intervalle, la date de départ, une échéance éventuelle (N jours après) et la fin (jamais, à une date, après un nombre de fois).
4. **Enregistrer**.

![Nouvelle tâche récurrente](images/lot2-06-nouvelle-recurrence.png)

*Figure 6. Nouvelle tâche récurrente : contenu saisi ou repris d'un modèle ; quotidienne, hebdomadaire (jours choisis) ou mensuelle ; fin à une date ou après un nombre de fois ; échéance optionnelle.*

### Depuis une tâche existante

Le menu **« … »** d'une tâche propose **Enregistrer comme modèle** (administrateurs du projet) et **Répéter cette tâche** (crée une récurrence à partir de la tâche).

![Menu « … » d'une tâche](images/lot2-07-menu-de-la-tache.png)

*Figure 7. Menu « … » d'une tâche : « Enregistrer comme modèle » (administrateurs du projet) et « Répéter cette tâche ».*

### Modèles de l'espace et modèles de projets

1. Ouvrez **Réglages de l'espace > Modèles** : modèles de projets, de tâches et de pages communs à tous les projets.
2. **Enregistrer un projet comme modèle** : choisissez le projet ; ses états, libellés, modules, fuseau horaire et fonctions activées sont repris, et ses tâches si vous cochez la case (sans responsables ni dates).

![Réglages de l'espace > Modèles](images/lot2-08-modeles-de-l-espace.png)

*Figure 8. Réglages de l'espace > Modèles : modèles de projets, de tâches et de pages communs à tous les projets ; « Enregistrer un projet comme modèle » reprend ses états, libellés, modules et fonctions.*

3. Pour créer un projet, ouvrez la fenêtre « Nouveau projet » de Plane et choisissez un modèle dans **Créer depuis un modèle** (ou cliquez sur **Utiliser** dans la liste des modèles). Le résumé indique ce qui sera créé.

![Fenêtre « Nouveau projet » de Plane avec « Créer depuis un modèle »](images/lot2-09-nouveau-projet-depuis-un-modele.png)

*Figure 9. Fenêtre « Nouveau projet » de Plane avec « Créer depuis un modèle » : états, libellés, modules, tâches et pages de départ du modèle.*

## Qui peut faire quoi

| Action | Rôles |
| --- | --- |
| Voir et utiliser les modèles d'un projet (et ceux de l'espace) | Administrateur, membre du projet |
| Créer, modifier, supprimer les modèles d'un projet ; enregistrer une tâche ou une page comme modèle | Administrateur du projet |
| Voir les modèles de l'espace ; créer un projet depuis un modèle | Administrateur, membre de l'espace |
| Créer, modifier, supprimer les modèles de l'espace | Administrateur de l'espace |
| Enregistrer un projet comme modèle | Administrateur de l'espace, membre du projet |
| Voir, créer, modifier, mettre en pause, supprimer les tâches récurrentes | Administrateur, membre du projet |

Les invités n'ont accès à rien de ce lot (ils ne créent pas de tâches dans Plane). Une page privée ne peut être enregistrée comme modèle que par son auteur. Dans la vue large de l'espace (modèles des projets compris), on ne voit que les modèles des projets dont on est membre.

## Utiliser par l'API

Toutes les routes acceptent la clé d'API (`X-API-Key`). Erreurs métier : 400 `{"error": "message en français"}`.

### Routes compatibles avec le SDK `plane-sdk` 0.3.3

Plane open source ne sert aucun de ces chemins ; Altitude les sert au format du SDK.

| Méthode | Chemin | SDK | Droits |
| --- | --- | --- | --- |
| GET, POST | `api/v1/workspaces/{slug}/workitems/templates/` | `workspace_templates.work_items` | lecture : membre ; écriture : admin espace |
| GET, PATCH, DELETE | `api/v1/workspaces/{slug}/workitems/templates/{id}/` | idem | idem |
| GET, POST / GET, PATCH, DELETE | `api/v1/workspaces/{slug}/pages/templates/` et `…/{id}/` | `workspace_templates.pages` | idem |
| GET, POST / GET, PATCH, DELETE | `api/v1/workspaces/{slug}/projects/templates/` et `…/{id}/` | `workspace_templates.projects` | idem |
| GET, POST / GET, PATCH, DELETE | `api/v1/workspaces/{slug}/projects/{project_id}/workitems/templates/` et `…/{id}` | `project_templates.work_item_templates` | lecture : membre ; écriture : admin projet |
| GET, POST / GET, PATCH, DELETE | `api/v1/workspaces/{slug}/projects/{project_id}/pages/templates/` et `…/{id}/` | `project_templates.page_templates` | idem |
| GET, POST / GET, PATCH, DELETE | `api/v2/workspaces/{slug}/work-item-templates/` et `…/{id}/` | `v2.workspaces.work_item_templates` | lecture : membre ; écriture : admin espace |
| GET, POST / GET, PATCH, DELETE | `api/v2/workspaces/{slug}/projects/{project_id}/work-item-templates/` et `…/{id}/` | `v2.workspaces.projects.work_item_templates` | lecture : membre ; écriture : admin projet |
| POST | `api/v2/workspaces/{slug}/projects/{project_id}/work-item-templates/{id}/use/` | `…work_item_templates.use` → tâche (201) | membre du projet |

Exemple (création v2) : `{"name": "Bogue", "template_data": {"name": "Bogue :", "priority": "high", "state": "En cours"}}`. Liste v2 : `?per_page=`, `?offset=`, `?order_by=name|-name|created_at|…`, `?is_published=true|false`.

### Routes propres à Altitude

Préfixe : `/api/plus/templates/workspaces/{slug}/`.

| Méthode | Chemin | Rôle | Droits |
| --- | --- | --- | --- |
| GET, POST | `templates/` | Modèles de l'espace ; `?type=work_item\|page\|project`, `?include_projects=1` ; création avec `template_type` | lecture : membre ; écriture : admin espace |
| GET, PATCH, DELETE | `templates/{id}/` | Un modèle | idem |
| POST | `templates/{id}/use/` | Tâche ou page (`{"project_id", "name"?}`) ou projet (`{"name", "identifier", "description"?, "network"?, "project_lead"?}`) | membre de l'espace (et du projet visé) |
| GET, POST | `projects/{project_id}/templates/` | Modèles du projet ; `?type=`, `?include_workspace=1` | lecture : membre ; écriture : admin projet |
| GET, PATCH, DELETE | `projects/{project_id}/templates/{id}/` | Un modèle du projet | idem |
| POST | `projects/{project_id}/templates/{id}/use/` | Crée une tâche ou une page dans le projet ; `{"name"?}` | membre du projet |
| POST | `projects/{project_id}/templates/{id}/sub-work-items/` | `{"parent_id"}` : ajoute les sous-tâches du modèle | membre du projet |
| POST | `projects/{project_id}/work-items/{issue_id}/save-as-template/` | Tâche (et sous-tâches) → modèle du projet ; `{"name"?, "short_description"?}` | admin projet |
| POST | `projects/{project_id}/pages/{page_id}/save-as-template/` | Page → modèle du projet | admin projet |
| POST | `projects/{project_id}/save-as-template/` | Projet → modèle de l'espace ; `{"name"?, "include_work_items"?}` | admin espace, membre du projet |
| GET, POST | `projects/{project_id}/recurrences/` | Tâches récurrentes | membre du projet |
| GET, PATCH, DELETE | `projects/{project_id}/recurrences/{id}/` | Une récurrence ; `{"is_active": false}` la met en pause | membre du projet |

Exemple de récurrence : `{"frequency": "weekly", "weekdays": [0, 3], "interval": 1, "start_date": "2027-01-04", "end_date": null, "occurrence_limit": null, "due_in_days": 2, "template_data": {"name": "Revue {date}", "priority": "medium"}}`, ou `"template_id": "<modèle de tâche>"` à la place de `template_data`. La réponse donne `summary` (calendrier en clair), `next_date`, `upcoming_dates` (5 prochaines), `last_occurrences` et `created_issue_id` (tâche créée tout de suite si elle était due).

## Utiliser par le MCP

- **Gérer les modèles** (lister, créer, modifier, supprimer ; tâches, pages, projets) : outil officiel **`template`**, qui fonctionne tel quel.
- **Le reste** : outil **`plus_work`**, actions `template_list`, `template_use` (tâche ou page depuis un modèle), `project_from_template`, `template_save_workitem`, `template_save_page`, `template_save_project`, `recurring_list`, `recurring_create`, `recurring_update`, `recurring_delete`. Le paramètre `kind` vaut `workitem`, `page` ou `project`.

Exemple : `plus_work` avec `{"action": "recurring_create", "project_id": "<projet>", "frequency": "weekly", "weekdays": [0, 3], "start_date": "2027-01-04", "template_data": "{\"name\": \"Sauvegarde {date}\"}"}`.

## Limites connues

- **Pas d'éditeur riche dans les fenêtres de modèle** : texte simple ; le contenu mis en forme vient d'une tâche ou d'une page existante.
- **Pas de propriétés personnalisées ni de types de tâches** dans les modèles : Plane open source n'en a pas.
- **Modèle de projet : pas d'estimations, de vues ni de membres** (seuls le créateur et le chef de projet sont ajoutés, comme dans Plane).
- Chaque occurrence d'une tâche récurrente n'est créée qu'une fois, dans le fuseau horaire du projet.
- Textes en français uniquement (voir [Mise en route](Mise-en-route#limites-communes-à-tous-les-lots)).
