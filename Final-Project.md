*Before getting into it, I must confess that I don’t find interesting the type of game that TANKS! tries to be. I notice the game **blend** and **déjà vu** without having any particular eye candy features. My goal in this project (as for all other assignments this semester) is to **dissemble** TANKS! and transform the game in something completely different and exploiting new mechanics to create (or test) a **unique** user experience.*  

# Fixes // 03.26.18

Now, I have three iterations that I wish to put in the same final product. They all require fixes and polishing to reach some kind of quality level. One point that I want to be clear before I start going into details for each version is on the esthetic side. Indeed, all iterations will have the chance to have the graphics improved. That means having me reshape some of the textures and models. I will probably need to redo the tank since the .fbx file seems protected or broken when transferred in *Substance Painter* or *Blender*.

Also, the whole project will be updated to Unity 2018. I decided to move the game to the newest version with the goal of testing the new method for creating shaders (via blueprints).

#### Projection

It seems such a long time since I worked on that project. Coming back into it, I can see that it’s a bit of a mess. The scene needs a lot of optimizations and bugs fixing. Some camera changes are glitchy if the player alternate from one to another quickly. To be clearer about the modifications that I want to bring, here’s a complete list of my next update on *Projection*:

* Add volumetric lighting to the scene
* Fix the cameras’ position (so the tank doesn’t get out of the screen)
* Enhance the textures and smoothness of all surfaces
* Add more sequences

#### Dialogue

I’ve already made a major update for this iteration (available [here](https://github.com/charlesDouc/CART-415/wiki/Sounds-Update)), that I decided to do after the playtest in class. However, I believe there’s still thought to do with the game. The control seems weird. The collision is not perfect and the puzzle is quite annoying again to some people. Here are the next steps in my fixes of *Dialogue*:

* Fix the tank’s rigid body
* Add more scenery
* Rectify the puzzle
* Add more feedback between the entity and the player
* Rethink the ending of the game
* Enhance the textures and smoothness of all surfaces
* Fix the camera’s movement
* Clipping on the terrain

#### Farewell

The weakest iteration of the entire project, in my opinion. There’s a to do with the portals. I will probably need to find a way to make them more efficient to the software. If they become too much of a pain, I’ll replace the actual renders for each portal by an authentic bright light. It would be less impressive but will give a better experience for the player. Here’s my complete list of changes for *Farewell*:

* Fix the portal efficiency
* Add a puzzle or other variant (so it’s not just going forward)
* Create more interesting effect like the actual last portal
* Replace the ladder 
* Fix the ending
* Enhance the scenery of the last sequence

# Main Menu // 04.01.18

Something that I want to integrate in this final version is a main menu. I want all my project to be linked from there so it’s the player’s choice to decide which iteration to play. 

I picture the menu to be more interactive and visually interesting than a simple menu with normal commands (play, option, credit, exit). The menu will live in a 3D scene and will operate via horizontal translations. Each game will own their own full-screen frame, showcasing one or few elements key to the version they’re representing. For example, *Projection* would have a miniature sequence of the game floating in the air. *Dialgogue* would have the giant entity rotating on itself. And finally, *Farewell* would have many floating cubes with a narrow path leading to a portal. 

![]()

Each frame would have the title of the game, a small description and a play button. It’s a plan that the menu has some movement to it, so it doesn’t look flat and static. 

Talking of the menu, I will integrate a pause menu to all the iterations. That way, it will be easy for the player to go back to the main menu and change scenes. The other way to get back to the main menu is obviously by finishing a game.

No need to say that I will customize the splash screen of the software, getting rid of the *made in Unity* logo.