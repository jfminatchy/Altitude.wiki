# Altitude — documentation utilisateur

**Altitude** est une distribution auto-hébergée de [Plane](https://github.com/makeplane/plane), l'outil open source de gestion de projet. Elle part de l'édition Community de Plane (v1.5.1) et y ajoute **40 fonctionnalités** des offres payantes Pro, Business et Enterprise : wiki, suivi du temps, modèles, tableaux de bord, initiatives, journal d'audit, automatisations, formulaires publics, bases de données dans les pages, et d'autres encore.

- **Tout est gratuit et auto-hébergé** : pas de clé de licence, pas de limite d'utilisateurs, vos données restent sur votre serveur.
- **Le cœur de Plane n'est presque pas modifié** : chaque lot de fonctionnalités est une application à part, activée par une variable d'environnement.
- **Chaque fonctionnalité s'utilise de trois façons** : dans l'interface web, par l'API REST (clé d'API de Plane) et par le serveur MCP [Altitude-MCP](https://github.com/jfminatchy/Altitude-MCP), pour les assistants IA.

Ce wiki reprend le guide des fonctionnalités : pour chaque lot, ce que fait chaque fonctionnalité, comment s'en servir pas à pas (avec les captures d'écran), qui a le droit de faire quoi, l'API, les actions MCP et les limites connues.

## Les 12 lots

| Lot | Thème | Ce que vous obtenez |
| :-: | ----- | ------------------- |
| 1 | [Cycles](Lot-1-Cycles) | Cycles en cours de tout l'espace · démarrage et arrêt manuels · report automatique des tâches non terminées · création automatique des cycles · avancement jour par jour |
| 2 | [Modèles et tâches récurrentes](Lot-2-Modeles-et-recurrence) | Modèles de tâches, de pages et de projets · tâches récurrentes |
| 3 | [Temps passé](Lot-3-Temps-passe) | Saisie du temps sur les tâches · feuilles de temps · validation par semaine avec motif de refus · exports |
| 4 | [Pilotage des projets](Lot-4-Pilotage-des-projets) | États de projet · vues d'ensemble des projets et des modules · mises à jour de statut · jalons |
| 5 | [Opérations sur les tâches](Lot-5-Operations-sur-les-taches) | Modifications en masse · dépendances dans le Gantt, avec alerte en cas de non-respect |
| 6 | [Wiki](Lot-6-Wiki) | Wiki de l'espace · collections publiques ou privées · pages imbriquées · partage avec des personnes précises |
| 7 | [Éditeur de pages](Lot-7-Editeur-de-pages) | Historique des versions avec comparaison et restauration · tâches intégrées dans les pages · diagrammes Draw.io · pages liées |
| 8 | [Recherche et statistiques des pages](Lot-8-Recherche-et-statistiques) | Recherche plein texte insensible aux accents · exports de pages · statistiques par page et par espace |
| 9 | [Demandes entrantes et clients](Lot-9-Demandes-entrantes-et-clients) | Formulaires publics · demandes par e-mail · fiches clients liées aux tâches |
| 10 | [Portefeuille](Lot-10-Portefeuille) | Équipes · initiatives · tableaux de bord à widgets · versions (releases) |
| 11 | [Événements](Lot-11-Evenements) | Journal d'audit avec avant / après · règles automatiques · intégration GitHub |
| 12 | [Bases de données dans les pages](Lot-12-Bases-de-donnees) | Tableaux typés dans l'éditeur : tri, filtres, vue en colonnes, fiche par ligne, import et export CSV |

Pages transverses :

- [Mise en route](Mise-en-route) : activer les fonctionnalités (ordre des applications), réglages, utiliser l'API et le serveur MCP ;
- [Données de démonstration](Donnees-de-demonstration) : le jeu de données qui a servi aux captures, pour essayer chaque lot ;
- [Vérifications](Verifications) : les tests et essais faits sur la version documentée.

## Installation (résumé)

Altitude se déploie comme Plane, avec le `docker-compose.yml` officiel et une surcouche qui remplace les images par celles d'Altitude (publiées sur `ghcr.io`). Prérequis : Docker avec Compose v2, 4 Go de RAM, une machine `linux/amd64`.

1. Récupérer le `docker-compose.yml`, le fichier de variables (`plane.env`) et la surcouche `docker-compose.altitude.yml` ;
2. régler au minimum `WEB_URL`, `CORS_ALLOWED_ORIGINS`, `SECRET_KEY` et `LIVE_SERVER_SECRET_KEY` ;
3. démarrer avec `docker compose -f docker-compose.yml -f docker-compose.altitude.yml --env-file plane.env up -d`, puis ouvrir `WEB_URL` (l'écran `/god-mode` crée le compte administrateur de l'instance).

Les commandes complètes, les images publiées et les réglages propres à Altitude sont dans le README du dépôt : **[Installation](https://github.com/jfminatchy/Altitude#-installation)**. Pour choisir les fonctionnalités actives, voir [Mise en route](Mise-en-route).

## Serveur MCP

Le serveur **[Altitude-MCP](https://github.com/jfminatchy/Altitude-MCP)** est un fork du serveur MCP officiel de Plane : il garde tous les outils officiels (qui fonctionnent avec les routes qu'Altitude sert en plus) et ajoute quatre outils regroupés, `plus_cycle`, `plus_wiki`, `plus_work` et `plus_project`, qui couvrent le reste. Chaque page de lot liste les actions MCP qui le concernent.

> [!NOTE]
> Altitude est un projet indépendant. Il n'est ni affilié à Plane Software, Inc., ni soutenu par elle. « Plane » est une marque de son propriétaire ; il n'apparaît ici que pour désigner le logiciel d'origine.
