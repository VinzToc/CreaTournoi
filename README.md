# CreaTournoi

Application prof (PWA) du portail **Mes apps EPS** : créer et piloter des tournois et rencontres sur un ou plusieurs terrains / tables, en individuel ou par équipes.

## Fonctions
- Formules : championnat, poules puis phase finale, élimination directe (exempts automatiques)
- **Poules autogérées** : une poule par terrain, arbitre désigné automatiquement parmi les joueurs au repos
- Rotations horodatées, chronomètre, vue « terrains en direct »
- Classements (barème réglable), tableau final généré à partir des qualifiés
- Composition d'équipes au hasard, grille d'observation configurable
- **Liaison élèves par QR code**, sans réseau, avec l'app élève [TournoiTerrain](https://github.com/VinzToc/TournoiTerrain) :
  1. le prof affiche le QR d'un terrain → l'élève gestionnaire reçoit le tournoi de sa poule
  2. l'élève affiche son QR « résultats » → le prof le scanne et intègre les scores
- Données stockées sur l'appareil, export / import JSON

## Mise en ligne
Fichiers statiques, sans compilation. Activer GitHub Pages (Settings → Pages → branche `main`, dossier `/`).
L'adresse de l'app élève se règle en haut du script de `index.html` (`ELEVE_URL`).
Le scan caméra nécessite HTTPS (c'est le cas sur GitHub Pages).

## Bibliothèques incluses
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4 (MIT)
- [jsQR](https://github.com/cozmo/jsQR) 1.4.0 (Apache-2.0)
