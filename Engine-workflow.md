# Workflow

Our Engine is working with 4 main projects : Engine, Scripting, Editor and Game

## Engine (DLL)
This is the heart of the engine. It defines main systems to control everything.

The **ResourcesManager** allows to dynamically load resources (Models, Meshes, Textures, Scenes, etc..)\
The **SceneManager** allows to access all the scenes and to modify them. A scene is defined by a hierarchical graph that contains **GameObject**\
The **GameObject** is the default object that you can use in a scene. It has a **Transform** and a list of **Component**\
The **Component** is the default object to apply a custom behavior to a GameObject. It is drived by a system given it's type (**BehaviorSystem** for user scripts, **PhysicsSystem** for colliders and rigidbody, **CameraSystem** for cameras, etc..)\
The **RendererManager** organises the rendering pipeline by filtering scene objects and send them to the corresponding **Renderer** (Lit, Unlit, PBR)\
The **EngineContext** is the main entry to access all the managers and systems of the engine

## Scripting (DLL)
This is the project where you can create you own gameplay features.\
The user can create personal scripts (**Behavior**) and assigning them to a specific **GameObject** in the editor.\
The goal is to give a powerful tool for users to interact with the scene, gameobjects and their components. (moving an entity, make an action on a collision, change the rendering camera, etc..)\
Also, for more simplicity, there is a hot reload system to avoid the user to relaunch the Editor when writing a new script. After recompiling, you press one button and the dll is dynamically updated for the engine and the editor.

## Editor (EXE)
This is the application that allows to use the engine and edit objects easily.\
The user interface allows to manage resources and modify the scene without having to write a single line of code.\
Multiple widgets are available for that:
The **Scene Window** allows to render the scene from an editor specific camera\
The **GameWindow** allows to render the game with a camera used in the scene, it is used to test the final game\
The **Content Browser** allows to see and manage all the engine resources (only in the "Assets/" folder)\
The **Scene Graph** allows to see all the scene **GameObject** and select them to apply modifications\
The **Inspector** allows to modify the **GameObject** parameters and components\
The **Console** allows to print logs and understand what is happening\
The **Toolbar** allows to run, pause and stop the game instance. It also gives the possibility to reload the user scripts


## Game (EXE)
This is the application used for the release version of the game.\
It's like having only the **GameWindow** from the editor.

# Flow control

<div align="center">
<img src="https://user-images.githubusercontent.com/105592874/203803690-30549a62-461e-40da-b996-714b163fba83.png" width=750>
</div>

# UML
<div align="center">
<img src="https://user-images.githubusercontent.com/105592874/203803704-e4bada89-728a-4541-9b14-a132e77677ee.png" width=750>
</div>