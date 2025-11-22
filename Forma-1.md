Bienvenu sur cette première formation Godot. Durant cette formation on verra la base de Godot que sont les noeuds, les scènes et le GDScript.

# Création d'un nouveau projet

Dans un premier temps on va lancer Godot, on arrive sur la fenêtre qui permet de gérer les projets Godot.
On va créer un nouveau projet Godot : 

<img width="292" height="128" alt="image" src="https://github.com/user-attachments/assets/0b87822f-6e93-480f-9d2b-25770010f600" />

On peut nommer le projet comme on le souhaite, on peut choisir l'emplacement où le projet sera enregistré. On laisse les paramètres par défaut tel quel puis on créer le projet en cliquant sur Créer : 

<img width="735" height="537" alt="image" src="https://github.com/user-attachments/assets/0376b022-1a71-4fba-a00a-1d1445aef76f" />

On arrive sur l'interface Godot : 

<img width="957" height="507" alt="image" src="https://github.com/user-attachments/assets/65bfe627-eb21-4dc9-adb3-b5f4fccac690" />

Dans l'interface on a 4 éléments principaux : 
## Vue principale
Au centre on a une vue 2D, 3D ou script. On peut changer d'onglet avec les trois boutons **2D  3D  Script** qu'il y a en haut, on ne touchera pas aux onglets **Jeu** et **AssetLib**, dans le cadre de cette formation on ne va pas non plus toucher à l'onglet **3D** afin de se concentrer sur un jeu en 2D.

Pour le moment on va rester sur l'onglet **2D**.
Dans cette vue il n'y a rien d'intéressant pour le moment : 

<img width="1358" height="924" alt="image" src="https://github.com/user-attachments/assets/88462616-7882-4e3f-979e-aad3ddad139d" />

Cette vue représent un espace 2D avec un axe X en rouge et un axe Y en vert. Il est possible de se déplacer dans la vue avec le clic molette.
De plus nous avons un rectangle rose qui représente ce qui sera vue pas la caméra dans le jeu, mais on y reviendra.

## Système de fichiers

En bas à gauche on a l'explorateur de fichier. 

<img width="460" height="487" alt="image" src="https://github.com/user-attachments/assets/937fa34e-4e3a-4d60-881a-d677c88cf1bb" />

Rien de sorcier il s'agit des fichiers du projet. Si on clic-droit dedans puis qu'on clique sur "Ouvrir dans le gestionnaire de fichiers" on se retrouve avec les fichiers du projets : 

<img width="617" height="189" alt="image" src="https://github.com/user-attachments/assets/401bafd3-ffd1-4eea-a0d3-1222b2e95ece" />

On retrouve les fichiers de configuration, le fichier "projet.godot" qui correspond au projet (on peut double clic dessus pour ouvrir le projet), et finalement on a aussi une icon.svg avec icon.svg.import. Il s'agit d'une image du logo de Godot. Et comme tout les assets que nous rajouterons au projet, il y a un fichier d'import qui va avec.

Dans l'éditeur on peut drag and drop le fichier icon.svg depuis le Système de fichiers dans la vue 2D : 

<img width="950" height="503" alt="image" src="https://github.com/user-attachments/assets/1a01b321-f541-4de5-83d0-8d72af9de5d9" />

On se retrouve alors avec une image qui représente le logo de Godot. C'est le seul fichier par défaut qu'il y a dans le projet. Mais vous allez voir, il va nous être utile :)

## Arborescence de la scène

Ensuite, à gauche, nous avons l'arborescence de la scène, on se retrouve avec un item dedans qui correspond à l'image qu'on a ajouté.

<img width="277" height="491" alt="image" src="https://github.com/user-attachments/assets/f0b3285c-1431-4ff6-8ed2-3fc224d513da" />

Si on s'amuse à ajouter d'autres images on ajouter des items dans cette arborescence.

<img width="276" height="254" alt="image" src="https://github.com/user-attachments/assets/8c38bec0-ae1c-4c43-894c-876b3b207938" />
<img width="404" height="465" alt="image" src="https://github.com/user-attachments/assets/8834c2f7-913f-4cd5-ac1c-fa70ad4273b5" />

## Inspecteur

Enfin, nous avons à droite la panneau d'inspection : 

<img width="279" height="702" alt="image" src="https://github.com/user-attachments/assets/1ae15015-0ac7-4578-b172-93d7c84b423e" />

Cette ici qu'on va retrouver toutes les variables liées à l'objet sélectionné.
Par exemple si on va dans `Node2D > Transform` on peut voir les variables liés à la position, la rotation ou encore au scaling de l'objet.
On peut s'amuser à changer les valeurs des variables et voir l'objet changer dans la vue.

<img width="281" height="615" alt="image" src="https://github.com/user-attachments/assets/b2102d8d-2b2a-4412-99eb-cb84862212f2" />


# Node

Objet, item... le terme désigné dans Godot pour tous les éléments qu'on manipule est : `Node` (noeud en anglais).
Dans l'arborescence le panel à gauche on retrouve donc une arborescence composée de noeuds. 
Et si on regarde dans l'inspecteur à gauche on peut voir les catégories `Sprite2D   Node2D   CanvasItem   Node` il s'agit là des classes dont hérite le noeud sélectionné. Donc les images de Godot qu'on a sont considéré comme des noeuds qui héritent de la classe `Sprite2D` qui hérite de 'Node2D', qui hérite de `CanvasItem` et qui hérite de `Node`.

`Node` est la classe de base pour tout les objets que nous allons manipuler, d'où la dénomination "noeud".
En pratique on a aussi les scripts et les ressources qui n'héritent pas de Node, mais on ne va pas en parler tout de suite.

## Parent
Si on revient sur notre arborescence on peut drag and drop les noeuds pour les placer en tant qu'enfant d'autres noeuds.

<img width="257" height="155" alt="image" src="https://github.com/user-attachments/assets/03fab958-d08f-4e84-8b9c-e25831a22b08" />

Cette arborescence représente la structure des noeuds, et l'entièreté de notre jeu va en réalité être une immense arborescence.
Le principe d'avoir des noeuds qui sont enfants d'un autre noeud est que, si le noeud parent est modifié, la modification impacte aussi l'enfant.
Par exemple, si on sélectionne le noeud racine, et qu'on le déplace dans la vue, tout les autres noeuds vont aussi bouger.
Si, avec l'arborescence ci-dessus, on sélectionne le noeud "Icon" et qu'on le déplace, seulement lui-même et ses noeuds enfants sont déplacé.
Si on sélectionne "Icon2", seul Icon2 et Icon3 vont être déplacés.

En haut de la vue, on a différent outils pour intéragir avec les noeuds.

<img width="580" height="91" alt="image" src="https://github.com/user-attachments/assets/89134fce-853d-42f1-9fb6-1353c3364ec4" />

On retrouve notamment des outils pour : 
- Déplacer <img width="32" height="32" alt="image" src="https://github.com/user-attachments/assets/33a0c684-59e7-4188-90cd-e227560fa8dd" />

- Rotate <img width="32" height="32" alt="image" src="https://github.com/user-attachments/assets/b5679568-a0a4-4d33-aa0b-d974afe75751" />

- Scale <img width="32" height="32" alt="image" src="https://github.com/user-attachments/assets/7833d7b5-67ee-4f83-91dd-4883f23270fc" />

Ainsi on peut mieux tester le fait que, si on modifie un parent, les enfants sont modifiés.

<img width="754" height="513" alt="image" src="https://github.com/user-attachments/assets/d56ff2ba-8f39-457b-90a9-132add62ac51" />

