# Solutions alternatives

Toutes les compositions suivantes sont À TESTER MANUELLEMENT.

| Capacité | Approche | Fidélité et limite |
|---|---|---|
| Vitesse | Statistique de vitesse Game Rules | Candidate à une modification réelle. Vérifier avatar et restauration. |
| Vitesse | Équipement à attribut de vitesse | Peut modifier la vitesse effective. Vérifier retrait et cumul. |
| Gravité | Commande native locale si découverte | Seule une mesure avatar peut confirmer la physique demandée. |
| Gravité | Plateformes et trajectoires contrôlées | Modifie la traversée, sans modifier la gravité du joueur. |
| NPC | Follow, Walk et Flee sur messages | Modules documentés, bascule à vérifier. Cible arbitraire à chaud inconnue. |
| NPC | Groupes préconfigurés activés par état | Peut reproduire certains changements observables. Vérifier continuité de position et identité. |
| Son | Play Sound seul | Lecture documentée, aucune preuve de perception NPC. |
| Son | Messages de bruit par catégorie et volume | Reproduit une réaction à des événements déclarés, sans analyse acoustique. |
| Sauvegarde | Variables joueur persistantes et reconstruction | Adapté aux décisions individuelles si confirmé en session. Monde partagé à traiter séparément. |
| Ordre | Décision centrale par propriété | Réduit les écritures contradictoires. Atomicité et livraison restent à vérifier. |
