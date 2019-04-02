# Expérimentations
Sur cette page seront répertoriées les diverses expérimentations ayant conduits au résultat final de Panno.

## Première itération
Développement de l'algorithme de base. 
* Normalisation de l'image
* Canny
* Ouverture avec un kernel de (5, 5)
* Gradient avec le même kernel

## Deuxième itération
* Ajout d'un filtre median avant la normalisation
* Réduction de la taille du kernel à (3, 3)
* Ajout de la dilatation
* Ouverture
* Canny
* Fermeture

## Troisième itération (Ajout de Hough)
* Ajout de Hough pour détecter les contours
* Essaies avec diverses valeurs pour trouver les meilleures paramètres
* Utilisation d'une image de qualité (4k original)

## Ajout du crop
* Ajout du découpage des régions intéressantes (Cercles uniquement dans un premier temps)
* Remplacement du filtre median par un filtre gaussien pour de meilleurs résultats
* Ajout d'une méthode pour enregistrer les images

### TODO
Ajouter les résultats intermédiaires et les observations