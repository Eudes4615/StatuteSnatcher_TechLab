# A — Dynamic Player Speed

CONFIRMÉ PAR DOCUMENTATION — [FAQ gameplay](https://docs.sandbox.game/en/creator/basics/faqs-gameplay) décrit les réglages marche/course et saut d’un avatar personnalisé au point d’apparition. [Notes 0.9](https://docs.sandbox.game/en/creator/game-maker/version-notes-and-changelogs/game-maker-0.9) décrit des changements de statistiques dont la vitesse pendant le jeu. La portée exacte pour l’avatar standard est NON DÉMONTRÉ.

## Expérience À TESTER MANUELLEMENT

1. Créer TechLab_A avec un couloir de longueur fixe, deux volumes et un bouton. Mesurer trois traversées à vitesse initiale sans sprint, puis avec sprint.
2. Configurer un changement de statistique de vitesse dans Game Rules si disponible. Relier au bouton. Mesurer de nouveau sur le même trajet.
3. Appliquer successivement deux valeurs distinctes dans la plage autorisée, puis restaurer la valeur initiale. Relever temps et valeurs affichées.
4. Relier entrée et sortie des volumes aux mêmes actions. Traverser dans les deux sens, revenir au départ et vérifier restauration.
5. Répéter avec avatar personnalisé puis avatar personnel. Relever si les commandes changent seulement une statistique ou la vitesse effective.

Résultat observé : aucun. Une variation mesurée et réversible valide uniquement la configuration testée. Si seule une statistique d’équipement agit, essayer cette voie séparément et contrôler son cumul.
