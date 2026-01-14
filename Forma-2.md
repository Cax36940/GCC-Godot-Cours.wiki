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

On va ajouter un noeud AnimationTree à la scène de notre joueur. 

<img width="678" height="216" alt="image" src="https://github.com/user-attachments/assets/9a39e908-0313-4061-b4a0-849e84154ddd" />

Comme souvent on a un warning. Ici il faut ajouter une racine pour notre AnimationTree. On va alors mettre une AnimationNodeStateMachine.

<img width="272" height="340" alt="image" src="https://github.com/user-attachments/assets/bd58ba7a-a61f-485a-80e0-7a772ee1afbf" />

Nous allons aussi lier notre AnimationPlayer à notre AnimationTree en cliquant sur "Assigner..."

<img width="627" height="201" alt="image" src="https://github.com/user-attachments/assets/bce73228-f99a-424b-8e4a-a529198c8397" />

On a alors une zone d'édition de graphe qui s'affiche en bas. Nous allons traîter nos animation comme des états. Nous avons un état "Idle", un état "Run" et un état "Jump". Pour représenter nos états ici nous allons faire un clique droit et ajouter un "BlendSpace1D"

<img width="1351" height="388" alt="image" src="https://github.com/user-attachments/assets/2741351a-6082-486b-a74f-67eb2fbe8c3e" />

On va même en ajouter 3 et les renommer "Idle", "Run" et "Jump".

<img width="595" height="203" alt="image" src="https://github.com/user-attachments/assets/8c32ad01-1829-4844-b02b-9e1c7a266d5b" />

On peut venir éditer nos état en cliquant sur le petit crayon à côté du nom.

<img width="350" height="217" alt="image" src="https://github.com/user-attachments/assets/2e9c10f4-dd30-4264-96e7-7e397f8cb944" />

<img width="1349" height="510" alt="image" src="https://github.com/user-attachments/assets/6290b8d6-c6a6-4dcb-a4cc-7ed14b624dfa" />

Ici nous avons un axe allant de -1 à 1. Il y a trois outils pour la souris en haut à gauche 
<img width="107" height="42" alt="image" src="https://github.com/user-attachments/assets/78cdfd3c-4941-4aaa-a959-a7de9069dd1a" />
.

Avec le premier on peut déplacer le curseur sur l'axe. 
<img width="25" height="25" alt="image" src="https://github.com/user-attachments/assets/0c9442e7-8362-4749-9ad9-4f93d0ed7bcb" />

Ce curseur va permettre d'indiquer dans quelle animation nous sommes. Par la suite nous modifierons sa valeur depuis le code.

Et avec le deuxième nous pouvons placer des animations avec le clique droit. 

<img width="377" height="291" alt="image" src="https://github.com/user-attachments/assets/df0f0737-9e8c-4374-8e21-4351fb97c1d7" />

On va alors ajouter les animations "Idle_Left" et "Idle_Right", puis on les positionnes respectivement à gauche en -1.0 et à droite en 1.0.

<img width="97" height="272" alt="image" src="https://github.com/user-attachments/assets/62b4921a-cbe7-41fa-b5ba-b5b6d5b176d7" />
<img width="116" height="281" alt="image" src="https://github.com/user-attachments/assets/82eae554-9b93-48d1-868a-ddc2045a8324" />

On effectue la même chose pour les états "Run" et "Jump". On ajoute pour chaque les deux états "_Left" et "_Right" en -1.0 et 1.0.

Maintenant on retourne sur la racine de notre AnimationTree. Nous allons sélectionner l'outils de création de transition.
On fait en sorte que la petit icône "Auto Advance" 
<img width="34" height="37" alt="image" src="https://github.com/user-attachments/assets/dfd0d3fd-7815-45c6-a0b7-7d8f61c84fa3" /> 
soit bien sélectionnée en bleu, puis on tire une ligne entre "Start" et "Idle". La flèche qui apparaît devrait être verte.

<img width="660" height="188" alt="image" src="https://github.com/user-attachments/assets/38a405bc-727d-4ebb-8f3c-7e03f1b90fcc" />

Puis, on désélectionne "Auto Advance" et on trace des lignes dans les deux sens entres chaque états. 

<img width="502" height="182" alt="image" src="https://github.com/user-attachments/assets/e89644e7-1141-4756-9593-ffeb1c18d642" />

On a ici ce qu'on appelle une machine à état (state machine en anglais). Vous le verrez (ou avez vu) le principe en cours normalement. Simplement, on commance dans l'état "Start", puis ici on a une transition vers "Idle" qui va se faire automatiquement. Puis avec le code, on va contrôler vers quelle état on passe, et cela changera notre animation. L'animation choisie dépendra de l'état dans lequel on est, et de la valeur du curseur dans l'état actuel, -1.0 (Left) ou bien 1.0 (Right).

Ici nous n'avons que trois animations donc c'est plutôt simple. En pratique on peut avoir des dizaines d'animations et c'est plus simple de les gérer depuis un graphe que depuis le code.

---
Je digresse un peu pour voir l'usage d'une telle machine à état.

### Exemple 1

Si on prend l'exemple d'un personnage qui s'assoit sur une chaise. On va avoir l'animation ou le personnage est debout "Standing", l'animation ou le personnage s'assoit "Sitting_Begin", l'animation ou le personnage est assit "Sitting_Idle" et l'animation ou le personnage se relève "Sitting_End".
Ici on a deux transitions qui vont être contrôlées par le code. Le joueur, ou une horloge interne, choisit le moment où le personnage s'assoit et se relève. On gère automatiquement, ici avec les flèches vertes, les transitions entre l'animation où le personnage s'assoit et où il est assit. De même pour la transition entre le moment où le personnage se relève et le moment où il est debout.

<img width="533" height="200" alt="image" src="https://github.com/user-attachments/assets/7a050612-bfec-468a-b1e2-a9eb83d8e173" />

### Exemple 2

Nous avons utiliser des "BlendState1D" où on contrôle une variable sur un axe et on a la bonne animation en fonction de sa valeur (c'est détaillé dans la suite). Mais on a aussi des "BlendState2D" ou ici on contrôle une variable sur deux axes. 

<img width="1355" height="581" alt="image" src="https://github.com/user-attachments/assets/c461dadc-8366-423c-a0a8-1fb9b2521ad7" />

Cela peut être pratique pour les jeux 2D isométriques. Si on prend Mario & Luigi. On a 8 degrés de libertés pour la direction.

<img width="691" height="101" alt="image" src="https://github.com/user-attachments/assets/b5f685b7-55d5-4fca-afc0-d20a3ba777a7" />

On a alors 8 versions de chaque animation, pour chaque direction. On a donc 8 animations de marche : 

<img width="694" height="677" alt="image" src="https://github.com/user-attachments/assets/0f312b8e-7063-4202-8259-45041408800a" />

Et là on se rend compte que si on gère tout ça depuis le code ça va vite être relou. Mais avec le "BlendState2D" on peut placer une animation dans chaque coins et sur chaque côté, puis on modifie simplement une variable 2D qui dictera l'animation à jouer.

On ne va pas rentrer dans les détails mais les animations, en plus des machines à états, sont des outils assez puissant permettant pas mal de choses.
- Fin de la digression
---

On part maintenant sur le code.
On commance par ajouter deux variables. On récupère ici l'enfant l'AnimationTree et un "AnimationNodeStateMachinePlayback", il s'agit de l'objet qui nous permet de modifier le curseur à l'intérieur des états.

```gdscript
@onready var anim_tree : AnimationTree = $AnimationTree
@onready var anim_state : AnimationNodeStateMachinePlayback = anim_tree.get("parameters/playback")
```

On va pouvoir remplacer nos conditions qui dépendaient de la direction par les conditions sans la direction, et cette fois si on contrôle les transitions entre état de l'AnimationTree.

```gdscript
# On remplace ce code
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
# Par celui-ci
	if !is_on_floor():
		anim_state.travel("Jump")
	elif dir:
		anim_state.travel("Run")
	else :
		anim_state.travel("Idle")
```

Enfin on va remplacer notre variable `animation_direction` par une méthode `set_direction`.

```gdscript
#...
	if dir :
		set_direction(dir)
#...


func set_direction(direction : float) -> void :
	anim_tree["parameters/Idle/blend_position"] = direction
	anim_tree["parameters/Run/blend_position"] = direction
	anim_tree["parameters/Jump/blend_position"] = direction
```

Finalement on remplace entièrement notre variable `animation_player`. On n'a plus besoin de set la l'animation courante dans le `_ready()`, néanmoins on initialise quand même l'orientation.

Le code final ressemble à ceci : 

```gdscript
extends CharacterBody2D

var speed : float = 20000
var jump_speed : float = -30000
const GRAVITY : float = 1000

@onready var anim_tree : AnimationTree = $AnimationTree
@onready var anim_state : AnimationNodeStateMachinePlayback = anim_tree.get("parameters/playback")

var animation_direction : float = 1.0

func _ready() -> void:
	set_direction(1.0)
	
func _physics_process(delta: float) -> void:
	var dir : float = Input.get_axis("left", "right")
	velocity.x = dir * speed * delta
	
	velocity.y += GRAVITY * delta
	
	if is_on_floor() and Input.is_action_just_pressed("jump"):
		velocity.y = jump_speed * delta
	
	move_and_slide()
	
	if dir :
		set_direction(dir)
	
	if !is_on_floor():
		anim_state.travel("Jump")
	elif dir :
		anim_state.travel("Run")
	else :
		anim_state.travel("Idle")

func set_direction(direction : float) -> void :
	anim_tree["parameters/Idle/blend_position"] = direction
	anim_tree["parameters/Run/blend_position"] = direction
	anim_tree["parameters/Jump/blend_position"] = direction

```

Si tout fonctionne correctement vous devriez avoir le même résultat qu'avant, mais le code est un peu plus simple à gérer. On pourrait même avoir une liste de nom d'animation et mettre une boucle dans `set_direction` si on veut avoir plus d'animations.

# Tilemap

Pour cette section on ne va pas avoir besoin de coder une seule ligne de code. Certains vont peut être trouver ça super ! Néanmoins nous allons devoir pas mal utiliser la souris donc ceux qui sont au pad accrocher vous ;)

Dans cette partie nous allons apprendre à utiliser les `TileMaps`. C'est un outils très pratique pour pouvoir créer très rapidement le terrain d'un niveau. Jusqu'ici on avait simplement des platformes, mais si on veut créer un niveau entier ça va prendre du temps. Les `TileMap` permettent de faire pas mal de choses mais là on va s'en servir pour faire tout ce qui va faire le sol et les murs de notre platformer. Cela s'utilise un peu comme dans Mario Maker. 

<img width="450" height="253" alt="image" src="https://github.com/user-attachments/assets/58e9240b-504a-4b72-bef8-847fb5a8e0af" />

## Tileset

Nous allons revenir sur notre scène principale.

<img width="1637" height="931" alt="image" src="https://github.com/user-attachments/assets/4b5bfa98-9474-4313-8b64-6f322a1063cc" />

Depuis ici on va rajouter un noeud `TileMapLayer`.

<img width="265" height="224" alt="image" src="https://github.com/user-attachments/assets/a0989700-ca33-4869-b425-f4ee9e8c3db5" />

Puis dans la `TileMapLayer` on va ajouter un `TileSet` en cliquant sur **<vide>** puis sur `TileSet`.

<img width="404" height="326" alt="image" src="https://github.com/user-attachments/assets/4f856b6f-c496-4b25-9caa-c717930e4dea" />

La tilemap va correspondre à une grille dans laquelle on peut placer des éléments. Le tileset va correspondre à l'ensemble d'objet qu'on peut placer dans cette grille.

<img width="176" height="80" alt="TileMap" src="https://github.com/user-attachments/assets/117c18db-7a14-4ecf-be25-243e4cac6ee2" />

Vous pouvez récupérer l'image si dessus. Elle représent des tuiles pour un terrain de glace.

Si en bas on clique sur l'onglet "TileSet", on peut venir faire glisser "TileMap.png" dans l'encard "Sources de tuile". Une popup s'ouvre et vous pouvez cliquer sur "Oui".

<img width="849" height="559" alt="image" src="https://github.com/user-attachments/assets/d1299cec-e1d6-4a00-9ebe-ea40dcc2f74d" />

Puis si on retourne sur l'onglet "TileMap" on doit pouvoir voir notre image dans l'onglet "Tuiles". 
Avec ceci on peut directement sélectionner une tuile et dessiner dans la scène, cela va placer la tuile selon une grille.

<img width="821" height="807" alt="image" src="https://github.com/user-attachments/assets/9210b2ba-5067-4785-a44b-c63b0a9ee5a7" />

Vous pouvez aussi sélectionner plusieurs tuiles, cela permet de placer directement un pettern dans la scène.

<img width="760" height="754" alt="image" src="https://github.com/user-attachments/assets/a35ba322-1a4e-44e5-ba50-7b64d72458ba" />

Néanmoins, dès qu'on veut faire des trucs plus grand ça devient long car il faut changer de tuile sélectionnée pour que les bord soient propre avec le sprite actuel. Pour simplifier le processus il y a un système appelé autotile, mais cela nécessite un peu de travail au préalable.

## Autotile

Si on clique sur le `TileSet` dans l'inspecteur, on peut venir modifier les paramètres de la tileset directement. On va ici ajouter un "Terrain Set" en cliquant sur "Ajouter un élément". Puis on ouvre le sous-menu "Terrain" et on ajoute un élément. On a alors un terrain avec un nom et une couleur qu'on peut modifier.

<img width="280" height="357" alt="image" src="https://github.com/user-attachments/assets/c1e7b62b-7731-48a3-9f82-daf440a875b3" />
<img width="318" height="179" alt="image" src="https://github.com/user-attachments/assets/d94b24ef-b3e6-49a0-aa68-da28ad9b2e0d" />
<img width="305" height="194" alt="image" src="https://github.com/user-attachments/assets/3d7573f4-ed28-4c3c-8779-88db5b9dfc36" />

Les éléments terrains servent pour différencier des types de terrains. Pour un jeu on pourrais retrouver du sable, de la roche, de la glace, de la verdure... Ici nous allons avoir qu'un seul type de terrain qui sera de la glace.

Puis on revient sur l'onglet "TileSet". On clique sur l'onglet "Peindre" au milieu, puis on sélectionne "Terrains", "errain Set 0" et "Terrain 0".
On va d'abord cliquer et sélectionner toutes les tuiles pour quelles passent de sombres à claires. 

<img width="505" height="273" alt="image" src="https://github.com/user-attachments/assets/f54e131f-523a-49ca-b22d-47c5633dd738" />

On remarquera qu'on peut désormais peindre avec la couleur de notre "Terrain 0" sur les tuiles.

<img width="299" height="282" alt="image" src="https://github.com/user-attachments/assets/ac86e634-833d-4c74-a717-6af6f2951fcc" />

Chacune de nos tuiles est divisée en 9 (3 par 3). Ici, nous allons peindre, le milieu de chaque tuile par défaut, et on va colorer les côtés de chaque tuiles qui correspondrait à un endroit qui serait en contact direct avec un voisin.
Qu'est ce que ça veut dire ?

En fait, la coloration qu'on fait là va être interprétée pour le placement automatique du bon sprite en fonction des sprites voisins.
Ici, le sprite de la tuile du milieu doit être placée automatiquement si elle est entourée d'une tuile à sa gauche, et d'une tuile à sa droite.

<img width="590" height="204" alt="image" src="https://github.com/user-attachments/assets/f0d77918-3234-4581-81c1-dba3b85aef73" />

Autrement, on va se retrouver avec un bout de platformer qui ne semble pas correct.

<img width="693" height="286" alt="image" src="https://github.com/user-attachments/assets/ce4046e0-4c8b-4c31-a378-b6b924c3edba" />


<img width="424" height="438" alt="image" src="https://github.com/user-attachments/assets/5efcddc3-fbcf-4e0b-95ce-f658fd2a7411" />

<img width="606" height="437" alt="image" src="https://github.com/user-attachments/assets/672fc839-861f-4316-9f7d-c04025648b7a" />

Finalement, on se retrouve à colorer sur chaque tuile tous les carrés qui ne contiennent pas de pixel transparent.


Maintenant, si on retourne dans l'onglet "TileMap" puis qu'on va dans l'onglet "Terrain", on a la première icône qui représente l'autotile. On n'a plus besoin de sélectionner de tuile à poser, on peut juste déssiner tout ce qu'on souhaite et l'autotile s'occupe du reste.

<img width="1288" height="673" alt="image" src="https://github.com/user-attachments/assets/8a56579e-0e76-4f01-99ab-8fac69094798" />

J'ai mis le scale du noeud "TileMapLayer" à 5.0. On peut donc dessiner des platformes comme on le souhaite beaucoup plus rapidement.
Mais si on lance le jeu il reste un problème, les tuiles qu'on pose n'ont pas de collision.

<img width="480" height="298" alt="image" src="https://github.com/user-attachments/assets/bbaa60dc-44ba-4814-b43c-7020d6c1bfcb" />

## Physique

On retourne alors sur le `TileSet` dans notre inspecteur. Nous allons lui ajouter un "Physics Layer" en cliquant sur "Ajouter un élément".

<img width="331" height="416" alt="image" src="https://github.com/user-attachments/assets/7a39615d-04e4-4b2d-8ce8-c99ba9567b56" />

Cette fois-ci, dans l'onglet "TileSet", dans l'onglet "Peindre", au lieu de "Terrains" on peut sélectionner "Calque physique 0".

<img width="1285" height="389" alt="image" src="https://github.com/user-attachments/assets/582464ec-2f3f-4629-8a32-629926956116" />

Ici, on va pouvoir peindre les colisions qui correspondent à nos sprites.
On va commencer par activer la grille aimentée.

<img width="597" height="377" alt="image" src="https://github.com/user-attachments/assets/75e0ed4e-2e90-4069-8a13-c12456131c9b" />

Si on clique sur une tuile, on vois que cela la teint entièrement en bleu. Cela correspond au carré bleu qu'on a sur la droite. Cela désigne en quelque sorte la forme de notre pinceau.

On peut venir modifier la forme de cette collision puis en recliquant sur notre tuile on se retrouve avec une collision plus conforme au sprite.

<img width="666" height="407" alt="image" src="https://github.com/user-attachments/assets/e1bbd84d-1fd0-428c-a9b6-19111fb24446" />

On va devoir ainsi dessiner la forme de la collision pour chaque tuile, puis venir cliquer sur notre tuile pour la peindre avec cette collision.
Cela prend du temps, mais il y a deux raccourcies utiles.

- R : permet de rotate de 90° la collision
- H : permet une symétrie verticale
- V : permet une symétrie horizontale (oui c'est inversé c'est chelou)

Comme au final il y a pas mal de symétrie dans le sritesheet ça prend pas autant de temps que ça.
On peut ajouter des points en cliquant sur les côtés de notre collision, et on peut enlever des points en faisant clic-droit dessus.

<img width="135" height="119" alt="image" src="https://github.com/user-attachments/assets/bdb4c218-2620-4354-a040-a01cd29eac87" />

<img width="656" height="350" alt="image" src="https://github.com/user-attachments/assets/344b1833-9df2-485e-a2ba-a087e4b2de15" />

Une fois que nous avons fait tout ça qu'est-ce-qu'il nous reste à faire ?
Rien. Oui oui, vous pouvez lancer le jeu et c'est bon, on a les collisions. C'est pratique quand-même :D 

On peut maintenant retirer les platformes qu'on avait faites. La tilemap s'occupe de tout !

<img width="1162" height="681" alt="image" src="https://github.com/user-attachments/assets/6ed18650-9877-46aa-ab0d-72c7ed9f14da" />











