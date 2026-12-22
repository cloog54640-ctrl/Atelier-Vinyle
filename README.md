# Atelier vinyle 3D

Transforme une phrase en disque façon vinyle à imprimer en 3D (fichier STL).

La phrase est gravée en son dans le sillon (voix de synthèse française, micro ou fichier audio) et écrite en relief sur l'étiquette.

## Utilisation

1. Télécharger le dépôt (bouton **Code**, puis **Download ZIP**) et le décompresser.
2. Ouvrir `index.html` dans un navigateur récent. Garder `voix.js` dans le même dossier.
3. Taper la phrase, choisir les réglages, puis **Télécharger le STL**.

Aucune installation. L'outil fonctionne hors ligne (seule la police d'écriture vient d'Internet).

## Types de disque

- **Pour platine** : sillon fin en V. Voix étouffée avec du souffle ; buse de 0,2 mm et 78 tours conseillés.
- **Décoratif** : grandes ondulations visibles, non lisibles sur une platine.

## Impression

- À plat, sillons vers le haut, couches de 0,08 mm, sans support ni lissage du dessus.
- Texte d'une autre couleur : changement de filament à la hauteur indiquée dans la page (2,4 mm par défaut).
- Le plastique imprimé peut abîmer un diamant : utiliser une vieille cellule.

## Fichiers

- `index.html` : l'outil (interface, son, maillage, aperçu 3D)
- `voix.js` : voix de synthèse

## Composants tiers

- [meSpeak](https://www.masswerk.at/mespeak/) (N. Landsteiner), d'après eSpeak : licence GNU GPL
- [earcut](https://github.com/mapbox/earcut) (Mapbox) : licence ISC
