# Lot 7 — Éditeur de pages

Retrouver, comparer et restaurer les versions d'une page, intégrer des tâches vivantes dans une page (avec les « pages liées » côté tâche) et dessiner des diagrammes Draw.io directement dans l'éditeur. Ces fonctionnalités valent pour les pages de projet, les pages du wiki et les pages partagées.

> Application à activer : `plane_plus.editor`, après `plane_plus.wiki` (voir [Mise en route](Mise-en-route)).

## Ce que vous pouvez faire

| # | Fonctionnalité | Où la trouver | Ce qu'elle fait |
| --- | --- | --- | --- |
| 4.4 | Historique des versions de pages | Page > panneau de droite > **Historique des versions** ; une version s'ouvre en lecture seule | Liste des versions (auteur, date), aperçu, **« Mettre en évidence les modifications »** : comparaison avec le contenu actuel, bloc par bloc (titres, paragraphes, éléments de liste, lignes de tableau, tâches, diagrammes), mots ajoutés et retirés dans un bloc modifié, blocs identiques repliés. **« Restaurer »** : les personnes qui éditent la page reçoivent le contenu restauré en direct, le titre ne change pas, et le contenu d'avant reste dans l'historique. |
| 4.5 | Tâches intégrées dans une page | Éditeur : « / » > **Tâche** ; détail d'une tâche : section **Pages liées** | Le bloc vide propose une recherche par identifiant (`PRJ-12`) ou par mot du titre, parmi les projets où vous pouvez lire les tâches. Le bloc affiche l'identifiant, le titre (lien vers la tâche), l'état, la priorité et les responsables, relus toutes les 30 s et au retour sur l'onglet. Tâche supprimée ou projet inaccessible : « Tâche inaccessible ». À chaque enregistrement d'une page, ses blocs « tâche » deviennent des liens page ↔ tâche ; le détail de la tâche liste les pages qui la citent (bloc ou lien posé par l'API), seulement celles que la personne peut ouvrir. |
| 7.8 | Diagrammes Draw.io | Éditeur : « / » > **Diagramme Draw.io** ; sur un diagramme : **Modifier le diagramme** (ou double-clic) | L'éditeur diagrams.net s'ouvre en plein écran, en français. « Enregistrer » ou « Enregistrer et quitter » garde le diagramme comme **fichier joint de la page** (image SVG modifiable). Chaque enregistrement crée une **révision** qui ne change plus : une ancienne version de la page retrouve le diagramme tel qu'il était. |

Bon à savoir sur les versions : une page garde 20 versions au plus (les plus anciennes sont supprimées), et les enregistrements d'une même personne à moins de 10 minutes d'intervalle se fusionnent dans la même version.

## Pas à pas

### Intégrer une tâche dans une page

1. Dans l'éditeur, tapez **/** puis choisissez **Tâche** (le menu propose aussi **Diagramme Draw.io**).

![Dans l'éditeur, « / » propose désormais « Tâche » (intégrer une tâche) et « Diagramme Draw.io ».](images/lot7-02-commande-tache.png)

*Figure 1. Dans l'éditeur, « / » propose désormais « Tâche » (intégrer une tâche) et « Diagramme Draw.io ».*

2. Dans le bloc vide, cherchez la tâche par son identifiant (`APP-12`) ou par un mot de son titre, puis cliquez sur le résultat.

![Le bloc « Tâche » vide](images/lot7-03-recherche-tache.png)

*Figure 2. Le bloc « Tâche » vide : on cherche la tâche par son identifiant (PRJ-12) ou par un mot de son titre.*

3. Le bloc affiche l'état, la priorité et les responsables de la tâche, relus en direct ; un clic sur le titre ouvre la tâche.

![Des tâches intégrées dans une page](images/lot7-01-taches-dans-la-page.png)

*Figure 3. Des tâches intégrées dans une page : chaque bloc affiche l'état, la priorité et les responsables de la tâche, relus en direct. Un clic sur le titre ouvre la tâche.*

4. Côté tâche, la section **Pages liées** liste les pages qui l'intègrent ou qui y sont liées (par l'API ou le MCP), dans les projets comme dans le wiki.

![Détail d'une tâche](images/lot7-08-pages-liees.png)

*Figure 4. Détail d'une tâche : « Pages liées » liste les pages qui l'intègrent ou qui y sont liées (outil MCP « page » ou API), dans les projets comme dans le wiki.*

### Consulter, comparer et restaurer une version

1. Ouvrez le panneau de droite de la page > **Historique des versions** : chaque version avec son auteur et sa date. Une version s'ouvre en lecture seule.

![Historique des versions (panneau de droite)](images/lot7-04-apercu-version.png)

*Figure 5. Historique des versions (panneau de droite) : chaque version avec son auteur et sa date. Une version s'ouvre en lecture seule.*

2. **Mettre en évidence les modifications** compare la version au contenu actuel : blocs ajoutés en vert, retirés en rouge et barrés, mots changés surlignés dans un bloc modifié.

![« Mettre en évidence les modifications » compare la version au contenu actuel](images/lot7-05-comparaison.png)

*Figure 6. « Mettre en évidence les modifications » compare la version au contenu actuel : blocs ajoutés en vert, retirés en rouge et barrés, mots changés surlignés dans un bloc modifié.*

3. **Restaurer** remet le contenu de la version ; les personnes qui éditent la page le reçoivent en direct et le contenu remplacé reste dans l'historique.

### Dessiner un diagramme Draw.io

1. Dans l'éditeur, **/** > **Diagramme Draw.io** : l'éditeur diagrams.net s'ouvre en plein écran.
2. Dessinez, puis **Enregistrer et quitter** : le diagramme s'affiche dans la page.
3. Pour le reprendre, survolez-le et cliquez sur **Modifier le diagramme** (ou double-cliquez).

![Un diagramme Draw.io dans une page du wiki](images/lot7-07-diagramme.png)

*Figure 7. Un diagramme Draw.io dans une page du wiki. « Modifier le diagramme » ouvre l'éditeur diagrams.net ; le diagramme est enregistré comme fichier joint de la page (SVG modifiable).*

## Réglages (administrateur de l'instance)

| Variable | Défaut | Rôle |
| --- | --- | --- |
| `PLUS_DRAWIO_URL` | `https://embed.diagrams.net` | Éditeur diagrams.net utilisé. Hors ligne, hébergez diagrams.net (image Docker `jgraph/drawio`) et indiquez son adresse. |
| `PLUS_LIVE_URL` | `http://live:3000/live` | Adresse du serveur temps réel vue depuis l'API, nécessaire à la restauration des versions |

## Qui peut faire quoi

| Action | Qui |
| --- | --- |
| Voir les versions, comparer | Toute personne qui peut lire la page (règles du [lot 6](Lot-6-Wiki)) |
| Restaurer une version | Toute personne qui peut modifier la page |
| Rechercher une tâche à intégrer | Parmi les projets dont on peut lire les tâches : membre ou administrateur, invité si le projet l'autorise |
| Voir un bloc « tâche » | Il faut pouvoir lire la tâche ; sinon le bloc affiche « Tâche inaccessible » (la page reste lisible) |
| Pages liées d'une tâche | Ceux qui lisent la tâche ; seules les pages qu'ils peuvent ouvrir sont listées |
| Poser / retirer un lien page ↔ tâche (API) | Administrateurs et membres du projet de la tâche, qui peuvent lire la page ; un lien venant d'un bloc ne se retire pas par l'API |
| Enregistrer un diagramme | Toute personne qui peut modifier la page |
| Lire un diagramme | Toute personne qui peut lire la page du diagramme |

## Utiliser par l'API

Toutes les routes acceptent la clé d'API (`X-API-Key`). Erreurs métier : 400 `{"error": "message en français"}` ; refus de lecture : 404.

### Routes compatibles avec le SDK `plane-sdk` 0.3.3

Préfixe : `/api/v1/workspaces/<slug>/projects/<projet>/work-items/<tâche>/`.

| Méthode | Chemin | Droits / effet |
| --- | --- | --- |
| GET | `pages/` | Pages liées à la tâche (blocs et liens manuels), pages lisibles seulement ; champ `source` en plus |
| POST | `pages/` | `{"page_id": "<page>"}` : lien manuel (administrateur ou membre du projet) |
| GET / DELETE | `pages/<lien>/` | Un lien / le retire (400 si le lien vient d'un bloc de la page) |

### Routes propres à Altitude

Préfixe : `/api/plus/editor/workspaces/<slug>/`.

| Méthode | Chemin | Rôle |
| --- | --- | --- |
| GET | `config/` | `{"drawio_url": "…"}` |
| GET | `pages/<page>/versions/` | Versions, la plus récente d'abord : `id`, `last_saved_at`, `owned_by`, `owned_by_name`, `restored_from` |
| GET | `pages/<page>/versions/<version>/` | Idem, avec le contenu (`description_html`) |
| GET | `pages/<page>/versions/<version>/compare/` | `?against=<version>` facultatif ; blocs `equal`, `added`, `removed`, `changed` |
| POST | `pages/<page>/versions/<version>/restore/` | Restaure la version (201) |
| GET | `work-items/search/?search=PRJ-12` | Tâches à intégrer (10 au plus) |
| GET | `work-items/<tâche>/summary/` | Résumé d'une tâche pour son bloc |
| GET | `work-items/<tâche>/pages/` | Pages qui citent la tâche |
| GET / POST | `pages/<page>/diagrams/` | Révisions des diagrammes de la page / enregistre `{"xml", "svg", "title"?, "previous_id"?}` (5 Mo au plus chacun) |
| GET | `diagrams/<diagramme>/` | Révision avec son XML |
| GET | `diagrams/<diagramme>/image/` | Image SVG |

Exemple :

```bash
curl -X POST -H "X-API-Key: $PLANE_API_KEY" \
  https://plane.exemple.fr/api/plus/editor/workspaces/demo/pages/<page>/versions/<version>/restore/
```

## Utiliser par le MCP

- **Outil officiel `page`** : `list_workitem_pages`, `attach_to_workitem`, `detach_from_workitem`.
- **Outil `plus_wiki`** : `version_list`, `version_get`, `version_compare` (`against_version_id` facultatif), `version_restore`, `diagram_list`, `diagram_get`.

`version_restore` demande que l'API joigne le serveur temps réel (`PLUS_LIVE_URL`).

## Limites connues

- **Insérer une tâche ou un diagramme par l'API** : la mise à jour d'une page par l'API réécrit tout son HTML ; on peut y écrire `<issue-embed-component entity_identifier="<tâche>" project_identifier="<projet>" workspace_identifier="<espace>" entity_name="issue">` et `<drawio-component diagram_id="<révision>">`, sur une page que personne n'édite à ce moment.
- **Une page dupliquée** garde les révisions de diagramme de la page d'origine : elles restent lisibles par qui peut lire la page d'origine ; modifier le diagramme dans la copie crée une révision rattachée à la copie.
- **Comparaison** au niveau des blocs de texte (pas de mise en forme ni d'attributs comme une couleur) ; les images sont signalées sans être comparées.
- **diagrams.net** est par défaut le service public (Internet) ; hors ligne, réglez `PLUS_DRAWIO_URL`.
- **Export PDF de Plane** : les blocs « tâche » et les diagrammes ne sont pas rendus.
- Les fichiers des anciennes révisions de diagramme ne sont pas purgés (ils servent aux anciennes versions).
- Textes en français uniquement, sauf le libellé de Plane « Mettre en évidence les modifications ».
