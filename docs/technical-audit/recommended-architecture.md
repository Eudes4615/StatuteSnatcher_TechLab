# Architecture recommandée

Architecture de référence à traduire en règles visuelles. Les modules sont des responsabilités de conception et ne constituent pas des bibliothèques installables.

```mermaid
flowchart TD
  I[Interactions et volumes] --> V[Validation]
  V --> R[Grand Registre]
  R --> L[Résolution des lois]
  L --> A[Adaptateurs objets et NPC]
  L --> W[État du monde]
  R --> P[Progression et conséquences]
  P --> N[Narration et objectifs]
  W --> F[Retours visuels et sonores]
  A --> F
```

## Responsabilités

- Entrées collecte interactions et zones. Les messages contiennent un sens défini par convention de nommage.
- Validation vérifie identité logique, emplacement et possession avant modification.
- Registre détient les états actifs, transportés et installés. Variables globales pour le monde et variables joueur pour la possession individuelle.
- Résolution applique les priorités par propriété et publie les valeurs effectives.
- Adaptateurs traduisent ces valeurs en messages aux objets, portes et NPC. Une capacité manquante doit rester explicitement signalée.
- Monde calcule les trois états depuis des seuils de déséquilibre à définir. Les sorties pilotent météo, effets et machines.
- Progression suit les quatre actes, extraction et choix finaux. Narration et objectifs lisent ces états.
- Présentation associe animations, lumière et sons intégrés aux changements.

## Contrats proposés

Une demande porte identifiant de loi, zone, action et acteur. Un changement porte propriété, ancienne valeur et nouvelle valeur. Ces champs sont conceptuels. Les messages natifs ne garantissent pas un transport structuré de ces données. Prévoir des messages nommés et des variables dédiées.

## Dépendances et extension

Le registre est la source de vérité. Les consommateurs ne réécrivent pas les lois. Réutiliser les configurations par presets et règles copiées. Maintenir un inventaire des instances car une modification de preset ne les met pas à jour. Pour une nouvelle loi, compléter la table de conditions et les consommateurs concernés. Une commande moteur absente impose une réévaluation de la fidélité.

## Reprise

Sauvegarder les décisions et états nécessaires si les mécanismes 0.12 le permettent pour chaque variable. Reconstruire les états dérivés au chargement. Prévoir une version des données et une remise à zéro explicite en cas d’incompatibilité. Vérifier les garanties réelles avant publication.
