# Capacités de la plateforme

Audit documentaire du 29 décembre 2026. Périmètre The Sandbox Game Maker, référence documentaire 0.12. Version installée et accès au client non vérifiés. Aucun test exécuté.

## Lecture des preuves

CONFIRMÉ signifie décrit dans une source officielle citée. TESTÉ exige une exécution observée, aucune ici. À EXPÉRIMENTER désigne une hypothèse de conception. NON SUPPORTÉ est réservé à une restriction explicite ou au périmètre documenté indiqué. INCONNU signale une absence de preuve suffisante.

## Capacités documentées

- CONFIRMÉ [Création](https://docs.sandbox.game/en/creator/game-maker) présente Game Maker comme éditeur sans code et VoxEdit comme source d’assets. Les expériences peuvent être partagées dans la galerie. La publication sur LAND et la monétisation suivent un parcours distinct.
- CONFIRMÉ [Game Rules](https://docs.sandbox.game/en/creator/game-maker/docs/game-rules) décrit des règles visuelles, variables globales, joueur et équipe, calculs, comparaisons, temps et affichage HUD.
- CONFIRMÉ [Messages](https://docs.sandbox.game/en/creator/game-maker/docs/using-assets-and-objects/messages) décrit les messages entre objets et règles. [Paramètres](https://docs.sandbox.game/en/creator/game-maker/docs/using-assets-and-objects/behaviour-and-component-parameters) décrit les destinataires et filtres.
- CONFIRMÉ [Propriétés](https://docs.sandbox.game/en/creator/game-maker/docs/build-menus/properties-panel) décrit collisions, absence de collisions, collisions avec gravité. La physique décrite ne tient pas compte de la masse pour reproduire la mécanique réelle.
- CONFIRMÉ [Porte](https://docs.sandbox.game/en/creator/game-maker/docs/behaviours/movement/door) décrit ouverture et fermeture sur messages, rotation ou animation. Ce comportement est MP pour éviter les problèmes de collision.
- CONFIRMÉ [Version 0.12](https://docs.sandbox.game/en/creator/game-maker/version-notes-and-changelogs/game-maker-0.12) annonce collisions personnalisées, NPC améliorés et sauvegarde de progression. Les anciens NPC ne sont plus disponibles pour de nouveaux projets sauf Soldier et Melee Enemy en solo. Les NPC décrits peuvent suivre des cibles par tags sur terrain en blocs et tenir compte des portes.
- CONFIRMÉ [Logique solo et multijoueur](https://docs.sandbox.game/en/creator/game-maker/docs/build-singleplayer-and-multiplayer-logic) distingue logique SP locale et MP synchronisée. Le simulateur multijoueur est documenté.
- CONFIRMÉ [Comportements](https://docs.sandbox.game/en/creator/game-maker/docs/behaviours) décrit un comportement par objet et des composants de différents types. [Play Sound](https://docs.sandbox.game/en/creator/game-maker/docs/components/audio/play-sound) décrit sons locaux ou globaux, déclenchement par message, pause et arrêt. La page indique que le téléversement de sons personnalisés n’est pas disponible.
- CONFIRMÉ [FAQ](https://docs.sandbox.game/en/creator/game-maker/faqs-game-maker) évoque le code facultatif comme projet futur. Aucun SDK TypeScript/JavaScript public exploitable n’a été établi dans cet audit. Ne pas en faire une dépendance.
- CONFIRMÉ [Presets](https://docs.sandbox.game/en/creator/game-maker/docs/build-menus/side-bar/presets) sauvegarde des configurations d’objets pour réutilisation. Modifier un preset ne met pas à jour les instances déjà placées.
- INCONNU Les limites exactes de performances pour la combinaison proposée, les mutations physiques à chaud et les garanties transactionnelles ne sont pas établies. Voir les questions ouvertes.
