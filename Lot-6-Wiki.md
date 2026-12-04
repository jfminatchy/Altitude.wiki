# Lot 6 — Wiki

Un wiki pour tout l'espace de travail, avec des pages qui n'appartiennent à aucun projet, rangées en collections publiques ou privées, imbriquées les unes dans les autres et partageables avec des personnes précises. Les pages imbriquées et le partage valent aussi pour les pages de projet.

> Application à activer : `plane_plus.wiki` (voir [Mise en route](Mise-en-route)). Les lots [7](Lot-7-Editeur-de-pages), [8](Lot-8-Recherche-et-statistiques) et [12](Lot-12-Bases-de-donnees) s'appuient sur elle.

## Ce que vous pouvez faire

| # | Fonctionnalité | Où la trouver | Ce qu'elle fait |
| --- | --- | --- | --- |
| 4.1 | Wiki de l'espace de travail | Barre latérale > **Wiki** | Des pages qui n'appartiennent à aucun projet. Accueil (collections, pages récentes), arborescence à gauche, éditeur collaboratif temps réel de Plane (le même que pour les pages de projet : mentions, images, plan, historique des versions). Une page publique est modifiable par les administrateurs et membres de l'espace ; une page privée par son propriétaire seul (et ceux avec qui elle est partagée). |
| 4.2 | Collections du wiki | Arborescence du wiki (icône dossier : « Nouvelle collection » ; roue : « Gérer la collection ») | Une collection regroupe des pages du wiki. **Publique** : visible de tous les membres de l'espace. **Privée** : visible de son propriétaire et de ses membres seulement, chacun en lecture ou en modification. La visibilité est fixée à la création. Supprimer une collection ne supprime jamais ses pages : elles sont archivées (par défaut) ou deviennent « non classées ». |
| 4.8 | Pages imbriquées | Wiki : arborescence, « + » au survol d'une page ; partout : menu « … » > « Nouvelle sous-page », « Ranger sous… » | Une page peut avoir une page parente, à toute profondeur (dans le wiki comme dans un projet). Ranger une page sous une autre déplace aussi ses sous-pages ; dans le wiki, elles rejoignent la collection de leur nouvelle parente. Une page ne peut pas être rangée sous elle-même ni sous une de ses sous-pages, ni passer du wiki à un projet. Archiver une page archive ses sous-pages ; supprimer une page fait remonter ses sous-pages d'un niveau (comme Plane). Fil d'Ariane des pages parentes dans le wiki et dans les projets. Dans la liste des pages d'un projet, chaque page déplie ses sous-pages. |
| 4.9 | Pages partagées avec des personnes | Menu « … » d'une page > « Partager… » ; wiki : section « Partagées avec moi » | Partager une page (du wiki ou d'un projet, publique ou privée) avec des membres nommés, en lecture ou en modification. Un partage **ajoute** des droits, il n'en retire jamais : il ouvre une page privée, ou donne la modification à un invité. Pour une page de projet, la personne doit être membre du projet. Un partage ne vaut que tant que la personne reste membre de l'espace (et du projet). La page partagée s'ouvre depuis « Partagées avec moi », dans le wiki. |

## Pas à pas

### Découvrir le wiki

1. Dans la barre latérale, cliquez sur **Wiki**.
2. L'accueil montre les collections et les pages récentes ; à gauche, l'arborescence complète : collections, pages non classées, pages partagées avec vous, archives.
3. **Nouvelle page** et **Nouvelle collection** sont en haut de l'accueil et de l'arborescence.

![Wiki de l'espace (barre latérale > Wiki)](images/lot6-01-accueil-wiki.png)

*Figure 1. Wiki de l'espace (barre latérale > Wiki) : les collections, les pages récentes, et à gauche l'arborescence complète. Les pages n'appartiennent à aucun projet.*

### Créer et ouvrir des sous-pages

1. Dans l'arborescence, survolez une page et cliquez sur **+**, ou ouvrez le menu **« … »** de la page > **Nouvelle sous-page**.
2. Une sous-page ouverte déplie l'arborescence jusqu'à elle ; le fil d'Ariane, en haut, montre ses pages parentes. L'éditeur permet la modification à plusieurs en temps réel.

![Une sous-page ouverte dans le wiki](images/lot6-02-page-imbriquee.png)

*Figure 2. Une sous-page ouverte dans le wiki : l'arborescence se déplie jusqu'à elle et le fil d'Ariane montre ses pages parentes. L'éditeur est le même que pour les pages de projet, avec la modification à plusieurs en temps réel.*

### Créer une collection privée

1. Dans l'arborescence, icône dossier > **Nouvelle collection** ; choisissez **privée** (la visibilité ne se change plus ensuite).
2. Avec la roue de la collection (**Gérer la collection**), ajoutez des membres, chacun en **Lecture** ou en **Modification**. Seuls le propriétaire et ces membres voient ses pages.

![Collection privée « Direction »](images/lot6-03-collection-privee.png)

*Figure 3. Collection privée « Direction » : seuls son propriétaire et ses membres voient ses pages ; chaque membre est en lecture ou en modification.*

### Partager une page avec une personne

1. Menu **« … »** de la page > **Partager…**.
2. Choisissez la personne et le niveau (**Lecture** ou **Modification**), puis **Partager**. Le niveau d'un partage se change ou se retire dans la même fenêtre.
3. La personne retrouve la page dans **Partagées avec moi**, à gauche du wiki, même si la page est privée.

![Partager une page](images/lot6-04-partage.png)

*Figure 4. Partager une page : la page privée « Notes de réunion client » est ouverte à Camille en modification. Elle la retrouve dans « Partagées avec moi », à gauche du wiki.*

### Ranger une page sous une autre

1. Menu **« … »** de la page > **Ranger sous…**.
2. Choisissez la page parente (ou « premier niveau ») et, au premier niveau, la collection. Ses sous-pages la suivent.

![« Ranger sous… » dans le menu d'une page](images/lot6-05-ranger-sous.png)

*Figure 5. « Ranger sous… » dans le menu d'une page : choisir sa page parente (ses sous-pages la suivent) et, au premier niveau, sa collection.*

### Les sous-pages dans un projet

Dans la liste des pages d'un projet, chaque page déplie ses sous-pages en arbre. **Nouvelle sous-page** est dans le menu **« … »** de la page.

![Pages d'un projet](images/lot6-06-sous-pages-projet.png)

*Figure 6. Pages d'un projet : sous chaque page, ses sous-pages se déplient en arbre. « Nouvelle sous-page » est dans le menu « … » de la page.*

Une sous-page de projet affiche dans le fil d'Ariane ses pages parentes.

![Une sous-page de projet](images/lot6-07-fil-ariane-projet.png)

*Figure 7. Une sous-page de projet : le fil d'Ariane passe par sa page parente « Spécifications ».*

## Qui peut faire quoi

| Action | Qui |
| --- | --- |
| Voir le wiki | Membres actifs de l'espace. Les invités de l'espace ne voient que ce qu'on leur partage et les collections dont ils sont membres. |
| Créer une page ou une collection dans le wiki | Administrateurs et membres de l'espace |
| Modifier une page publique du wiki | Administrateurs et membres ; dans une collection privée : son propriétaire et ses membres « modification » |
| Voir / modifier une page privée | Son propriétaire, et les personnes avec qui elle est partagée (à leur niveau) |
| Changer la visibilité, archiver, supprimer une page | Son propriétaire ; un administrateur de l'espace (page publique du wiki) ou du projet (page de projet) |
| Partager une page | Son propriétaire ; pour une page publique, toute personne qui peut la modifier |
| Gérer une collection (nom, membres, suppression) | Son propriétaire ; un administrateur de l'espace pour une collection publique (une collection privée reste à son propriétaire) |
| Ranger une page dans une collection | Quelqu'un qui peut modifier la page et la collection |
| Pages de projet | Règles de Plane (membres du projet ; invités en lecture si le projet l'autorise), plus les partages |

Un refus de lecture répond toujours **404**, pour ne jamais confirmer qu'une page privée existe.

## Utiliser par l'API

Toutes les routes acceptent la clé d'API (`X-API-Key`). Erreurs métier : 400 `{"error": "message en français"}`.

### Routes compatibles avec le SDK `plane-sdk` 0.3.3

Préfixe : `/api/v1/workspaces/<slug>/`. Plane open source ne sert aucune de ces routes. Listes paginées au format de Plane (`results`, `next_cursor`, `total_count`…).

| Méthode | Chemin | Droits / effet |
| --- | --- | --- |
| GET / POST | `pages/` | Pages du wiki visibles / crée : `{"name", "description_html", "access"?, "parent_id"?, "collection_id"?}` |
| GET / PATCH / DELETE | `pages/<page_id>/` | Page du wiki. PATCH : `name`, `description_html`, `access`, `is_locked`, `parent_id` (déplace). DELETE : page archivée seulement |
| POST / DELETE | `pages/<page_id>/archive/` | Archive (avec les sous-pages) / restaure |
| GET / POST | `projects/<project_id>/pages/` | Pages d'un projet (avec `parent_id` à la création) |
| GET / PATCH / DELETE | `projects/<project_id>/pages/<page_id>/` | Page de projet |
| POST / DELETE | `projects/<project_id>/pages/<page_id>/archive/` | Archive / restaure |
| GET / POST | `collections/` | Collections visibles / crée `{"name", "access": 0 ou 1}` |
| GET / PATCH / DELETE | `collections/<id>/` | PATCH `{"name"?, "sort_order"?, "logo_props"?}` (la visibilité ne change pas). DELETE `?archive_pages=false` pour ne pas archiver les pages |
| GET / POST | `collections/<id>/pages/` | Pages rangées (`?parent_id=`, `?search=`) / range `{"page_ids": [...]}` |
| GET | `collections/<id>/pages-search/?search=` | Pages modifiables pas encore dans la collection |
| PATCH / DELETE | `collections/<id>/pages/<page_collection_id>/` | `{"collection": <autre id>}` déplace, `{"sort_order"}` réordonne / sort la page de la collection |
| GET / POST | `collections/<id>/members/` | Membres / ajoute `{"member": <user id>, "access": 0 \| 1 \| 2}` |
| PATCH / DELETE | `collections/<id>/members/<member_id>/` | Change le niveau / retire |

### Routes propres à Altitude

Préfixe : `/api/plus/wiki/workspaces/<slug>/`.

| Méthode | Chemin | Rôle |
| --- | --- | --- |
| GET | `tree/?archived=true` | Arborescence : pages, collections, droit de créer |
| GET | `shared-pages/` | Pages partagées avec moi |
| GET | `projects/<project_id>/page-tree/` | Pages d'un projet avec leurs sous-pages |
| POST | `pages/` | Crée une page du wiki |
| GET / PATCH / DELETE | `pages/<id>/` | **Toute** page lisible (wiki, partagée, projet), avec `current_user_access`, `can_manage`, `can_share` |
| POST / DELETE | `pages/<id>/archive/` | Archive / restaure |
| POST | `pages/<id>/move/` | `{"parent_id": <id ou null>}` |
| POST | `pages/<id>/collection/` | `{"collection_id": <id ou null>}` |
| GET | `pages/<id>/breadcrumb/`, `children/` | Pages parentes (racine d'abord) / sous-pages directes |
| GET / POST | `pages/<id>/shares/` | Partages / partage `{"member": <user id>, "access": "view" \| "edit"}` (ou `0` / `2`) |
| PATCH / DELETE | `pages/<id>/shares/<share_id>/` | Change le niveau / retire (la personne concernée peut toujours retirer son partage) |
| … | `collections/…` | Comme en v1 |

## Utiliser par le MCP

- **Outil officiel `page`** : `list`, `retrieve`, `create` (avec `parent_id` ou `collection_id`), `update`, `archive`, `delete`, `set_collection` — sans `project_id` pour le wiki, avec pour une page de projet.
- **Outil officiel `collection`** : `list`, `create`, `update`, `delete`, `list_pages`, `search_pages`, `add_pages`, `remove_page`, `list_members`, `add_member`, `update_member`, `remove_member`.
- **Outil `plus_wiki`** : `tree`, `project_tree`, `shared_with_me`, `children`, `breadcrumb`, `move` (ranger une page sous une autre), `list_shares`, `share`, `unshare`.

Exemple : `plus_wiki` avec `{"action": "share", "page_id": "<page>", "user_id": "<personne>", "member_access": "view"}`.

## Limites connues

- **Pas de favoris pour les pages du wiki** (les favoris de Plane sont liés à un projet).
- **Pas de glisser-déposer** dans l'arborescence : on range une page par « Ranger sous… ».
- **« Faire une copie » est masqué** pour les pages du wiki.
- **Le niveau « commentaire »** (prévu par le SDK) est accepté et se comporte comme la lecture : les commentaires de pages ne sont pas pris en charge.
- **Export PDF de Plane** d'une page du wiki : non vérifié (voir plutôt les exports du [lot 8](Lot-8-Recherche-et-statistiques)).
- La restauration de versions est apportée par le [lot 7](Lot-7-Editeur-de-pages) et la recherche des pages du wiki (Ctrl+K) par le [lot 8](Lot-8-Recherche-et-statistiques).
- Textes en français uniquement (voir [Mise en route](Mise-en-route#limites-communes-à-tous-les-lots)).
