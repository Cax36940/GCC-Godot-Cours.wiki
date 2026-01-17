_Work In Progress_
<!---


Dans cette formation nous allons voir un peu les bases des shaders.

Cette formation se base sur cette incroyable vidéo : [An introduction to Shader Art Coding](https://www.youtube.com/watch?v=f4s1h2YETNY)

# Shaders

Avant toute chose, qu'est ce que c'est un shader ? Un shader est simplement un programme qui est exécuté sur une carte graphique et non sur un processeur.
Ce programme peut effectuer des calculs scientifiques ou de l'IA mais ce qui va nous intéresser est d'exécuter un shader pour des graphismes. On parle donc de shader graphiques, en opposition avec les "compute shaders" uniquement calculatoires. Mais par abus on va simplement parler de shader ici pour ce qui est graphique. 

Quand on parle de shaders vous avz sûrement en tête les shaders Minecraft qui permettent d'avoir des graphismes plus jolie / réalistes. Mais en réalité la quasi-totalité des graphismes d'un jeux vidéo est affiché à l'aide d'un shader. Même Minecraft par défaut est affiché à l'aide de shader.

Pour le jeux vidéo, les shaders vont prendre en entrée : des textures, des coordonées de point d'objets 3D, des informations sur la lumière ou la surface des objets afin de calculer la couleur de chaque pixel de l'écran.


# Setup

shadertoy

godot


# Couleur et Pixel

Petit point pour mettre au clair les bases des graphismes en informatique. Un écran est composé de millions de pixels, 1920 pixels de large pour 1080 pixels de haut pour un écran classique. La couleur qui est affichée par chacun de ces pixels est divisée en 3 et possède une composante Rouge, une Verte et une Bleue. On retrouve alors l'acronyme RVB (Rouge, Vert, Bleu) et plus souvent RGB (Red, Green, Blue) en anglais. Généralement on retrouve pour chaque composante une valeur codée sur un octet et comprise entre 0 et 255, ou bien 0x00 à 0xFF en hexadécimal. En ce qui concerne les shaders, la convention qu'on utilise là est d'avoir des composantes normalisée, c'est à dire que chaque composante va avoir une valeur flotante comprise entre 0.0 et 1.0.

Nous allons aussi avoir une quatrième composante en plus de RGB qui va être Alpha et qui va gérer la transparence. Si on considère un seul shader cela n'a pas de sens, mais en contexte on peux avoir des objets qui se superposent et pour lesquels on peut voir légèrement au travers.

Enfin, notre shader va permettre ici de colorer une image 2D. On peut considérer que notre shader va être une fonction qui va prendre une position 2D (X, Y) et retourner une couleur 4D (RGBA). En pratique la position est aussi normalisée, donc peut importe le ratio de notre image, on retrouve les axes X et Y qui vont de 0.0 à 1.0. Pour éviter la confusion on parle de coordonnées UV en parlant des coordonnées normalisée ici.

```glsl
void mainImage( out vec4 fragColor, in vec2 fragCoord )
{
    fragColor = vec4(0.0, 0.0, 0.0, 1.0);
}
```


shader pour création

shader pour modification

-->