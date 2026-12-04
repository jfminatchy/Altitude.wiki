# Lot 1 — Cycles

Voir les cycles en cours de tous vos projets sur une seule page, démarrer ou arrêter un cycle à la main, reporter automatiquement les tâches non terminées vers le cycle suivant, faire créer les cycles à l'avance et suivre l'avancement d'un cycle jour par jour.

> Application à activer : `plane_plus.cycles` (voir [Mise en route](Mise-en-route)).

## Ce que vous pouvez faire

| # | Fonctionnalité | Où la trouver | Ce qu'elle fait |
| --- | --- | --- | --- |
| 1.1 | Cycles en cours de l'espace | Barre latérale > **Cycles** | Un bloc par projet dont vous êtes membre et qui a un cycle en cours. Chaque bloc reprend le tableau de bord « cycle actif » de Plane : avancement, graphique, tâches prioritaires. Réservé aux administrateurs et membres de l'espace, comme dans Plane. |
| 1.2 | Démarrer / arrêter un cycle | Menu « … » d'un cycle | **Démarrer** (cycle à venir) : la date de début devient aujourd'hui, la date de fin ne change pas. Refusé si un autre cycle du projet est en cours sur la période. **Arrêter** (cycle en cours) : la date de fin devient aujourd'hui ; la fenêtre propose de reporter les tâches non terminées vers le prochain cycle (choix modifiable, ou aucun report). |
| 1.3 | Report automatique | Réglages du projet > **Automatisations** | Toutes les heures, chaque cycle terminé **après l'activation du réglage** voit ses tâches non terminées (backlog, à faire, en cours) passer au prochain cycle non terminé du projet. Un cycle n'est traité qu'une fois. Sans cycle suivant, nouvel essai l'heure d'après. |
| 1.4 | Planification automatique | Réglages du projet > **Automatisations** | Garde toujours N cycles à venir (2 par défaut), de durée fixe (14 jours par défaut), avec une pause éventuelle entre deux cycles. Ils s'enchaînent après le dernier cycle du projet, ou commencent aujourd'hui s'il n'y en a pas. Nom tiré d'un modèle où `{n}` est le numéro (« Cycle {n} »). Ne crée jamais un cycle qui chevauche un cycle saisi à la main. |
| 1.5 | Avancement jour par jour | Barre latérale d'un cycle (panneau d'analyse) | Diagramme de flux cumulé : nombre de tâches du cycle par groupe d'état, un relevé par jour (dans le fuseau horaire du projet). Le haut de la pile est le périmètre du cycle : les tâches ajoutées en cours de route se voient. Le jour en cours est calculé en direct. |

Le report, qu'il vienne de l'arrêt manuel ou du report automatique, enregistre aussi le bilan du cycle et l'activité des tâches, comme le transfert de cycle de Plane.

## Pas à pas

### Voir tous les cycles en cours

1. Dans la barre latérale, cliquez sur **Cycles**.
2. Chaque projet qui a un cycle en cours a son bloc : avancement, graphique d'avancement et tâches prioritaires.

![Barre latérale > Cycles](images/lot1-01-cycles-en-cours.png)

*Figure 1. Barre latérale > Cycles : les cycles en cours de tous vos projets, un bloc par projet, avec l'avancement, le graphique et les tâches prioritaires de chacun.*

### Arrêter un cycle en cours

1. Dans la liste des cycles du projet, ouvrez le menu **« … »** du cycle en cours.
2. Choisissez **Arrêter maintenant**.

![Menu « … » d'un cycle en cours](images/lot1-02-menu-arreter.png)

*Figure 2. Menu « … » d'un cycle en cours : « Arrêter maintenant » termine le cycle aujourd'hui.*

3. Dans la fenêtre, choisissez le cycle qui recevra les tâches non terminées (le prochain cycle est proposé), ou ne rien reporter.
4. Validez avec **Arrêter le cycle** : le cycle se termine aujourd'hui.

![La fenêtre d'arrêt propose de reporter les tâches non terminées vers le prochain cycle (ou de les laisser dans le cycle arrêté).](images/lot1-03-fenetre-arret.png)

*Figure 3. La fenêtre d'arrêt propose de reporter les tâches non terminées vers le prochain cycle (ou de les laisser dans le cycle arrêté).*

### Démarrer un cycle à venir

1. Ouvrez le menu **« … »** du cycle à venir.
2. Choisissez **Démarrer maintenant** : sa date de début devient aujourd'hui.

Si un autre cycle du projet est encore en cours, le démarrage est refusé avec un message : arrêtez d'abord le cycle en cours.

![Menu « … » d'un cycle à venir](images/lot1-04-menu-demarrer.png)

*Figure 4. Menu « … » d'un cycle à venir : « Démarrer maintenant » avance sa date de début à aujourd'hui. C'est refusé, avec un message clair, tant qu'un autre cycle du projet est en cours.*

### Suivre l'avancement jour par jour

Ouvrez un cycle : le panneau d'analyse de sa barre latérale montre le graphique **Avancement jour par jour**. Chaque couleur est un groupe d'état (terminées, annulées, en cours, à faire, backlog) ; si le haut de la pile monte, des tâches ont été ajoutées au cycle.

![Barre latérale d'un cycle](images/lot1-05-avancement-jour-par-jour.png)

*Figure 5. Barre latérale d'un cycle : nombre de tâches par groupe d'état, jour par jour. Le haut de la pile est le périmètre du cycle : les tâches ajoutées en cours de route se voient.*

### Automatiser le report et la création des cycles

1. Ouvrez **Réglages du projet > Automatisations** (administrateur du projet).
2. Activez **Reporter les tâches non terminées** : à la fin de chaque cycle, ses tâches non terminées passent au cycle suivant. Seuls les cycles qui se terminent après l'activation sont concernés.
3. Activez **Planifier les cycles automatiquement**, puis réglez :
   - la **durée d'un cycle** (en jours) ;
   - la **pause entre deux cycles** (en jours) ;
   - le nombre de **cycles à venir toujours prêts** ;
   - le **nom des cycles**, où `{n}` est remplacé par le numéro.

À l'enregistrement, les cycles manquants sont créés tout de suite ; ensuite, la vérification se fait toutes les heures.

![Réglages du projet > Automatisations](images/lot1-06-automatisations.png)

*Figure 6. Réglages du projet > Automatisations : report automatique des tâches non terminées et planification automatique des cycles à venir (durée, pause, nombre de cycles prêts, modèle de nom).*

## Qui peut faire quoi

| Action | Rôles du projet |
| --- | --- |
| Voir les cycles en cours, l'avancement jour par jour, les réglages | Administrateur, membre |
| Démarrer, arrêter un cycle | Administrateur, membre |
| Modifier les réglages d'automatisation | Administrateur |

Les invités n'ont pas accès au graphique jour par jour : il donne des comptes globaux, comme le détail d'un cycle dans Plane, que les invités ne voient pas non plus.

## Utiliser par l'API

Routes sous `/api/plus/cycles/workspaces/<espace>/…`, avec la clé d'API (`X-API-Key`). Le SDK `plane-sdk` ne prévoit pas ces actions.

| Méthode | Chemin | Droits | Corps / réponse |
| --- | --- | --- | --- |
| GET | `active-cycles/` | membre de l'espace | Cycles en cours des projets de l'utilisateur |
| GET | `projects/<projet>/settings/` | admin, membre | Réglages d'automatisation |
| PATCH | `projects/<projet>/settings/` | admin | `{"auto_transfer": true, "auto_schedule": true, "cycle_duration_days": 14, "gap_days": 0, "upcoming_count": 2, "name_template": "Sprint {n}"}` ; réponse avec `created_cycle_ids` |
| POST | `projects/<projet>/cycles/<cycle>/start/` | admin, membre | Démarre un cycle à venir |
| POST | `projects/<projet>/cycles/<cycle>/stop/` | admin, membre | `{"transfer_to_cycle_id": "<id>"}` (facultatif) ; réponse avec `transfer` |
| GET | `projects/<projet>/cycles/<cycle>/daily-progress/` | admin, membre | `days` : un relevé par jour et par groupe d'état |

Exemple :

```bash
curl -X POST -H "X-API-Key: $PLANE_API_KEY" \
  https://plane.exemple.fr/api/plus/cycles/workspaces/demo/projects/<projet>/cycles/<cycle>/stop/ \
  -H "Content-Type: application/json" -d '{"transfer_to_cycle_id": "<cycle suivant>"}'
```

Une erreur métier répond 400 avec un message en français, par exemple `{"error": "Un autre cycle du projet est en cours sur cette période : arrêtez-le d'abord."}`.

## Utiliser par le MCP

Outil `plus_cycle` :

| Action | Paramètres |
| --- | --- |
| `list_active` | — |
| `start` | `project_id`, `cycle_id` |
| `stop` | `project_id`, `cycle_id`, `transfer_to_cycle_id` (facultatif) |
| `daily_progress` | `project_id`, `cycle_id` |
| `get_settings` | `project_id` |
| `update_settings` | `project_id` et les réglages à changer |

La création, la modification et le transfert manuel des cycles passent par l'outil officiel `cycle`.

## Limites connues

- **Pas d'avancement en points d'estimation** : le graphique jour par jour compte des tâches.
- **Changer la durée ou la pause ne touche pas les cycles déjà créés** : seuls les prochains cycles sont concernés.
- Le passage horaire tient compte du fuseau de chaque projet : un cycle se termine à 23 h 59, heure du projet.
- Textes en français uniquement (voir [Mise en route](Mise-en-route#limites-communes-à-tous-les-lots)).
