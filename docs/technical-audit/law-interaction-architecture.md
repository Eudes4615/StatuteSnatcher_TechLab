# Architecture des interactions

Proposition conceptuelle, À EXPÉRIMENTER. Aucune interface ci-dessous n’est une API du moteur.

## Données

Chaque loi possède un identifiant stable, une activation, une zone, une priorité, une condition et une liste d’effets ciblant une propriété. Chaque cible possède un identifiant d’auteur et des propriétés pertinentes. Le registre conserve propriétaire logique, emplacement et état. Les variables Game Maker pourraient encoder un ensemble fini de ces champs.

## Résolution

À réception d’une installation ou d’un retrait, valider la possession et la zone, modifier le registre, recalculer les propriétés affectées puis émettre les changements. Pour chaque propriété, retenir les lois applicables, trier par priorité puis identifiant stable en cas d’égalité. Définir explicitement les effets combinables et les effets exclusifs. Une priorité ne doit pas annuler une loi agissant sur une autre propriété.

NO RUNNING limite la vitesse tandis que TIME MUST ADVANCE pilote les mécanismes. NO DOOR SHALL OPEN arbitre l’état d’ouverture tandis que SILENCE IS LAW émet une demande de vigilance. GOLD IS CONTRABAND et UNIFORM TRESPASS peuvent produire des demandes de ciblage incompatibles, à départager par priorité et admissibilité de la cible. GRAVITY IS MANDATORY et NO JUMPING combinent des contraintes distinctes sous réserve des commandes disponibles.

## Zones et retrait

Utiliser des zones nommées et des volumes configurés. À l’entrée, sortie ou retrait, recalculer depuis les lois restantes et la valeur de base. Prévoir les chevauchements et les objets mobiles. Une loi transportée est inactive jusqu’à installation selon la règle proposée. L’activation pendant transport demeure une décision de conception.

## Mise en œuvre visuelle

Prévoir un point de décision par propriété et zone, des variables d’état et messages de sortie. Éviter que plusieurs composants écrivent directement le même état. Pour une nouvelle loi, ajouter ses conditions et effets aux tables concernées. Une nouvelle propriété exige un nouveau consommateur. La génération automatique de règles depuis des données externes n’est pas établie.

## Erreurs

Refuser identifiants inconnus et double installation, rendre les messages répétés sans effet supplémentaire, prévoir un état de repli sûr pour les portes et déplacements. Une transaction atomique native et un ordre garanti des messages sont inconnus. Prévoir des phases de validation puis application et tester les événements simultanés.
