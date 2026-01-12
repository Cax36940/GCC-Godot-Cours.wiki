Bienvenue sur cette première formation Godot. Durant cette formation, on verra les bases de Godot que sont les nœuds, les scènes et le GDScript.

# Création d'un nouveau projet

Dans un premier temps, on va lancer Godot. On arrive sur la fenêtre qui permet de gérer les projets Godot.  
On va créer un nouveau projet Godot :

<img width="292" height="128" alt="image" src="https://github.com/user-attachments/assets/0b87822f-6e93-480f-9d2b-25770010f600" />

On peut nommer le projet comme on le souhaite, on peut choisir l'emplacement où le projet sera enregistré.  
On laisse les paramètres par défaut tels quels puis on crée le projet en cliquant sur **Créer** :

<img width="735" height="537" alt="image" src="https://github.com/user-attachments/assets/0376b022-1a71-4fba-a00a-1d1445aef76f" />

On arrive sur l'interface Godot : 

<img width="957" height="507" alt="image" src="https://github.com/user-attachments/assets/65bfe627-eb21-4dc9-adb3-b5f4fccac690" />

Dans l'interface, on a 4 éléments principaux :

## Vue principale

Au centre, on a une vue 2D, 3D ou Script.  
On peut changer d'onglet avec les trois boutons **2D**, **3D**, **Script** qu'il y a en haut.

On ne touchera pas aux onglets **Jeu** et **AssetLib**.  
Dans le cadre de cette formation, on ne va pas non plus toucher à l'onglet **3D** afin de se concentrer sur un jeu en 2D.

Pour le moment, on va rester sur l'onglet **2D**.

Dans cette vue il n'y a rien d'intéressant pour le moment : 

<img width="1358" height="924" alt="image" src="https://github.com/user-attachments/assets/88462616-7882-4e3f-979e-aad3ddad139d" />

Cette vue représente un espace 2D avec un axe X en rouge et un axe Y en vert.  
Il est possible de se déplacer dans la vue avec le clic molette.

De plus, nous avons un rectangle rose qui représente ce qui sera vu par la caméra dans le jeu, mais on y reviendra.

## Système de fichiers

En bas à gauche, on a l'explorateur de fichiers.

<img width="460" height="487" alt="image" src="https://github.com/user-attachments/assets/937fa34e-4e3a-4d60-881a-d677c88cf1bb" />

Rien de sorcier, il s'agit des fichiers du projet.  
Si on fait un clic droit dedans puis qu'on clique sur **Ouvrir dans le gestionnaire de fichiers**, on se retrouve avec les fichiers du projet :

<img width="617" height="189" alt="image" src="https://github.com/user-attachments/assets/401bafd3-ffd1-4eea-a0d3-1222b2e95ece" />


On retrouve les fichiers de configuration, le fichier `project.godot` qui correspond au projet (on peut double-cliquer dessus pour ouvrir le projet), et aussi `icon.svg` avec `icon.svg.import`.

Il s'agit d'une image du logo de Godot.  
Et comme tous les assets que nous rajouterons au projet, il y a un fichier d'import qui va avec et qui est créé automatiquement.

Dans l'éditeur, on peut faire un **drag and drop** du fichier `icon.svg` depuis le système de fichiers dans la vue 2D : 

<img width="950" height="503" alt="image" src="https://github.com/user-attachments/assets/1a01b321-f541-4de5-83d0-8d72af9de5d9" />

On se retrouve alors avec une image qui représente le logo de Godot.  
C'est le seul fichier présent par défaut dans le projet, mais il va nous être utile :)

## Arborescence de la scène

À gauche, nous avons l'arborescence de la scène.  
On se retrouve avec un item dedans correspondant à l'image que l'on a ajoutée.

<img width="277" height="491" alt="image" src="https://github.com/user-attachments/assets/f0b3285c-1431-4ff6-8ed2-3fc224d513da" />

Si on s'amuse à ajouter d'autres images, les items correspondant s'ajoutent dans cette arborescence.

<img width="276" height="254" alt="image" src="https://github.com/user-attachments/assets/8c38bec0-ae1c-4c43-894c-876b3b207938" />
<img width="404" height="465" alt="image" src="https://github.com/user-attachments/assets/8834c2f7-913f-4cd5-ac1c-fa70ad4273b5" />

## Inspecteur

Enfin, nous avons à droite la panneau d'inspection : 

<img width="279" height="702" alt="image" src="https://github.com/user-attachments/assets/1ae15015-0ac7-4578-b172-93d7c84b423e" />

C'estici qu'on va retrouver toutes les variables liées à l'objet sélectionné.
Par exemple, si on va dans `Node2D > Transform` on peut voir les variables liées à la position, la rotation ou encore au scaling de l'objet.
On peut s'amuser à changer les valeurs des variables et voir l'objet changer dans la vue.

<img width="281" height="615" alt="image" src="https://github.com/user-attachments/assets/b2102d8d-2b2a-4412-99eb-cb84862212f2" />

# Node

Objet, item... le terme désigné dans Godot pour tous les éléments qu'on manipule est : `Node` (nœud en anglais).
Dans l'arborescence située à gauche est composée de nœuds. 
Et si on regarde dans l'inspecteur à droite on peut voir les catégories `Sprite2D   Node2D   CanvasItem   Node` il s'agit là des classes dont hérite le nœud sélectionné. Donc les images de Godot qu'on a sont considéré comme des nœuds qui héritent de la classe `Sprite2D` qui hérite de 'Node2D', qui hérite de `CanvasItem` et qui hérite de `Node`.

`Node` est la classe de base pour tout les objets que nous allons manipuler, d'où la dénomination "nœud".
En pratique on a aussi les scripts et les ressources qui n'héritent pas de Node, mais on ne va pas en parler tout de suite.

## Parent
Si on revient sur notre arborescence on peut **drag and drop** les nœuds pour les placer en tant qu'enfant d'autres nœuds.

<img width="257" height="155" alt="image" src="https://github.com/user-attachments/assets/03fab958-d08f-4e84-8b9c-e25831a22b08" />

Cette arborescence représente la structure des nœuds, et l'entièreté de notre jeu va en réalité être une immense arborescence.
Le principe d'avoir des nœuds qui sont enfants d'un autre nœud est que, si le nœud parent est modifié, la modification impacte aussi l'enfant.
Par exemple, si on sélectionne le nœud racine, et qu'on le déplace dans la vue, tout les autres nœuds vont aussi bouger.
Si, avec l'arborescence ci-dessus, on sélectionne le nœud `Icon` et qu'on le déplace, seulement lui-même et ses nœuds enfants sont déplacés.
Si on sélectionne `Icon2`, seul `Icon2` et `Icon3` vont être déplacés.

En haut de la vue, on a différents outils pour interagir avec les nœuds.

<img width="580" height="91" alt="image" src="https://github.com/user-attachments/assets/89134fce-853d-42f1-9fb6-1353c3364ec4" />

On retrouve notamment des outils pour : 
- Déplacer <img width="32" height="32" alt="image" src="https://github.com/user-attachments/assets/33a0c684-59e7-4188-90cd-e227560fa8dd" />

- Rotate <img width="32" height="32" alt="image" src="https://github.com/user-attachments/assets/b5679568-a0a4-4d33-aa0b-d974afe75751" />

- Scale <img width="32" height="32" alt="image" src="https://github.com/user-attachments/assets/7833d7b5-67ee-4f83-91dd-4883f23270fc" />

Ainsi on peut mieux tester le fait que, si on modifie un parent, les enfants sont modifiés.

<img width="754" height="513" alt="image" src="https://github.com/user-attachments/assets/d56ff2ba-8f39-457b-90a9-132add62ac51" />

# World

Jouer avec le logo Godot, c'est sympa, mais c'était juste pour voir un peu les bases. Maintenant il est temps de créer un monde.
On va d'abord créer une nouvelle scène 2D.

On peut fermer la scène en cours en cliquant sur la croix, on ne va pas l'enregistrer. 
Puis en cliquant sur le plus on peut ouvrir une nouvelle scène vide : 

<img width="449" height="165" alt="image" src="https://github.com/user-attachments/assets/d544b30f-90c8-4e4e-8cc9-9d4eddf41c5d" />

Y'a potentiellement pas besoin d'ouvrir une nouvelle scène vide car c'est celle par défaut.
Puis on va cliquer sur "Scène 2D" à gauche.

<img width="293" height="307" alt="image" src="https://github.com/user-attachments/assets/f31f2b8f-8f6f-405b-bcb1-4af76666f361" />

Cela crée une arborescence avec comme nœud racine un `Node2D`.
On peut renommer le nœud racine en `World` en double cliquant dessus.
Puis on sauvegarde ce qu'on a actuellement avec **Ctrl+S**.
Et on va directement enregistrer la scène dans le dossier par défaut.

Enfin, on va cliquer sur le bouton **Play** en haut à droite, puis cliquer sur "Choisir l'actuelle".

<img width="278" height="118" alt="image" src="https://github.com/user-attachments/assets/a5c79784-f6cd-4356-a164-4cad4a755444" />

<img width="524" height="140" alt="image" src="https://github.com/user-attachments/assets/ce535b49-a081-4fc2-b202-e236ce9725bb" />

On a alors une nouvelle fenêtre qui s'ouvre, c'est notre jeu !
Bon, actuellement c'est juste un fond gris pas ouf.
Mais on peut glisser un logo Godot dans notre scène.

<img width="450" height="259" alt="image" src="https://github.com/user-attachments/assets/ce9dc259-aa6f-4fb8-ac6a-c7128952fff9" />

<img width="450" height="270" alt="image" src="https://github.com/user-attachments/assets/fdbbf3fa-4637-4c44-8616-2434acdb2080" />

On se rend alors compte que ce qu'on voit dans notre jeu est en réalité ce qui est présent dans le rectangle bleu dans la scène.

Maintenant on va ajouter des nœuds dans notre scène pour voir ce qu'il est possible de faire assez simplement.

## Plateforme

On va commencer par créer une plateforme.
Pour commencer on va sélectionner le nœud racine `World`, puis on clique sur le bouton plus + : 

<img width="272" height="143" alt="image" src="https://github.com/user-attachments/assets/a44f7692-b0e8-4fdf-8e11-3179165b2970" />

On arrive alors sur la fenêtre qui contient tous les nœuds existant dans Godot.
On va chercher le nœud `StaticBody2D`.

<img width="431" height="377" alt="image" src="https://github.com/user-attachments/assets/6064d4b6-6c9c-40b8-8fad-195355dadd29" />

On a alors un nœud `StaticBody2D` qui se crée dans notre arborescence. Néanmoins, il y a un warning : 

<img width="500" height="111" alt="image" src="https://github.com/user-attachments/assets/7a991221-fffd-4bee-8c87-7eebae81d3c4" />

On nous demande d'ajouter une `CollisionShape2D` en tant qu'enfant de notre body.
C'est ce que nous allons faire. On sélectionne notre nœud `StaticBody2D`, puis on clique sur le bouton + , enfin on cherche `CollisionShape2D` parmi les nœuds Godot.

<img width="280" height="161" alt="image" src="https://github.com/user-attachments/assets/5e709c60-1399-49a8-9cf0-a03be116674b" />

On se retrouve alors avec une `CollisionShape2D` qui est ajouté à notre `StaticBody2D`.

Mais on a encore un warning ! Cette fois si on nous demande de créer une forme pour notre collision.
Pour cela on va dans l'inspecteur à droite dans `Shape`.

<img width="280" height="404" alt="image" src="https://github.com/user-attachments/assets/bea08944-4bf6-4918-a003-c9289bc8fd66" />

On clique sur `<vide>` qui correspond au paramètre `Shape`.
Puis on sélectionne `RectangleShape2D` : 

<img width="474" height="395" alt="image" src="https://github.com/user-attachments/assets/2a702df7-0262-44d6-a8b8-53aaf88b40c6" />

C'est bon ! On a plus de warning !
Bon par contre qu'est ce qu'on vient de faire au juste ?

Le nœud `StaticBody2D` est le type de nœud à utiliser pour tout ce qui va concerner les objets qui nécessitent des collisions solides mais qui ne sont pas affectés pas la physique, et qui n'ont pas besoin de gérer de collisions liées à leur propre mouvement.
Donc on va utiliser ça pour des plateformes et des plateformes mouvantes principalement.

Néanmoins par défaut les _body_ n'ont pas de collision qui leur est associée, c'est pour cela qu'il faut que l'on ajoute un nœud qui gère la zone de collision. La collision totale de notre _body_ va correspondre à l'ensemble des zones de collisions définies par ses enfants directes.

<img width="445" height="339" alt="image" src="https://github.com/user-attachments/assets/239ca7dc-537c-4f91-b322-e2fd6aa0f3ae" />

Voilà notre plateforme. Néanmoins, on va avoir un problème. Les collisions ne sont pas visible quand le jeu est lancé. Elles ne sont visibles que dans l'éditeur. Il faut donc ajouter un sprite à notre plateforme.
Ça tombe bien, on en a un directement dans notre scène, le logo Godot.

<img width="254" height="125" alt="image" src="https://github.com/user-attachments/assets/ac763f45-30c6-43ad-98b8-19d696014000" />

<img width="261" height="131" alt="image" src="https://github.com/user-attachments/assets/06232aa4-c97a-4dd7-abb7-b7268866d039" />

Il suffit juste de le reparenter en cliquant sur `Icon` et en le glissant dans son parent le `StaticBody2D`.

Mais là on va encore avoir un problème : 

<img width="666" height="516" alt="image" src="https://github.com/user-attachments/assets/82becdfe-55fc-447c-8867-f68f35a3339c" />

Le sprite et la collision ne coïncident pas vraiment. Cela signifie que dans le jeu il va y avoir un petit carré invisible sur lequel on va avoir des collision, et un sprite de plateforme à travers lequel on va passer.
On va donc ajuster la taille du sprite et de la collision.

<img width="507" height="456" alt="image" src="https://github.com/user-attachments/assets/78b55965-c885-4aab-989a-ad272c511d99" />

Voilà, là ça devrait mieux marcher.

Par contre quand on lance le jeu on voit pas trop la plateforme.
En fait on la voit en tout petit en haut à gauche.

<img width="205" height="110" alt="image" src="https://github.com/user-attachments/assets/4df6a564-873d-42b5-95c2-4db6fe495c67" />

Si on dézoom on se rend bien compte que ça correspond à la position par rapport au rectangle bleu.

<img width="842" height="496" alt="image" src="https://github.com/user-attachments/assets/3c5f3308-488e-4b1b-8ec3-b6f0fde3c6c1" />

Si on déplace la plateforme et qu'on la resize un peu on peut mieux la voir.

<img width="353" height="241" alt="image" src="https://github.com/user-attachments/assets/ea888512-d3e6-4e23-85c3-551603358fb7" />

<img width="366" height="303" alt="image" src="https://github.com/user-attachments/assets/e3ea9047-1457-4b74-894e-8233b977a98b" />

Avant d'aller plus loin, petit point pour vérifier qu'on a la même chose : 

L'arborescence est la suivante : 

<img width="263" height="127" alt="image" src="https://github.com/user-attachments/assets/0cb36848-b3fc-4130-962e-61b16c4d6ac9" />

J'ai renommé les nœuds pour pouvoir mieux me repérer.
Si jamais vous ne voyez pas la collision bleue cela peut être dû à l'ordre des enfants du nœud `Platform`.

<img width="253" height="94" alt="image" src="https://github.com/user-attachments/assets/971bcc3a-90d3-4070-8a4a-3177c51f421f" />
<img width="135" height="104" alt="image" src="https://github.com/user-attachments/assets/8b2a998a-50dd-42d9-a6dd-39357e14656f" />

<img width="262" height="98" alt="image" src="https://github.com/user-attachments/assets/cd4f8397-a47b-4e7e-b446-3ed9e25afd44" />
<img width="167" height="127" alt="image" src="https://github.com/user-attachments/assets/95cfda98-19d7-4e92-b819-cbc411189db7" />

Par défaut les nœuds sont dessiné dans leur ordre d'apparition dans l'arborescence. Donc si on a la collision avant le sprite, on dessine la collision, puis on dessine le sprite par dessus. On préfèrerait l'inverse pour mieux voir la collision, surtout qu'elle est transparente.

<img width="275" height="608" alt="image" src="https://github.com/user-attachments/assets/837a9e23-c27a-4028-92d2-ac1a9bfdda52" />
<img width="269" height="511" alt="image" src="https://github.com/user-attachments/assets/3f7a8029-d0ca-427d-8a1d-ce74502687fd" />
<img width="276" height="535" alt="image" src="https://github.com/user-attachments/assets/28aca1b6-dff0-4c22-8580-aa047fe25e96" />

Voici les paramètres des différents nœuds de la plateforme.
On remarque que la position du sprite et de la collision est (0, 0) alors que pourtant il ne sont pas à l'origine dans le `World`. Cela est dû au fait que la position des enfants est une position relative à celle du parent direct.
Donc ici la position globales des deux enfants est égale à celle du parent. C'est ce qu'on veut la plupart du temps. Si ce n'est pas le cas vous avez peut être le sprite et la collision à une certaine position (x,y), mais la plateforme est toujours en (0, 0). Cela peut arriver car il est pas vraiment simple de déplacer le nœud `Platform`e directement car il a une taille nulle et comme on a le sprite devant ça peut être compliqué de le sélectionner.

<img width="596" height="376" alt="image" src="https://github.com/user-attachments/assets/304eca40-1a38-4cbb-9f2d-1b55470962a2" />

Le plus simple est de sélectionner la plateforme dans l'arborescence, puis d'utiliser l'outil de déplacement <img width="29" height="36" alt="image" src="https://github.com/user-attachments/assets/7cd96930-c849-4a0e-8cf1-80052f5e9395" />.

Aussi, si vous avez du mal à reset la position du sprite et de la collision à (0, 0), vous pouvez cliquer sur la flèche en cercle à côté du paramètre dans l'inspecteur :  

<img width="248" height="72" alt="image" src="https://github.com/user-attachments/assets/12047d43-0cc0-495a-aef4-fc82fb92d633" />

Cela reset le paramètre à sa valeur par défaut ce qui est très pratique.

On peut maintenant dupliquer la plateforme et la placer un peu partout.
Notez qu'il faut faire un peu attention, si on sélectionne simplement le nœud `Platform` et qu'on fait **Ctrl+C -> Ctrl+V** on se retrouve avec une autre plateforme mais qui est enfant de la première : 

<img width="656" height="285" alt="image" src="https://github.com/user-attachments/assets/26a59340-9530-4ffa-9744-6f8acf019a76" />

Si on veut coller il faut donc sélectionner le nœud racine `World` pour que la plateforme soit correctement parentée.
Le plus simple pour Dupliquer un nœud et tous ses enfants est, soit de clic-droit dessus puis cliquer sur Dupliquer, ou sinon il y a le raccourci **Ctrl+D**.

<img width="620" height="258" alt="image" src="https://github.com/user-attachments/assets/a94fecc1-733d-4a10-aa30-b16c8a6a3e30" />

## Balle

Ok, c'est cool tout ça, on a des plateformes mais y'a pas grand chose qui se passe quand on clique sur `Play`.
Donc on va rajouter une balle.

Pour faire une balle on va avoir besoin d'un _body_ mais cette fois-ci il s'agit d'un `RigidBody2D`.
Puis on ajoute un sprite et un collision comme précédemment, ce sont des actions que vous aller sûrement faire souvent donc faut s'habituer.
Au final on a la même structure que pour la plateforme, mais avec un `RigidBody2D` comme type de nœud.

<img width="593" height="235" alt="image" src="https://github.com/user-attachments/assets/67ea7c2c-019f-49e8-b345-2569c99ba3fd" />

Au lieu de mettre une collision rectangulaire pour la collision, j'ai mis une `CircleShape2D`.
C'est pratique parce que les balles c'est rond et ça roule, alors que les rectangles, bah ça roule pas.
Par contre le sprite est rectangulaire lui. Mais bon, ça va le faire quand même.

On peut alors placer la balle au dessus de nos plateformes, et quand on lance `Play`, c'est magique la balle tombe toute seule, elle roule, et elle collide avec les plateformes. Et tout ça sans la moindre ligne de code !

Comme vous l'aurez compris les nœuds de type `RigidBody2D` servent à tous les objets soumis à la physique et aux forces.
De plus il y a une force de gravité par défaut dans Godot.

## Player

Maintenant on a des trucs qui bougent, c'est cool mais on peut pas vraiment interagir avec.
On va donc créer notre personnage. Pour cela il va nous falloir un `CharacterBody2D`.
Il va aussi nous falloir, comme vous l'aurez devinez, un sprite et une collision.

<img width="531" height="258" alt="image" src="https://github.com/user-attachments/assets/3b8fdeec-e6c6-4144-b552-5d00893bde84" />

Ici j'ai repris un collision rectangulaire pour le joueur, certains prendraient une capsule, mais vous pouvez faire comme vous le sentez.
On peut ensuite placer notre personnage au dessus d'une plateforme, et si on lance le jeu... On a pas vraiment la possibilité de bouger le joueur.
On remarquera que le joueur n'est pas soumis à la gravité.
Tout ne se fait pas non plus automatiquement, si on veut pouvoir déplacer le joueur on va devoir écrire du code.

### Script

On va commencer par attacher un script au nœud `Player`, pour cela on clique sur le _parchemin avec un plus vert_ qu'il y a en haut à droite de l'arborescence -> <img width="31" height="33" alt="image" src="https://github.com/user-attachments/assets/d5d8c9fd-cba4-4a31-833b-f3c427be666e" />
Puis on clique sur Créer.

On arrive sur une éditeur de code intégré à Godot avec ce code : 

```gdscript
extends CharacterBody2D
```

Cette indication en entête de script indique que le nœud sur lequel on est attaché est censé hériter de la classe `CharacterBody2D`. Cela permet entre autre d'avoir de la complétion automatique pour les fonctions prédéfinies de la classe `CharacterBody2D`.

Dans les fichiers de script nous allons utiliser le langage de programmation **GodotScript** qui est un langage propre à Godot. Mais ne vous en faites pas. La syntaxe est très proche du `Python`, les variables peuvent ne pas être typées, même si on peut quand même y ajouter des types, et on va le faire la plupart du temps d'ailleurs.

Bref. Nous allons commencer par un simple `Hello World`.

Dans la suite du fichier vous pouvez écrire : 
```gdscript
func _ready() -> void:
	print("Hello World")
```

Normalement, si vous lancer le jeu, vous devriez avoir `Hello World` qui s'affiche dans la console.

<img width="201" height="176" alt="image" src="https://github.com/user-attachments/assets/229e88e5-317c-4858-905e-b48eb3ef7f7f" />

En ce qui concerne la syntaxe. On indente avec des espaces / tabulations, sinon ça marche pas, comme en Python. Le langage est interprété et non compilé, comme en Python. Donc s'il doit y avoir une erreur ça sera souvent au dernier moment que ça crash.
Et je pense que vous aurez compris que la fonction `print` se comporte... comme en Python.

Néanmoins, il y a quelques différences. On déclare une fonction avec le mot clé `func` et non `def`.
Aussi, il y a quelques fonctions de bases en GDScript et si on les définis, elles ont un comportement particulier.
Ici, nous avons la fonction `_ready`. Ce qui est défini dans cette fonction sera appelé une seule fois, la première fois que le nœud sur lequel est attaché le script est ajouté à l'arborescence de la scène. Dans notre cas le nœud est ajouté au moment où on lance le jeu et où la scène charge.

De plus on a ` -> void`, c'est le type de retour de la fonction, et comme tout les types c'est totalement facultatif et on pourrait l'enlever. Mais ça reste quand même conseillé de bien tout typer surtout quand le code commence à devenir complexe.

Finalement, comme on a pu le voir, le `print` est déclenché une seule fois.
En dessous on peut ajouter une autre fonction de base :

```gdscript
extends CharacterBody2D

func _ready() -> void:
	print("Hello World")

func _process(delta: float) -> void:
	print("Goodbye World")
```

La fonction `_process` est quant à elle appelée à chaque frame. Si votre écran est en 60 FPS la fonction est appelée 60 fois par seconde, et s'il est à 120 FPS, alors elle sera appelée 120 fois par seconde.
Si on lance le jeu on peu voir dans la console : 

<img width="124" height="164" alt="image" src="https://github.com/user-attachments/assets/0b1df7dd-17bc-451a-a2f6-dfb26ea47685" />
<img width="101" height="231" alt="image" src="https://github.com/user-attachments/assets/6ea79f76-467c-4ef7-8a3b-28a7054341ba" />

Ça défile vite !

Les deux fonctions `_ready` et `_process` vont être les principales utilisée. Néanmoins il y a plein d'autre fonction par défaut qui sont appelée à certains moment, et elle commencent toutes par un underscore.

On peut voir ça avec la complétion automatique : 

<img width="492" height="225" alt="image" src="https://github.com/user-attachments/assets/06ecb910-79f0-4e9b-8723-6871b47681cd" />

### Input

On aimerais pouvoir faire se déplacer le joueur quand on appuit sur les touches du clavier.
Avant d'écrire du code, nous allons devoir lier des inputs à des actions.

<img width="560" height="362" alt="image" src="https://github.com/user-attachments/assets/c3377f39-2daf-48b7-aedf-b6463e7aa79d" />

On va allez dans les paramètres du projet.
Puis dans l'onglet contrôle : 

<img width="296" height="150" alt="image" src="https://github.com/user-attachments/assets/8ec5723b-9eb5-484e-bc15-19aff9de85b9" />

Ici, on va lier des inputs à des chaînes de caractères pour pouvoir simplement les récupérer dans le code.

On écrit donc un premier nom, ici "left" dans le champ "Ajouter une Action" puis on clique sur Ajouter.
Cela ajoute une ligne. On va cliquer sur le `+` sur la droite de cette ligne : 

<img width="340" height="123" alt="image" src="https://github.com/user-attachments/assets/caf637ff-10f9-4863-b306-c65dd0752e61" />

On a alors une fenêtre pour choisir un input à lier à la chaîne "left" : 

<img width="801" height="501" alt="image" src="https://github.com/user-attachments/assets/ccb3feff-167c-46d2-885b-3cf6fba7acd0" />

Le plus simple est d'avoir le focus sur le champ "Ecoute des entrées en cours" et de cliquer sur la touche que l'on souhaite.

<img width="795" height="599" alt="image" src="https://github.com/user-attachments/assets/f1ca7228-9986-447a-a0b7-b55da88c683a" />

Puis on clique sur "Ok" et la touche est ajoutée.

<img width="189" height="103" alt="image" src="https://github.com/user-attachments/assets/479e4196-1851-4bfb-97e7-37565560aafc" />

On fait cela pour les quatres directions : 

<img width="206" height="302" alt="image" src="https://github.com/user-attachments/assets/ed19401f-5311-41ea-8093-a8b88441300e" />

Plusieurs inputs peuvent être liés à la même chaîne de caractère.
Donc on peut aussi ajouter ZQSD pour que tous les joueurs aients des touches par défaut qui leur convient : 

<img width="246" height="434" alt="image" src="https://github.com/user-attachments/assets/d104d478-2e51-4b91-900e-899f55dd1049" />

On peut finalement ajouter une action pour que le joueur puisse sauter : 

<img width="188" height="70" alt="image" src="https://github.com/user-attachments/assets/35ab4aad-22d1-4b53-bb3e-307ce9ac47cf" />

Revenons maintenant au code !

### Déplacer le joueur

On va commencer par simplement voir qu'il y a quelques membres prédéfinit dans la classe `CharacterBody2D` pour nous aider.
Nous allons nous intéresser tout d'abord à la variable `velocity` et à la méthode `move_and_slide()`.

`velocity` est un vecteur 2D correspondant à la vitesse du joueur.
Et la méthode `move_and_slide()` s'occupe de déplacer le joueur en fonction de sa vitesse et s'occupe de gérer tout ce qui est gestion de collision en faisant en sorte que notre joueur _glisse_ sur ce avec quoi il entre en collision.
Un méthode similaire est `move_and_collide()` qui va plutôt considérer des collisions qui _rebondissent_.

```gdscript
func _process(delta: float) -> void:
	velocity.x = 100
	move_and_slide()
```

Si on lance le jeu on voit que le joueur se déplace à vitesse constante vers la droite.
Néanmoins, pour certains d'entre vous le joueur se déplace plus vite que pour d'autres.
Comme indiqué plus haut, la fonction `_process` est appelée en fonction du nombre de FPS de votre écran.
Pour une personne avec un écran à 60 FPS, le `_process` est appelé 60 fois par seconde donc le joueur va avancer de `60 * 100 = 6000` unités par seconde.
Pour du 120 FPS, le joueur va se déplacer plus vite, soit à 12000 unité par seconde.
Pour nous aider à réguler cette vitesse nous avons la paramètre `delta`. Cela correspond au temps écoulé depuis la dernière frame. Donc correspond à environ 1/FPS. Cela permet d'ajuster les vitesses en fonction des FPS de chaque joueur pour que leur joueur ait tous la même vitesse.

```gdscript
func _process(delta: float) -> void:
	velocity.x = 100 * delta * 60
	move_and_slide()
```

Comme `delta` est petit j'ai réajusté la vitesse sinon le joueur avance lentement.

On a vu le déplacement basique, maintenant on va lier le déplacement du joueur au touche que l'on presse.

```gdscript
func _process(delta: float) -> void:
	if Input.is_action_pressed("left") :
		velocity.x = -100 * delta * 60
	elif Input.is_action_pressed("right"):
		velocity.x = 100 * delta * 60
	else :
		velocity.x = 0
	move_and_slide()
```

On a ajouté des conditions. Le système de condition est comme en Python. On a les classiques `if`, `elif` et `else`.
Ici en fonction de l'action qui est pressée, on assigne la vitesse souhaitée. Si on ne touche à rien, la vitesse est nulle.
Avec le système d'input de Godot, dans le code on fait référence aux nom des actions que l'on a définit plus tôt.
Cela permet de facilement changer les contrôles, et permet même à l'utilisateur de paramétrer lui-même ses contrôles comme on a dans le menu "Option" de certains jeux.

Par contre, le fait d'avoir des valeurs magiques dans le code en plusieurs fois c'est jamais bon signe.
On va donc ajouter une variable `speed`.

```gdscript
var speed : float = 6000

func _process(delta: float) -> void:
	if Input.is_action_pressed("left") :
		velocity.x = -speed * delta
	elif Input.is_action_pressed("right"):
		velocity.x = speed * delta
	else :
		velocity.x = 0
	move_and_slide()
```

Pour déclarer une variable en GDScript, on utilise le mot clé `var`, suivi du nom de la variable.
On est pas obligé de typer la variable, mais ça coûte rien de le faire et c'est pratique.
Et on peut définir une valeur par défaut.
Maintenant si on veut modifier la vitesse on peut directement changer la variable `speed` plutôt que de cherche un peu partout dans le code.

Une dernière amélioration.
En utilisant les fonctions de Godot on peut simplifier le code.

```gdscript
var speed : float = 6000

func _process(delta: float) -> void:
	var dir = Input.get_axis("left", "right")
	velocity.x = dir * speed * delta
	move_and_slide()
```

On utilise ici la fonction `get_axis` présente dans `Input`.
Elle retourne -1 si la première action est appuyée, 1 si c'est la deuxième, et 0 si aucune ou les deux actions sont maintenues.
On a ainsi le même fonctionnement en plus court.

Si on lance le jeu on peut maintenant déplacer le joueur avec les touches gauche et droite.

Néanmoins notre personnage n'est pas affecté par la gravité comme les objets physiques. Nous allons devoir l'appliquer nous-même.
La gravité n'est pas censée changer dans notre jeu, donc nous allons la déclarer constante avec le mot clé `const`.

```gdscript
var speed : float = 6000
const GRAVITY : float = 981

func _process(delta: float) -> void:
	var dir : float = Input.get_axis("left", "right")
	velocity.x = dir * speed * delta
	
	velocity.y += GRAVITY * delta
	
	move_and_slide()
```

Et nous allons ajouter notre gravité à la vitesse de notre joueur à chaque frame. _(On retrouve la méthode d'intégration d'Euler pour ceux à qui ça parle)_
Si on lance le jeu, on a bien le joueur qui se trouve affecté par la gravité.
On notera, qu'on a bien une gravité positive qui pointe vers le bas car l'axe des Y positif pointe vers le bas.

On n'oublie par non plus de multiplier par `delta` car comme cette accélération est ajoutée à chaque frame les joueurs qui auront plus de FPS risquent d'accélérer plus rapidement.

Enfin, on aimerait s'extirper de la gravité et permettre à notre joueur de sauter.
Pour cela, nous allons ajouter deux conditions.
Pour que l'on puisse sauter. Il faut que le joueur soit sur le sol ET qu'il appuis sur la touche de saut.
On a des fonctions déjà présentes pour cela.

```gdscript
func _process(delta: float) -> void:
	var dir : float = Input.get_axis("left", "right")
	velocity.x = dir * speed * delta
	
	velocity.y += GRAVITY * delta
	
	if is_on_floor() and Input.is_action_just_pressed("jump"):
		velocity.y = -240
	
	move_and_slide()
```

`is_on_floor` vaut `true` si le joueur est sur le sol. Et `is_action_just_pressed` fonctionne un peu comme `is_action_pressed` mais n'est vrai que pendant la frame où l'on vient d'appuyer sur _jump_. Si nous avions utiliser `is_action_pressed` le joueur sauterais à chaque frame et s'envolerait.
Ici, pas besoin de multiplier par `delta` car l'action n'est effectuée que pendant une seule frame et ne dépend pas du taux de réfraîchissement du joueur.

Si on lance le jeu, le personnage se déplace de gauche à droite avec les flèches, et il peux aussi sauter.
Et voilà ! Vous avez un personnage pour un platformer !

_Note :_
Pour les calculs qui font intervenir de la physique, et ici c'est le cas avec l'appel à la méthode `move_and_slide`. On préfèrera exécuter le code dans la fonction `_physics_process` plutôt que `_process`.
`_physics_process` est appelée 60 fois par seconde, par défaut, sur toute les configurations. Donc cela permet pour Godot d'effectuer des calculs plus stable numériquement.

En ajoutant une variable pour la vitesse de saut et en ajustant un peu les valeurs, notre code final ressemble à ça : 

```gdscript
extends CharacterBody2D

var speed : float = 20000
var jump_speed : float = -30000
const GRAVITY : float = 1000

func _physics_process(delta: float) -> void:
	var dir : float = Input.get_axis("left", "right")
	velocity.x = dir * speed * delta
	
	velocity.y += GRAVITY * delta
	
	if is_on_floor() and Input.is_action_just_pressed("jump"):
		velocity.y = jump_speed * delta
	
	move_and_slide()
```

# Scène

Dans cette forma j'ai pu parler de scènes. Mais on peut bien se demander à quoi ça sert ?

Si on reprend notre projet, on a actuellement une seule scène nommée `world`. Dans cette scène on a une arborescence avec tous nos noeuds.

<img width="405" height="441" alt="image" src="https://github.com/user-attachments/assets/ffa05a3c-ba1a-427b-80e6-1e995eb70c96" />

On a vu qu'il est possible de modifier comme on le souhaite les plateformes par exemple. Néanmoins, si on veut faire une modification qui impacte toutes les platformes, ça peut être plus compliqué. De plus, notre arborescence est plutôt simple, mais pour une jeu entier, cela serait compliqué à maintenir en ayant tout au même endroit.

L'intéret d'une scène est en quelque sorte d'encapsuler les objets qui vont composer notre jeu.

On va prendre un exemple ici. Si on sélectionne une plateforme, à droite dans l'inspecteur, sous `CanvasItem -> Visibility` il y a le paramètre `Modulate` qu'on peut modifier, cela modifiera la teinte de notre platforme.

<img width="276" height="355" alt="image" src="https://github.com/user-attachments/assets/82f0cb6d-7483-471e-85f2-167dd3cab728" />

<img width="313" height="558" alt="image" src="https://github.com/user-attachments/assets/60182305-9c43-4a70-b545-21de5bfdeddb" />

<img width="697" height="473" alt="image" src="https://github.com/user-attachments/assets/48286f1c-c1d7-4bfd-aa27-616f9ec7947d" />

Mais si nous voulons changer la couleur de toutes les platformes, c'est relou.
On va alors créer une scène pour notre plateforme. Sur notre noeud platforme on vient faire un clic-droit puis on sélectionne "Sauvegarder la branche en tant que scène..."

<img width="518" height="644" alt="image" src="https://github.com/user-attachments/assets/89ad4db2-dd52-4b21-afd4-0a62d40b22c2" />

Puis on sauvegarde notre scène.

<img width="1041" height="721" alt="image" src="https://github.com/user-attachments/assets/8c1f2c63-6000-4d8f-a605-730a72b0a497" />

Dans notre arborescence de fichier on a alors une scène qui vient d'être créée.

<img width="249" height="204" alt="image" src="https://github.com/user-attachments/assets/1f077782-7861-4739-a04b-ddfcd084a5e4" />

Si on l'ouvre on se retrouve avec une copie de notre noeud et de ses enfants.

<img width="400" height="284" alt="image" src="https://github.com/user-attachments/assets/5617ff14-bd27-4895-b454-a962999f03c1" />

Maintenant, on peut supprimer nos platformes et les remplacer par des scènes `platformes.tscn`.

<img width="532" height="472" alt="image" src="https://github.com/user-attachments/assets/7191b2a6-e32e-4b33-bab8-a542a02b42e3" />

Pour ajouter une scène platforme dans notre scène principale on vient glisser la scène depuis les panneaux des dossiers directement dans notre scène 2D : 

<img width="532" height="339" alt="image" src="https://github.com/user-attachments/assets/ee19a8df-d7e7-44e5-9496-2125b38c8105" />

On se retrouve alors avec 4 copies de notre platforme : 

<img width="943" height="482" alt="image" src="https://github.com/user-attachments/assets/ceb3b205-00a6-40f5-96b8-1fa24ad2cf2d" />

Actuellement ce n'est pas pratique car il faut replacer les platformes là où elles étaient. En pratique, quand on vaut ajouter un nouvelle objet dans notre monde, on le crée dans une scène à part. Puis on ajoute une instance de cette scène dans le monde.

Une instance d'une scène possède toutes les caractéristiques de cette scène (couleur par défaut, taille par défaut, rotation...) et les partages avec les autres instances. Puis chaque instance va aussi avoir des modifications qui lui sont propre une fois dans le monde.

Dans notre scène platforme, on va alors avoir les paramètres par défaut que toutes les platformes auront.
Si on reset la rotation, le scaling, la teinte... On va voir que toutes les instances sont modifiée : 

<img width="1043" height="526" alt="image" src="https://github.com/user-attachments/assets/b4782c2e-b281-4b15-aa25-64ab316b8810" />

<img width="1110" height="654" alt="image" src="https://github.com/user-attachments/assets/7d0d7509-7c12-40e7-b052-1635484d5d29" />

Maintenant si on décide de changer la taille par défaut et la teinte, cela sera aussi appliqué à toutes les instances.

<img width="1165" height="544" alt="image" src="https://github.com/user-attachments/assets/b6b28076-4114-48d9-b9f0-be42ff671bbf" />

<img width="950" height="650" alt="image" src="https://github.com/user-attachments/assets/1b922b8d-e22c-457d-be3d-2a99c85f181b" />

Ensuite les instances peuvent être remodifiée dans le `World`, mais seront quand même affecté par les modifications de la scène :

<img width="898" height="523" alt="image" src="https://github.com/user-attachments/assets/f3bb4dba-2a00-4773-bd2f-0f169e4a1414" />

<img width="827" height="514" alt="image" src="https://github.com/user-attachments/assets/cf0046d9-9172-46d0-8229-fd196e2b8baa" />

Ici, la teine est enlevée dans la scène, donc elle est enlevée sur toutes les platformes.
Il faut juste faire attention à une chose, si les modifications sont apportées à la racine de la scène, alors il peut n'y avoir aucune modification sur les instances si elles ont déjà une modification dans le monde. Par exemple, avec la disposition des platformes ci-dessus, si je modifie la taille de la platforme dans la scène cela n'affectera pas les platformes car la taille qu'elles ont dans le monde est différent de leur taille par défaut, donc elle l'écrase.
Ce qu'il faut plutôt faire en général est de modifier seulement les enfants dans la scène et ne pas toucher à la racine.

Nous allons aussi placer notre personnage dans une scène pour que cela soit plus simple à traiter pour la suite.
Diviser comme cela les différents objets d'un jeu en scène permet aussi de se partager le travail. Par exemple, quelqu'un peut travailler sur l'épée d'un personnage, pendant que quelqu'un d'autre travaille directement sur le personnage, sans qu'il y ait de conflit quand on fusionne le travail par la suite.

Un dernier intérêt des scènes est de pouvoir être instancié dynamiquement. Par exemple, si dans notre jeu nous avons un fusil. Nous allons avoir une scène pour la balle. Et quand on tire, cela va créer une instance de la scène dans le jeu, sans que la balle n'existe dans le monde au préalable.

Cela marque la fin de la séance. Celle-ci est un peu plus longue que les prochaines mais sert à poser les bases de ce que nous ferons pas la suite.
