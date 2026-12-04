# Lot 12 — Bases de données dans les pages

Insérer dans une page un tableau typé, à la manière de Notion en version raisonnable : colonnes de différents types, édition en ligne, tri, filtres, vue en colonnes (kanban), fiche par ligne, import et export CSV. Valable pour les pages de projet, les pages du wiki et les pages partagées.

> Application à activer : `plane_plus.pagedb`, après `plane_plus.wiki` (voir [Mise en route](Mise-en-route)).

## Ce que vous pouvez faire

| # | Fonctionnalité | Où la trouver | Ce qu'elle fait |
| --- | --- | --- | --- |
| 4.13 | Bases de données dans les pages | Éditeur : « / » > **Base de données** ; dans le bloc : barre d'outils et en-têtes de colonnes | Un tableau typé rattaché à la page. **Colonnes** : texte, nombre, date, case à cocher, sélection (choix colorés), multi-sélection, personne (membre de l'espace), tâche Plane, URL. **Vue « Tableau »** : édition en ligne de chaque cellule, ajout et suppression de lignes et de colonnes, menu de colonne (renommer, changer le type avec conversion des valeurs, modifier les choix, trier, supprimer), **tri** (5 niveaux) et **filtres** (toutes les conditions). **Vue « Colonnes »** (kanban) groupée par une colonne « Sélection » : glisser une carte change sa valeur, un clic ouvre la fiche de la ligne. **Import / export CSV**. |

Bon à savoir :

- **Insertion** : la commande « / » insère le bloc et crée aussitôt une base « Base sans titre » (colonnes Nom, État, Date). Un bloc vide reçu d'une autre personne (insertion en cours chez elle) ne crée rien : il propose « Créer une base » ou de **réinsérer une base de la page** dont le bloc a été retiré.
- **Retirer le bloc** ne supprime pas la base (une ancienne version de la page peut la réafficher) ; « … » > **Supprimer la base** la supprime pour de bon, après confirmation.
- **Un bloc copié dans une autre page** affiche la base de la page d'origine (avec ses droits) et propose « En faire une copie ici ».
- **Saisie** : « 12,5 » ou « 1 200 » pour un nombre, « 31/12/2026 » pour une date, « oui / non » pour une case, libellé d'un choix, e-mail ou nom d'une personne, « PRJ-12 » pour une tâche ; « exemple.fr » devient `https://exemple.fr`. Une valeur invalide est refusée avec un message en français.
- **Changer le type d'une colonne** convertit les valeurs par leur texte (vers une sélection, les textes distincts deviennent des choix) ; celles qui ne passent pas sont vidées.
- **Tri et filtres** sont enregistrés pour tous les lecteurs par ceux qui peuvent modifier la page ; un lecteur trie et filtre pour lui seul, le temps de sa visite. Les cellules vides vont toujours en fin de tri.
- **Mise à jour** : le bloc relit la base toutes les 15 secondes et au retour sur l'onglet ; une cellule modifiée s'affiche aussitôt.
- **Tâche inaccessible** : une cellule « tâche » que la personne ne peut pas lire affiche « Tâche inaccessible », sans identifiant ni titre.

## Pas à pas

### Insérer une base dans une page

Dans l'éditeur, tapez **/** puis choisissez **Base de données** : une nouvelle base (Nom, État, Date) est insérée dans la page.

![Dans l'éditeur, « / » > « Base de données » insère une nouvelle base (Nom, État, Date) dans la page.](images/lot12-06-commande-base.png)

*Figure 1. Dans l'éditeur, « / » > « Base de données » insère une nouvelle base (Nom, État, Date) dans la page.*

### Remplir et modifier la base

1. Chaque cellule se modifie en ligne ; **Nouvelle ligne** ajoute une ligne. Les colonnes peuvent être de types différents : texte, sélection colorée, personne, date, nombre, case à cocher, tâche Plane, lien, étiquettes.

![Une base de données dans une page](images/lot12-01-base-dans-une-page.png)

*Figure 2. Une base de données dans une page : texte, sélection colorée, personne, date, nombre, case à cocher, tâche Plane, lien et étiquettes. Chaque cellule se modifie en ligne ; la vue est triée par échéance.*

2. Dans une cellule « Sélection », choisissez parmi les choix colorés de la colonne, ou créez-en un en le tapant.

![Une cellule « Sélection »](images/lot12-02-cellule-selection.png)

*Figure 3. Une cellule « Sélection » : on choisit parmi les choix colorés de la colonne, ou on en crée un en le tapant.*

3. Cliquez sur l'en-tête d'une colonne pour la renommer, changer son type (les valeurs sont converties), trier ou la supprimer.

![Le menu d'une colonne](images/lot12-03-menu-colonne.png)

*Figure 4. Le menu d'une colonne : renommer, changer de type (les valeurs sont converties), trier, supprimer.*

### Trier et filtrer

**Trier** ajoute jusqu'à cinq tris successifs ; **Filtrer** ajoute des conditions par colonne (contient, est, avant le, est vide…). La vue est enregistrée pour tous les lecteurs de la page.

![« Trier »](images/lot12-04-tri.png)

*Figure 5. « Trier » : jusqu'à cinq tris successifs. « Filtrer » ajoute des conditions par colonne (contient, est, avant le, est vide…). La vue est enregistrée pour tous les lecteurs de la page.*

### Importer, exporter, supprimer

Le menu **« … »** de la base propose l'export CSV (lignes affichées, séparateur « ; » pour Excel), l'import d'un CSV (les colonnes inconnues sont créées) et la suppression de la base.

![Le menu « … » de la base](images/lot12-05-import-export.png)

*Figure 6. Le menu « … » de la base : export CSV (séparateur « ; » pour Excel), import d'un CSV (les colonnes inconnues sont créées), suppression de la base.*

### Afficher la base en colonnes

1. Cliquez sur **Colonnes** dans la barre de la base : les lignes deviennent des cartes, groupées par une colonne « Sélection ». Glissez une carte d'une colonne à l'autre pour changer sa valeur.

![Une base du wiki affichée « en colonnes », groupée par une colonne « Sélection »](images/lot12-07-vue-colonnes.png)

*Figure 7. Une base du wiki affichée « en colonnes », groupée par une colonne « Sélection » : on glisse une carte d'une colonne à l'autre pour changer sa valeur.*

2. Un clic sur une carte ouvre la fiche de la ligne : toutes ses valeurs, modifiables, et **Supprimer la ligne**.

![Un clic sur une carte ouvre la fiche de la ligne](images/lot12-08-fiche-ligne.png)

*Figure 8. Un clic sur une carte ouvre la fiche de la ligne : toutes ses valeurs, modifiables.*

## Qui peut faire quoi

| Action | Qui |
| --- | --- |
| Voir une base, l'exporter | Toute personne qui peut lire la page de la base (règles du [lot 6](Lot-6-Wiki) : wiki, projet, page privée, partages) |
| Créer, modifier (nom, vue, colonnes, lignes), importer, supprimer | Toute personne qui peut **modifier** la page ; un partage « modification » suffit (même à un invité) |
| Page verrouillée ou archivée | Base en lecture seule pour tous |
| Tâche dans une cellule | Choisie parmi les projets dont on lit les tâches ; affichée seulement à ceux qui peuvent la lire |

Refus de lecture : 404 (la base d'une page privée n'est jamais confirmée).

## Utiliser par l'API

Toutes les routes acceptent la clé d'API (`X-API-Key`). Erreurs métier : 400 `{"error": "message en français"}`. Le SDK `plane-sdk` n'a rien pour les bases de données dans les pages : routes propres à Altitude uniquement.

Préfixe : `/api/plus/pagedb/workspaces/<slug>/`.

| Méthode | Chemin | Droits | Rôle / corps |
| --- | --- | --- | --- |
| GET | `pages/<page>/databases/` | lecture | Bases de la page : `id`, `name`, `column_count`, `row_count`, `in_page` (le bloc est dans le contenu actuel) |
| POST | `pages/<page>/databases/` | modification | Crée : `{"name"?, "columns"?: [{"name", "type"?, "options"?}], "rows"?: [{colonne: valeur}], "view"?}` ou `{"name"?, "csv"}` → 201, la base complète |
| GET | `databases/<base>/` | lecture | Base : `columns`, `rows`, `view`, `people`, `work_items`, `can_edit`, `page`. `?apply_view=true` : vue enregistrée ; `?sorts=[…]&filters=[…]` (JSON) : ponctuels |
| PATCH / DELETE | `databases/<base>/` | modification | `{"name"?, "view"?: {"layout": "table"\|"board", "sorts": [{"column", "direction"}], "filters": [{"column", "operator", "value"}], "group_by"}}` (colonnes par identifiant ou nom) / supprime (204) |
| POST | `databases/<base>/duplicate/` | lecture + modification de la page cible | `{"page_id"}` : copie colonnes, lignes et vue |
| POST | `databases/<base>/columns/` | modification | `{"name", "type"?, "options"?, "position"?, "width"?}` |
| PATCH / DELETE | `databases/<base>/columns/<colonne>/` | modification | Renomme, change le type (conversion), les choix, la position, la largeur / supprime (une base garde au moins une colonne) |
| GET / POST | `databases/<base>/rows/` | lecture / modification | Lignes / ajoute `{"values": {colonne: valeur}}` ou `{"rows": [...]}` (tout ou rien) |
| POST | `databases/<base>/rows/delete/` | modification | `{"ids": [...]}` |
| GET / PATCH / DELETE | `databases/<base>/rows/<ligne>/` | lecture / modification | Une ligne / `{"values": {...}}` (`null` vide la cellule), `"position"` / supprime |
| GET | `databases/<base>/export/` | lecture | CSV (`?delimiter=;`, `?apply_view=true`) ; `?format=json` → `{"name", "csv"}` |
| POST | `databases/<base>/import/` | modification | `{"csv": "…", "create_columns"?: true}` ou fichier `file` (multipart) |
| GET | `databases/<base>/people/?search=` | lecture | Membres de l'espace (colonne « personne ») |
| GET | `databases/<base>/work-items/?search=` | lecture | Tâches lisibles (`PRJ-12` ou mot du titre, 10 au plus) |

Types de colonnes : `text`, `number`, `date`, `checkbox`, `select`, `multi_select`, `person`, `work_item` (ou `workitem`), `url`. Opérateurs de filtre : texte et URL `contains`, `not_contains`, `is`, `is_not` ; nombre et date `is`, `is_not`, `gt`, `gte`, `lt`, `lte` ; case `checked`, `unchecked` ; sélection `is`, `is_not` ; multi-sélection `contains`, `not_contains` ; personne `is`, `is_not` (valeur `"me"` possible) ; tâche `contains`, `is` ; partout sauf la case : `is_empty`, `is_not_empty`.

```bash
curl -X POST -H "X-API-Key: $PLANE_API_KEY" -H "Content-Type: application/json" \
  https://plane.exemple.fr/api/plus/pagedb/workspaces/demo/pages/<page>/databases/ \
  -d '{"name": "Stock", "columns": [{"name": "Article"}, {"name": "Quantité", "type": "number"}],
       "rows": [{"Article": "Vis", "Quantité": 40}]}'
```

## Utiliser par le MCP

Outil **`plus_wiki`** : `database_list`, `database_get`, `database_create`, `database_update`, `database_delete`, `database_column` (ajoute, ou modifie avec `item_id`), `database_column_delete`, `database_row` (ajoute, ou modifie avec `item_id`), `database_row_delete`, `database_export` (texte CSV), `database_import`. Paramètres : `page_id`, `database_id`, `item_id` (colonne ou ligne), `data` (**objet JSON en chaîne**, même forme que les corps de l'API).

Exemple : `plus_wiki` avec `{"action": "database_row", "database_id": "<base>", "data": "{\"values\": {\"Nom\": \"Ligne 1\", \"Prix\": \"12,5\"}}"}`.

## Limites connues

- **Pas de temps réel** dans la base : les modifications des autres apparaissent sous 15 s (ou au retour sur l'onglet) ; si deux personnes modifient la même cellule, la dernière l'emporte.
- **Une seule vue par base**, partagée ; pas de vues nommées, de calendrier ni de galerie ; pas de formules, de relations entre bases, de cumuls ni de colonnes « créé le / par ».
- **Pas de glisser-déposer des lignes** dans le tableau (ordre d'ajout, ou tri) ; pas de redimensionnement des colonnes à la souris (la largeur se règle par l'API).
- **Historique des versions** : une ancienne version de la page réaffiche la base **dans son état actuel** (les données de la base ne sont pas versionnées) ; la comparaison de versions ([lot 7](Lot-7-Editeur-de-pages)) ne montre pas le bloc.
- **Recherche et exports de pages** ([lot 8](Lot-8-Recherche-et-statistiques)) : le contenu des bases n'est ni cherché ni exporté avec la page (le CSV de chaque base, oui).
- **Page dupliquée par Plane** (« Faire une copie ») : le bloc copié montre la base de la page d'origine ; « En faire une copie ici » la duplique.
- **Personne et tâche** : une seule valeur par cellule ; le filtre « personne » propose « Moi » et les personnes déjà présentes dans la base.
- **Plafonds** : 50 colonnes, 5 000 lignes, 100 choix par sélection, CSV de 2 Mo.
- Textes en français uniquement (voir [Mise en route](Mise-en-route#limites-communes-à-tous-les-lots)).
