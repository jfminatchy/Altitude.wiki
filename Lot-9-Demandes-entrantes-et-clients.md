# Lot 9 — Demandes entrantes et clients

Recevoir des demandes de personnes extérieures, sans compte, par un formulaire public ou par e-mail, directement dans la réception (« Intake ») d'un projet ; tenir des fiches clients, rattachées automatiquement aux demandes qui viennent de leurs domaines de messagerie et liées aux tâches.

> Applications à activer : `plane_plus.intake` (formulaires et e-mail) et `plane_plus.customers` (clients). Elles sont indépendantes : les formulaires fonctionnent sans les clients. Voir [Mise en route](Mise-en-route).

## Ce que vous pouvez faire

| # | Fonctionnalité | Où la trouver | Ce qu'elle fait |
| --- | --- | --- | --- |
| 5.1 | Demandes par formulaire public | Réglages du projet > **Réception**, section « Formulaires publics » | Un administrateur du projet crée un ou plusieurs formulaires : nom, texte d'accueil, priorité choisie par le demandeur ou imposée, jusqu'à 10 champs supplémentaires (texte court ou long, e-mail, nombre, date, liste de choix ; obligatoires ou non), message de confirmation. Chaque formulaire a un **lien public, sans connexion** : une page en français, claire ou sombre selon l'appareil. Toujours demandés : objet, description, nom, e-mail. Chaque envoi crée une demande **en attente** dans la réception du projet, avec le texte du demandeur suivi du nom du formulaire, du demandeur et des champs remplis. Un formulaire se désactive d'un clic (le lien affiche « Formulaire indisponible »), et automatiquement quand la réception du projet est désactivée. Le lien peut être renouvelé (l'ancien cesse de marcher). |
| | Protection contre les robots | | Champ piège caché (rempli, l'envoi est ignoré, mais le robot voit « Demande envoyée ») ; ticket remis avec le formulaire, valable 24 h (un envoi sans ticket est refusé, un envoi moins de 2 secondes après l'affichage est traité comme un robot) ; **limitation** à 20 envois par heure et par adresse IP pour un formulaire (au-delà : « Trop d'envois depuis cette adresse »). L'adresse IP n'est pas enregistrée. |
| 5.2 | Demandes par e-mail | Réglages du projet > **Réception**, section « Demandes par e-mail » | **Une boîte IMAP** pour toute l'instance et **une adresse par projet** : `<boîte>+<repère>@<domaine>` (sous-adressage : boîte `demandes`, repère `app-3f9a1c`), ou une adresse dédiée (alias qui arrive dans la même boîte). Le destinataire choisit le projet. Chaque message devient une demande : objet → titre, texte → description (suivi de « Reçu par e-mail de … »), expéditeur → demandeur, **pièces jointes** conservées (10 au plus, 10 Mo chacune par défaut). Priorité réglable par projet. **Sans doublon** : un message n'est traité qu'une fois par projet, même s'il est relu. Journal des 20 derniers messages par projet (créé, ignoré, refusé, erreur, avec le motif). Un administrateur peut lancer la relève tout de suite (« Relever maintenant »). |
| 5.4 | Clients | Barre latérale > **Clients** ; détail d'une tâche > propriété **Clients** ; réception > propriétés d'une demande | Fiches clients de l'espace : nom, contact, e-mail, téléphone, site, secteur, effectif, chiffre d'affaires, étape (prospect … client, perdu), état du contrat, notes, **domaines de messagerie**. **Propriétés** définies par les administrateurs (texte, nombre, oui/non, date, liste de choix simple ou multiple, lien, e-mail). **Demandes** d'un client : notées à la main, ou créées automatiquement quand une demande entrante arrive d'un de ses domaines (avec son état dans la réception : en attente, acceptée, refusée…). **Tâches liées** : liste des tâches d'un client, lien ou retrait depuis la fiche ou depuis la tâche. **Rattachement automatique** : l'e-mail du demandeur est comparé aux domaines de chaque client (domaines saisis, plus ceux de son e-mail et de son site ; sous-domaines compris) ; les messageries grand public (gmail.com, orange.fr…) ne désignent jamais un client. |

## Pas à pas

### Créer un formulaire public

1. Ouvrez **Réglages du projet > Réception** (la réception du projet doit être activée).
2. Dans **Formulaires publics**, cliquez sur **Nouveau formulaire**. Chaque formulaire a son lien à partager (**Copier le lien**, **Ouvrir**), se désactive d'un clic et compte les demandes reçues.

![Réglages du projet > Réception](images/lot9-01-formulaires-publics.png)

*Figure 1. Réglages du projet > Réception : chaque formulaire public a son lien à partager (sans compte), se désactive d'un clic et compte les demandes reçues.*

3. Réglez le formulaire : texte d'accueil, priorité choisie par le demandeur ou imposée, champs supplémentaires (texte, liste de choix, date…, obligatoires ou non) et message affiché après l'envoi.

![Un formulaire](images/lot9-02-modifier-formulaire.png)

*Figure 2. Un formulaire : texte d'accueil, priorité choisie par le demandeur ou imposée, champs supplémentaires (texte, liste de choix, date…) et message affiché après l'envoi.*

### Recevoir les demandes par e-mail

Dans la même page, section **Demandes par e-mail** : activez **Recevoir les demandes par e-mail**, puis notez l'adresse du projet (ou saisissez une adresse dédiée) et choisissez la priorité appliquée. Le journal liste les derniers messages relevés. La boîte doit d'abord être configurée sur le serveur (voir plus bas) ; sinon, un message l'indique et les réglages sont quand même gardés.

![Demandes par e-mail](images/lot9-03-demandes-par-email.png)

*Figure 3. Demandes par e-mail : l'adresse du projet (ou une adresse dédiée), la priorité appliquée et le journal des derniers messages relevés. La boîte est relevée toutes les 2 minutes.*

### Côté demandeur

1. Le demandeur ouvre le lien du formulaire, sans compte : objet, description, nom, e-mail, priorité et les champs ajoutés par l'administrateur.

![Le formulaire public, ouvert sans compte](images/lot9-04-formulaire-public.png)

*Figure 4. Le formulaire public, ouvert sans compte : objet, description, nom, e-mail, priorité et les champs ajoutés par l'administrateur.*

2. Après **Envoyer la demande**, il voit le message de confirmation. La demande est déjà dans la réception du projet.

![Après l'envoi](images/lot9-05-demande-envoyee.png)

*Figure 5. Après l'envoi : le message de confirmation du formulaire. La demande est déjà dans la réception du projet.*

### Traiter la demande dans la réception

Dans la réception du projet, la demande indique son **origine** (formulaire ou e-mail), le **demandeur**, les champs remplis et, si son domaine est connu, le client rattaché. On l'accepte ou la refuse comme toute demande de Plane.

![Dans la réception, la demande indique son origine (formulaire ou e-mail), le demandeur, les champs remplis et le client rattaché automatiquement par le domaine de son e-mail.](images/lot9-06-reception-origine.png)

*Figure 6. Dans la réception, la demande indique son origine (formulaire ou e-mail), le demandeur, les champs remplis et le client rattaché automatiquement par le domaine de son e-mail.*

### Tenir les fiches clients

1. Dans la barre latérale, cliquez sur **Clients** : la fiche d'un client montre son contact, ses domaines, ses notes, ses propriétés, ses demandes (avec leur état dans la réception) et ses tâches. **Noter une demande du client** ajoute une demande à la main ; **Propriétés des clients…** définit les propriétés (administrateurs).

![« Clients » dans la barre latérale](images/lot9-07-fiche-client.png)

*Figure 7. « Clients » dans la barre latérale : la fiche d'un client (contact, domaines rattachés, notes, propriétés), ses demandes avec leur état dans la réception, et ses tâches.*

2. **Modifier** ouvre la fiche complète : contact, téléphone, site, **domaines de messagerie** (pour rattacher les demandes), secteur, étape, contrat, effectif, chiffre d'affaires et notes.

![Une fiche client](images/lot9-08-modifier-client.png)

*Figure 8. Une fiche client : contact, téléphone, site, domaines de messagerie (pour rattacher les demandes), étape, contrat et notes.*

3. Dans le détail d'une tâche, la propriété **Clients** montre les clients liés ; on en lie ou en retire un sans quitter la tâche.

![Détail d'une tâche](images/lot9-09-tache-clients.png)

*Figure 9. Détail d'une tâche : la propriété « Clients » montre les clients liés ; on en lie ou en retire un sans quitter la tâche.*

## Configuration de la boîte e-mail

À l'administrateur de l'instance : variables des conteneurs `api`, `worker` et `beat-worker` (dans `plane.env`).

| Variable | Défaut | Rôle |
| --- | --- | --- |
| `PLANE_PLUS_INTAKE_IMAP_HOST` | — | Serveur IMAP (obligatoire pour relever) |
| `PLANE_PLUS_INTAKE_IMAP_PORT` | `993` | Port |
| `PLANE_PLUS_INTAKE_IMAP_SSL` | `true` | `true` : IMAPS ; `false` : IMAP + STARTTLS si le serveur le propose |
| `PLANE_PLUS_INTAKE_IMAP_USER` | — | Identifiant (obligatoire) |
| `PLANE_PLUS_INTAKE_IMAP_PASSWORD` | — | Mot de passe (mot de passe d'application chez Gmail ou Microsoft 365) |
| `PLANE_PLUS_INTAKE_IMAP_FOLDER` | `INBOX` | Dossier relevé |
| `PLANE_PLUS_INTAKE_EMAIL_ADDRESS` | — | Adresse de la boîte, base des adresses `+repère` |
| `PLANE_PLUS_INTAKE_IMAP_BATCH` | `50` | Messages traités au plus par relève |
| `PLANE_PLUS_INTAKE_MAX_ATTACHMENT_MB` | `10` | Taille maximale d'une pièce jointe conservée |
| `PLANE_PLUS_INTAKE_FORM_MAX_PER_HOUR` | `20` | Envois d'un formulaire par heure et par adresse IP (0 : pas de limite) |
| `PLANE_PLUS_INTAKE_FORMS_ENABLED` | `true` | `false` coupe tous les formulaires publics |

La boîte est relevée toutes les 2 minutes. La relève lit les messages **non lus** du dossier, les traite, puis les marque comme lus (elle ne supprime ni ne déplace rien). Un message sans adresse de projet parmi ses destinataires est marqué lu et journalisé « Aucun projet ne correspond ». Le sous-adressage (`+repère`) est accepté par Gmail, Microsoft 365, OVH, Infomaniak, Fastmail ; sinon, créez un alias par projet et saisissez-le comme « adresse dédiée ».

## Qui peut faire quoi

| Action | Rôle |
| --- | --- |
| Voir les formulaires d'un projet | Administrateur, membre du projet |
| Créer, modifier, supprimer un formulaire ; adresse e-mail ; relève | Administrateur du projet |
| Envoyer un formulaire public | Tout le monde, sans compte |
| Voir l'origine d'une demande (demandeur, champs, clients) | Administrateur, membre du projet |
| Voir, créer, modifier les clients ; leurs demandes ; valeurs des propriétés | Administrateur, membre de l'espace |
| Supprimer un client ; créer, modifier, supprimer une propriété | Administrateur de l'espace |
| Lier ou retirer une tâche | Administrateur, membre de l'espace, membre du projet de la tâche |

Les invités n'ont accès ni aux clients ni aux réglages. Une tâche d'un projet dont on n'est pas membre n'apparaît pas dans la liste des tâches d'un client et ne peut pas être liée.

## Utiliser par l'API

Toutes les routes acceptent la clé d'API (`X-API-Key`), sauf le formulaire public (sans authentification). Erreurs métier : 400 `{"error": "message"}` ; 403 pour un refus de droits.

### Routes compatibles avec le SDK `plane-sdk` 0.3.3 (clients)

Préfixe : `/api/v1/workspaces/<slug>/`. Listes paginées au format de Plane, avec `per_page` et `cursor`.

| Méthode | Chemin | Droits | SDK / outil MCP officiel |
| --- | --- | --- | --- |
| GET, POST | `customers/` (`?query=` cherche nom, e-mail, contact, secteur, domaines) | Admin, membre | `client.customers.list/create` ; `customer` list/create (sans doublon : correspondance par référence externe puis par nom) |
| DELETE | `customers/?external_source=&external_id=` | Admin | `customers.delete(…)` ; `customer` delete |
| GET, PATCH, DELETE | `customers/<id>/` | Admin, membre (DELETE : admin) | `retrieve/update/delete` |
| GET, POST | `customers/<id>/issues/` ; POST `{"issue_ids": [...]}` | Admin, membre | `customers.work_items.list/create` ; `customer` list_workitems/manage_workitems |
| DELETE | `customers/<id>/issues/<issue_id>/` | Admin, membre | `work_items.delete` |
| GET, POST | `customers/<id>/requests/` | Admin, membre | `customers.requests.list/create` ; `customer_request` list/create |
| GET, PATCH, DELETE | `customers/<id>/requests/<id>/` | Admin, membre | `customer_request` retrieve/update/delete |
| GET, POST | `customers/<id>/property-values/` ; POST `{"customer_property_values": {"<id>": ["…"]}}` | Admin, membre | `customers.property_values.list/create` ; `customer_property` get_values/set_values |
| GET, PATCH | `customers/<id>/property-values/<property_id>/` ; PATCH `{"values": [...]}` | Admin, membre | `property_values.retrieve/update` |
| GET, POST | `customer-properties/` | GET : admin, membre ; POST : admin | `customers.properties.list/create` ; `customer_property` list/create |
| GET, PATCH, DELETE | `customer-properties/<id>/` | écriture : admin | `customer_property` retrieve/update/delete |

Les champs propres à Altitude (`contact_name`, `phone`, `email_domains`…) s'écrivent aussi par ces routes, par exemple `PATCH customers/<id>/ {"phone": "…"}`.

```bash
H="X-API-Key: $PLANE_API_KEY"; W=https://plane.exemple.fr/api/v1/workspaces/demo
curl -H "$H" -H 'Content-Type: application/json' -d '{"name":"Acme","email_domains":["acme.fr"]}' $W/customers/
curl -H "$H" -H 'Content-Type: application/json' -d '{"issue_ids":["<id tâche>"]}' $W/customers/<id>/issues/
```

### Routes propres à Altitude

| Méthode | Chemin (`/api/plus/…`) | Droits | Corps / réponse |
| --- | --- | --- | --- |
| GET, POST | `intake/workspaces/<slug>/projects/<id>/forms/` | GET : admin, membre ; POST : admin | `{"name", "description", "ask_priority", "default_priority", "fields": [{"label", "type", "required", "options"}], "success_message"}` → formulaire avec son lien public |
| GET, PATCH, DELETE | `intake/workspaces/<slug>/projects/<id>/forms/<id>/` | écriture : admin | PATCH : mêmes champs + `is_active`, `regenerate_token: true` |
| GET, PATCH | `intake/workspaces/<slug>/projects/<id>/email/` | Admin du projet | `{"is_enabled", "custom_address", "default_priority", "regenerate_tag"}` → adresse(s), journal des messages |
| POST | `intake/workspaces/<slug>/projects/<id>/email/poll/` | Admin du projet | Relève tout de suite ; 400 si aucune boîte n'est configurée |
| GET | `intake/workspaces/<slug>/projects/<id>/issues/<issue_id>/requester/` | Admin, membre | Origine d'une demande : source, demandeur, formulaire, champs, clients |
| GET, POST | `intake/public/forms/<jeton>/` | **Sans connexion** | Page HTML du formulaire ; POST → confirmation (201), erreurs (400), trop d'envois (429), indisponible (410) |
| GET, POST | `intake/public/forms/<jeton>/submit/` | **Sans connexion** | Même formulaire en JSON : GET → définition + `ticket` ; POST → 201 `{"status": "received"}` |
| GET, POST | `customers/workspaces/<slug>/issues/<issue_id>/customers/` | Admin, membre | Clients liés à une tâche ; POST `{"customer_id"}` lie |
| DELETE | `customers/workspaces/<slug>/issues/<issue_id>/customers/<customer_id>/` | Admin, membre | Retire le lien |

Les demandes elles-mêmes (lister, accepter, refuser…) restent celles de Plane : `api/v1/workspaces/<slug>/projects/<id>/intake-issues/` (outil MCP officiel `intake`).

## Utiliser par le MCP

| Besoin | Outil | Actions |
| --- | --- | --- |
| Fiches clients | **`customer`** (officiel) | `list`, `retrieve`, `create`, `update`, `delete`, `list_workitems`, `manage_workitems` |
| Propriétés des clients et leurs valeurs | **`customer_property`** (officiel) | `list`, `retrieve`, `create`, `update`, `delete`, `get_values`, `set_values` |
| Demandes d'un client | **`customer_request`** (officiel) | `list`, `retrieve`, `create`, `update`, `delete` |
| Demandes de la réception (accepter, refuser…) | **`intake`** (officiel) | inchangé |
| Formulaires publics, adresse e-mail, relève, origine d'une demande | `plus_project` | `intake_form_list`, `intake_form_create`, `intake_form_update`, `intake_form_delete`, `intake_email_get`, `intake_email_update`, `intake_email_poll`, `intake_requester` |
| Contact, téléphone, domaines d'un client ; clients d'une tâche | `plus_project` | `customer_contact`, `customer_for_workitem` |

## Limites connues

- **Une seule boîte IMAP** pour l'instance (pas de boîte par projet) ; pas d'accusé de réception envoyé au demandeur ; les réponses à un même fil créent une nouvelle demande.
- **Pas de pièce jointe par le formulaire public.**
- **Client v2 du SDK non servi** (`api/v2/workspaces/<slug>/customers/`) ; propriétés de type fichier refusées ; pas de logo de client.
- **Pas d'archivage des clients** depuis l'interface (un client archivé par l'API n'est plus proposé au rattachement).
- La liste des clients charge 500 fiches au plus.
- Textes en français uniquement (voir [Mise en route](Mise-en-route#limites-communes-à-tous-les-lots)).
