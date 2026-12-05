# Projet 04 — Actualités en podcast, deux voix fabriquées en local

*Même volume, même vitesse, sous-titres calés au mot.*

[← Tous les projets](../README.md)

`> task` : écouter l'actualité comme un podcast, sans envoyer de texte à un service de voix.

![Débrief tech et IA](../img/m03-episode.png)

[Débrief tech et IA](../img/m03-extrait.mp3)


## Le problème

Premier essai : une voix plus rapide que l'autre, des écarts de volume, des sous-titres faux une fois sur deux. Un caractère inhabituel suffisait à tout bloquer.

## La réponse

- **Voix locale, phrase par phrase**, avec un modèle de secours.
- **Mesure systématique** : volume et vitesse vérifiés à chaque phrase. Hors tolérance, elle est refaite.
- **Sous-titres au mot** : trois méthodes comparées, la plus simple était la plus juste.

![Sous-titres](../img/m03-carte.gif)


![Volume et vitesse](../img/m03-niveaux.png)


| Chiffre | |
|--:|:--|
| **0,5 dB** | d'écart de volume entre 50 phrases consécutives |
| **9 %** | d'écart de vitesse au plus, phrases de 20 lettres et plus |
| **202 ms** | d'écart moyen sur la fin des mots |
| **0** | service en ligne pour fabriquer la voix |
