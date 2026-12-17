# Déconvolution automatique d'images

Projet de traitement d'image consacré au réglage automatique du paramètre de régularisation d'une déconvolution de Wiener.

## Objectif

Restaurer des images floutées et bruitées en estimant automatiquement le paramètre `lambda`, y compris dans un cadre non supervisé où l'image originale n'est pas disponible.

## Approches étudiées

- Recherche par grille, utilisée comme référence ;
- Optimisation supervisée par descente de gradient ;
- Optimisation non supervisée à partir de deux observations dégradées de la même image.

## Résultat

La méthode non supervisée atteint une qualité proche des approches supervisées : **23,88 dB de PSNR**, contre **23,96 dB** pour la descente de gradient supervisée et **24,31 dB** pour la recherche par grille.

## Technologies

Python, PyTorch, NumPy, SciPy, OpenCV, scikit-image, Matplotlib et FFT 2D.

Le rapport PDF inclus dans le dépôt détaille la méthode, le protocole expérimental et les résultats.
