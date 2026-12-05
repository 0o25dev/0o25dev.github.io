# Projet 03 — Design memory, montrer au lieu de décrire

*Un clic désigne l'élément. L'assistant vérifie son travail et retient les règles validées.*

[← Tous les projets](../README.md)

`> task` : désigner l'élément à corriger, au lieu de le décrire.

## Le problème

« Le bouton bleu, en haut, à droite de la carte. » L'assistant visait souvent le mauvais élément, et oubliait d'une session à l'autre ce qui avait été refusé.

## La réponse

- **Pointer** : une pastille numérotée se pose sur l'élément cliqué, avec sa fiche : styles, contraste, fichier source probable.
- **Vérifier** : captures avant et après, comparées au pixel, sur deux largeurs et deux thèmes. Ce qui n'est pas mesuré est signalé.
- **Retenir** : une retouche validée devient une règle, appliquée ensuite toute seule.
- **Local** : le serveur n'écoute que sur la machine et exige un jeton.

![Démo](../img/m02-demo-apercu.gif)


![Pointer](../img/m02-pointer.png)

![Fiche](../img/m02-fiche.png)


![Mémoire](../img/m02-memoire.png)

![Avant / après](../img/m02-avant-apres.png)


| Chiffre | |
|--:|:--|
| **1 clic** | pour désigner un élément |
| **4** | rendus contrôlés à chaque fois (2 largeurs × 2 thèmes) |
| **31** | tests automatiques, dont 42 étapes dans un vrai navigateur |
| **11** | outils pour piloter le navigateur |
