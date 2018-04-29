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

I’ve already made a major update for this iteration (available [here](https://github.com/charlesDouc/CART-415/wiki/Sounds-Update)), that I decided to do after the play test in class. However, I believe there’s still thought to do with the game. The control seems weird. The collision is not perfect and the puzzle is quite annoying again to some people. Here are the next steps in my fixes of *Dialogue*:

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

Each frame would have the title of the game, a small description and a play button. It’s a plan that the menu has some movement to it, so it doesn’t look flat and static. 

Talking of the menu, I will integrate a pause menu to all the iterations. That way, it will be easy for the player to go back to the main menu and change scenes. The other way to get back to the main menu is obviously by finishing a game.

No need to say that I will customize the splash screen of the software, getting rid of the *made in Unity* logo.

# Clean-Up // 04.09.18

The first thing that I did is a huge clean-up in my Unity project file. It was a mess. It was still organized, but the naming of my scripts and the arrangement of the folder made difficult to navigate between files. 

I started by deleting all the original files from the *TANKS!* game. I didn’t need all the environmental meshes and scripts. I only required the tank mesh and the scripts linked to it. It was a bit tricky, because deleting something is a non-return command in Unity. If I made a mistake, I needed to reload my last commit and restart from there. That’s why I made all my modifications from another branch before committing everything to the master.

![](https://github.com/charlesDouc/CART-415/blob/master/Screenshots/final_sourceTree.png)

After the original game, the clean-up for each iteration was more straight forward. The main issue was that each iteration had a script called more or less the same: *gameMaster.cs*, *gameMasterController.cs*, *levelMaster.cs*. I knew that my main menu will have a master game controller that won’t be deleted when a scene loads. That’s why it was a problem that needed to be fixed. I decided to rename each iteration master script by the name of the game + *LevelMaster.cs*. The fix took me more time than I expected, knowing that I had to change the name of all public functions the scripts are called. But at the end, it worked out without any major bugs. 

I finished my clean up by deleting all files in my iterations that were not useful anymore. The main target in the process was the rough prototypes. They were often broken since the scripts they were linked to, evolved for the full prototypes. So I saw no reason to keep them. 

Last point to mention is that I didn’t transfer the game into Unity 2018. I had some problem with other projects, and felt like it would have been more of a problem than an upgrade in this situation.

# Update - Part 1 // 04.15.18

No need to say that I focused on the main menu and UI elements for most of my time. I never really experiment with the canvas inside Unity and this final project had been an excuse to get my hands on it. I must be honest, I didn’t really sketch out something on paper before starting work on the menu. I just started, right at it, by trying stuff, even though, I had my idea in mind.

I discovered a really efficient function for the camera movement. It works a bit like a *Lerp()*, but it is especially for the camera and add smoothness when near the destination. 

```csharp

// Animation sequence to go from a pos to another
if (m_isMoving) 
{
    // Start movement animation with an easing effect
    transform.position = Vector3.SmoothDamp(transform.position, 
    m_targetPositions[m_currentTarget].position, ref m_velocity, m_smoothTime);
}

```

*SmoothDamp* saved my life in the creation of my main menu. It made movement so much easier to handle. That said, pretty all commands for the main menu reside inside the camera script. It listens to users' inputs and capture the different position Transform for each iteration. I managed to implement a method that block all users' command if the camera is moving (so you can’t create bugs by overloading the functions of the camera). 

In the end, my main menu manager (that is at the same time my Game Master) only exist for one reason. It keeps in mind what iteration the player has started. That way, when the player comes back into the main menu, the screen is already positing ionized to the last played iteration. 

I wanted my menu to be elegant and interesting. That said, all the iterations have a visual representation of them, living in a 3D space. It was important for me not to let them static. I desired them to have a bit of movement. Also, I added sound effect that represent each game. 

![](https://github.com/charlesDouc/CART-415/blob/master/Screenshots/final_projectionMenu.jpg)

* **Projection** displays the tank on the plane with pillars surrounding it. The plane seems to disappear behind a pillar, to appeal to the illusion aspect of the game. A red light is glowing on the scene. The torchlight of the tank is flickering and only the engine of the vehicle can be heard. 

* **Dialogue** lets all the place for the entity. It’s hovering under a glowing blue light. It kept the original rotation movement and stands really close to the camera. The entity also emits the sound it makes while moving in the actual iteration.

* **Farewell** leads a way towards a portal, standing at the edge of a narrow path. Players can hear the distinctive sound that makes the portal. Cubes are floating around the path, up and down. I decided to make the path go under the camera, to get a bit of the first-person perspective the game offers compared to the other iteration. The scene is under a glowing orange-ish light.

I also wanted a credit scene to be an extension of my menu. I didn’t want it to be only displayed over the game or accessible under a simpler menu. I added another interactive scene after **Farewell** where only text can be visible. I found the sequence to be boring compared to the other one. Also, the lack of lights made the scene distant from the others. That’s why I integrated some floating tanks with white lights to make the credits more appealing. 

![](https://github.com/charlesDouc/CART-415/blob/master/Screenshots/final_creditMenu.jpg)

One last point with the UI is in the game. I now added a pause menu, that let the player see the controls and gives access to return to the main menu. The pause menu also freeze the current game.

# Update - Part 2 // 04.15.18

Once the main menu done, I started working around my games. One major problem that I had was to return into my old scripts. This semester was weird to me. I gained a lot of scripting experience with this project, as with other games I had to develop. That said, the scripting of my first game **Projection**, was far more different in its organization than my last one  **Farewell**. 

It made the process more complicated than I expected. Often breaking stuff then fixing. I passed a lot of time just on **Projection**, to fix small bugs and rewriting some scripts. Once I got into **Dialogue**, every modification turned out to break some other line of code. At this point, I decided to leave it be. I put a lot of effort into those games, I didn’t want them to break at this point to fix some minor bugs. That said, only one major bugs still resides into all my games, and it’s tank physic in **Dialogue**. It’s a frustrating problem since it’s not even from a script of my creation. Indeed, it’s because of the way it’s moving. Unity team developed a tank movement that will enable it to move on a flat surface and freeze every Y-Axis movement and Z-Axis rotation. That way, no problem on a flat surface of weird collision. However, put that in a 3D crazy terrain and it goes crazy because of the move forwards physical function. 

I decided to let it go. After many tests, making the object heavier, messing with the velocity of collision or changing the way it moves, I discovered that the only way would be to rewrite a movement script only for the scene. I took the decision not to do it. The main reason was to prioritize other fixes and enhancements since the main menu took most of my time. Another reason was that I hate that tank now, but that’s not relevant.

I then started to enhance some visual of my games. **Projection** now has some nice shaders and textures, not that much more visible, but there. For example, now all pillars and objects in the dark can be seen without having a light on them. That helps for the player’s orientation. Also, I block the ratio of the screen to 16:9, so the camera’s triggers can be more accurate on the player’s monitor.

![](https://github.com/charlesDouc/CART-415/blob/master/Screenshots/final_projectionMonolith.png)

**Dialogue** has now snow textures on the ground. The entity and cubes have more details and reflections, compared to the original matte colours. I discovered that putting too much stuff became ugly and disconnect from my original vision of the game. That said, I added a giant wall behind the player initial position, and that’s pretty much it. Tank speed has been upgraded and I added a cheap fix for the rigid body. By pressing **R**, the tank is now reset in the air. That iteration had a lot of fixes in the past, check my *[Sound Update](https://github.com/charlesDouc/CART-415/wiki/Sounds-Update)* for more details. 

**Farewell** had a scenery modification in the end sequence to make it more spectacular. I got rid of the ladder at the beginning. I wanted the top of the tank to be open, although, the .fbx file was not compatible with *Blender*, which was frustrating for me. The only piece that is from the original game is not even customizable. 

I then decided to put the tank on its side at least, to show that it broke or fell and that you had to get out. I didn’t reintegrate the movement of steps to the camera, I think the game works best while you don’t know who you’re controlling (a spirit, human, alien, nothing).

![](https://github.com/charlesDouc/CART-415/blob/master/Screenshots/final_farewellTank.png)

Those are my main upgrades from my original games. Again, most of my time went into my main menu. A lot of fixes weren’t touched so I don’t break more stuff. In the end, I something that blocks me a lot is from the tank mesh itself. I think I can develop something bigger from all my iterations without the use of the tank. After all, my goal with all of them was to experiment with new mechanics. 

# The end. A conclusion // 04.29.18

It has been almost two weeks since my last entry. I wanted to let time past before writing my final entry. Having a better vision on my project now, I can say that I’m satisfied with the result. It has been a long and bumpy road. A lot of crashes and fixes, but also, a lot of fun. 

**TANK or Theatre showcasing the Annihilation of a Nonaligned Kingdom** 

The name of my game is a summary of my experience with the original game. It started with something basic and without thought to become an overcomplicated and ambitious project. The theme is around a lost civilization and an alien-ish environment and presence. Looking at it now, I notice that I just kept working around the theme I first implement in **Projection**. References to *2001 A Space Odyssey* (Kubrick, 1968) and *Arrival* (Villeneuve, 2016) are all over the place in all iterations (monolith, communication, unknown...). 

The words for my title were specifically chosen, not only to use the first letter of TANK, but also to add some meaning to my unspoken narrative. It’s a theatre. It displays situations, acts. The player is more a spectator of a fallen kingdom. Why is it destroyed? No clues. I made it clear during all my iterations that there’s no side of a war. There’s no intention or reason for a fight. If you look at it closer, all the tanks in my games don’t shoot. Which is odd for a violent vehicle. 

It has been a journey. My aptitude as a developer has evolved drastically during all semester. Thanks to this class, who let me create the way I wanted. I’m not yet in the search for the perfect or making a popular game. Now, my main focus is to create weird experience that exploit an unusual mechanic. I don’t think I will revisit TANK, at least, not in its current version. Each iteration has something that can become a complete game. If I decide to revisit a mechanic, I will do it, but without the tank. It was for me an aspect that blocks me to write down a narrative. I like to tell the story, and it’s something that I missed in this project. I didn’t know what to tell with the cartoonish looking tank. The vehicle himself is already a strong symbol of war and violence that it felt cliché making a story about it.

This project is officially my second project in Unity 3D. It is, for now, one of the biggest games I produced. It gave me more interest in the engine. I’m not close to stop my realizations inside Unity. I think it’s a wonderful software that gets better and better each year (with the 2018 new version coming...). 

I still have some problem with my iterations. I find **Projection** to be a bit confusing. **Dialogue** feels a bit glitchy again and **Farewell** still is just a portal demo. But at the end, I’m pleased with the progress of all of them. I’m really satisfied with my main menu and the game is totally playable. 

I think I’ve said it all. I’ll continue this summer developing other small game. I have some projects already started. All my work will be available on my [website](www.charlesdoucet.com) soon.

That was my game of TANK. 

**CD**