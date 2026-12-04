# Données de démonstration

Altitude fournit un jeu de données de démonstration, celui qui a servi aux captures de ce wiki. Il se charge sur une **instance de développement ou d'essai**, jamais en production : il crée des personnes, des projets et des contenus fictifs.

## Charger les données

Sur l'instance locale de développement (voir la section « Développement et tests » du [README](https://github.com/jfminatchy/Altitude#-développement-et-tests)) :

```bash
docker compose -f docker-compose-local.yml -f docker-compose-local.plus.yml -p altitude-dev exec api \
  python manage.py shell -c "from plane_plus.seed_demo import run; run()"
```

Le chargement est **relançable sans doublon**. Il crée l'espace « Démo », le compte de démonstration (ses identifiants sont dans le README) et deux projets, **Application mobile** (`APP`) et **Site vitrine** (`WEB`), puis ajoute les données de chaque lot dont l'application est activée.

## Ce que contient chaque lot

| Lot | Données créées |
| :-: | -------------- |
| [1](Lot-1-Cycles) | Cycles des deux projets, dont le **Sprint 12** en cours et le **Sprint 13** à venir sur l'application mobile, et « Refonte accueil » en cours sur le site vitrine. |
| [2](Lot-2-Modeles-et-recurrence) | Projet Application mobile : modèles de tâches « Rapport d'anomalie » (3 sous-tâches) et « Nouvelle fonctionnalité », modèle de page « Compte rendu de réunion ». Espace : modèle de tâche « Revue de code », modèle de page « Note de cadrage », modèle de projet « Projet client » (6 états, 3 libellés, 3 modules, 3 tâches et une page de départ). Tâches récurrentes « Revue hebdomadaire {date} » (chaque lundi, échéance à 2 jours) et « Vérifier les sauvegardes » (chaque jour, quatre tâches déjà créées). |
| [3](Lot-3-Temps-passe) | La collègue **Awa Diallo**, membre des projets ; trois semaines de temps pour elle et pour le compte de démonstration ; une semaine **validée**, une **en attente** sur l'application mobile et une **refusée** (« Il manque le détail du jeudi. ») sur le site vitrine. |
| [4](Lot-4-Pilotage-des-projets) | Application mobile **En cours**, Site vitrine **Planifié**, avec dates et responsable ; jalons **Bêta privée** (en retard), **Version 1.0** et **Lancement public** ; module **Paiement** ; mises à jour du projet (en bonne voie, puis **à risque** avec un commentaire), du Sprint 12 et du module Paiement (**en retard**). |
| [5](Lot-5-Operations-sur-les-taches) | Couleurs des états (pour que les barres du Gantt soient visibles) ; libellés « Front », « Back », « Demande client » et module « Paiements » sur l'application mobile ; planning daté du site vitrine (Maquette, Intégration, Contenus, Recette, Mise en ligne) relié par quatre dépendances, dont **une non respectée** (la Recette commence avant la fin de l'Intégration). |
| [6](Lot-6-Wiki) | La collègue **Camille Martin** ; collection publique **Procédures** (« Accueil de l'équipe » › « Arrivée d'un nouveau collaborateur » › « Checklist du premier jour », et « Astreinte et incidents ») ; collection privée **Direction** (Camille en lecture) avec « Budget 2027 » ; « Glossaire » et la page privée « Notes de réunion client », partagée avec Camille ; dans l'application mobile, « Spécifications » › « API d'authentification » et la page privée « Rétrospective du sprint 12 ». |
| [7](Lot-7-Editeur-de-pages) | Page de projet **« Plan de livraison »** avec trois blocs « tâche » et quatre versions ; page du wiki **« Architecture du service »** avec un diagramme Draw.io ; un lien manuel entre la tâche « Écran de connexion » et cette page. |
| [8](Lot-8-Recherche-et-statistiques) | « Procédure de sauvegarde des serveurs » (sous-page d'« Astreinte et incidents »), « Ancienne procédure de déploiement » (page orpheline, lue il y a 120 jours), « Plan de tests de la version 2.0 » ; un mois de consultations et plusieurs versions, pour les statistiques. Recherches à essayer : « sauvegarde », « procedure deploiement ». |
| [9](Lot-9-Demandes-entrantes-et-clients) | Réception activée sur l'application mobile ; formulaire public **« Signaler un problème »** ; adresse e-mail du projet activée ; clients **Acme Industrie**, **Boulangerie Ti Pain**, **Mairie de Basse-Terre**, avec les propriétés **Offre**, **Licences**, **Renouvellement** ; trois demandes dans la réception (deux par formulaire, une par e-mail), dont deux rattachées automatiquement à leur client ; deux tâches liées à Acme et une demande notée à la main. |
| [10](Lot-10-Portefeuille) | Équipe **Équipe produit** (les deux projets) ; initiative **Lancement 2027** ; tableau de bord public **Pilotage du portefeuille** ; versions **Version 0.9** (publiée) et **Version 1.0** (à venir), avec numéros, étiquettes, notes générées, un lien et un commentaire. |
| [11](Lot-11-Evenements) | Événements du journal d'audit (changement de priorité, arrivée de Léa Khan devenue administratrice, connexion) ; 4 règles automatiques et leurs exécutions ; dépôt GitHub `acme/application-mobile` relié, avec une branche, un push et une pull request fusionnée rejoués. |
| [12](Lot-12-Bases-de-donnees) | Page **« Suivi des livrables »** (application mobile) avec la base **« Livrables »** (une colonne de chaque type, triée par échéance) ; page du wiki **« Veille fournisseurs »** avec la base **« Fournisseurs »** affichée en colonnes. |

## Captures d'écran

Les captures de ce wiki sont produites par des scénarios automatisés (Playwright) qui parcourent l'interface en français sur ces données. La plupart n'enregistrent rien ; certains ouvrent des pages (consultations du lot 8), envoient une demande par le formulaire public (lot 9) ou demandent un export.
