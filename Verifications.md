# Vérifications

Bilan des vérifications faites sur la version documentée dans ce wiki (Altitude sur Plane v1.5.1, avec les 17 applications activées).

| Vérification | Résultat |
| ------------ | -------- |
| Suite complète de tests de Plane avec les 17 applications Altitude activées | 2 423 tests réussis, aucun échec |
| Tests du serveur MCP [Altitude-MCP](https://github.com/jfminatchy/Altitude-MCP) (outils officiels et Altitude) | 1 979 tests réussis |
| Vérification des types du front et du serveur temps réel | Sans erreur |
| Scénarios d'interface de bout en bout sur l'instance complète (interface en français) | 12 lots sur 12, 90 captures |
| Essai réel du MCP sur l'instance complète | 15 appels sur 15 (outils Altitude et officiels) |

Chaque lot a en plus été essayé à la main dans l'application, sur les [données de démonstration](Donnees-de-demonstration), et par son SDK ou ses outils MCP. Les commandes exactes des tests sont dans le fichier `PATCHES.md` du dépôt (section « Tests »).

## Refaire les vérifications

Sur l'instance locale de développement décrite dans le [README](https://github.com/jfminatchy/Altitude#-développement-et-tests) :

1. charger les [données de démonstration](Donnees-de-demonstration) ;
2. lancer les tests de Plane et d'Altitude dans le conteneur `api` (commandes dans `PATCHES.md`) ;
3. parcourir les pages de ce wiki, lot par lot : chaque capture correspond à une étape que l'on peut refaire sur les mêmes données.
