# Risques techniques

| Risque | Impact | Vérification ultérieure autorisée et critère |
|---|---|---|
| Gravité locale et vitesse avatar | Critique | Vérifier les commandes disponibles en éditeur puis observer deux zones distinctes. Sans commande, fidélité non démontrée. |
| Mutation des NPC | Élevé | Vérifier changement de vitesse, cible et comportement en cours de partie. |
| Ordre des messages | Élevé | Déclencher deux lois simultanées et vérifier le même résultat après répétition. |
| Sauvegarde du monde | Élevé | Quitter puis reprendre après déplacement d’une loi. Vérifier registre, portes et décisions. La quête seule ne conserve pas le monde. |
| Charge logique | Élevé | Mesurer temps de réponse et fluidité avec plusieurs zones et gardes. Aucun budget mesuré. |
| Synchronisation | Élevé en MP | Vérifier deux joueurs, arrivée tardive et retrait simultané dans le simulateur puis client. |
| Publication | Moyen à élevé | Vérifier conditions du concours, accès galerie et éventuel LAND. Les règles spécifiques du concours ne sont pas fournies. |

Ces vérifications nécessitent une autorisation de prototype distincte.
