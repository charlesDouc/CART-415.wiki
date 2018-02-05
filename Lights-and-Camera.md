*Before getting into it, I must confess that I don’t find interesting the type of game that TANKS! tries to be. I notice the game **blend** and **déjà vu** without having any particular eye candy features. My goal in this project (as for all other assignments this semester) is to **dissemble** TANKS! and transform the game in something completely different and exploiting new mechanics to create (or test) a **unique** user experience.*  

# Ideas  // 01.15.18


#### Horde

This concept turns around the [shotgun scene] (https://www.youtube.com/watch?v=8WcVZ4NLOjk) in **Bioshock**. Basically, the game starts in the dark, pitch dark. Then suddenly there’s a spotlight revealing a tank in the centre of the screen. The tank doesn’t move with the arrow keys like in TANKS!. Here, it can only rotate in itself sync with the movement of the user’s mouse. On click, the tank shoot the usual shell, lighting up the way under it. Multiple tanks are approaching the player, controlled by a really basic AI (making tanks shift toward the player). Once one enemy tank touch the player, game over. Opponent tanks would have different colours showing their hp (red = 1 hit, blue = 2 hits, black = 3 hits). 


#### Statues

This would feel more like an experience and wouldn’t really have gameplay. It would be a simple player game where a lonely tank wanders in the desert under the moonlight. The landscape would be populated by many statues with weird shapes or representing historical figures (linked to the war theme?). The tank will have a powerful torchlight on him so he can reveal the relics and creating interesting shadows on the sand. I picture the camera to be a top-down view so the player can see the shadows he’s forming.


#### Projector

This might be a bit complicated and over scoping, but I like the idea and the challenge behind it. What if the lights are the enemy of our little tank? In the sense that we don’t have any other tanks in the scene and only red glares can harm the player (without really knowing where the lights are coming from). The lights can give feedback to the player by forming a vibration sound (even if this project is focused on lights and cameras), I think it would amplify the mystery effect around the lights. I imagined cameras that are static and change point of view when the player goes out of the screen (like in old **Resident Evil**). This idea, however, reacquires me to jump in Blender to create some low poly mesh.


#### Finding Your Way

This is maybe a nostalgic idea but I can’t get rid of it. It would be highly inspired by some of those **Rare** game (more like scenes in those games) on the **N64**. One setting that I can remember is in **Donkey Kong 64** when you need to travel into a perilous path in the dark, briefly light by some lightbulb on the ceiling. Another similar scene is in **Banjo Tooie** where the player is confronted with the same type of room, but he requires to light up the trail by throwing [flaming eggs] (https://youtu.be/YEpEsTwSyNw?t=7m24s) (even if the player doesn’t use them in the link I post here … pff). Anyway, it would be nice to create this kind of 3D platformer in the context of TANKS!. I can clearly see the player shooting shell to guide him while he tries to get on the other side of a dangerous path.


#### The Light Trail

In this concept, the tank is trapped in a maze, set completely in the dark. The player would have a torchlight, of course, to find his way but I want the maze to be complex and seen by a top-view camera. The twist of this idea is that the tank leaves a light trail on the ground behind him, so it may guide the player where he comes from and where he never went (like the bread in Hansel and Gretel). However, I need to figure out more gameplay elements, because, in my opinion, mazes are far to be an interesting idea (usually boring and frustrating to players. Just have to think of the Water Temple in **Zelda Ocarina of Time**). 


# Rough Prototype  // 01.22.18

![](https://github.com/charlesDouc/CART-415/blob/master/screenshots/spotted_roughPrototype.png)

Yes. I decided to go with the idea *Projector*. Probably a bit of a foolish move, but I consider learning new Unity stuff while working on it. Also I already got some of my mechanics to work inside of Unity and in scripting. 


#### The Lights

Lights are really important in this project. They’re acting as an enemy to our little tank. I didn’t want those lights to always be there. I, instead, desired to have them light up by the player’s progression. Since all the scenes are made like long corridors, it was pretty easy to solve this problem. I created a trigger for each light that when the player enters it, it turns on the red glares slowly and destroy itself (the trigger, so we don’t have weird effects when the player goes backward and forward again). 


#### The Antenna

It was an early decision to get rid of the UI bar under the tank (serving as feedback for tanks’ health). I created a new indicator for the player to know if his tank is in danger. I put a little glowing sphere (with a point light) on top of the antenna of the vehicule. This sphere is green when not at risk (and help the player to see where the tank is situated in the dark areas), and turns red when the tank bumps into the red lights (I put a collider directly inside the Lights’ GameObject). If the players stay for too long under a red light, the screen gains some blurry noise and aggressing sound vibration until it’s game over.


#### The Scenery

Since I wish to have every focus on the tank and the lights, I decided to keep my look and feel from my Rough Prototype (having basic shapes overlapping each other to have some kind of rocky sensation). Also, I don’t want to have a specific location (like the desert field in the original TANKS!). I desire the player to imagine a bit where he is, what time it is, in what era he is living in.


#### The Assets

For now, I only apply one asset from outside Unity. Although, it is created by the Unity team. It’s [Post-Processing Stack Asset] (https://assetstore.unity.com/packages/essentials/post-processing-stack-83912), available for free. This asset is really useful to add some punch into your lighting effect and other post-process essential. You just need to link a Post-Process to the main camera so all the scene viewed by the camera can make drastic visual changes. In the rough prototype, this helped me have the bloom effect on the red light.


#### What’s Next

Since light is really important, I want to integrate volumetric lighting into my scene. Also, I need to determine how the game starts and ends. I have to keep in mind that the deadline is not far away and that I don’t have a lot of time to build quality levels. So the way I imagine it is a really short experience (like 5 min) with a simple beginning (the tank leaves a hangar), 4-5 different scenes shots/corridors, and an ending (tank enters a new hangar). That seems boring at first, but I need to make sure that every scene is perfect before doing more.

# First problems  // 01.25.18

#### Volumetric lights

Soooooo… Since lights will be really important in my final prototype, I wanted to try out implementing some volumetric lights into my scenes. I have the chance to have the asset [Fog Volume 3] (https://assetstore.unity.com/packages/tools/particles-effects/fog-volume-3-81802), perfect for creating heavy matter particles into the air and have light passing through them. I started working on it on my PC at home without having any problem. However, the instant I got back on my MAC to continue working on the project, I discovered that the asset makes my whole computer run super slow (actually, so slow that the prototype would become unplayable). After many hours of trying to optimize my volumetric lights, I decided to move on and drop it to focus more on the gameplay than the effects.

#### Setting the cameras

I had two initial choices for how I would set up the cameras. The first one consists of colliders that act like triggers to the player. Each time the tank run into a trigger, a new transform position data is sent to the main camera. This method is pretty useful to keep only one camera to manage. Although, after some testing, I ran into some transform problem because you need to track not only the position, but also the rotation of the game object. Even if it’s nicer to only have one camera in your hierarchy, it is more script heavy when you need to change some component of the camera (background, distance, etc.). 

This is why I choose to go with this second solution. It works in the same way, however, when the player enters a trigger, it’s not moving the main camera, but set active a new camera instead (while deactivating the previous camera). This method makes the camera script be more flexible since each camera is independent of their components.

# The map  // 01.29.18

This week, I worked a lot on how the player will navigate the environment in the game. In other words, I worked on the map. At first, I tried having a long corridor that offers drastic turns (so it shouldn’t be a go forward all the time). Although, I had trouble picturing scenery with sharp turns and how the road would look like. 

That’s when I had the idea of having only one path that changes behind the cameras. So I was going with some mechanics we can see in games like *Layers of Fears*, in which the environment can convert in drastic methods. That brings the effect of being lost in your surroundings and not understanding where you are. I decided to exploit this kind of shaping level in real time by using a common plane (path) for all areas.

![](https://github.com/charlesDouc/CART-415/blob/master/screenshots/mapStructure.jpg)

It maybe seemed to complicate, but it’s simpler than what it looks like. Basically, our triggers for switching cameras will also be used to shape the environment. I separated in different areas and scenery into specific game objects (zone 1, zone 2, zone 3, etc.). That way, when the camera change and you don’t see from where you’re coming from, you can completely change the environment without loading screens or having the player notice any change until he moves back into that space. 

I personally think the fixed camera that I used to be a good set up to create this illusion. In the sense that the player can’t move his own camera and look back at any time to see what’s going on around him. It helped me also to have a feeling of being alone in the game. Some camera angles can be taken from very far (but you can still see the bright little antenna on the tank and the torchlight pointing in front of the player).  

# No more gameplay (YES) // 02.02.18

After a lot of testing, I decided to trash the idea of making lights hurt the player (with the green antenna turning into red and starting some glitch on the screen). Technically, everything worked fine, but on another level, it was not satisfying. Since I made the decision not to have volumetric lights, being harmed by a light wasn’t obvious and was before all, an annoying feature for the player.

I think it is more interesting to let the player discover a mysterious environment without having to check if the tank’s antenna is turning red. After archiving the scripts needed for the hurting lights, I found the tank figure to be more lonely in those vast empty spaces. I also find enchanting that you can’t do anything other than going forward, like if the destiny of the tank is already written (which is literally the case).

Furthermore, ripping this mechanic will let me more time setting up more dramatic scenes. Indeed, managing the "enemy" lights stopped a little my creativity on the construction of the environment. Since those lights would have affected the player directly, they needed to be placed at specific position. They couldn’t be used as props, so I had to make sure that every position of light would not destroy the experience of the player. With that problem out of the way, I can focus on what my static point of view will look like. 

In the end, I don’t think eliminating the hurting lights will have a negative aspect of my game. Sure, it will be more of a walking simulator type of game. But after experimenting with this last mechanic, I believe, in my opinion, that cameras and lights are more useful in creating an ambiance. That said, my game will now be some sort of a merge with the initial idea and the **Statues** idea. I also want to create my environment with unknown landmarks and let the player being lost in a 3D space. I must say that I got a lot inspiration from the ending of *2001 Space Odyssey* by Stanley Kubrick.

# Conclusion // 02.05.18

![](https://github.com/charlesDouc/CART-415/blob/master/screenshots/fullProtype_projection.png)

**Projection** is done. I think it situates itself far away the original *TANK!* game, which is good, in my opinion. I definitely find the game going down the abstract path. Even if it’s linear and tells an exploration story, I believe I let a lot of places for the imagination of the player. 

Maybe this is because of the purity of the white lights have, but I feel some sense of divinity coming out of the game. Like if something more powerful than the tank is watching the player making his way. In that context, I see the red lights following the player like an evil entity that tries to reach the tank. 

Some scenes really put the emphasis on how the player is actually small in the environment (especially near the end of the *Hall Sequence*). I added sounds to create some kind of texture to the emptiness surrounding the player. The red lights have also sound now when activating, to apply more effect on their presence. 

![](https://github.com/charlesDouc/CART-415/blob/master/screenshots/projection_monolith.png)

Down the road, I found a lot of new ways to interact with the camera in Unity. I though the *Resident Evil* type of view was something dead, that was not that interesting. But after putting my hands into it, I found it really satisfactory. That let so much liberty to the developer to create whatever you want in the back of the player. Many games today are focused on how you can navigate freely and do whatever you want in massive open worlds. It felt for me refreshing to settle boundaries to the player and obligates him to follow a unique path. 

For now, it’s time for me to send this prototype to my friends and colleagues to hear some feedback about it. Nobody except me test the prototype so I’M eager to see how people will react to it.

That was **Projection**.
Enjoy.

## Builds

* [Mac](https://github.com/charlesDouc/CART-415/tree/master/Builds/Projection/MAC)
* [Windows](https://github.com/charlesDouc/CART-415/tree/master/Builds/Projection/Windows)
