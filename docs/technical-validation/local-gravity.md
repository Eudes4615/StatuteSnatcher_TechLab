# B — Local Gravity

CONFIRMÉ PAR DOCUMENTATION — [Propriétés physiques](https://docs.sandbox.game/en/creator/game-maker/docs/build-menus/properties-panel) décrit Collisions + Gravity pour les objets. Cela ne démontre aucune gravité locale du joueur. Gravité avatar par zone : NON DÉMONTRÉ.

## Expérience À TESTER MANUELLEMENT

1. Créer TechLab_B avec sol plat, repères de hauteur, trois zones et un objet physique témoin.
2. Mesurer la hauteur et durée d’un saut normal et la chute depuis une hauteur fixe. Filmer séparément la chute de l’objet.
3. Inspecter les paramètres Gameplay, Spawn Point et règles disponibles pour une commande de gravité du joueur. Si elle existe, noter son nom exact et l’appliquer à la zone 2 puis une valeur différente à la zone 3.
4. Répéter sauts et chutes dans chaque zone, franchir les frontières dans les deux sens et vérifier le retour au témoin. Tester contact avec sol et plafond.
5. Si aucune commande n’est visible, consigner les menus inspectés et arrêter cette branche. Ne pas déduire la gravité avatar du mouvement de l’objet.

Résultat observé : aucun. Une plateforme mobile ou un saut modifié ne prouve pas une accélération gravitationnelle locale. La direction arbitraire de gravité est une question distincte.
