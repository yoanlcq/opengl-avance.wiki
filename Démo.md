# Demoscenes d'inspiration

*Plutôt des inspirations d'"ambience". En termes de techniques on ne pourra clairement pas aller aussi loin qu'eux (ils avaient un max de temps).  
Ce sont aussi surtout des inspirations niveau post-processing et choix de musique !*

- [Conspiracy - Universal Sequence](https://youtu.be/1PmRoLFtPRo)
- [Logicoma - Engage](https://youtu.be/GjuridCR2Fo)

# Musiques

## Critères (pas obligatoires mais très désirables)
- Evoque l'espace ou la nuit d'une façon ou d'une autre;
- Comporte le moins de chants possibles (ou alors, les chants ne captent pas l'attention);
- "Raccordable" pour offrir une bonne histoire qui dure plus d'1 minute (1 minute = minimum requis par l'énoncé);
- N'est pas forcément "trop bien" (i.e émotionnellement poussée); Il faut une musique plutôt modeste sinon ça rendra notre démo malaisante.

## Propositions (Yoan)

*C'est mon best-of perso, j'en avais d'autres mais vaut mieux restreindre le nombre de choix x)*

- [Sinister Souls ft. MC Dart & MC Swift - Horns Up \[PRSPCT Recordings\]](https://youtu.be/DLIl53fbss0)  
  Ambiance: Radar sous-marin, alerte, urgence.  
  Pour: Je vois vraiment, vraiment bien un storyboard avec.  
  Contre: Les paroles peut-être, et le style (c'est pas _exactement_ du Rock)  
- [Toronto Is Broken - Breathe Clear VIP (feat. Jodie Carnall)](https://youtu.be/9c8lG7q0REU)  
  Ambiance: Isolation, calme.  
  Pour: Elle passe bien et a un beat marqué.  
  Contre: Manque de punch ?
- [Black Sun Empire - Arrakis (Noisia Remix)](https://youtu.be/x7mADamRuRI?t=43s)  
  Début à 0:43. L'intro est bien, mais prendrait trop de temps sur la démo.  
  Ambiance: On va se faire engloutir par le soleil et il faut sortir de la base.  
  Pour: C'est un bon son de demoscene.  
  Contre: Beat peut-être trop intense, qui se prête à de trop nombreux cuts ou flashs.
- [Keldian - Lords of Polaris](https://www.youtube.com/watch?v=QkJcoJYbrtc&t=206s)  
  Ambiance: Contemplation, polaire, nocturne.  
  Pour: C'est du Sci-Fi Power Metal, donc c'est sûr qu'on n'aura pas de problème de goûts musicaux ici :)  
  Contre: Il y a du chant distrayant.

# :white_check_mark:  Techniques implémentées

## Bloom
Via `PostFX_FragmentPass`. Voir la GUI.
## Cuts en Fade-in et Fade-out en noir (ou toute autre couleur)
Via `PostFX_ComputePass`: Agir sur `m_FinalTouchMul` et `m_FinalTouchAdd` pour changer les coefficent qui, respectivement, multiplient et s'ajoutent aux pixels au dernier moment.
## Flashs à base de correction Gamma
Via `PostFX_ComputePass`: Agir sur `m_Gamma`.

# :unicorn:  Techniques pas encore implémentées
## Glitches
Devrait être fait via `PostFX_ComputePass` (shader: `postFX.cs.glsl`).
Il suffit de dire que, sur certaines lignes/colonnes, on utilise pour position décalée pour charger le pixel.

## Camera Shaking
Devrait être fait en ajoutant du 2D Noise (2D Perlin Noise ?) aux vecteurs `up` et `right` de la `Camera`.
- [ ] Ajouter un membre `m_ShakingMultiplierX` et `m_ShakingMultiplierY` à `Camera`;
- [ ] Dans sa méthode `update()`, choper une nouvelle valeur de noise et stocker dans `m_CurrentNoiseValue`;
- [ ] Dans sa méthode `getViewMatrix()`, utiliser `m_Position + m_CurrentNoiseValue` au lieu de `m_Position`.
  Aussi faire gaffe à `getRcpViewMatrix()`.

## Flou radial sur les bords de l'écran
Améliorer le radial blur de `PostFX_FragmentPass` (shader: `postFX.fs.glsl`) pour moins affecter la zone centrale.  
Pendant qu'on y est, on pourrait faire que le point de focus puisse être autre que le centre de l'image.

## Rendu de texte
Pas sûr qu'on fera du vrai rendu de texte. Mais on peut charger des textures qui contiennent le texte qu'on veut mettre, et les rendre avec un full-screen quad.

## Skybox
Presque obligé quand on est dans l'espace (ou tout autre en fait).

La façon moderne de faire est d'utiliser une Cube Map Texture, un type de texture fait exprès pour les skyboxes: C'est une texture qui stocke 6 images, une pour chaque face du cube.

Ca justifie la création d'une classe `GLCubeMapTexture`, un peu calquée sur `GLTexture2D` de `glmlv`.
Le code est environ : 

```C
    const GLuint level = 0;
    const GLenum internalFormat = GL_RGBA, format = GL_RGBA;
    const GLenum type = GL_UNSIGNED_BYTE;

    GLuint cubemap = 0;
    glGenTextures(1, &cubemap);
    glBindTexture(GL_TEXTURE_CUBE_MAP, cubemap);
    // Envoyer chacune des 6 faces. Les variables img_* sont des pointeurs de pixels.
    glTexImage2D(GL_TEXTURE_CUBE_MAP_POSITIVE_X, level, internalFormat, w, h, 0, format, type, img_px);
    glTexImage2D(GL_TEXTURE_CUBE_MAP_POSITIVE_Y, level, internalFormat, w, h, 0, format, type, img_py);
    glTexImage2D(GL_TEXTURE_CUBE_MAP_POSITIVE_Z, level, internalFormat, w, h, 0, format, type, img_pz);
    glTexImage2D(GL_TEXTURE_CUBE_MAP_NEGATIVE_X, level, internalFormat, w, h, 0, format, type, img_nx);
    glTexImage2D(GL_TEXTURE_CUBE_MAP_NEGATIVE_Y, level, internalFormat, w, h, 0, format, type, img_ny);
    glTexImage2D(GL_TEXTURE_CUBE_MAP_NEGATIVE_Z, level, internalFormat, w, h, 0, format, type, img_nz);
```

Fragment Shader : 
```glsl
uniform samplerCube uCubemap;
in vec3 vNormal;
out vec4 fColor;
void main() {
    fColor = textureCube(uCubeMap, vNormal);
}
```

## Particules

Utiliser des Point Sprites. C'est à dire que : 
- On dessine des `GL_POINTS` au lieu de `GL_TRIANGLES`;
- Vertex Shader: On écrit dans `gl_PointSize`;
- Fragment Shader: On lit la variable `gl_PointCoord`, et d'après elle, on calcule la valeur du fragment. Selon ce qu'on fait avec, on peut aboutir à des disques remplis. Puis on peut améliorer pour qu'ils soient un peu floutés sur les bords, et on peut aussi faire varier la couleur d'après la distance du fragment par rapport au centre du cercle.