# Mise en route

Altitude ajoute ses fonctionnalités à Plane sans modifier son cœur : chaque lot est une **application** à part, activée par une variable d'environnement, avec ses propres tables. Le code de Plane n'est touché qu'à quelques endroits, tous recensés dans le fichier `PATCHES.md` du dépôt. Chaque fonctionnalité s'utilise de trois façons : dans l'interface, par l'API et par le serveur MCP.

## Les applications

| Lot | Thème | Application(s) |
| :-: | ----- | -------------- |
| — | Socle commun (obligatoire) | `plane_plus.core` |
| 1 | [Cycles](Lot-1-Cycles) | `plane_plus.cycles` |
| 2 | [Modèles et tâches récurrentes](Lot-2-Modeles-et-recurrence) | `plane_plus.templates` |
| 3 | [Temps passé](Lot-3-Temps-passe) | `plane_plus.worklogs`, `plane_plus.exports` (file d'export, utilisée aussi par les lots 8 et 11) |
| 4 | [Pilotage des projets](Lot-4-Pilotage-des-projets) | `plane_plus.pilotage` |
| 5 | [Opérations sur les tâches](Lot-5-Operations-sur-les-taches) | `plane_plus.bulk` |
| 6 | [Wiki](Lot-6-Wiki) | `plane_plus.wiki` |
| 7 | [Éditeur de pages](Lot-7-Editeur-de-pages) | `plane_plus.editor` |
| 8 | [Recherche et statistiques des pages](Lot-8-Recherche-et-statistiques) | `plane_plus.pagesearch` |
| 9 | [Demandes entrantes et clients](Lot-9-Demandes-entrantes-et-clients) | `plane_plus.intake`, `plane_plus.customers` |
| 10 | [Portefeuille](Lot-10-Portefeuille) | `plane_plus.portfolio` |
| 11 | [Événements](Lot-11-Evenements) | `plane_plus.events`, `plane_plus.automations`, `plane_plus.github` |
| 12 | [Bases de données dans les pages](Lot-12-Bases-de-donnees) | `plane_plus.pagedb` |

## Activer les fonctionnalités (ordre des applications)

Les applications actives sont listées dans la variable `PLANE_EXTRA_APPS`, à donner aux conteneurs `api`, `worker` et `beat-worker` (dans `plane.env` avec la surcouche Altitude). Par défaut, les images d'Altitude activent les 17 applications. Pour écrire la liste à la main, respectez **cet ordre** :

```
PLANE_EXTRA_APPS=plane_plus.core,plane_plus.cycles,plane_plus.wiki,plane_plus.editor,plane_plus.templates,plane_plus.exports,plane_plus.worklogs,plane_plus.pilotage,plane_plus.bulk,plane_plus.pagesearch,plane_plus.intake,plane_plus.customers,plane_plus.portfolio,plane_plus.pagedb,plane_plus.events,plane_plus.automations,plane_plus.github
```

L'ordre compte :

- le wiki (`plane_plus.wiki`) avant l'éditeur (`plane_plus.editor`), la recherche (`plane_plus.pagesearch`) et les bases de données (`plane_plus.pagedb`) ;
- la file d'export (`plane_plus.exports`) avant le temps passé (`plane_plus.worklogs`) et la recherche (`plane_plus.pagesearch`) ;
- le flux d'événements (`plane_plus.events`) avant les automatisations et GitHub, qui refusent de démarrer sans lui.

Appliquez ensuite les migrations (`python manage.py migrate`, fait automatiquement par le conteneur `migrator`).

Une valeur inconnue **fait échouer le démarrage** : une faute de frappe ne peut pas désactiver une fonctionnalité en silence. Le front affiche toujours les écrans d'Altitude, sans vérifier que l'application correspondante est activée côté serveur : **activez toutes les applications listées ci-dessus**.

`GET /api/plus/core/status/` renvoie la liste des extensions actives.

## Réglages propres à Altitude

À ajouter dans `plane.env` si besoin ; toutes les autres variables sont celles de Plane.

| Variable | Défaut | Rôle |
| -------- | ------ | ---- |
| `PLANE_EXTRA_APPS` | les 17 applications | Applications activées (voir plus haut) |
| `PLUS_LIVE_URL` | `http://live:3000/live` | Serveur temps réel vu depuis l'API (restauration des versions de pages, [lot 7](Lot-7-Editeur-de-pages)) |
| `PLUS_DRAWIO_URL` | `https://embed.diagrams.net` | Votre propre instance de diagrams.net ([lot 7](Lot-7-Editeur-de-pages)) |
| `PLANE_PLUS_INTAKE_*` | — | Formulaires publics et boîte e-mail des demandes entrantes ([lot 9](Lot-9-Demandes-entrantes-et-clients#configuration-de-la-boîte-e-mail)) |

Les tâches planifiées d'Altitude (report et planification des cycles, tâches récurrentes, relève des e-mails, purge du journal d'audit…) sont inscrites automatiquement par les migrations : le `worker` et le `beat-worker` doivent avoir la même valeur de `PLANE_EXTRA_APPS` que l'`api`.

## Utiliser l'API

Les routes d'Altitude acceptent la clé d'API de Plane (Profil > Jetons d'accès personnels), dans l'en-tête `X-API-Key`, ainsi que la session du navigateur.

- Quand une fonctionnalité existe dans l'API de la version payante de Plane, Altitude sert **le même chemin et le même format** : le SDK officiel `plane-sdk` (0.3.3) fonctionne tel quel (modèles, collections, clients, temps passé, initiatives, tableaux de bord, versions…).
- Les autres routes sont sous `/api/plus/<application>/…`.
- Les erreurs métier répondent `400` avec un message en français : `{"error": "…"}`. Un refus de lecture sur un objet privé répond `404`, pour ne jamais confirmer qu'il existe.

Chaque page de lot donne ses routes.

```bash
curl -H "X-API-Key: $PLANE_API_KEY" https://plane.exemple.fr/api/plus/core/status/
```

## Utiliser le serveur MCP

Le serveur [Altitude-MCP](https://github.com/jfminatchy/Altitude-MCP) est un fork du serveur MCP officiel de Plane : tous les outils officiels sont là, plus quatre outils regroupés :

| Outil | Contenu |
| ----- | ------- |
| `plus_cycle` | Cycles ([lot 1](Lot-1-Cycles)) |
| `plus_work` | Tâches : modèles et récurrences ([lot 2](Lot-2-Modeles-et-recurrence)), temps passé et exports ([lot 3](Lot-3-Temps-passe)), modifications en masse et dépendances ([lot 5](Lot-5-Operations-sur-les-taches)) |
| `plus_wiki` | Wiki ([lot 6](Lot-6-Wiki)), versions et diagrammes ([lot 7](Lot-7-Editeur-de-pages)), recherche, statistiques, exports de pages ([lot 8](Lot-8-Recherche-et-statistiques)), bases de données ([lot 12](Lot-12-Bases-de-donnees)) |
| `plus_project` | Pilotage ([lot 4](Lot-4-Pilotage-des-projets)), demandes entrantes et clients ([lot 9](Lot-9-Demandes-entrantes-et-clients)), équipes et portefeuille ([lot 10](Lot-10-Portefeuille)), journal d'audit, automatisations, GitHub ([lot 11](Lot-11-Evenements)) |

Configuration en local (stdio) :

```bash
PLANE_API_KEY=<clé d'API>
PLANE_BASE_URL=https://plane.exemple.fr
PLANE_WORKSPACE_SLUG=<espace>
uv run python -m plane_mcp stdio
```

> [!IMPORTANT]
> Les outils d'Altitude demandent une clé d'API : la connexion OAuth n'est pas prise en charge par les routes `/api/plus/`.

## Limites communes à tous les lots

- **Textes en français uniquement** : les écrans d'Altitude ne passent pas par le système de traduction de Plane. Certains libellés de Plane lui-même restent en anglais dans les captures.
- **Le front ne vérifie pas que l'application est activée côté serveur** : activez-les toutes.
