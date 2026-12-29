# C — Dynamic NPC Behavior

CONFIRMÉ PAR DOCUMENTATION — [Notes 0.12](https://docs.sandbox.game/en/creator/game-maker/version-notes-and-changelogs/game-maker-0.12) décrit modules Walk, Follow, Flee, activation par message et exemple de désactivation du suivi. Les capacités diffèrent entre SP et MP. Le changement arbitraire de vitesse et de cible à chaud reste NON DÉMONTRÉ.

## Expérience À TESTER MANUELLEMENT

1. Créer TechLab_C avec un NPC 0.12 sur terrain en blocs, zone de marche et cible étiquetée.
2. Configurer Walk et noter vitesse de référence. Déclencher Follow par message si le réglage est proposé. Observer trajectoire et retour à la patrouille hors portée.
3. Envoyer un message pour désactiver Follow. Réactiver, puis tester Flee si disponible. Relever la commande exacte et les états.
4. Essayer deux vitesses et deux cibles pendant le jeu uniquement si une commande existe. Sinon comparer des NPC préconfigurés en indiquant que ce sont des instances distinctes.
5. Relier l’activation à un changement de variable représentant une loi. Réinitialiser et répéter en SP puis MP si disponible.

Résultat observé : aucun. Navigation sur blocs et limites de terrain peuvent expliquer une absence de mouvement. Conserver un témoin de suivi direct.
