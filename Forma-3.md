La dernière fois on s'était quitté en ayant ajouté une tilemap afin de simplifier la création de terrain, et nous avions aussi ajouté des sprites et une animation sur notre joueur.

Dans cette troisième formation Godot nous allons voir comment ajouter une zone de mort pour notre joueur.
De plus, nous allons ajouter un ennemis sur lequel on pourra sauter à la manière d'un Mario.

Je repars ici du projet obtenu à la fin de la deuxième forma.

# Zone de mort

<img width="998" height="558" alt="image" src="https://github.com/user-attachments/assets/47de1b0a-fd96-4218-bdb0-c1956d704478" />

On retrouve ici notre joueur et les platformes.
On veut que quand le joueur tombe dans le vide, il respawn à un endroit, par défaut on va se dire que le joueur respawn à sa position initiale.

Si on prend en main notre joueur et qu'on saute dans le vide, actuellement on voit un premier problème, notre joueur sort de la caméra, c'est dommage :'(.

## Caméra
Si on dézoom dans notre scène on peut voir un rectangle bleu-rose, il s'agit de la zone visible par la caméra par défaut. Cette caméra est statique, et on préfèrerait qu'elle suive le joueur. On va alors aller dans la scène du joueur et ajouter un noeud `Camera2D`.

<img width="1163" height="286" alt="image" src="https://github.com/user-attachments/assets/eeed1b8e-2a95-470a-80b0-ea5baa0d9f98" />

Et voilà ! Oui oui, c'est tout. On peut sauvegarder, et si on retourne dans notre scène principale on peut voir un rectangle rose, il s'agit de la caméra, mais maintenant, elle est centrée sur notre joueur.

<img width="675" height="440" alt="image" src="https://github.com/user-attachments/assets/23e61684-874a-4d89-b401-8655556dee27" />

On peut lancer le jeu et bien vérifier que la caméra suit le joueur.

## Zone de mort

Bon maintenant on peut tomber indéfiniment dans le vide, c'est cool mais bon, nous on veut mourir !

Pour cela on va commencer par créer une nouvelle scène.
Le noeud racine de cette scène va être une Area2D.

Pensez à bien cliquer sur Autre Noeud puis à aller chercher une Area2D.

<img width="993" height="288" alt="image" src="https://github.com/user-attachments/assets/71552906-53ac-4164-80b0-6c993b1b070d" />

Vous vous retrouverez alors avec une Area2D en noeud racine : 

<img width="262" height="156" alt="image" src="https://github.com/user-attachments/assets/c1f9ba5f-f1c7-4b7a-b2d1-931e620cfe40" />

### Problème potentiel

Si vous vous êtes précipité sans avoir lu les lignes précédente, puis que vous continuez avec ce que vous avez, vous pourriez avoir cliqué sur Scène2D puis ajouté une Area2D et vous retrouver avec cette arborescence :
 
<img width="279" height="105" alt="image" src="https://github.com/user-attachments/assets/6c9001e9-cdfa-45b7-8b6c-57f3a158974f" />

C'est un peu embêtant car on peut pas facilement prendre le noeud Area2D pour le glisser en tant que racine. Dans ce cas il faut faire un clic-droit sur Area2D puis cliquer sur "Choisir comme racine de la scène".

<img width="483" height="692" alt="image" src="https://github.com/user-attachments/assets/3fc394ad-1cb8-48b9-9bd9-c83bd751b86f" />

Puis vous pouvez supprimer le Node2D.

---

Bon, maintenant on peut renommer le noeud (en *DeadZone* par exemple) et le sauvegarder dans un dossier.

Si on regarde attentivement on peut se rendre compte qu'il y a un warning sur notre noeud.

<img width="584" height="264" alt="image" src="https://github.com/user-attachments/assets/f9e3b971-b5fa-4849-a1f0-213cd3971c3d" />

C'est un warning qu'on commence à connaître. Il manque une collision shape.
Puis une fois la CollisionShape2D ajoutée on peut sélectionner un RectangleShape2D pour nous servir de forme.

<img width="492" height="270" alt="image" src="https://github.com/user-attachments/assets/773181eb-11b6-4b19-8e52-058de95de197" />

Maintenant qu'on a notre scène prête on va pouvoir l'ajouter dans notre scène principale.

<img width="1067" height="498" alt="image" src="https://github.com/user-attachments/assets/dea3a2e3-e124-4da2-bf09-4697720679d4" />

Pour qu'on soit sûr de bien tomber dans la zone, j'ai mis le Scale à (2000, 30) pour qu'elle soit très large. Pensez à décocher la chaîne pour éviter que le x et y restent liés.

<img width="267" height="276" alt="image" src="https://github.com/user-attachments/assets/42596b6a-7b80-44ac-93bb-732442277826" />

Mainenant si on saute dans le vide qu'est-ce qu'il se passe ? Rien. Evidemment, ça serait étonnant qu'il se passe quoi que ce soit.

Mais quand même on a un truc un peu différent de d'habitude, on ne s'arrête pas de tomber, alors que pourtant il y a bien une collision.
En fait, on viens de voir le dernier noeud qui se sert de CollisionShape comme enfant.
Avant nous avions vue les "Body" avec : 
- le StaticBody2D, qui sert pour les platformes statique ou mouvante selon un script par exemple.
- le CharacterBody2D, pour le joueur.
- le RigidBody2D, pour les objects soumis à la physique.

<img width="171" height="92" alt="image" src="https://github.com/user-attachments/assets/fe15480d-3487-4cf7-af15-c46f51e5e62c" />

Tout ces types avaient des collisions "dures" avec les objects, c'est à dire que s'il y a des collisions, les objects se bloquent ou rebondissent.

Les Area2D quant à elle, servent à définir des zones dans lesquelles on peut pénétrer, et qui permettent de détecter quels objets sont rentrés à l'intérieur.
Ce type de noeud est très utile, que ça soit pour des collectibles, de l'eau, des checkpoints, et globalement toute zone non solide que l'ont veut définir. Dans notre cas, on veut une zone de mort.

Pour ça on va rajouter un script à notre DeadZone.
Ensuite, si on clique sur notre Area2D, on retrouve à droite le panneau Inspecteur qui permet de modifier nos paramètres, et nous allons cliquer sur le deuxième panneau nommé : Noeud

<img width="415" height="440" alt="image" src="https://github.com/user-attachments/assets/0a4113a1-5ed0-4f8f-a62f-6cecda56b1fb" />

On se retrouve avec ce panneau : 

<img width="280" height="390" alt="image" src="https://github.com/user-attachments/assets/7ff8cb10-6c6a-4c00-9d6c-af20f7dc22fa" />

Puis on double clique sur body_entered

On a cette fenêtre qui s'affiche, on touche à rien et on clique juste sur "Connecter"

<img width="422" height="531" alt="image" src="https://github.com/user-attachments/assets/e6e7226f-6f34-4bcb-bc28-1c46edc800b4" />

On se retrouve dans notre script avec un petit bout de code en plus.

```gdscript
func _on_body_entered(body: Node2D) -> void:
	pass # Replace with function body.
```

Cette méthode est appelée "On Body Entered", c'est à dire qu'elle sera appelée quand un Body entre dans l'Area2D. Un Body est ici n'importe quel objet avec une collision shape.

Pour faire un test simple, on peut ajouter un print dans la méthode.

```gdscript
func _on_body_entered(body: Node2D) -> void:
	print("Mort")
	pass # Replace with function body.
```

Puis on lance le jeu et on saute dans le vide.

<img width="98" height="134" alt="image" src="https://github.com/user-attachments/assets/a410ebb8-11c0-4330-a620-98f7191389fb" />

On verra qu'on a bien "Mort" qui vient de s'afficher au moment où on touche notre zone.

### Signal

Ce qu'on viens d'utiliser ici c'est ce qu'on appelle un signal.

<img width="245" height="70" alt="image" src="https://github.com/user-attachments/assets/9fe9e5d6-995b-45db-bb04-1dcae5fbc998" />

Le système de signal et de slot est retrouvé dans beaucoup d'appplications dont Godot

Ici le signal (le petit logo rouge 
<img width="22" height="23" alt="image" src="https://github.com/user-attachments/assets/2a846e9e-9518-44f5-b030-1f37fe2047fe" />
) est body_entered, et est émis à chaque fois qu'un body entre dans la zone.
Et on voit qu'il possède un slot (le petit logo vert
<img width="26" height="23" alt="image" src="https://github.com/user-attachments/assets/5bdcfa62-f809-46b4-ba1d-2dd7aca48b69" />
) qui est une méthode qui sera appelée à chaque fois que le signal est émis. On peut avoir plusieurs slot pour un même signal. L'inverse est aussi vrai même si ça à moins d'intérêt.

---

Maintenant on aimerait que notre personnage respawn quand il touche la zone.
Pour cela on va utiliser le paramètre du signal, qui correspond ici au body qui viens d'entrer dans la zone. Dans notre cas, le body sera notre joueur.
Et le code qu'on voudrait faire est ceci : 

```gdscript
func _on_body_entered(body: Node2D) -> void:
	body.die()
```

Quand le body touche la zone, il meurt. Actuellement cela ne va pas marcher car on n'a pas de méthode die dans le Player. On va donc l'ajouter.

## Fonction de mort

On ajoute dans un premier temps une variable pour enregistrer la position de spawn du joueur, comme le joueur va bouger sa position ne restera pas constante et on ne pourrait pas s'en servir directement.

Dans le Player on se retrouve avec ce code : 

```gdscript
var spawn_position : Vector2

func _ready():
	set_direction(1.0)
	spawn_position = position

func die():
	position = spawn_position
```

On ajoute une variable spawn_position qui va stocker la position initiale du joueur dans la fonction _ready. Pour rappel, la méthode _ready est appelée une fois au moment ou notre scène rejoint l'arborescence du jeu.
Enfin on a une méthode die, qui simplement reset notre position.

Maintenant si on relance le jeu et qu'on saute dans le vide, on respawn bien à notre position initiale.


## Robustesse

Si on laisse notre code comme cela on pourrait avoir certains problèmes. En effet dans notre zone de mort on appelle la méthode die sur le body qui rentre dans la zone. Mais cela concerne n'importe quel body.
Par exemple, on a une Balle qui est soumise à la gravité. Si on la place au dessus du vide et qu'on lance le jeu, le jeu crash au bout de 2 secondes. Plus précisément, il crash au moment où la Balle touche la zone de mort. Cela arrive car la Balle ne possède pas la méthode die. Il nous faut donc vérifier qu'il s'agit bien de notre joueur qui rentre dans la zone pour le tuer.

<img width="641" height="547" alt="image" src="https://github.com/user-attachments/assets/a9ee35d5-3610-4b2d-af39-f843004854db" />

<img width="413" height="38" alt="image" src="https://github.com/user-attachments/assets/65959918-40cb-42b0-8dfa-5a9651965e45" />

Il y a plein de manière de faire cela. Dans notre cas nous allons ajouter du typage.
Dans notre script Player, nous allons ajouter en haut : 
```gdscript
class_name Player
```

<img width="301" height="143" alt="image" src="https://github.com/user-attachments/assets/d146dad4-ca52-47f0-a417-ec4dd7179c35" />

Cela indique que notre objet est de la classe Player.
Pour ceux qui ont fait un peu de programmation orientée objet. C'est exactement comme cela que l'on fait pour déclarer une classe.
Pour avoir une classe qui hérite de la classe Player, il suffit d'ajouter : 
```gdscript
extends Player
```
en haut de son script, et elle aura accès à tous les membres de Player.
On remarquera que notre Player hérite déjà de CharacterBody2D, ce qui lui permet d'accéder à tous les membres de CharacterBody2D (position, is_on_floor, move_and_slide, ...)

Enfin, dans le script de la DeadZone, on ajoute une condition : 

```gdscript
func _on_body_entered(body: Node2D) -> void:
	if body is Player:
		body.die()

```

On regarde si le body EST un Player, donc est-ce qu'il hérite de Player, puis, si c'est le cas, on appelle la méthode die.
On peut alors relancer le jeu.
Il ne crash plus quand la balle tombe, et le joueur retourne bien à sa position initiale, quand il tombe dans le vide.

### Typage

Un petit commentaire supplémentaire concernant le typage de variable.
Godot est un langage qui de base n'est pas typé, comme le Python, et contrairement au C.
Mais on peut quand même assigner des types aux variables.
Cela est pratique pour le débuggage mais aussi pour la complétion automatique.

Dans notre exemple, si on voulais vraiment faire les choses proprement, on aurait : 

```gdscript
func _on_body_entered(body: Node2D) -> void:
	if body is Player:
		var player : Player = (body as Player)
		player.die()
```

On viens ici de cast Body sous le type Player. Ainsi, en tapant `player` suivi d'un point. On obtient une complétion automatique pour `die()`.

<img width="412" height="197" alt="image" src="https://github.com/user-attachments/assets/8bf5b145-e18c-4734-a3b3-1641d94a4cfe" />

# Ennemi

Nous allons maintenant créer un ennemi assez simple sur lequel on peut sauter comme dans Mario.

## Scène Enemy
Tout d'abord on va créer la scène ennemi.
Cet ennemi va être composé d'un StaticBody2D à la racine, puis de trois enfants, un sprite, une collision2D et un animation player.

Le fichier pour le sprite de l'ennemi est accessible si dessous, ou alors il peut être trouvé sur le discord GCC dans le channel #godot.

<img width="112" height="32" alt="Enemy" src="https://github.com/user-attachments/assets/191e0ddf-4fde-45f4-87c2-59bec3c3f2ca" />

On choisi une collision rectangulaire.
On se retrouve alors avec ceci:

<img width="659" height="293" alt="image" src="https://github.com/user-attachments/assets/1562c65b-56fe-482d-8429-aa0b5b49e974" />

### Animation
On va ajouter une animation sur notre ennemi.
On clique sur le sprite, puis on met le HFrame à 7. Cela signifie que notre sprite est composé de 7 sous images agencés horizontalement.
On recentre ensuite l'ennemi. Essayez de positionner le sprite de sorte que le bas de l'ennemi soit en (0, 0) comme haut dessus.

<img width="275" height="254" alt="image" src="https://github.com/user-attachments/assets/7da8b7b3-0ab2-45c9-b546-76121890e286" />

On va maintenant créer une animation d'Idle pour notre ennemi.
L'animation tourne en boucle, elle a une durée de 0.7 seconde. On tourne l'animation à 10 FPS, ce qui signifie qu'on met 0.1 seconde entre chaque frame.

<img width="677" height="120" alt="image" src="https://github.com/user-attachments/assets/21095718-547a-439f-9627-86a5108e514d" />

Puis on ajoute no keyframe en cliquant sur la clé à côté de Frame dans le paramètre de notre Sprite : 

<img width="258" height="298" alt="image" src="https://github.com/user-attachments/assets/4756cd59-b4cc-424f-ab54-7c160b0b0824" />

En cliquant plusieurs fois on peut ajouter nos différentes frames.

Enfin, on ajoute un script pour lancer l'animation dans la racine de notre ennemi : 

```gdscript
extends StaticBody2D

@onready var animation_player : AnimationPlayer = $AnimationPlayer

func _ready() -> void:
	animation_player.current_animation = "Idle"
```
---

Yay ! On peut maintenant placer notre ennemi dans la scène principale et quand on lance le jeu on le retrouve à faire des tout petit saut.

<img width="204" height="134" alt="image" src="https://github.com/user-attachments/assets/01c9e215-4c83-428b-b646-532eabdc11fd" />

Maintenant on peut que quand on saute sur cette ennemi il DISPARAISSE.

Pour cela on va réutiliser ce qu'on a apprit tout à l'heure et on va ajouter une Area2D dans le Player en dessous de ses pieds.

On commence à connaitre l'affaire. On ajoute une Area2D avec une collisionShape rectangulaire dans le joueur.

<img width="285" height="268" alt="image" src="https://github.com/user-attachments/assets/c50a7d7e-c735-4556-835d-428008fabe6b" />

On la place sous les pieds du joueur : 

<img width="781" height="289" alt="image" src="https://github.com/user-attachments/assets/091e4638-8e51-4775-9469-c3a8a95482d8" />

Il est à noté qu'on peut modifier la couleur de la collision shape à droite dans Debug Color.

<img width="371" height="826" alt="image" src="https://github.com/user-attachments/assets/a2af5912-9b21-4ed4-a4ee-f0b8454c8eb0" />

Cela est invisible pour le joueur mais pour nous les développeur c'est utile pour bien visualiser quelle shape fais quoi.
Quand on en a beaucoup et quelle sont toute de la même couleur bleue on peut s'y perdre.

Maintenant si on saute sur l'ennemi dans le jeu il ne se passe rien.
C'est normal nous n'avons aucun code pour gérer cela.
On va donc faire comme pour la zone de mort et utiliser un signal de l'Area2D.

On clique sur l'Area2D du joueur, on clique sur l'onglet Noeud dans le panneau à droite et on va reprendre le même signal que tout à l'heure c'est à dire `body_entered`.

<img width="304" height="349" alt="image" src="https://github.com/user-attachments/assets/627de72b-ebd3-4400-9782-f71a03e9911a" />


Cette fois-ci il va venir s'attacher au script du joueur.

<img width="424" height="529" alt="image" src="https://github.com/user-attachments/assets/071ae6dc-6ad7-4e45-b2fd-a26b5145f476" />

On retrouve la même fonction que tout à l'heure qui vient d'apparaître dans le joueur.

```gdscript
func _on_area_2d_body_entered(body: Node2D) -> void:
	print("Bonjour")
	pass # Replace with function body.
```

On peut là aussi ajouter un print pour voir ce qu'il se passe.
On voit que ça print plusieurs fois "Bonjour".

<img width="104" height="149" alt="image" src="https://github.com/user-attachments/assets/0cdbad9e-eb41-4b51-8de6-add0265065cc" />

ça le print même plus que ce à quoi on pourrait s'attendre.

Un truc qui peut être bien c'est qu'on peut print le nom du body avec lequel on a collisionner.

```gdscript
func _on_area_2d_body_entered(body: Node2D) -> void:
	print(body.name)
```

<img width="97" height="145" alt="image" src="https://github.com/user-attachments/assets/cd9be0eb-f678-4f1d-a3ef-01957ecef551" />

Et là on se rend compte que l'Area collisionne aussi avec le joueur.
En effet l'Area et en intersection avec la collision du joueur et cela peut avoir un comportement inattendu.
Cela est dû au fait que la manière qu'on est en train de faire est un peu sale, mais qu'on cherche des excuse pour vous faire manipuler des Area :D 
Si vous voulez avoir un système de gestion de collision un peu plus propre vous pouvez vous référer à la documentation Godot qui gère les collisions avec du code plutôt qu'avec un Area.

[Jumping and squashing monsters](https://docs.godotengine.org/en/stable/getting_started/first_3d_game/06.jump_and_squash.html#coding-the-squash-mechanic)

Avant de faire disparaître notre monstre il faudrait filtrer un peu la détection de ce sur quoi on saute, auquel cas on vas faire disparaitre tout ce sur quoi on saute.

Pour ça on va réutiliser le typage.
Dans notre ennemi on ajoute le nom de classe Enemy : 

<img width="233" height="132" alt="image" src="https://github.com/user-attachments/assets/5884bedf-3862-4093-bffe-21c0011fd775" />

On pense à sauvegarder. Puis on peut ajouter une condition dans notre slot.

```gdscript
func _on_area_2d_body_entered(body: Node2D) -> void:
	if body is Enemy:
		print(body.name)
```

Maintenant, on a bien le print qui ne se déclanche que quand on saute sur l'ennemi.
Pour faire disparaître l'ennemi il faut appeler la méthode `queue_free` : 

```gdscript
func _on_area_2d_body_entered(body: Node2D) -> void:
	if body is Enemy:
		body.queue_free()
```
Cela supprimera entièrement l'entité du jeu.
Finalement on peut ajouter un petit saut une fois qu'on a tuer l'ennemi.

```
func _on_area_2d_body_entered(body: Node2D) -> void:
	if body is Enemy:
		body.queue_free()
		velocity.y = JUMP_VELOCITY / 2
```


## Spawner

Comme on a un peu de temps supplémentaire on va rajouter un spawner.
Pour cela on a besoin d'une scène toute simple. Il s'agit juste d'un Node2D.
Tout le reste se fait par un script qu'on y attache.

```gdscript
extends Node2D

@onready var enemy_scene : PackedScene = load("res://Enemy/enemy.tscn")

func _ready() -> void:
	for i in range(10):
		var enemy : Enemy = enemy_scene.instantiate()
		enemy.position.x = 100 * i
		enemy.scale = Vector2(3., 3.)
		add_child(enemy)

```

On va détailler le code point par point.
La première ligne signifie qu'on hérite de Node2D, ça on est un peu habitué.

Maintenant on créé une variable. Cette variable est une scène.
Cela signifie que le concept / blueprint d'un enemy se trouve à l'intérieur de cette variable.
On utilise la fonction `load` pour charger la ressource qui correspond à la scène de l'ennemi.
Enfin on retrouve le mot clé @onready.
On avait déjà croisé ce mot clé dans des scripts pour pouvoir enregistrer les enfants d'un noeud dans des variables.
Comme les enfants sont chargé après leur parent. Il faut attendre onready pour assigner l'enfant à la variable.
On a pu faire ça plus haut avec l'animation player de l'ennemi.

Cette fois-ci le @onready à une autre fonction.
Il est possible en jouant à des jeux que parfois il y ait des pics de lague quand on arrive dans une nouvelle zone, ou bien qu'on ennemi attaque pour la première fois. En fait, charger des fichiers depuis un SSD ça peut être long.
Donc ce qui se passe ici c'est que ce chargement se fait au tout début du jeu.
Comme ça le jeu met légèrement plus de temps à se lancer mais après on a aucun lague.

Puis on arrive à notre fonction `_ready`.
Dedans on a une boucle. On a pas vu les boucles mais en vrai c'est comme du python.
range(10) ça correspond à la liste [0, 1, 2, 3, 4, 5, 6, 7, 8, 9].
En GDScript on parle d'Array et non de liste.
Donc cette liste est de type `Array[int]`.
Et donc on peut itérer sur n'importe quelle liste avec le mot clé `in`.

Dans cette boucle on commence par créé une instance de la scène Enemy.
On ne confond pas, la scène c'est vraiment le prototype de base, et chaque entité dans le jeu est une instance de cette scène.
Puis sur cette instance on peut effectuer diverses transformations.
On commence par ajouter une position. On se souvient que la variable position est une position relative au parent directe.
Et on scale l'ennemi car ils étaient un peu petit.

Finalement on ajoute l'Enemy en tant qu'enfant de notre Spawner.

On peut alors venir placer notre Spawner dans le jeu sur une platforme par exemple.

<img width="1014" height="415" alt="image" src="https://github.com/user-attachments/assets/aa11bb55-f98e-446c-a5bd-74b090732d09" />

Et quand on lance on se retrouve avec une ligne d'ennemis sur lesquels on peut sauter successivement.

<img width="952" height="441" alt="image" src="https://github.com/user-attachments/assets/23b11cc6-eff9-43c3-a4b0-c38236cc46bd" />

Et voilà on a fini la forma !

### Bonus

En vrai je l'ajoute ici car on l'a vu dans la séance et c'est important.
Il y a un outil très pratique pour débugger les jeux.

<img width="285" height="177" alt="image" src="https://github.com/user-attachments/assets/3fef9db9-5c8c-4375-b3b0-3fd17500a9be" />
<img width="279" height="209" alt="image" src="https://github.com/user-attachments/assets/2daaa0bb-386b-40d9-b46a-5ab36f6a269c" />

Quand on lance le jeu, on peut voir au dessus de l'arborescence de la scène qu'il y a deux onglets "Distant" et "Local" qui apparaissent.

L'onglet "Local" correspond à la scène sur laquelle on est en train de travailler.
Mais l'onglet "Distant" quant à lui possède l'arborescence entière de notre jeu en direct.

<img width="282" height="521" alt="image" src="https://github.com/user-attachments/assets/2e7610c8-9497-4c96-90ed-9ee9fcc3b5e3" />

Déjà on peut voir que même si dans notre scène locale le Spawner est vide, en jeu on retrouve tous les ennemis dedans.
C'est parsqu'on a utilisé "add_child" qui ajoute l'instance de l'enemmi comme enfant du Spawner.

Dans cet onglet on peut aussi s'amuser un peu. Par exemple on peut modifier en direct les paramètres des noeuds.
En cliquant sur le spawner on peut changer sa position dans le panneaux à droite.
à noté que les modifications que l'on fait là ne sont valables que dans le jeu et laisse notre scène Locale inchangée dans l'éditeur.

Par défaut le jeu s'ouvre dans une fenêtre à part. Cela peut être embêtant car quand on clique dans l'éditeur pour changer une valeur ça met le jeu en arrière plan.
Pour cela on va dans l'onglet Game en haut : 

<img width="921" height="162" alt="image" src="https://github.com/user-attachments/assets/71016563-1d44-488e-ada3-464ab02f4e17" />

Puis on va sur les trois point et on coche le fait d'avoir le jeu dans notre fenêtre et on décoche le fait de lancer le jeu dans une fenêtre séparée : 

<img width="378" height="129" alt="image" src="https://github.com/user-attachments/assets/4890bd49-137d-476c-8f1e-74ac702261c8" />

jsp pourquoi mais là ça marche pas sur mon PC fixe mais sinon sur mon pc portable ça marchait ;(

Un usage utile est pour changer des variables : dans le joueur on a la vitesse de saut par exemple.
On ne peut pas la modifier dans le menu car elle est définie comme constante, mais si on la définie comme variable on peut venir modifier la hauteur de saut pendant le jeu.
```gdscript
var JUMP_VELOCITY = -400.0
```

<img width="284" height="463" alt="image" src="https://github.com/user-attachments/assets/1d037153-2a4c-45b5-8d97-1336954d0ef7" />

C'est super pratique, ça évite d'aller dans le code, de modifier une variable, de lancer le jeu, puis de se rendre compte que la variable est trop faible, et de recommencer. On peut désormais changer ça facilement. N'hésitez pas à abuser de cette fonctionnalités pour régler les différentes valeurs numériques de vos jeux ! (vitesse du personnage, hauteur de saut, dégâts infligés ou subis, ...)

