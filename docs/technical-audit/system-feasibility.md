# Faisabilité des systèmes

Tous les niveaux sont des estimations documentaires. Les mécanismes proposés restent À EXPÉRIMENTER. Les références techniques sont détaillées dans api-verification.md.

| Système | Réalisation envisagée et dépendances | Limites, alternative et faisabilité |
|---|---|---|
| Edict System | Variables globales par décret, messages d’installation et retrait, objets interactifs et état transporté par joueur. Alimente tous les consommateurs. | Moyenne. Identité d’objet et transfert réel à vérifier. Représenter la possession par variable joueur et plaque visible dédiée. |
| Law Interaction Engine | Règles visuelles de conditions, priorités et sorties par propriété. Dépend du registre et des zones. | Moyenne pour ensemble fini. Pas de moteur programmable dynamique établi. Générer manuellement des tables de règles réutilisables. |
| Reactive Security | NPC documentés en 0.12, tags, volumes et messages pour états de vigilance. Consomme bruit, lois et objectifs. | Moyenne. Perception sonore et changement de cible à chaud inconnus. Déclencheurs de bruit explicites et groupes de gardes préconfigurés. |
| World State | Variable globale ordre/déséquilibre/effondrement, messages vers portes, météo et effets. Consomme lois et conséquences. | Moyenne. Gravité locale arbitraire inconnue. Pour certains parcours, plateformes et géométrie alternatives, sans garantir la gravité réelle. |
| Heist Progression | Quêtes, variables joueur, interactions, extraction et conditions d’accès. Dépend du registre. | Moyenne à élevée pour progression discrète. Inventaire persistant à vérifier. États de possession explicites. |
| Grand Registry | Tableau de variables globales et affichage HUD, objets de contrôle. Alimente les lois. | Moyenne. Pas de collection dynamique confirmée. Nombre fini de lois configurées. |
| Narrative System | Quêtes et dialogues conditionnés par actes et décisions. Consomme progression et conséquences. | Moyenne. Reprise exacte du dialogue inconnue. Points de reprise par acte. |
| Visual Feedback | Messages vers lumière, animations d’assets, effets et Play Sound. Consomme changements de lois. | Moyenne. Palette et effets disponibles à contrôler dans l’éditeur. Sons intégrés documentés. |
| Dynamic Objectives | Règles et variables pour variantes de conditions, quêtes individuelles à complétion unique. | Moyenne. Génération arbitraire de quêtes inconnue. Objectifs préécrits sélectionnés par état. |
| Consequence System | Variables de décisions et seuils de crise, branches finales restaurer/détruire/diriger. | Moyenne. Persistance des conséquences à valider avec sauvegarde 0.12. Recalcul des états dérivés au chargement. |

## Six lois

NO RUNNING exige une modification effective de vitesse du joueur ou NPC. Les vitesses NPC sont documentées comme paramètres, leur mutation à chaud et la vitesse joueur restent à vérifier. Sans ces capacités, la fidélité reste bloquée.

GRAVITY IS MANDATORY exige une gravité locale et son effet sur l’avatar. Le mode physique des objets ne démontre pas cette capacité. Un parcours à plateformes mobiles conserve une partie des possibilités de traversée, sans satisfaire la simulation demandée.

SILENCE IS LAW peut réagir à des événements de bruit explicitement émis. La mesure des sons réels ou de tous les déplacements est inconnue.

NO DOOR SHALL OPEN dispose de Door sur messages. La priorité entre demandes contradictoires doit être construite et la collision vérifiée.

TIME MUST ADVANCE peut piloter séquences et temporisations. Une inversion générale du temps et de la physique reste inconnue. Des séquences d’animations préconçues inversées constituent une approximation limitée.

GOLD IS CONTRABAND exige des identités ou équipements détectables. Les tags documentés fournissent une piste. La détection dynamique du port d’or et le changement de cible des NPC restent à expérimenter. Les variantes préconfigurées peuvent représenter des porteurs connus.
