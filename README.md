# Blocus

Blocus est un jeu de stratégie et d'encerclement sur grille 31×22. Posez vos points tour à tour pour former des polygones fermés : chaque enceinte capture les points adverses enfermés et offre un tour bonus. Affrontez l'ordinateur sur 5 niveaux, un ami sur le même écran ou des joueurs en ligne, avec analyse détaillée et sauvegardes.

## Jouer

Jeu en ligne : https://angika-pixel.github.io/Blocus/

- **Solo** : 5 niveaux de difficulté (Novice, Initié, Avancé, Expert, Grand Maître)
- **2 Joueurs** : sur le même écran
- **En ligne** : partie rapide aléatoire ou avec un code à partager
- **Analyse** : profils de jeu, indicateurs tactiques et séquence chronologique
- **Sauvegardes** : slots manuels + reprise automatique
- **PWA** : installable sur mobile/desktop et jouable hors-ligne

## Notes techniques

- 100 % HTML/CSS/JavaScript dans un seul fichier `index.html`, aucune dépendance externe.
- Multijoueur en ligne : messages MQTT 3.1.1 over WebSocket TLS via des brokers publics
  (EMQX, HiveMQ, Mosquitto) — aucun serveur à héberger.
- `manifest.json` + `sw.js` : support PWA (installation sur l'appareil et cache hors-ligne).
- Hébergement : GitHub Pages depuis la branche `main`.

## Licence

MIT — voir le fichier [LICENSE](LICENSE).
