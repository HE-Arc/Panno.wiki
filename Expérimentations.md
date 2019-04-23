# Expérimentations
Sur cette page seront répertoriées les diverses expérimentations ayant conduits au résultat final de Panno.

## Partie IA (Tri entre "image avec panneau" et "image sans panno")
Pour la première partie du projet, qui est de filtrer et garder uniquement les images contenant des panneaux, le but a été d'entraîner un modèle avec pleins d'images contenant des panneaux et d'autre ne contenant pas de panneau.

### Problème de l’acquisition d'images d'entraînement / test
Un des premiers problèmes a été de trouver des images, plusieurs solutions existantes :
1. Prendre des images nous-même, cette façon de faire est très coûteuse en temps mais pourrait permettre d'avoir les meilleures images pour l'apprentissage car les images de tests doivent être prise depuis l'habitacle d'une voiture, ainsi prendre des images d'entraînement nous-même depuis l'habitacle d'une voiture justement.
2. Chercher des images existantes sur internet. Le problème que l'on remarque immédiatement est déjà qu'un dataset d'image de la même nature que celle dont on a besoin est relativement introuvable, ou alors ne correspond pas aux genre de panneau de signalisation que nous recherchons. Nous avons trouvé certains dataset et entraîné, mais ils ne fournissent pas de bons résultats dû à la nature complètement différente de notre problème. En effet la plupart des datasets ont pour objectif de classifier par panneau (multi-classes) alors que nous cherchons à classifier entre "panneau" et "pas panneau" ce qui est un problème de classification binaire.
3. Prendre des captures d'écran de Google Street View. Cette dernière option semble être la plus faisable en terme de temps / efficacité. Nous avons donc décider de prendre quelques images venant de cette source pour entraîner notre modèle.

### Problème de la quantité d'images
En effet il est impossible d'obtenir de bons résultats avec un jeu de données d'uniquement des dizaines d'images, il en faudrait au moins quelques milliers pour chacune des deux classes. Pour avoir une telle quantité d'images il faudrait passer des heures à prendre des captures d'écran de Google Street View, ce qui n'est absolument pas possible en terme de temps.

La solution directe à ce problème est donc d'augmenter ce jeu d'images en utilisant des fonctions d'OpenCV. C'est à ce moment là que nous nous sommes rendu compte qu'OpenCV lui-seul pouvait nous permettre de classifier ces images.



## Partie détection (Recherche du panneau dans une image classifiée "avec panneau"
### Première itération
Développement de l'algorithme de base. 
* Normalisation de l'image
* Canny
* Ouverture avec un kernel de (5, 5)
* Gradient avec le même kernel

### Deuxième itération
* Ajout d'un filtre median avant la normalisation
* Réduction de la taille du kernel à (3, 3)
* Ajout de la dilatation
* Ouverture
* Canny
* Fermeture

### Troisième itération (Ajout de Hough)
* Ajout de Hough pour détecter les contours
* Essaies avec diverses valeurs pour trouver les meilleures paramètres
* Utilisation d'une image de qualité (4k original)

### Ajout du crop
* Ajout du découpage des régions intéressantes (Cercles uniquement dans un premier temps)
* Remplacement du filtre median par un filtre gaussien pour de meilleurs résultats
* Ajout d'une méthode pour enregistrer les images

## TODO
Ajouter les résultats intermédiaires et les observations