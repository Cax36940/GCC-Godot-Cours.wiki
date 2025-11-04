La dernière fois on c'était quitté en ayant ajouté une tilemap afin de simplifier la création de terrain, et nous avions aussi ajouté des sprites et une animation sur notre joueur.

Dans cette troisième formation Godot nous allons voir comment ajouter une zone de mort pour notre joueur.
De plus, nous allons ajouter un ennemis sur lequel on pourra sauter à la manière d'un Mario.

Je repars ici du projet obtenu à la fin de la deuxième forma.

# Zone de mort

<img width="998" height="558" alt="image" src="https://github.com/user-attachments/assets/47de1b0a-fd96-4218-bdb0-c1956d704478" />

On retrouve ici notre joueur et les platformes.
On veut que quand le joueur tombe dans le vide, il respawn à un endroit, par défaut on va se dire que le joueur respawn à sa position initiale.

Si on prend en main notre joueur et qu'on saute dans le vide, actuellement on voit un premier problème, notre joueur sort de la caméra, c'est dommage :'(.

## Caméra
Si on dézoom dans notre scène on peut voir un rectangle bleu-rose, il s'agit de la zone visible par la caméra par défaut qui est statique. Nous on voudrait une caméra qui suit le joueur. On va alors allez dans la scène du joueur, et on y ajoute un noeud `Camera2D`.

<img width="1163" height="286" alt="image" src="https://github.com/user-attachments/assets/eeed1b8e-2a95-470a-80b0-ea5baa0d9f98" />

Et voilà ! Oui oui, c'est tout. On peut sauvegarder, et si on retourne dans notre scène principale on peut voir un rectangle rose, il s'agit de la caméra. Elle est centrée sur notre joueur.

<img width="675" height="440" alt="image" src="https://github.com/user-attachments/assets/23e61684-874a-4d89-b401-8655556dee27" />

On peut lancer le jeu et on peut bien appersevoir que la caméra suit le joueur.

## Zone de mort

Bon maintenant on peut tomber indéfiniement dans le vide, c'est cool mais bon, nous on veut mourrir !

Pour cela on va commencer par créer une nouvelle scène.
Comme noeud racine de cette scène on va mettre une Area2D.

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

Bon, maintenant on peut renommer le noeud en DeadZone par exemple et le sauvegarder dans un dossier.

Si on regarde plus précisément on se rend compte qu'il y a un warning sur notre noeud.

<img width="584" height="264" alt="image" src="https://github.com/user-attachments/assets/f9e3b971-b5fa-4849-a1f0-213cd3971c3d" />

C'est un warning qu'on commence à connaître. Il manque une collision shape.
Puis une fois la CollisionShape2D ajoutée on peut sélectionner un RectangleShape2D pour nous servir de forme.

<img width="492" height="270" alt="image" src="https://github.com/user-attachments/assets/773181eb-11b6-4b19-8e52-058de95de197" />

Maintenant qu'on a notre scène prête on va pouvoir l'ajouter dans notre scène principale.

<img width="1067" height="498" alt="image" src="https://github.com/user-attachments/assets/dea3a2e3-e124-4da2-bf09-4697720679d4" />

Pour qu'on soit sûr de bien tomber dans la zone, j'ai mis le Scale à (2000, 30). Pensez à décocher la chaîne pour éviter que le x et y restent liés.

<img width="267" height="276" alt="image" src="https://github.com/user-attachments/assets/42596b6a-7b80-44ac-93bb-732442277826" />

Mainenant si on saute dans le vide qu'est-ce qu'il se passe ? Rien. Evidemment, ça serait étonnant qu'il se passe quoi que ce soit.

Mais quand même on a un truc un peu différent de d'habitude, on ne s'arrête pas de tomber, alors que pourtant il y a bien une collision.
En fait, on viens de voir le dernier noeud qui se sert de CollisionShape comme enfant.
Avant nous avions vue les "Body" avec : 
- le StaticBody2D, qui sert pour les platformes statique ou mouvante selon un script par exemple.
- le CharacterBody2D, pour le joueur.
- le RigidBody2D, pour les objects soumis à la physique.

<img width="171" height="92" alt="image" src="https://github.com/user-attachments/assets/fe15480d-3487-4cf7-af15-c46f51e5e62c" />

Et tout ces types avaient des collisions "durs" avec les objects, c'est à dire que s'il y a des collisions, il se bloquent ou rebondissent.

Les Area2D quant à elle, servent à définir des zones dans lesquels on peut pénétrer, et qui permettent de détecter quels objets sont rentrer à l'intérieur.
Ce type de noeud est très utile, que ça soit pour des collectibles, de l'eau, des checkpoints, et globalement toute zone non solide que l'ont veut définir. Dans notre cas, on veut une zone de mort.

Pour ça on va rajouter un script à notre DeadZone.
Puis, si on clique sur notre Area2D on retrouve à droite le panneau Inspecteur qui permet de modifier nos paramètres, et nous allons cliquer sur le deuxième panneau noté : Noeud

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

Cette méthode est appelée "On Body Entered" c'est à dire quand un Body entre dans l'Area2D.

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

Ce qu'on viens d'utiliser ici c'est ce qu'on appel un signal.

<img width="245" height="70" alt="image" src="https://github.com/user-attachments/assets/9fe9e5d6-995b-45db-bb04-1dcae5fbc998" />

Dans Godot, et même dans pas mal d'application, on a un système de signal et de slot.

Ici le signal (le petit logo rouge 
<img width="22" height="23" alt="image" src="https://github.com/user-attachments/assets/2a846e9e-9518-44f5-b030-1f37fe2047fe" />
) est body_entered, et est emis à chaque fois qu'un body entre dans la zone.
Et on voit qu'il possède un slot (le petit logo vert
<img width="26" height="23" alt="image" src="https://github.com/user-attachments/assets/5bdcfa62-f809-46b4-ba1d-2dd7aca48b69" />
) qui est une méthode qui sera appelée à chaque fois que le signal est emis. On peut avoir plusieurs slot pour un même signal. L'inverse est aussi vrai même si ça à moins d'intérêt.

---

Maintenant on aimerait que notre personnage respawn quand il touche la zone.
Pour cela va utiliser le paramètre du signal, il correspond ici au body qui viens d'entrer dans la zone.
Et le code qu'on voudrait faire est ceci : 

```gdscript
func _on_body_entered(body: Node2D) -> void:
	body.die()
```

Quand le body touche la zone, il meurt. Actuellement cela ne va pas marcher car on n'a pas de méthode die dans le Player. On va donc l'ajouter.

## Fonction de mort

On ajoute dans un premier temps un variable pour enregistrer la position de spawn du joueur, comme le joueur va bouger sa position ne restera pas constante et on ne pourrait pas s'en servir directement.

Dans le Player on se retrouve avec ce code : 

```gdscript
var spawn_position : Vector2

func _ready():
	set_direction(1.0)
	spawn_position = position

func die():
	position = spawn_position
```

On ajoute une variable spawn_position.
Puis dans la fonction _ready, qui on se le rappel est appelée une fois au moment ou notre scène rejoint l'arborescence du jeu, on sauvegarde la position du joueur.
Enfin on a une méthode die, qui simplement reset notre position.

Maintenant si on relance le jeu et qu'on saute dans le vide, on respawn bien à notre position initiale.


## Robustesse

Si on laisse notre code comme cela on peut avoir certain problème. En effet dans notre zone de mort on appel la méthode die sur le body qui rentre dans la zone. Mais cela concerne n'importe quel body.
Par exemple, dans notre scène on a une Balle qui est soumise à la gravité. Si on la place au dessus du vide et qu'on lance le jeu, le jeu crash au bout de 2 secondes. Plus précisément, il crash au moment où la Balle touche la zone de mort. Cela car la Balle ne possède pas la méthode die. Il nous faut donc vérifier qu'il s'agit bien de notre joueur que l'on veut tuer.

<img width="641" height="547" alt="image" src="https://github.com/user-attachments/assets/a9ee35d5-3610-4b2d-af39-f843004854db" />

<img width="413" height="38" alt="image" src="https://github.com/user-attachments/assets/65959918-40cb-42b0-8dfa-5a9651965e45" />

Il y a plein de manière de faire cela. Dans notre cas nous allons ajouter du typage.
Dans notre script Player, nous allons ajouter en haut : 
```gdscript
class_name Player
```

<img width="301" height="143" alt="image" src="https://github.com/user-attachments/assets/d146dad4-ca52-47f0-a417-ec4dd7179c35" />

Cela indique que notre objet est de la classe Player.
Pour ceux qui ont fait un peu de programmation orientée object. C'est exactement comme cela que l'on fait pour déclarer une classe.
Pour avoir une classe qui hérite de la classe Player, il suffit d'ajouter : 
```gdscript
extends Player
```
en haut de son script, et elle aura accès à toutes les membres de Player.
On remarquera que notre Player hérite déja de CharacterBody2D, ce qui lui permet d'accéder à tous les membres de CharacterBody2D (position, is_on_floor, move_and_slide)

Enfin, dans le script de la DeadZone, on ajoute une condition : 

```gdscript
func _on_body_entered(body: Node2D) -> void:
	if body is Player:
		body.die()

```

On regarde si le body EST un Player, donc est-ce qu'il hérite de Player, puis, si c'est le cas, on appelle die.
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

On viens ici de cast Body sous le type Player. Ainsi, en tapant `player`suivi d'un point. On obtient une complétion automatique pour `die()`.

<img width="412" height="197" alt="image" src="https://github.com/user-attachments/assets/8bf5b145-e18c-4734-a3b3-1641d94a4cfe" />



