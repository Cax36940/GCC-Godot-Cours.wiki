Salut ! On attaque la dernière forma de ce début d'année sur l'introduction à Godot.

La dernière fois on a créé des ennemis et une zone de mort. Cela nous a permis de voir un peu mieux comment les signaux fonctionnent sous Godot.
Cette fois si on a allez un peu plus loin sur le signaux afin de pouvoir les centraliser. Mais avant ça on va voir une petite astuce pour diversifier nos assets. 

# Diversifier les sprites 🌈 

<p align="center">
<img width="491" height="255" alt="image" src="https://github.com/user-attachments/assets/92bca3e3-4038-49be-b411-01b39cd6f7ad" />
</p>

Nous avons de mignon petit ennemis. Et leur sprite est définit par une unique spritesheet.

<img width="112" height="32" alt="Enemy" src="https://github.com/user-attachments/assets/fa1f35e9-a5c6-4219-b77a-d2ccbc447a2b" />

Si nous voulons avoir plusieurs types de cet ennemis avec des couleurs différentes.
La solution avec laquelle on pourrait arriver est de créer une spritesheet pour chaque couleur ce qui pourrait donner ceci.

<img width="112" height="96" alt="Enemy_Color" src="https://github.com/user-attachments/assets/4d1af807-eb0a-415a-a4ee-9438b8cac7bd" />

Mais on se rend compte rapidement que ça va être galère. Dès qu'on veut ajouter un type de couleur faut rajoute une autre bande à notre spritesheet et c'est pas top.

## Niveaux de gris

On va aborder dans cette séance une solution simple, probablement plus adapté à du pixel art, et qui n'est pas parfaite. Mais dans notre cas ça fait l'affaire.

Dans un premier temps on va convertir notre spritesheet de base vers une spritesheet en niveau de gris.
Pour cela j'utilise Gimp mais ça peut être fait dans beaucoup de software.

<img width="709" height="377" alt="image" src="https://github.com/user-attachments/assets/5dd28108-37dd-4674-b92b-f7791cbf6f78" />

<img width="969" height="377" alt="image" src="https://github.com/user-attachments/assets/c491d55c-5ab1-47a5-a4b9-f04a1fb66bde" />

On obtient des blob tout gris et tout triste :'(
Mais ne vous en faite pas on les recolore plus tard !

En plus d'avoir le niveau de gris on va séparer la partie que nous souhaitons colorer du reste.
Cela est fait car si on colore tout le sprite on va avoir le blanc des yeux qui va aussi changer de couleur.
On obtient alors ces deux spritesheets : 

<img width="112" height="32" alt="EnemyOutline" src="https://github.com/user-attachments/assets/db68d596-fb98-4f93-976c-cfdc05c98ff0" />
<img width="112" height="32" alt="EnemySkin" src="https://github.com/user-attachments/assets/b2819b12-ae04-4c57-96b7-72803eb43642" />

Ces deux spritesheets pourraient être sur la même image. Ici c'est séparé en deux fichiers pour simplifier la compréhension.

## Modulate

Maintenant on peut retourner dans Godot.
On va tout d'abord remplacer l'ancien sprite de l'ennemi par les nouveaux.

Dans la scène de l'ennemis on supprime l'ancien sprite.

<img width="538" height="763" alt="image" src="https://github.com/user-attachments/assets/3147cf00-fd68-433c-bafb-bc2115915c6c" />

On nous demande si on veut supprimer l'animation qui va avec, on fait oui cela ne pose pas de problème.

<img width="418" height="171" alt="image" src="https://github.com/user-attachments/assets/89f8cee3-d21a-416b-95be-04cd835c726c" />

Puis on ajoute les nouveaux sprites. On pense à remettre le découpage horizontale à 7 : 

<img width="282" height="222" alt="image" src="https://github.com/user-attachments/assets/110cede8-3789-4389-9f46-4da07e4115aa" />

Puis en alignant les deux sprites on retrouve notre ennemis en un seul morceau : 

<img width="234" height="241" alt="image" src="https://github.com/user-attachments/assets/46180862-0bbb-4663-88c1-352971746553" />

On pense bien à remettre l'animation qui va avec.
On va dans l'onglet animation en bas.
On place le curseur sur 0 seconde.

<img width="508" height="310" alt="image" src="https://github.com/user-attachments/assets/482f726b-7aad-433c-8733-e89d0945dfb3" />

Puis on rajoute les frames d'animations avec la clé du paramètre Frame du Sprite2D (cf: Forma 3)

<img width="276" height="349" alt="image" src="https://github.com/user-attachments/assets/1a1e34d5-6edf-4dbd-9a55-7d8abba93b56" />

Normalement l'animation de notre ennemis devrait marcher une fois qu'on lance le jeu.

Maintenant pour la pertie amusante. Si on a fait tout cela c'est que nous allons pouvoir colorer la peau de l'ennemis.
Pour cela nous allons dans les paramètres de EnemySkin puis on trouve le paramètre CanvasItem > Visibility > Modulate

<img width="281" height="666" alt="image" src="https://github.com/user-attachments/assets/956a51b0-2f89-401b-af0c-ae79794cf0a1" />

C'est là qu'on peut venir modifier la couleur de l'ennemis : 

<img width="305" height="650" alt="image" src="https://github.com/user-attachments/assets/b2f7938b-8fb1-4fae-b2ab-323013b1afe5" />
<img width="312" height="297" alt="image" src="https://github.com/user-attachments/assets/146bec1c-6229-4dd0-a0de-ef981d685878" />

En utilisant `#42ff62` comme couleur en hexadécimal, on retrouve notre ennemis vert.
En pratique on a entre la convertion en niveau de gris et la recoloration on a perdu un peut d'information mais maintenant on peut colorer notre ennemis comme on le souhaite.

## Colorer avec le code

Maintenant on peut modifier la couleur depuis le code.

```gdscript
extends StaticBody2D
class_name Enemy
@onready var animation_player : AnimationPlayer = $AnimationPlayer
@onready var skin : Sprite2D = $EnemySkin

var color_array : Array[Color] = [Color("#42ff62"), Color("#2a9dfa"), Color("#ff1a34")]
var score_array : Array[int] = [200, 500, 1000]

func _ready() -> void:
	animation_player.current_animation = "Idle"
	var type : int = 2
	skin.modulate = color_array[type]
```

Ici on ajoute plusieurs choses.
D'abord on récupère le skin de notre ennemis via une variable.
Puis on défini deux listes, en Godot on a pas vraiment de classes List mais on utilise le terme Array, fonctionnelement c'est la même chose que les listes en Python.

On déclare donc une liste de couleurs. On peut modifier la couleur de notre ennemis dans l'éditeur pour voir ce qu'il nous faut et après on peut récupérer la couleur en hexadécimal pour le mettre dans la liste.

On déclare aussi une liste de score, cela sera utile pour la deuxième partie de la forma.
Enfin, dans la fonction `_ready` on set le paramètre modulate du skin à la couleur souhaitée de la liste.

<img width="355" height="198" alt="image" src="https://github.com/user-attachments/assets/d4157c30-c531-449e-8333-6ca6ad7c7983" />

On peut ainsi changer la couleur de tous nos ennemis en même temps.

On pourrait vouloir assigner une couleur aléatoire de notre liste.
Pour cela on utilise la fonction `randi_range()`.

```gdscript
	var type : int = randi_range(0, 2)
```

Si on ne sait pas très bien comment se comporte la fonction `randi_range()`, dans l'éditeur de code on peut faire Ctrl + Left-Click sur le nom de la fonction. Cela ouvre la documentation intégrée.

```gdscript
● int randi_range(from: int, to: int)

# Returns a random signed 32-bit integer between from and to (inclusive). If to is lesser than from, they are swapped.
```

Donc dans notre cas on va récupérer un entier aléatoire entre 0 et 2 inclus, donc un nombre aléatoire de la liste `[0, 1, 2]`.

## Différentes manières de faire

On peut par exemple définir le type à l'extérieur de la fonction en utilisant le mot clé `@export`.
Pour cela j'ai commenter la ligne avec laquel on définissait le type dans la fonction.
En GDScript, comme en Python, commenter une ligne se fait avec un hashtag #.

```gdscript
@export var type : int = 0

func _ready() -> void:
	animation_player.current_animation = "Idle"
	# var type : int = randi_range(0, 2)
	skin.modulate = color_array[type]
```

Le mot clé `@export` permet de rendre accessible la variable depuis l'éditeur.
Si on sauvegarde et qu'on retourne dans l'éditeur, maintenant le type est effectivement accessible dans les paramètres.

<img width="283" height="227" alt="image" src="https://github.com/user-attachments/assets/58e02b82-82ff-4411-ba64-f231acec27dd" />

On peut maintenant simplement modifier la couleur dans l'éditeur.
Si on ajoute des ennemis dans notre scène on peut mettre le premier avec un type qui vaut 0, un autre avec un type valant 1 et un autre avec un type valant 2.

<img width="206" height="125" alt="image" src="https://github.com/user-attachments/assets/e35c9a7c-b168-4466-808c-1bac27d07de1" />

Au lieu d'exporter un nombre on peut aussi exporter un enum.

```gdscript
enum Type {GREEN, BLUE, RED, NONE = -1}
@export var type : Type = Type.NONE
```

Cela change la menière de sélectionner le type dans l'éditeur.

<img width="281" height="214" alt="image" src="https://github.com/user-attachments/assets/efb99cee-1c5b-4bf4-bed7-5e580901bb5f" />

Pour éviter d'avoir des erreurs on peut ajouter une condition. Si notre type n'a pas été affecté dans l'éditeur alors on l'assigne aléatoirement.

```gdscript
func _ready() -> void:
	animation_player.current_animation = "Idle"
	if type == Type.NONE:
		type = randi_range(0, 2) as Type
	skin.modulate = color_array[type]
```

Le mot clé `as` permet de cast l'entier aléatoire en un Type, il pourrait y avoir des warning autrement si on essaye d'assigner directement un `int` à un `Type`.

On peut aussi exporter une couleur, j'exporte aussi un score pour plus tard.

```gdscript
@export var color : Color = Color.WHITE
@export var score : int = 0

func _ready() -> void:
	animation_player.current_animation = "Idle"
	if type == Type.NONE:
		type = randi_range(0, 2) as Type
	
	if color == Color.WHITE:
		skin.modulate = color_array[type]
	else :
		skin.modulate = color

	if type != Type.NONE:
		score = score_array[type]
```

On ajoute aussi une condition. Si notre couleur a été changée dans l'éditeur alors elle prend la priorité sur la couleur liée au type de l'ennemis.
De même j'ai mis en sorte que, si on a un type de selectionné, alors le score a une valeur qui est attribuée. (ça nous sera utlise plus tard ne vous en faites pas)

Maintenant on peut modifier directement la couleur depuis l'éditeur.

<img width="275" height="232" alt="image" src="https://github.com/user-attachments/assets/a9aca445-2ea1-4276-a652-86a2d3e52ae4" />
<img width="198" height="135" alt="image" src="https://github.com/user-attachments/assets/29fa11fe-cab5-4d25-a9a0-49575bafc625" />

Mais on peut encore avoir un dernier problème. C'est pratique de modifier la couleur dans l'éditeur mais on n'est obligé de relancer le jeu à chaque fois pour voir notre modification. Ce serait bien si la couleur changeait directement !

Pour cela nous allons ajouter le mot clé `@tool` tout en haut de notre script à la premier ligne.

<img width="686" height="250" alt="image" src="https://github.com/user-attachments/assets/2081bae8-b55c-4c02-9f36-b3ed660fde3c" />

En sauvegardant on voit que l'icône du script est devenue bleu.

Si on retroune dans notre monde on se rend compte que nos ennemis sont animé !

<img width="475" height="219" alt="image" src="https://github.com/user-attachments/assets/ce310445-4cdf-4813-ae7f-c45cd725f3e5" />

Si ce n'est pas le cas, vous pouvez essayer de fermer la scène `World` et de la rouvrir.
Ce qu'il se passe, c'est que le mot clé `@tool` exécute l'entièreté de notre script dans l'éditeur. C'est un outil très puissant mais il faut faire attention car on ne vaut pas forcément que tout le code soit exécuté.

Ainsi, quand on ajoute un ennemis dans la scène, le code de `_ready` est exécuté et l'animation `Idle` se lance.

Pour éviter tout problème on va par défaut éviter d'exécuté le code dans les fonctions prédéfinie de Godot.

```gdscript
func _ready() -> void:
	if Engine.is_editor_hint():
		return
```

Il existe un booléen `Engine.is_editor_hint()` qui vaut `true` si le script est exécuté dans l'éditeur.
Ici on `return` directement pour éviter d'exécuter le code qui suit. Ce n'est pas un problème actuellement mais cela peut être une bonne notamment pour éviter d'exécuter du code à chaque frame, par exemple dans les fonctions `_process` quand il une.

Finalement nous allons ajouter un setter à notre variable `color`.

```gdscript
@export var color : Color = Color.WHITE :
	set(new_value):
		color = new_value
		if Engine.is_editor_hint():
			skin.modulate = color
```

La fonction `set` est un peu spéciale. Elle est lié à la variable `color` et elle est appelée à chaque fois que cette variable est affectée, que cela soit depuis le code ou bien de l'extérieur. 
Plus précisément elle est appelée juste avant que la nouvelle valeur de `color` soit affectée, cela nous permet de récupérer l'ancienne valeur de `color` qui est encore stockée à l'intérieur. En plus de la nouvelle valeur.

De la même manière il existe la fonction `get` qui agit quand on accède à la variable.
Le nom de ces deux fonctions `set` et `get` est important. Il n'y a que ces deux fonctions que l'on peut déclarer comme ceci depuis une variable.

Il ne faut pas oublier les deux points après la ligne de déclaration de la variable dans ce cas.
Il ne faut pas non plus oublier d'assigner la nouvelle valeur à notre variable car `set` écrase le setter par défaut. Si on ne le fait pas, il sera impossible de modifier la variable `color`.

Dans cette fonction, à chaque fois que la valeur de `color` est modifiée, si on se trouve dans l'éditeur, alors on modifie la couleur du skin.
Il ne reste plus qu'à sauvegarder. Et désormais, quand on change la couleur de l'ennemis dans l'éditeur, la modification apparait directement.

# Score

Maintenant nous allons faire un tout petit peu d'UI afin d'afficher un score. Et nous allons faire en sorte que quand on saute sur les ennemis le score augmente.

## Ancrage
Nous allons créer une nouvelle scène. Cette fois-ci le noeud racine sera un CanvasLayer. On y ajoute un ColorRect comme enfant.

<img width="841" height="317" alt="image" src="https://github.com/user-attachments/assets/5c49b5a7-ec9b-4571-9915-d12864ddeeba" />

On peut sauvegarder la scène, puis la placer dans notre scène principale.
On se retrouve alors avec un carré blanc dans le coin de notre écran qui se déplace en même temps que la caméra.

<img width="1146" height="666" alt="image" src="https://github.com/user-attachments/assets/b588907a-cb0b-42c3-831a-2f9c7f842e55" />

Si on s'amuse à agrandir notre fenêtre de jeu avec le coin inférieur-droit ou bien avec le coin supérieur-gauche on se rend compte d'une chose, le carré reste à la même position par rapport au coin supérieur-gauche.

Si, cette fois-ci on change les paramètres du carré pour que l'ancrage soit placé en bas à droite.

<img width="284" height="506" alt="image" src="https://github.com/user-attachments/assets/c034f83d-7aea-446f-ace9-1e20a28f8461" />

On remarquera que lorsqu'on change la taille de l'écran le carré gardera la même position par rapport au coin inférieur-droit.

C'est ainsi qu'on peut simplement organiser des widgets dans l'UI.
Ces noeuds placé dans l'UI héritent tous de la classe contrôle (noeud vert 
<img width="78" height="24" alt="image" src="https://github.com/user-attachments/assets/de6c37d0-8d9d-44f9-ab7f-8a8c4d066cc4" />
)

On peut les placer dans l'UI avec une position d'ancrage qui restera fixe lorsqu'on change la taille de la fenêtre de jeu.
Et on positionne le noeud à une position relative à son point d'ancrage. Cette position restera constante lorsque la fenêtre change de taille.

## Label

Nous voulons afficher un score. Nous allons donc supprimer le ColorRect et mettre un Label à la place.
Les noeuds Label permettent d'afficher simplement du texte dans l'interface.
Le texte peut être changé grâce au paramètre Text dans l'inspecteur à droite.

<img width="588" height="208" alt="image" src="https://github.com/user-attachments/assets/4ca1374d-4dc3-4323-950c-06b86cc4d755" />
<img width="264" height="259" alt="image" src="https://github.com/user-attachments/assets/c74ac024-1f87-47f6-8e1b-61db29731b4b" />

La police d'écriture de base de Godot est un peu moche. Donc on va la remplacer.
On peut aller dans les paramètres du Label sous Control > Theme Overrides -> Fonts

<img width="262" height="500" alt="image" src="https://github.com/user-attachments/assets/ddb86e8d-f7ef-4f5c-92b4-13d032168001" />

Et on peut y charger cette police d'écriture : [Press Start](https://dl.dafont.com/dl/?f=press_start)

Une fois téléchargée, la police d'écrite peut être ajoutée au projet. Elle devrais apparaître quand on clique sur "Chargement Rapide..." lorsqu'on souhaite modifier la Font du Label.

On se retrouve alors avec une police d'écriture plus proche de la direction artistique de notre jeu.

<img width="343" height="106" alt="image" src="https://github.com/user-attachments/assets/eb163c99-1c6b-4911-ac58-2d00ec399a49" />

On va juste mettre le texte par défaut du label à 0, pour évité d'avoir déjà un score positif avant même de démarrer.

## Modifier le score

On veut que lorsqu'on saute sur un ennemis, le score soit incrémenté du paramètre `score` stocké dans l'ennemi tué.
Pour cela un petit setup est nécessaire afin que les choses puissent être expendable.

Dans un premier temps on va exposer le label depuis l'UI.
On ajoute un script à la racine de la scène UI avec ce code : 

```gdscript
extends CanvasLayer
class_name UI

@onready var score_label : Label = $Label
```

Rien de nouveau ici. On défini une classe propre à l'UI. Et on lui ajoute une variable qui correspond au label.

Maintenant dans la scène World, qui est la scène principale, nous allons là aussi ajouter un script avec le code suivant : 

```gdscript
extends Node2D

@export var ui : UI

var total_score : int = 0

func add_score(value : int):
	total_score += value
	ui.score_label.text = str(total_score)
```

Ici, on commence par définir une variable UI.
Puis nous avons une variable qui stocke le score total.
Enfin on a une méthode qui incrémente le score total d'une certaine valeur et update le texte du label afin qu'il affiche le score.
La convertion d'un entier en String est effectué avec la fonction `str` comme en Python.

On remarquera que cette fois-ci on export la variable ui au lieu d'utilisé `@onready`.
Le code ci-dessous fonctionnerait totalement :
```gdscript
@onready var ui : UI = $UI
```

Mais je veux juste montrer ce qu'il est possible de faire.
On peut exporte une variable d'une classe qu'on a créé.
Alors, dans les paramère de notre noeud World on retrouve un paramètre pour l'UI.

<img width="610" height="717" alt="image" src="https://github.com/user-attachments/assets/f3e0af29-62ea-46b3-80f8-9440ddb17c8f" />

On peut alors voir tous les enfants de World de type UI, et on peut sélectionné le notre.
Il s'agit d'une manière différente de sélectionné un noeud enfant.
Cela n'a pas besoin de `@onready` car on est sûr que le noeud sélectionné existe.

---

La mort de l'ennemis est actuellement gérée dans le Player. Cette architecture n'est pas la plus pertinante dans notre cas, il vaut mieux que la mort de l'ennemi soit gérée... dans l'ennemi.

On commence par ajouter une méthode de mort dans l'ennemi : 
```gdscript
func die():
	queue_free()
```

Puis on modifie la fonction qui gère la mort de l'ennemis dans le joueur : 
```gdscript
func _on_area_2d_body_entered(body: Node2D) -> void:
	if body is Enemy:
		var enemy : Enemy = body as Enemy
		enemy.die()
		velocity.y = JUMP_VELOCITY / 2
```

Ainsi, on se retrouve avec quelque chose de plus cohérent.

Maintenant on aimerais communiquer entre le World et les ennemis. Mais le problème c'est qu'on ne sait pas trop où se trouvent les ennemis dans l'arborescence. Il peut y en avoir beaucoup, il peuvent spawn / dispawn à tout moment, et faut savoir pour chacun le moment où ils meurent.

Pour cela on va utiliser les signaux.

## Signal Bus

Ce design pattern est tirée de cette vidéo : [Events Are The Way To Go(dot)](https://youtu.be/yB3Wv-Lr7pg?si=TgmDa8q_Yq4c5BSe)
J'en profite pour partager la chaîne officielle de l'organisation qui s'occupe de Godot : [Godot Engine](https://www.youtube.com/@GodotEngineOfficial)
Tout les ans il y a la GodotCon et pas mal d'intervenant font part de leur utilisation de Godot dans différents contexte.

### Variable Globale

Nous allons créer une variable globale, accessible depuis partout, et nous allons y faire transiter des signaux.
On va ouvrir les paramètres du projet puis aller dans "Généraux", puis on y ajoute une variable nommée "SignalBus" : 

<img width="629" height="45" alt="image" src="https://github.com/user-attachments/assets/7029bb72-807f-4f62-997a-1f04488ab698" />

On a une petite fenêtre de création de script qui s'affiche, on fait ok, et voilà... On a une variable globale.

Si on lance le jeu et qu'on regarde la branche distante au lieu de l'arborescence de notre scène, on peut remarquer que, en effet, il y a bien un noeud nommé `SignalBus` qui est présent : 

<img width="268" height="150" alt="image" src="https://github.com/user-attachments/assets/e4219974-0de9-4a9d-a28c-689506f3cdac" />

On peut ouvrir le script qui a dû être créé suite à la création de cette variable globale.
On y ajoute un signal qui prend en paramètre un entier : 

```gdscript
extends Node
signal enemy_dead(added_score : int)
```

Il est possible que vous ayez un warning si vous essayer de lancer la scène car le signal n'est pas utilisé dans le script.
Pour cela on peut ajoute `@warning` pour dire à Godot que tkt on sait ce qu'on fait.

```gdscript
extends Node
@warning_ignore("unused_signal")
signal enemy_dead(added_score)
```

Maintenant on a une variable qui est accessible partout. Et à l'intérieur, un signal qui permet de faire transiter des informations.
On va donc s'en servir pour transférer un score, depuis un ennemi quelconque, vers le World.

---

## Transmettre un signal 

Dans l'ennemi on va donc émettre le signal au moment de sa mort : 

```gdscript
func die():
	SignalBus.enemy_dead.emit(score)
	queue_free()
```

Et du côté du World, on va réceptionner le signal : 

```gdscript
func _ready() -> void:
	SignalBus.enemy_dead.connect(add_score)
```

Normalement tout devrais fonctionner. Si le score n'augmente pas, vérifier que le score de l'ennemi n'est pas nul, notamment s'il n'a pas de type en plus d'un score par défaut valant 0.

La structure du code utilisée n'est pas optimale, on aurait directement pu gérer la réception du signal depuis l'UI ! C'est à vous de jouer afin ce simplifier tout ça afin qu'on ait pas besoin du script dans le `World`.