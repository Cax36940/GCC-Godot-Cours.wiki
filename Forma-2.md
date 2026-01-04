Animation et tilemaps


Dans cette formation Godot numéro 2 nous allons voir comment rendre notre jeu un peu plus joli en ajoutant des sprites et une animation pour le personnage, puis nous allons voir le fonctionnement des tilesmaps qui permettent de simplifier la création de niveau entier plutôt que de le créer platforme par platforme.


# Sprites

Tout d'abord, voici les sprites que nous allons utiliser : 

<img width="48" height="16" alt="Ice" src="https://github.com/user-attachments/assets/c48e31d8-aa7a-4e41-a35e-76ca362c10f2" />

<img width="990" height="270" alt="Spritesheet" src="https://github.com/user-attachments/assets/5d4f0717-fa67-49fc-9e1b-da72268b84bb" />

<img width="176" height="80" alt="TileMap" src="https://github.com/user-attachments/assets/e21bc704-b923-4d3b-80d0-5d07aeb91fb6" />

Nous allons les ajouter à notre projet. L'architecture du projet ressemble alors à ceci : 

<img width="268" height="529" alt="image" src="https://github.com/user-attachments/assets/181c46d2-c2d4-4b36-9465-c9f4affc9132" />

On réorganise aussi un peu les scènes pour les mettre dans des dossiers séparés.

## Platform

Puis on va changer le sprite des platformes. Il suffit de déplacer le sprite dans la scène de la platforme.

<img width="588" height="347" alt="image" src="https://github.com/user-attachments/assets/2c61cc25-333f-43bc-bdea-927f1b9a8103" />

Néanmoins nous avons là un problème, l'image est floue. Cela est dû à l'interpolation linéaire utilisée. Nous allons changer cela des les paramètres du projet.

<img width="247" height="74" alt="image" src="https://github.com/user-attachments/assets/ce54a45f-13af-450a-945b-42be47bc62d5" />

<img width="593" height="207" alt="image" src="https://github.com/user-attachments/assets/66d255de-8add-4f33-ae13-2830eec72616" />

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

Quand on lance le jeu il semble manquer quelque chose quand même. Le sprite du joueur est statique. Quand il est debout, quand il cours, quand il saute le sprite du joueur est toujours le même et c'est pas top. Nous allons donc ajouter une animation au joueur.


# Animation

## Idle
Nous allons commencer par ajouter une animation par défaut (Idle) au joueur.
Pour cela il faut commencer par ajouter un noeud AnimationPlayer à la scène de notre joueur.

<img width="268" height="139" alt="image" src="https://github.com/user-attachments/assets/c7f48959-7c49-4875-bf87-33575984cd27" />

Lorsqu'on clique sur le noeud AnimationPlayer il y a un panneau en bas qui s'ouvre.

<img width="1352" height="245" alt="image" src="https://github.com/user-attachments/assets/0ab83ae7-e405-4836-94c0-9f20dffcf234" />

<img width="251" height="303" alt="image" src="https://github.com/user-attachments/assets/a122b6fc-6230-41e0-97c3-6663a21f41ca" />

<img width="297" height="146" alt="image" src="https://github.com/user-attachments/assets/f6b13ba1-6deb-47a0-a5c3-bd271ea10eb5" />

En cliquant sur le bouton "Animation" il est possible de créer une nouvelle animation que nous allons nommer "Idle".
Nous avons alors une timeline vide qui apparait dans le panneau. Pour ceux qui on déjà fait un peu de montage vidéo cela va marcher de la même manière, on a l'axe du temps de gauche à droite, et on va avoir différentes pistes permettant de modifier différents paramètres en fonction du temps.

<img width="1344" height="242" alt="image" src="https://github.com/user-attachments/assets/c201af7a-c7ef-4678-8895-76a12520de14" />

<img width="190" height="109" alt="image" src="https://github.com/user-attachments/assets/e9b6351d-f873-42a4-8bcc-c2e322668189" />
<img width="182" height="85" alt="image" src="https://github.com/user-attachments/assets/5af67fb5-2020-4b6c-a64f-b48a2b4acfae" />

<img width="268" height="53" alt="image" src="https://github.com/user-attachments/assets/52a6a794-c686-4696-a361-1d8333e6fa82" />
<img width="276" height="72" alt="image" src="https://github.com/user-attachments/assets/0802bfaa-db2f-4d64-b2f4-c43dbc9407c6" />

Nous allons modifier quelques paramètres par défauts. La durée de l'animation va valoir 1.1s à droite et on peut cliquer sur la double flèche pour l'activer. Cela permettra à l'animation de boucler plutôt que ne se lancer qu'une seule fois.
Enfin, on va mettre l'animation à 10 FPS en mettant la durée entre chaque image à 0.1s.

Maintenant nous allons pouvoir ajouter une piste. Pour cela nous allons sélectionner le sprite de notre joueur. Dans l'inspecteur nous pouvons voir qu'il y a de petite clés avec un + vert dessus. Nous allons cliquer sur la clé à côté du paramètre "Frame".

<img width="272" height="426" alt="image" src="https://github.com/user-attachments/assets/892e5c9d-f51b-4085-89bd-326df041e5a3" />

Puis nous cliquons sur "Créer" dans la popup qui s'affiche.
On a alors une nouvelle piste qui s'est ajoutée à notre animation.

<img width="263" height="142" alt="image" src="https://github.com/user-attachments/assets/fd313d98-baaa-4890-849a-205f3eb094fb" />

Nous allons continuer de cliquer sur la même icône de clé à côté du paramètre "Frame". Cela va ajouter successivement les différentes frames de notre animation.

<img width="741" height="193" alt="image" src="https://github.com/user-attachments/assets/a1672646-ba7a-461f-976f-5ef8ae5521aa" />

Enfin, nous pouvons cliquer sur l'icône "Play" du panneau d'animation afin de voir notre animation se jouer.

Une animation est une séquence d'image qui, lorsqu'elle est jouée à une certaine vitesse, donne l'illusion d'un mouvement continue. C'est ce qui est utilisé généralement pour les animations 2D et c'est ce que nous faisons ici. Le sprite du joueur est modifié toutes les 0.1 seconde et cela donne l'impression d'un mouvement continue.

Il est possible de créer des pistes pour modifier tous les paramètres de notre joueur. Les numéros de frames que nous avons utilisé ici sont discret de 0 à 10. Mais on pourrait ajouter une piste en utilisant la position du sprite. Ceci est juste un exemple mais si on place deux points (keyframes) pour la position en fonction du temps, les positions intermédiaires seront automatiquement calculé, cela permet une grande variété d'animations.

<img width="290" height="45" alt="image" src="https://github.com/user-attachments/assets/100a8791-a93b-4dea-b53a-39892109880e" />

Néanmoins, si on lance le jeu, l'animation ne se lance pas.
Pour cela il va falloir ajouter du code.

```gdscript
func _ready() -> void:
	$AnimationPlayer.current_animation = "Idle"
```

En ajoutant ces deux lignes dans le script du player, l'animation devrait être jouée quand le jeu est lancé.

Dans ce code nous utilisons la fonction `_ready` de notre joueur. Cette fonction est appelée automatiquement lorsque le noeud du joueur est ajouté pour la première fois dans notre scène principale, au moment ou on lance le jeu, mais après que tous ses noeuds enfant ait été créés.
Ici quand cette fonction sera appelée, on lancera l'animation "Idle". Pour cela on récupère le noeud enfant "AnimationPlayer" avec `$AnimationPlayer`, puis on affecte le string `"Idle"` au paramètre `current_animation `.

En ce qui concerne la notation `$`, elle est très pratique pour récupérer un noeud enfant. On peut même récupérer des noeuds enfants d'enfant, par exemple `$Sword/Blade/Particle`. Elle permet aussi de récupérer un autre noeud enfant de notre parent `$"../Platform/Sprite"`. Mais dès que nous modifions le nom du noeud dans l'arborescence il faut aussi le modifier partout où il est utilisé dans le code.
C'est pourquoi nous allons mettre ce noeud dans une variable.

```gdscript
var animation_player : AnimationPlayer = $AnimationPlayer
func _ready() -> void:
	animation_player.current_animation = "Idle"
```

Cela permet d'éviter d'avoir partout dans le code des lignes qui dépendent directement du nom du noeud.
Mais un dernier problème à résoudre est que le noeud enfant n'existe pas dès la création de notre joueur. Il faut alors ajouter le mot clé `@onready`.

```gdscript
@onready var animation_player : AnimationPlayer = $AnimationPlayer
func _ready() -> void:
	animation_player.current_animation = "Idle"
```

Cela permettra d'attendre que tous les enfants du joueur soient créé avant d'affecter la variable.

## Différentes animations.

On a une animation par défaut, mais quand notre joueur se déplace cela serait bien si l'animation changeait et soit correctement orientée.

On va d'abord ajouter deux autres animations à notre AnimationPlayer, l'une sera pour l'animation de course, et l'autre pour l'animation de saut.

<img width="1334" height="203" alt="image" src="https://github.com/user-attachments/assets/d56c4856-ef06-4004-9921-b5ea97020f21" />

<img width="1340" height="181" alt="image" src="https://github.com/user-attachments/assets/7adc7e57-ec48-4064-a75b-04796ca4909f" />

On ajoute alors une nouvelle animation nommée "Run", celle-si dure 0.8s et boucle, elle est composée de 8 frames, les frames numéro 11 à 18 incluses.
Puis on a l'animation "Jump" qui dure 0.3 et boucle elle aussi. Elle est composée de 3 frames n°22, 23 et 24.

Il reste alors à modifier le code pour que la bonne animation soit jouée.

```gdscript
	if !is_on_floor():
		animation_player.current_animation = "Jump"
	elif dir != 0:
		animation_player.current_animation = "Run"
	else :
		animation_player.current_animation = "Idle"
```

En ajoutant ceci à notre `_physics_process` cela permet de changer d'animation en fonction de si on se trouve en l'air et si on maintient une direction.

Quand on lance le jeu les animation se jouent correctement. Néanmoins le joueur n'est pas correctement orienté.

## Orientation du joueur

Avant de correctement orienter le joueur il y a un petit truc à faire. Certain pourrait avoir un problème au niveau des collisions. En effet, le sprite du joueur est moins large quand il saute que quand il court. Donc on pourrait avoir l'impression que le joueur collisionne avec un mur sans qu'il ne le touche.

<img width="340" height="341" alt="image" src="https://github.com/user-attachments/assets/e7437e05-de10-40d9-8f7f-f169ac69d21d" />

<img width="293" height="380" alt="image" src="https://github.com/user-attachments/assets/059ca4c6-ec8b-4bcd-9749-9129479a2649" />

Et en effet si on compare nos deux animations on voit bien que la collision ne suit pas le joueur. Mais dans une animation on n'est pas obligé de ne modifier que le sprite du joueur. On peut modifier n'importe quel paramètre en fonction du temps. On peut même appeler des méthodes !

On va alors ajouter des keyframes pour la collision du joueur.
Pour cela on commence par ajouter les keyframes pour l'animation Idle.

On sélectionne la collision du joueur et on ajoute des keyframes pour la `Size` de la shape de la collision ainsi que pour sa `Position`.

<img width="277" height="580" alt="image" src="https://github.com/user-attachments/assets/8bcda59d-07c4-45d9-9e42-80065197679f" />

<img width="338" height="219" alt="image" src="https://github.com/user-attachments/assets/0786c2ed-bbf9-4f24-99d4-4b67a6fe1b53" />

Puis on peut faire la même chose pour l'animation de Jump et de Run. On sélectionne l'animation, on sélectionne la collision, on positionne correctement la collision, puis on ajoute la keyframe. Maintenant si on lance une animation, puis qu'on en lance un autre, la collision devrait être positionnée correctement.

<img width="277" height="325" alt="image" src="https://github.com/user-attachments/assets/6fcbaae1-c547-4cb1-827c-465452ae8ddd" />
<img width="242" height="343" alt="image" src="https://github.com/user-attachments/assets/7f913af3-cd80-4107-9b50-02e91496322c" />
<img width="286" height="319" alt="image" src="https://github.com/user-attachments/assets/a172e943-d203-4658-8ec0-88f0e92d7253" />

Le fait d'avoir comme cela une hitbox animée qui suit le movement du sprite est assez utilisée. On peut le retrouver dans _Super Smash Bros_ par exemple.

![mewtwo_air](https://static.wikia.nocookie.net/ssb/images/9/94/Mewtwouair.gif)

Un dernier paramètre que l'on va ajouter à l'animation est le booléen `HFlip` du sprite.

<img width="271" height="334" alt="image" src="https://github.com/user-attachments/assets/e7594890-e24e-4255-980b-70457272a164" />

C'est le paramètre dont on va se servir pour retourner notre personnage.

Maintenant nous allons renomemr chacune de nos animations. Pour cela on sélectionne une animation et on clique sur le bouton "Animation" puis on sélectionne "Renommer".

<img width="292" height="345" alt="image" src="https://github.com/user-attachments/assets/b28e9f4c-9fdd-4413-9155-acce9210f40e" />

Et on peut renommer comme cela nos trois animation "Idle", "Jump" et "Run" en "Idle_Right", "Jump_Right" et "Run_Right".
Comme vous pouvez le deviner on va maintenant dupliquer nos animations pour avoir les mêmes mais orientées vers la gauche. On pourrait s'amuser en ayant que trois animations et en gérant le flip avec du code, mais la collision doit aussi est modifiée quand on passe d'une orientation de droite à gauche.
Donc on préfère ici dupliquer les aniamtions.

Pour dupliquer une animation on va encore une fois cliquer sur le bouton "Animation" et sélectionner "Dupliquer". Cela nous propose de renommer notre animation. On donne alors le même nom en changeant "Right" en "Left".

<img width="235" height="226" alt="image" src="https://github.com/user-attachments/assets/350e35fc-bb04-475e-865a-5e1741877d76" />
<img width="299" height="139" alt="image" src="https://github.com/user-attachments/assets/d6c3fe8e-74a5-481b-a22d-6c26d84ae3e1" />

Maintenant il ne reste qu'à remettre les valeurs correctes de `HFlip` et de la `Position` de la collision pour chaque animation orientée vers la gauche.
Pour cela faite bien attention à être sur le temps 0 de votre animation et utiliser l'icône de clé pour modifier les valeurs. 

<img width="274" height="339" alt="image" src="https://github.com/user-attachments/assets/03268532-0783-4e0b-9757-9dafc421e21a" />

On se retrouve alors avec nos trois animation correctement orientées vers la gauche.

<img width="315" height="332" alt="image" src="https://github.com/user-attachments/assets/1b8951e1-5a20-4ed1-b185-22cf8fd7eacb" />
<img width="235" height="418" alt="image" src="https://github.com/user-attachments/assets/c008067b-7dc9-4085-b3a6-9833e11e7754" />
<img width="329" height="352" alt="image" src="https://github.com/user-attachments/assets/cf092f34-4c19-43c6-94c7-7b0a8758d796" />

Maintenant en ajoutant une variable au script : 

```gdscript
var animation_direction : float = 1.0
```

Puis en remplaçant l'ancien code qui gérait l'animation par celui-ci : 

```gdscript
	if dir :
		animation_direction = dir
	
	if animation_direction == 1.0 :
		if !is_on_floor():
			animation_player.current_animation = "Jump_Right"
		elif dir != 0:
			animation_player.current_animation = "Run_Right"
		else :
			animation_player.current_animation = "Idle_Right"
	elif animation_direction == -1.0 :
		if !is_on_floor():
			animation_player.current_animation = "Jump_Left"
		elif dir != 0:
			animation_player.current_animation = "Run_Left"
		else :
			animation_player.current_animation = "Idle_Left"
```

On obtient bien ce que l'on souhaite. Mais on se rend aussi compte que si on voulait plus d'animation, des animations d'attaques au sol, des animations d'attaques dans les airs... Le code va commencer à être une enfer à maintenir. C'est pourquoi on va voir comment utiliser le noeud `AnimationTree` pour simplifier cela. Dans notre cas ça peut être un peu lourd à utiliser car on a que trois animations. Mais c'est bien de savoir ce qu'il est possible de faire avec Godot.

## Animation Tree



# Tilemap
