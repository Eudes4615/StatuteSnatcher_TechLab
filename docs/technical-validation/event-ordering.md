# F — Event and Message Ordering

CONFIRMÉ PAR DOCUMENTATION — [Messages](https://docs.sandbox.game/en/creator/game-maker/docs/using-assets-and-objects/messages) et [Game Rules](https://docs.sandbox.game/en/creator/game-maker/docs/game-rules) décrivent les échanges et variables. Garantie d’ordre : NON DÉMONTRÉ.

## Expérience À TESTER MANUELLEMENT

1. Créer TechLab_F avec une porte et deux règles demandant respectivement ouverture et fermeture.
2. Déclencher chaque message seul et vérifier la porte. Déclencher les deux depuis une même interaction, puis inverser l’ordre configuré.
3. Répéter au moins dix fois par configuration. Consigner état final, ordre visible et éventuelles oscillations. Utiliser un compteur ou affichage de variable si disponible.
4. Ajouter deux règles écrivant une même variable, puis répéter avec une règle centrale d’arbitrage par priorité et identifiant.
5. Tester SP puis MP avec latence et arrivée tardive si possible.

Résultat observé : aucun. Un résultat stable sur dix essais ne garantit pas un ordre contractuel. Éviter les écritures concurrentes et vérifier que le contrôleur reçoit toutes les demandes.
