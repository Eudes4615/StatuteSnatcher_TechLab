# E — Persistence

CONFIRMÉ PAR DOCUMENTATION — [Notes 0.12](https://docs.sandbox.game/en/creator/game-maker/version-notes-and-changelogs/game-maker-0.12) décrit Data Storage pour inventaire, variables joueur, checkpoints et quêtes. Variables globales et équipe non persistantes, variables Time exclues. Fonctionnalités indiquées pour logique MP. Sauvegarde initiale de l’expérience sur serveur requise.

## Expérience À TESTER MANUELLEMENT

1. Créer TechLab_E séparé, enregistrer une première fois si autorisé. Activer Data Storage et la persistance d’une variable joueur numérique et booléenne.
2. Affecter un identifiant de loi transportée, un code de zone et une décision. Configurer un objet Multiplayer Collectable avec Is Persistable si nécessaire.
3. Quitter puis revenir avec le même compte. Comparer valeurs, inventaire et checkpoint. Tester avant et après changement de zone.
4. Relier la restauration à des messages reconstruisant les portes et états du monde depuis les valeurs joueur. Vérifier une nouvelle session et un retour après interruption.
5. Vérifier séparément un monde partagé et deux joueurs avec décisions différentes. Ne pas supposer que leurs variables reconstruisent un état global cohérent.

Résultat observé : aucun. La complétion de quête ne sauvegarde pas le monde. Ne pas désactiver les options de stockage d’une expérience publiée pour effectuer ce test.
