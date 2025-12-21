Animation et tilemaps


Dans cette formation Godot numéro 2 nous allons voir comment rendre notre jeu un peu plus joli en ajoutant des sprites et une animation pour le personnage, puis nous allons voir le fonctionnement des tilesmaps qui permettent de simplifier la création de niveau entier plutôt que de le créer platforme par platforme.


# Sprites

Tout d'abord, voici les sprites que nous allons utiliser : 

<img width="48" height="16" alt="Ice" src="https://github.com/user-attachments/assets/c48e31d8-aa7a-4e41-a35e-76ca362c10f2" />

<img width="1980" height="540" alt="Spritesheet" src="https://github.com/user-attachments/assets/5d4f0717-fa67-49fc-9e1b-da72268b84bb" />

<img width="176" height="80" alt="TileMap" src="https://github.com/user-attachments/assets/e21bc704-b923-4d3b-80d0-5d07aeb91fb6" />

Nous allons les ajouter à notre projet. L'architecture du projet ressemble alors à ceci : 

<img width="268" height="529" alt="image" src="https://github.com/user-attachments/assets/181c46d2-c2d4-4b36-9465-c9f4affc9132" />

On réorganise aussi un peu les scènes pour les mettre dans des dossiers séparés.

## Platform

Puis on va changer le sprite des platformes. Il suffit de déplacer le sprite dans la scène de la platforme.

<img width="588" height="347" alt="image" src="https://github.com/user-attachments/assets/2c61cc25-333f-43bc-bdea-927f1b9a8103" />

Néanmoins nous avons là un problème, l'image est floue. Cela est dû à l'interpolation linéaire utilisée. Nous allons changer cela des les paramètres du projet.

<img width="247" height="74" alt="image" src="https://github.com/user-attachments/assets/ce54a45f-13af-450a-945b-42be47bc62d5" />

<img width="1186" height="414" alt="image" src="https://github.com/user-attachments/assets/66d255de-8add-4f33-ae13-2830eec72616" />

Puis nous allons dans Général -> Rendu -> Textures et on modifie le "Filtre de texture par défaut" pour le mettre en "Nearest" plutôt qu'en "Linear".

<img width="493" height="316" alt="image" src="https://github.com/user-attachments/assets/4a88f078-12b6-4429-92c0-c5c1d5415b24" />

Cela devrait résoudre notre problème.
Puis nous pouvons enlever l'ancienne icône de Godot et changer la collision pour qu'elle corresponde à notre sprite.

<img width="959" height="392" alt="image" src="https://github.com/user-attachments/assets/c6019a26-05b9-454f-b80a-6746e106c94e" />

Il faut potentiellement modifier la taille des platformes dans la scène world, mais toutes les platformes ont désormais le même sprite.

## Player

Nous allons aussi ajouter un sprite sur le joueur, de la même manière on peut glisser déposer depuis les fichiers dans la scène du joueur.
Néanmoins là nous avons un autre problème. Le sprite est en plusieurs fois.

<img width="624" height="328" alt="image" src="https://github.com/user-attachments/assets/2f68ce7f-0600-455f-8610-7232c7d80dfe" />

En effet, dans un jeu vidéo où on a des animations sur les objets 2D, on utilise généralement ce qu'on appelle des _Spritesheets_. Au lieu d'avoir des dizaines de sprites pour une animation, on les fusionne toutes en une seule image. Nous verrons l'animation juste après, mais pour l'instant on aimerais juste avoir une seule copie de notre sprite. 

Heureusement, le spritesheet est divisé selon un quadriage. On remarque que chaque bande verticale est divisée en 3 et que chaque bande horizontale est divisée en 11.

En sélectionnant le sprite, dans l'inspecteur il y a deux paramètres que nous allons modifier. Sous Sprite2D -> Animation nous allons mettre `Hframes` à 11 (car sur une bande horizontale il y a 11 frames) et `Vframes` à 3 (car sur une bande verticale on a 3 frames)

<img width="273" height="292" alt="image" src="https://github.com/user-attachments/assets/42adba5d-74c3-4451-9bfd-3fcc9626c499" />

On retrouve ainsi notre sprite de joueur qui est un chat humanoïde (jugez pas, on fait de notre mieux).

<img width="310" height="252" alt="image" src="https://github.com/user-attachments/assets/c3c6bc6e-396c-4ee2-b938-c840d3632e1b" />

Nous allons là aussi enlever l'ancien sprite de Godot et resize la collision pour que ça soit bien.

<img width="522" height="472" alt="image" src="https://github.com/user-attachments/assets/cf57b961-6f69-4f86-b0a9-32447edccb96" />

On rapelle que les hitbox sont invisibles et ne correspondent pas à ce que le joueur voit. Il n'est pas utile de faire des hitbox au pixel près. Généralement on préfère des hitbox plus petite que le sprite pour le player, cela évite de se cogner contre un mur dès que le moindre pixel de pied le touche.

Maintenant nous devrions avoir quelque chose d'un peu plus propre que des têtes de Godot partout :

<img width="888" height="505" alt="image" src="https://github.com/user-attachments/assets/613e95cd-f840-49ba-9989-721edbb408c4" />

Quand on lance le jeu il semble manquer quelque chose quand même. Le sprite du joueur est statique. Quand il est debout, quand il cours, quand il saute le srite du joueur est toujours le même et c'est pas top. Nous allons donc ajouter une animation au joueur.


# Animation

