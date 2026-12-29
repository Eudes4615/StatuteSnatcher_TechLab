# D — Sound Detection

CONFIRMÉ PAR DOCUMENTATION — [Play Sound](https://docs.sandbox.game/en/creator/game-maker/docs/components/audio/play-sound) joue des sons sur message, localement ou globalement. Audition acoustique native par NPC : NON DÉMONTRÉ.

## Expérience À TESTER MANUELLEMENT

1. Créer TechLab_D avec NPC, bouton, Play Sound et deux volumes.
2. Déclencher un son sur message seul. Observer si le NPC réagit sans autre liaison.
3. Ajouter un message explicite de bruit vers la logique du NPC. Comparer au témoin silencieux.
4. Créer deux catégories de messages, bruit faible et fort, avec zones distinctes. Tester dedans et dehors, puis chevauchement.
5. Désactiver la lecture audio en conservant le message. Si la réaction persiste, elle provient de la logique événementielle et non de l’audition.

Résultat observé : aucun. Une réaction par message peut représenter un bruit de jeu, sans mesurer l’audio réellement joué.
