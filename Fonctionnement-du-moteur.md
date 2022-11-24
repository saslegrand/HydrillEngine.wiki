![Engine_Milestone_02.drawio](https://user-images.githubusercontent.com/105592874/203803690-30549a62-461e-40da-b996-714b163fba83.png)

# UML ([Here](https://app.diagrams.net/#G1GhqUt337H1CQWdapmjN25yFj7M9Qk4D9))
![EngineArchitecture.drawio](https://user-images.githubusercontent.com/105592874/203803704-e4bada89-728a-4541-9b14-a132e77677ee.png)

# Explication du fonctionnement du moteur

Notre moteur fonctionne actuellement avec 4 projets : Engine, Scripting, Editor et Game



## Engine (DLL)
C'est le cœur du moteur et on y trouve les principaux systèmes permettant son fonctionnement.

Le **ResourcesManager** permet de charger des ressources (scènes, meshs, textures, shaders ...).\
Le **SceneManager** permet d'accéder à une scène et de la modifier. Une scène contient un SceneGraph de **GameObject**.\
Le **GameObject** possède un **Transform** et une liste de **Component**s.\
Les **Component**s s'inscrivent au système leur correspondant (**BehaviorSystem** pour les scripts, **PhysicsSystem** pour les colliders et les rigidbodies, etc).\
Le **RendererManager** organise la pipeline de rendu en triant les objets de la scène avant de les envoyer au **Renderer** approprié.

L'**EngineContext** est la porte d'entrée de la DLL lors de son accès depuis le projet Editor ou Game.
Il sert aussi de Singleton afin d'accéder aux managers & systèmes.


## Scripting (DLL)
C'est le projet où l'on peut coder les mécaniques de gameplay.\
L'utilisateur va pouvoir créer ses propres scripts (**Behavior**) qui seront ensuite attribués à un **GameObject** souhaité.\
L'objectif est de donner tous les outils à l'utilisateur pour qu'il puisse intéragir avec la/les scène(s), les gameobjects et leurs composants (déplacements d'une entité, action sur collisions, changement de caméra, etc).\
L'utilisateur aura aussi l'occasion (dans la prochaine milestone) d'utiliser le hotreload afin de mettre à jour les scripts du côté de l'Engine sans devoir redémarrer l'éditeur.

## Editor (EXE)
C'est l'application qui permet de lancer le moteur en mode édition.\
Il contient la window, l'engine et l'editeur, la classe qui gère l'interface graphique et toutes les interactions entre l'utilisateur et l'engine.\
L'interface graphique de l'editeur permet de gérer les ressources et de modifier la scène.\
Plusieurs widget sont mis a disposition de l'utilisateur pour faciliter l'usage de notre moteur.\
La **Scene Window** permet d'afficher la scene à partir d'une camera propre à l'éditeur.\
La **Game Window** permet d'afficher le jeu et de le tester directement dans le logiciel.\
Le **Content Browser** affiche tous les assets et ressources dans le dossier du projet.\
Le **Scene Graph** affiche tous les objets de la scene actuellement affiché.\
L'**Inspector** permet d'accéder aux paramètres de l'objet sélectionné dans la scène.\
La **Console** permet a l'utilisateur de consulter les logs directement sur le logiciel.\
La **Toolbar** est vide pour le moment mais contiendra plus tard différents boutons tel que Play, Pause, Stop...



## Game (EXE)
C'est l'application qui permet de lancer le jeu en version finale.\
Il fonctionnera de la même manière que l'exécutable editor mais sera uniquement composé de window et engine.
