# Lot 11 — Événements

Savoir qui a fait quoi dans l'espace grâce au **journal d'audit** (avec l'avant / après de chaque modification), automatiser les gestes répétitifs avec des **règles automatiques** (déclencheur → conditions → actions) et relier un dépôt **GitHub** pour que les commits, branches et pull requests qui citent une tâche apparaissent dans la tâche.

> Applications à activer : `plane_plus.events` (flux d'événements et journal d'audit), `plane_plus.automations` (règles) et `plane_plus.github` (GitHub). Les deux dernières refusent de démarrer sans `plane_plus.events`. Voir [Mise en route](Mise-en-route).

## Comment ça marche

Toutes les fonctionnalités de ce lot reposent sur un **flux d'événements** commun. Un événement est enregistré dans la même opération que l'action qu'il décrit : qui (personne, clé d'API, système), quoi (« tâche modifiée », « rôle changé »…), sur quoi (objet et libellé lisible), avant / après (**seulement les champs modifiés**, états et personnes en clair), et d'où (adresse IP, navigateur, origine : interface, API, connexion, système).

Sont suivis : les tâches (titre, état, priorité, dates, parent, estimation, description, brouillon, archivage, suppression, et aussi responsables, libellés, cycles et modules), les commentaires, cycles, modules, pages (titre, accès, parent, verrou, archivage), projets (réglages et fonctions), webhooks, membres de l'espace et des projets (ajout, retrait, **changement de rôle**), jetons d'API (création, révocation), connexions et déconnexions. Les règles automatiques et GitHub écoutent ce flux. Une erreur dans une règle n'empêche jamais l'action de Plane.

Les effets d'une règle ou de GitHub sont attribués à un compte robot (« Automatisations », « GitHub ») : l'activité de la tâche affiche son nom.

## Ce que vous pouvez faire

### 6.10 Journal d'audit

| Où | Ce qu'il fait |
| --- | --- |
| Réglages de l'espace > Sécurité > **Journal d'audit** | Administrateurs de l'espace. Recherche, filtres (catégorie, personne, action, projet, période), liste paginée, ligne dépliable (avant / après, e-mail, IP, navigateur, n° d'événement). « Exporter en CSV / Excel » passe par la file d'export du [lot 3](Lot-3-Temps-passe), avec les mêmes filtres. |
| Conservation | Réglable de 30 à 3 650 jours (365 par défaut), par espace. Purge chaque nuit. Le changement de durée est lui-même journalisé. |

### 3.5 Règles automatiques

Une règle se lit : **Quand** (déclencheur) … **Si** (conditions facultatives) … **Alors** (actions, dans l'ordre). Elles se règlent dans **Réglages du projet > Règles automatiques**.

| Déclencheur | Réglages |
| --- | --- |
| Une tâche est créée | — |
| Une tâche est modifiée | Ne réagir qu'à certains champs |
| L'état d'une tâche change | États de départ, d'arrivée, groupes d'arrivée |
| La priorité change | Priorités d'arrivée |
| Un responsable est ajouté | Personnes |
| Un libellé est ajouté | Libellés |
| Un commentaire est ajouté | — |
| La tâche est ajoutée à un cycle | Cycles |
| Une pull request liée est ouverte / fusionnée | — (événements GitHub) |
| Appel entrant signé (webhook) | — (API seulement) |

**Conditions** sur la tâche (toutes, ou au moins une) : état, groupe d'état, priorité, responsables, libellés, cycle, modules, parent, titre, auteur ; opérateurs « est », « n'est pas », « dans », « pas dans », « contient », « ne contient pas », « est vide », « n'est pas vide ».

| Action | Réglages |
| --- | --- |
| Changer l'état | État |
| Changer la priorité | Priorité |
| Changer les responsables | Ajouter, retirer ou remplacer ; personnes |
| Changer les libellés | Ajouter, retirer ou remplacer ; libellés |
| Ajouter un commentaire | Texte, avec les variables `{identifier}`, `{name}`, `{actor}`, `{event}` |
| Déplacer vers un cycle | Cycle choisi, cycle en cours ou cycle suivant |
| Appeler un webhook | Adresse, secret (signature `X-Plane-Plus-Signature: sha256=<HMAC>`) |

- **Exécution** : les modifications passent par les mêmes contrôles que l'écran de Plane, laissent la même activité dans l'historique de la tâche et déclenchent les mêmes webhooks de Plane. Le webhook sortant refuse les adresses internes et ne suit pas les redirections.
- **Historique** : chaque exécution et chacune de ses étapes (événement reçu, déclencheur, condition remplie ou non, action exécutée ou en échec avec le message).
- **Protection contre les boucles** : une règle ne se redéclenche **jamais** sur ses propres effets, et une chaîne de règles s'arrête à 3 (exécution « ignorée » tracée). En dernier recours : au plus 5 exécutions par minute d'une même règle sur une même tâche.
- **Activation** : une règle active doit avoir un déclencheur suivi d'au moins une action ; une règle modifiée qui ne l'est plus est désactivée automatiquement.
- **Automatisations de l'espace** (sans projet, éventuellement limitées à certains projets) : administrateurs de l'espace, par l'API seulement.

### 7.4 GitHub

- **Réglages du projet > GitHub** (administrateurs du projet) : relier `propriétaire/dépôt` (ou son adresse, GitHub Enterprise compris), copier l'adresse et le secret du webhook, choisir l'état appliqué à la fusion d'une pull request, jeton facultatif (« Vérifier le dépôt », seul appel sortant vers GitHub), nouveau secret, suspendre, délier, derniers appels reçus.
- Ce que GitHub envoie :
  - **push** : chaque commit dont le message cite une tâche du projet (`WEB-12`, majuscules ou non) ;
  - **création / suppression de branche** : nom de branche qui cite une tâche ; une branche supprimée est marquée ;
  - **pull request** : titre, description et branche source ; état ouverte / fermée / fusionnée tenu à jour. À la fusion, si un état est choisi, les tâches liées y passent (robot « GitHub », mêmes contrôles que l'écran).
- Chaque nouveau lien et chaque pull request ouverte / fusionnée / fermée est un événement : déclencheurs des règles automatiques.
- Détail d'une tâche (page et aperçu) : propriété **GitHub** (pull requests avec leur état, branches, commits, liens vers GitHub), visible si un dépôt est relié au projet ou si la tâche a des liens.
- Seules les tâches **du projet relié** sont reconnues.

## Pas à pas

### Consulter le journal d'audit

1. Ouvrez **Réglages de l'espace > Journal d'audit** (administrateurs de l'espace).
2. Cherchez ou filtrez par catégorie, personne, action, projet et période. En haut, la durée de conservation se règle (en jours) puis **Enregistrer**.

![Réglages de l'espace > Journal d'audit](images/lot11-01-journal-audit.png)

*Figure 1. Réglages de l'espace > Journal d'audit : qui a fait quoi, quand, sur quel objet, avec des filtres (catégorie, personne, action, projet, période) et la durée de conservation.*

3. Cliquez sur une ligne : les champs modifiés avant / après, l'e-mail, l'adresse IP et le navigateur. **Exporter en CSV** ou **Exporter en Excel** prépare un fichier avec les filtres en cours.

![Une ligne ouverte](images/lot11-02-audit-avant-apres.png)

*Figure 2. Une ligne ouverte : les champs modifiés avant / après (états et personnes en clair), l'adresse IP et le navigateur. « Exporter en CSV / Excel » passe par la file d'export.*

### Créer une règle automatique

1. Ouvrez **Réglages du projet > Règles automatiques**. Chaque règle se lit « Quand… Si… Alors… », s'active d'un clic et indique son nombre d'exécutions ; l'historique montre chaque exécution (réussie, ignorée, en échec).

![Réglages du projet > Règles automatiques](images/lot11-03-regles-automatiques.png)

*Figure 3. Réglages du projet > Règles automatiques : chaque règle se lit « Quand… Si… Alors… », s'active d'un clic, et l'historique montre chaque exécution (réussie, ignorée, en échec).*

2. **Nouvelle règle** (ou **Modifier**) : choisissez le déclencheur (**Quand**), ajoutez des conditions sur la tâche (**Si**, toutes ou au moins une), puis les actions dans l'ordre (**Alors**). **Enregistrer**.

![Une règle](images/lot11-04-modifier-regle.png)

*Figure 4. Une règle : le déclencheur, des conditions sur la tâche (toutes ou au moins une), puis les actions dans l'ordre (état, priorité, responsables, libellés, commentaire, cycle, webhook).*

### Relier un dépôt GitHub

1. Ouvrez **Réglages du projet > GitHub** et saisissez `propriétaire/dépôt`, avec l'état à appliquer à la fusion, puis **Relier**.
2. Copiez l'**adresse du webhook** et le **secret** ; dans GitHub : Settings > Webhooks > Add webhook, type `application/json`, événements Pushes, Pull requests, Branch or tag creation et deletion.
3. La liste des **derniers appels reçus** permet de vérifier que GitHub envoie bien ses événements.

![Réglages du projet > GitHub](images/lot11-05-github.png)

*Figure 5. Réglages du projet > GitHub : adresse et secret du webhook à copier dans GitHub, état appliqué quand une pull request est fusionnée, derniers appels reçus.*

4. Dans une tâche citée (par exemple « APP-26 » dans un commit), la propriété **GitHub** montre la pull request, la branche et le commit ; ici, la fusion a fait passer la tâche à « Terminé » et une règle a ajouté un commentaire.

![Détail d'une tâche](images/lot11-06-tache-github.png)

*Figure 6. Détail d'une tâche : la pull request (fusionnée), la branche et le commit qui la citent ; la fusion l'a fait passer à « Terminé » et une règle a ajouté un commentaire.*

## Qui peut faire quoi

| Action | Rôles |
| --- | --- |
| Journal d'audit : lire, filtrer, exporter, régler | Administrateur de l'espace |
| Règles d'un projet, historique | Administrateur, membre du projet |
| Créer, modifier, activer, supprimer une règle | Administrateur du projet |
| Automatisations de l'espace (API) | Administrateur de l'espace |
| Dépôts GitHub : relier, régler, délier, journal des appels | Administrateur du projet |
| Liens GitHub d'une tâche | Administrateur, membre du projet |

Les invités ne voient ni les règles ni les liens GitHub.

## Utiliser par l'API

Toutes les routes acceptent la clé d'API (`X-API-Key`). Erreurs métier : 400 `{"error": "message en français"}` ; routes du SDK : erreurs au format `application/problem+json`.

### Routes compatibles avec le SDK `plane-sdk` 0.3.3

| Méthode | Chemin | SDK |
| --- | --- | --- |
| GET | `api/v2/workspaces/<slug>/audit-logs/?paginate=cursor` | `workspaces.audit_logs.list` / `iterate` (pagination par curseur obligatoire) |
| GET | `api/v2/workspaces/<slug>/audit-logs/<id>/` | `audit_logs.retrieve` |
| GET, POST | `api/v2/workspaces/<slug>/projects/<projet>/automations/` | `projects.automations.list` / `create` |
| GET, PATCH, DELETE | `…/automations/<id>/` | `retrieve` / `update` / `delete` |
| POST | `…/automations/<id>/status/` `{"is_enabled": true}` → 204 | `set_status` |
| GET, POST / GET, PATCH, DELETE | `…/automations/<id>/nodes/` et `nodes/<id>/` | `automations.nodes.*` |
| POST | `…/nodes/<id>/regenerate-webhook-secret/` | `nodes.regenerate_webhook_secret` |
| GET, POST / GET, PATCH, DELETE | `…/automations/<id>/edges/` et `edges/<id>/` | `automations.edges.*` |
| GET | `…/automations/<id>/activities/` et `activities/<id>/` | `automations.activities.*` |
| idem | `api/v2/workspaces/<slug>/automations/…` (automatisations de l'espace) | `workspaces.automations.*` |

Filtres du journal : `actor_id`, `category`, `created_after`, `created_before`, `event_name` (ou préfixe `work_item.*`), `ip_address`, `outcome`, `project_id`, `search`, `target_id`, `target_type`, `source`, `actor_type` ; `fields`, `order_by`, `per_page` (≤ 200).

```python
page = client.workspaces.audit_logs.list("demo", paginate="cursor", category="role")
```

### Routes propres à Altitude

| Méthode | Chemin | Droits | Corps / réponse |
| --- | --- | --- | --- |
| GET, PATCH | `api/plus/events/workspaces/<slug>/audit/settings/` | admin espace | `{"retention_days": 90}` |
| GET | `api/plus/events/workspaces/<slug>/audit/facets/` | admin espace | Catégories, personnes, actions présentes |
| GET | `api/plus/automations/workspaces/<slug>/catalog/` | membre espace | Déclencheurs, conditions, actions, opérateurs |
| GET, POST | `api/plus/automations/workspaces/<slug>/projects/<projet>/rules/` | lire : admin, membre ; écrire : admin | `{"name", "description", "trigger": {"handler_name", "config"}, "conditions": {...} \| null, "actions": [...], "is_enabled"}` |
| GET, PUT, DELETE | `…/rules/<id>/` | idem | Une règle |
| POST | `…/rules/<id>/status/` | admin projet | `{"is_enabled": false}` |
| GET | `…/projects/<projet>/runs/?automation_id=&status=&work_item_id=&limit=` | admin, membre | Exécutions avec leurs étapes |
| POST | `api/plus/automations/hooks/<node_id>/` | public, signé | `{"identifier": "WEB-12"}` ou `{"work_item_id"}`, `data` libre ; en-tête `X-Plane-Plus-Signature: sha256=<HMAC du corps>` ; 202 |
| GET, POST | `api/plus/github/workspaces/<slug>/projects/<projet>/repositories/` | admin projet | `{"repository": "acme/site-web", "merged_state_id": "<état>", "token": "", "api_url": ""}` ; réponse avec l'adresse et le secret du webhook (le jeton n'est jamais renvoyé) |
| GET, PATCH, DELETE | `…/repositories/<id>/` | admin projet | `merged_state_id`, `is_active`, `token`, `api_url`, `regenerate_secret` |
| POST | `…/repositories/<id>/check/` | admin projet | Vérifie le dépôt avec le jeton |
| GET | `…/repositories/<id>/deliveries/` | admin projet | 50 derniers appels |
| GET | `…/projects/<projet>/work-items/<tâche>/github/` | admin, membre | Liens GitHub de la tâche |
| POST | `api/plus/github/hooks/<id>/` | public, signé | Webhook GitHub (signature `X-Hub-Signature-256` obligatoire) |

Export du journal : `POST api/plus/exports/workspaces/<slug>/jobs/` avec `{"kind": "audit_log", "format": "csv"|"xlsx", "params": {<filtres>}}` (file d'export du [lot 3](Lot-3-Temps-passe#file-dexport)).

Noms techniques des déclencheurs (`handler_name`) : `record_created`, `record_updated`, `state_changed`, `priority_changed`, `assignee_added`, `label_added`, `comment_created`, `added_to_cycle`, `pull_request_opened`, `pull_request_merged`, `webhook_received`. Actions : `change_state`, `change_priority`, `change_assignees`, `change_labels`, `add_comment`, `move_to_cycle`, `call_webhook`. Condition : `work_item_matches` (`{"match": "all"|"any", "conditions": [{"field", "operator", "value"}]}`).

## Utiliser par le MCP

Le MCP officiel n'a pas d'outil d'audit ni d'automatisation. Actions de l'outil **`plus_project`** :

| Action | Paramètres |
| --- | --- |
| `audit_list` | `query` (JSON de filtres, ex. `{"category": "member"}`), `after` (`next_cursor` de la page précédente) |
| `audit_settings` | `retention_days` (facultatif : sans lui, lecture) |
| `automation_catalog` | — |
| `automation_list` | `project_id` |
| `automation_save` | `project_id`, `name`, `rule` (JSON `{trigger, conditions, actions}`), `automation_id` (modification), `is_enabled` |
| `automation_toggle` | `project_id`, `automation_id`, `is_enabled` |
| `automation_delete` | `project_id`, `automation_id` |
| `automation_runs` | `project_id`, `automation_id` (facultatif) |
| `github_repos` | `project_id` |
| `github_link` | `project_id`, `name` (= `propriétaire/dépôt`), `state_id` (état à la fusion) |
| `github_update` | `project_id`, `repository_id`, `state_id` (`none` retire), `is_active`, `regenerate_token` (nouveau secret) |
| `github_unlink` | `project_id`, `repository_id` |
| `github_deliveries` | `project_id`, `repository_id` |
| `github_workitem` | `project_id`, `workitem_id` |

## Limites connues

- **Certaines modifications de Plane n'apparaissent pas au journal** : celles qu'il fait en masse sans écrire d'activité (tri par glisser-déposer, archivage en masse par Plane…). Responsables, libellés, cycles et modules sont relus depuis l'activité de Plane, donc **en différé** et sans adresse IP.
- **Connexions échouées non journalisées** : Plane ne signale pas un échec d'authentification.
- **Contenu des pages** : seules les modifications de titre, accès, parent, verrou et archivage sont journalisées (pas chaque enregistrement du texte).
- Le **projet d'une page** est inconnu à sa création.
- **Règles automatiques** : déclencheurs sur les tâches seulement ; pas de déclencheur à heure fixe ; pas de versions des règles. Le déclencheur « appel entrant » n'a pas d'écran (API).
- **GitHub** : liens à sens unique (GitHub → Altitude) ; pas de commentaire posté sur GitHub ; seuls les identifiants du projet relié sont reconnus.
- Textes en français uniquement (voir [Mise en route](Mise-en-route#limites-communes-à-tous-les-lots)).
