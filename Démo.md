# Autres infos

BPM = 170

# :white_check_mark:  Techniques implémentées

## Bloom
Via `PostFX_FragmentPass`. Voir la GUI.

## Cuts en Fade-in et Fade-out en noir (ou toute autre couleur)
Via `PostFX_ComputePass`: Agir sur `m_FinalTouchMul` et `m_FinalTouchAdd` pour changer les coefficent qui, 
respectivement, multiplient et s'ajoutent aux pixels au dernier moment.

## Flashs à base de correction Gamma
Via `PostFX_ComputePass`: Agir sur `m_Gamma`.

## Skyboxes
On n'a *qu'un seul* objet Skybox, mais on peut changer la CubeMapTexture qu'il utilise.
On aurait une CubMapTexture par skybox souhaitée.

## Flou radial sur les bords de l'écran
Fait. Un peu moche et améliorable, mais on peut dire que c'est bon à moins qu'on voit à un moment que c'est vraiment dégueu.

# :unicorn:  Techniques pas encore implémentées
## Glitches
Devrait être fait via `PostFX_ComputePass` (shader: `postFX.cs.glsl`).
Il suffit de dire que, sur certaines lignes/colonnes, on utilise pour position décalée pour charger le pixel.

## Camera Shaking
Conceptuellement: devrait être fait en ajoutant du 2D Noise (`OpenSimplexNoise`) aux vecteurs `up` et `right` de la `Camera`. Aussi conceptuellement (à voir en fonction de comment le code se présente) : 
- [ ] Ajouter un membre `m_ShakingMultiplierX` et `m_ShakingMultiplierY` à `Camera`;
- [ ] Dans sa méthode `update()`, choper une nouvelle valeur de noise et stocker dans `m_CurrentNoiseValue`;
- [ ] Dans sa méthode `getViewMatrix()`, utiliser `m_Position + m_CurrentNoiseValue` au lieu de `m_Position`.
  Aussi faire gaffe à `getRcpViewMatrix()`.

La classe de base `ViewController` n'expose pas les vecteurs qu'elle calcule en interne (dans son `update()`), mais ça nous faciliterait la vie si elle les conservait et les stockait dans des membres publics.  
Y'a deux possibilités: Soit on modifie `ViewController` pour avoir les membres publics `position`, `forward`, `right` et `up`, soit on le copie-colle dans `Camera` pour se le réapproprier et changer ce qu'on veut.  

## Rendu de texte
Pas sûr qu'on fera du vrai rendu de texte. Mais on peut charger des textures qui contiennent le texte qu'on veut mettre, et les rendre avec un full-screen quad.

## Particules

Utiliser des Point Sprites. C'est à dire que : 
- On dessine des `GL_POINTS` au lieu de `GL_TRIANGLES`;
- Vertex Shader: On écrit dans `gl_PointSize`;
- Fragment Shader: On lit la variable `gl_PointCoord`, et d'après elle, on calcule la valeur du fragment. Selon ce qu'on fait avec, on peut aboutir à des disques remplis. Puis on peut améliorer pour qu'ils soient un peu floutés sur les bords, et on peut aussi faire varier la couleur d'après la distance du fragment par rapport au centre du cercle.