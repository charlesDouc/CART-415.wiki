Before getting into it, I must confess that I don't find interesting the type of game that TANKS! tries to be. I find the game **blend** and **déjà vu** without having any particular eye candy features. My goal in this project (as for all other projects this semester) is to **dissemble** TANKS! and transform the game in something completely different and exploiting new mechanics to create (or test) a **unique** user experience.  

# Ideas  // 01.15.18


#### Horde

This concept turns around the [shotgun scene](https://www.youtube.com/watch?v=8WcVZ4NLOjk) in **Bioshock**. Basically, the game starts in the dark, pitch dark. Then suddenly there's a spotlight revealing a tank in the centre of the screen. The tank doesn't move with the arrow keys like in TANKS!. Here, it can only rotate in itself sync with the movement of the user's mouse. On click, the tank shoot the usual shell, lighting up the way under it. Multiple tanks are approaching the player, controlled by a really basic AI (making the tanks moving toward the player). Once one enemy tank touch the player, game over. Enemy tanks would have different colours showing their hp (red = 1 hit, blue = 2 hits, black = 3 hits). 


#### Statues

This would feel more like an experience and wouldn't really have gameplay. It would be a simple player game where a lonely tank wanders in the desert under the moonlight. The landscape would be populated by many statues with weird shapes or representing historical figures (linked to the war theme?). The tank will have a powerful torchlight on him so he can reveal the relics and creating interesting shadows on the sand. I picture the camera to be a top-down view so the player can see the shadows he's forming.


#### Projector

This might be a bit complicated and overscoping, but I really like the idea and the challenge behind it. What if the lights are the enemy of our little tank? In the sense that we don't have any other tanks in the scene and only red lights can harm the player (without really knowing where the lights are coming from). The lights can gives feedback to player by also creating a vibration sound (even if this project is focused on lights and camera), I think it would amplified the mystery effect around the lights. I imagined cameras that are static and change point of view when the player goes out of screen (like in old **Resident Evil**). This idea, however, reacquires me to jump in Blender to create some low poly mesh.


#### Finding your way

This is maybe a nostalgic idea but I can't get rid of it. It would be highly inspired by some of those **Rare** game (more like scenes in those games) on the **N64**. One scene that I can remember is in **Donkey Kong 64** when you need to travel into a perilous path in the dark, briefly light by some lightbulb on the celling. Another similar scene is in **Banjo Tooie** where the player is confronted with the same kind of room, but he needs to light up the path by trowing [flaming eggs](https://youtu.be/YEpEsTwSyNw?t=7m24s)(even if the player don't use them in the link I post here... pff). Anyway, it would be nice to create this kind of 3D platformer in the context of TANKS!. I can clearly see the player shooting shell to guide him while he tries to get on the other side of a dangerous path.


#### The light trail

In this concept, the tank is trap in a maze, set completely in the dark. The player would have a torchlight of course to find his way but I want the maze to be complex and seen by a top-view camera. The twist of this idea is that the tank leaves a light trail on the ground behind him, so it may guide the player where he comes from and where he never went (like the bread in Hanzel and Gretel). However, I need to figure out more gameplay element, because in my opinion, mazes are far to be an interesting idea (usally boring and frustrating to player. Just have to think of the Water Temple in **Zelda Ocarina of Time**). 


# Rough Prototype  // 01.22.18

![](https://github.com/charlesDouc/CART-415/blob/master/screenshots/spotted_roughPrototype.png)

Yes. I decided to go with the idea *Projector*. Probably a bit of a foolish move, but I consider learning new Unity stuff while working on it. Also I already got some of my mechanics to work inside of Unity and in scripting. 

#### The Lights

Lights are really important in this project. They're acting as enemy to our little tank. I didn't want those lights to always be there. I instead wanted to have them light up by the player's progression. Since all the scenes are made like long corridors, it was pretty easy to solve this problem. I created a trigger for each light that when the player enters it, it turns on the red lights slowly and destroy itself (the trigger, so we don't have weird effects when the player goes backward and forward again). 