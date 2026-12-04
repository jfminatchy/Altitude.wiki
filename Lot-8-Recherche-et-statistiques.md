# Lot 8 — Recherche et statistiques des pages

Chercher dans le titre **et le contenu** de toutes les pages (wiki et projets) sans se soucier des accents, exporter des pages en Markdown, HTML ou PDF, et savoir quelles pages sont lues, par qui, et lesquelles ne le sont plus.

> Application à activer : `plane_plus.pagesearch`, après `plane_plus.wiki` (le démarrage échoue sinon) ; `plane_plus.exports` est nécessaire pour les exports. Voir [Mise en route](Mise-en-route).

## Ce que vous pouvez faire

| # | Fonctionnalité | Où la trouver | Ce qu'elle fait |
| --- | --- | --- | --- |
| 4.7 | Recherche dans le contenu | Wiki > champ **Rechercher dans les pages** ; **Ctrl+K** partout (section « Pages ») | Cherche dans le **titre et le contenu** des pages du wiki et des pages de projet, selon vos droits de lecture (pages privées, collections privées, partages, invités). Classement par pertinence (le titre compte plus que le contenu), extrait avec les mots trouvés surlignés. Insensible aux accents et aux majuscules, par début de mot (« proc » trouve « procédure ») et par racine (« procédures » trouve « procédure »). Tous les mots saisis doivent être présents. Filtres : wiki, projets, un projet, pages archivées. Dans Ctrl+K, la recherche de Plane trouve maintenant les pages du wiki et affiche l'extrait sous le titre ; ouverte depuis un projet, elle se limite aux pages du projet, comme Plane. |
| 4.11 | Exports de pages | Menu « … » d'une page > **Exporter…** ; Wiki > **Statistiques et exports** (tout le wiki, une collection, toutes les pages d'un projet) | Markdown, HTML ou PDF, toujours dans une **archive zip** : un fichier par page, les sous-pages dans le dossier de leur page parente, un sommaire. Produit en arrière-plan par la file d'export du [lot 3](Lot-3-Temps-passe), puis téléchargeable 7 jours (liste « Mes exports de pages »). Seules les pages que vous pouvez lire **au moment de la production** entrent dans l'archive. Pages archivées exclues (sauf demande contraire). |
| 4.12 | Statistiques d'une page | Menu « … » d'une page > **Statistiques** | Sur 7, 30 ou 90 jours : consultations et lecteurs distincts, lecteurs par jour (histogramme), total depuis toujours ; dernières consultations (qui, quand) ; contributeurs avec leur nombre de modifications, et l'auteur de la page. |
| 4.12 | Statistiques de l'espace | Wiki > **Statistiques et exports** | Parmi les pages que vous pouvez lire (wiki et projets) : nombre de pages, consultations et lecteurs de la période, lecteurs par jour, **pages les plus lues**, **pages orphelines** (aucune consultation depuis 30, 90, 180 ou 365 jours ; les jamais lues en premier). |

**Consultation** : une personne qui ouvre une page un jour donné (dans son fuseau horaire). Rouvrir la page le même jour ne compte pas une seconde fois. Par jour, « consultations » et « lecteurs » sont donc égaux ; sur une période, les consultations comptent les jours × personnes, les lecteurs distincts les personnes.

**Modification** : une version de l'historique des versions. Plane regroupe en une version les enregistrements successifs d'une même personne pendant quelques minutes : c'est donc le nombre de sessions d'écriture.

## Pas à pas

### Chercher dans les pages

1. Dans le wiki, cliquez sur **Rechercher dans les pages** et tapez vos mots.
2. Les pages les plus pertinentes viennent d'abord, avec un extrait où les mots sont surlignés et l'origine (wiki ou code du projet).
3. Affinez avec les filtres : **Tout**, **Wiki** ou **Projets**, un projet précis, **Inclure les pages archivées**.

![Wiki > « Rechercher dans les pages »](images/lot8-01-recherche-wiki.png)

*Figure 1. Wiki > « Rechercher dans les pages » : le mot est cherché dans le titre et le contenu des pages du wiki et des projets, les plus pertinentes d'abord, avec un extrait où il est surligné. Filtres : wiki ou projets, un projet précis, pages archivées.*

Les accents et les majuscules ne comptent pas : « procedure deploiement » trouve « Ancienne procédure de déploiement ».

![La recherche ne tient compte ni des accents ni des majuscules](images/lot8-02-recherche-sans-accents.png)

*Figure 2. La recherche ne tient compte ni des accents ni des majuscules : « procedure deploiement » trouve « Ancienne procédure de déploiement ». Un début de mot suffit (« sauvegar »).*

La recherche rapide de Plane (**Ctrl+K**) trouve aussi les pages du wiki et le contenu des pages, avec l'extrait sous le titre.

![Ctrl+K (recherche de Plane)](images/lot8-03-ctrl-k.png)

*Figure 3. Ctrl+K (recherche de Plane) : la section « Pages » trouve désormais les pages du wiki et le contenu des pages, avec l'extrait trouvé sous le titre.*

### Voir les statistiques d'une page

Menu **« … »** de la page > **Statistiques** ; choisissez la période (7, 30 ou 90 jours).

![Menu « … » d'une page > Statistiques](images/lot8-04-statistiques-page.png)

*Figure 4. Menu « … » d'une page > Statistiques : consultations et lecteurs distincts sur 7, 30 ou 90 jours, lecteurs par jour, dernières consultations, contributeurs et nombre de modifications.*

### Exporter une page

1. Menu **« … »** de la page > **Exporter…**.
2. Choisissez **Markdown**, **HTML** ou **PDF**, et si les sous-pages sont incluses (rangées en dossiers).
3. **Exporter** : l'archive zip est préparée en arrière-plan ; elle apparaît dans **Mes exports de pages**, téléchargeable 7 jours.

![Menu « … » > Exporter…](images/lot8-05-export-page.png)

*Figure 5. Menu « … » > Exporter… : la page (et ses sous-pages, rangées en dossiers) en Markdown, HTML ou PDF, dans une archive zip préparée en arrière-plan puis téléchargeable 7 jours.*

### Voir les statistiques de l'espace et exporter en masse

1. Dans le wiki, ouvrez **Statistiques et exports** : nombre de pages, consultations, lecteurs par jour, pages les plus lues et pages orphelines (réglez « Sans lecture depuis »).

![Wiki > Statistiques et exports](images/lot8-06-statistiques-espace.png)

*Figure 6. Wiki > Statistiques et exports : pages les plus lues de la période et pages orphelines (aucune lecture depuis 30 à 365 jours), parmi les pages que l'on peut lire.*

2. Plus bas, **Exporter des pages** : choisissez tout le wiki, une collection ou toutes les pages d'un projet, puis le format, et **Exporter**. Quand l'archive est prête, **Télécharger** la donne (un fichier par page et un sommaire).

![Exporter tout le wiki, une collection ou toutes les pages d'un projet](images/lot8-07-export-wiki.png)

*Figure 7. Exporter tout le wiki, une collection ou toutes les pages d'un projet : la demande rejoint la file d'export, puis « Télécharger » donne l'archive (un fichier par page et un sommaire).*

## Qui peut faire quoi

| Donnée | Règle |
| --- | --- |
| Résultats de recherche, listes de statistiques | Pages que la personne peut lire (règles du [lot 6](Lot-6-Wiki)) ; projets archivés écartés comme dans Plane |
| Statistiques d'une page | Toute personne qui peut lire la page (sinon 404) |
| Exports de pages | Administrateurs et membres de l'espace ; seules les pages lisibles sont exportées |

## Utiliser par l'API

Toutes les routes acceptent la clé d'API (`X-API-Key`). Erreurs métier : 400 `{"error": "message"}` ; page ou projet illisible : 404.

### Routes propres à Altitude

Préfixe : `/api/plus/pagesearch/workspaces/<slug>/`.

| Méthode | Chemin | Droits | Paramètres / réponse |
| --- | --- | --- | --- |
| GET | `search/` | Admin, membre, invité de l'espace (pages lisibles) | `?q=sauvegarde&scope=all\|wiki\|projects&project_id=&include_archived=false&limit=20&offset=0` (limit ≤ 50) → résultats avec `rank`, `headline` (extrait HTML avec `<mark>`) |
| POST | `pages/<id>/view/` | Qui peut lire la page | Enregistre la consultation du jour |
| GET | `pages/<id>/stats/` | Qui peut lire la page | `?days=30` (1 à 365) → consultations, lecteurs, `per_day`, `recent_views`, `contributors` |
| GET | `stats/` | Admin, membre, invité de l'espace | `?days=30&orphan_days=90&limit=10&scope=all\|wiki\|projects&project_id=` → `page_count`, `most_read`, `orphans`… |

### Export de pages

Par la file d'export (`/api/plus/exports/workspaces/<slug>/`, voir [lot 3](Lot-3-Temps-passe#file-dexport)) : `POST jobs/` avec `{"kind": "pages", "format": "md" | "html" | "pdf", "params": {...}}` :

| `params` | Pages exportées |
| --- | --- |
| `{"scope": "page", "page_id": "<id>", "include_children": true}` | La page et (par défaut) toutes ses sous-pages |
| `{"scope": "collection", "collection_id": "<id>"}` | Les pages rangées dans une collection du wiki |
| `{"scope": "project", "project_id": "<id>"}` | Toutes les pages du projet |
| `{"scope": "wiki"}` | Tout le wiki visible |
| `"include_archived": true` (avec l'un des précédents) | Ajoute les pages archivées |

Puis `GET jobs/<id>/` (état) et `GET jobs/<id>/download/` (lien signé de 15 minutes vers le `.zip`).

## Utiliser par le MCP

| Besoin | Outil | Actions |
| --- | --- | --- |
| Chercher dans le contenu des pages | `plus_wiki` | `search` (`query`, `scope`, `project_id`, `archived`) |
| Statistiques d'une page, de l'espace | `plus_wiki` | `page_stats` (`page_id`, `days`), `space_stats` (`days`, `orphan_days`, `scope`, `project_id`) |
| Exporter des pages | `plus_wiki` | `export_pages` (`export_scope`, `export_format`, `page_id` / `collection_id` / `project_id`, `skip_children`, `archived`) |
| Suivre et télécharger l'export | `plus_work` | `export_status`, `export_download` (`job_id`) |

L'enregistrement d'une consultation reste propre à l'interface (une consultation par un agent n'a pas de sens).

## Limites connues

- **PDF en texte seul** : pas d'images ni de mise en forme des tableaux ; police standard. Les caractères hors de l'alphabet latin deviennent « ? ». Les **images** ne sont pas incluses dans les archives (en Markdown : « [image : …] », sauf lien absolu).
- **Recherche par mots** : pas de recherche d'expression exacte entre guillemets ni d'exclusion ; tous les mots doivent être présents.
- **Ctrl+K** limite les pages à 10 résultats ; la page de recherche du wiki en affiche jusqu'à 50.
- **Les consultations ne sont comptées que dans l'interface** : une page lue par l'API ou le MCP ne compte pas.
- **Statistiques visibles de tous les lecteurs de la page** (y compris qui l'a lue) : pas de réglage pour les masquer.
- **Exports réservés aux administrateurs et membres de l'espace** : un invité ne peut pas exporter une page qu'on lui a partagée.
- Le contenu des [bases de données](Lot-12-Bases-de-donnees) n'est ni cherché ni exporté avec la page.
- Textes en français uniquement (voir [Mise en route](Mise-en-route#limites-communes-à-tous-les-lots)).
