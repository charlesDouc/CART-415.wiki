*Before getting into it, I must confess that I don’t find interesting the type of game that TANKS! tries to be. I notice the game **blend** and **déjà vu** without having any particular eye candy features. My goal in this project (as for all other assignments this semester) is to **dissemble** TANKS! and transform the game in something completely different and exploiting new mechanics to create (or test) a **unique** user experience.*

# Ideas 02.05.18

#### Tank orchestra

This one is from boring mini games that 3D platform used to have (for no reason). Let's use for example one present in **[Banjo-Kazooie](https://www.youtube.com/watch?v=3zO4vXKtysY)**, in the belly of a turtle living in the swamp world. The rules are simple, there is a bunch of different turtles, making different sounds. They do a series of notes, and the player needs to memorize the sequence to redo it. With my idea, I don't want to have a prefab sequence necessarily, I prefer having an orchestra of tanks. The player will stand on a podium, and be the conductor. Shooting tanks will emit an instrument sound on impact. Shooting multiple shells would create chaos and cacophony. 

#### The recording

Probably my most absurd idea for this project. It takes place in a studio, and the player is in the post-production panel. From the window, you can see a tank in front of a microphone. The tank plays different air of saxophone at the end of his canon (making low notes when pointing down, and high notes when pointing up). The player could play with the panel to change the rhythm, or add effects to the record. Basically, in this concept, the player doesn't play a tank (or maybe?). He is playing the role of remixing the audio for the upcoming album of a popular saxophone tank player.

#### Bat vision

In this prototype, the player is exploring an environment. Although, all the environment is hidden in darkness. To be able to see, the player can hit space to release a sonic noise (coming from the canon) that reveals the edge of the world. This is base on how bats can orient themselves with ultrasound. The environment won't have colours, but when the sound is released (doing a ripple effect from the player), the edges of the object bright up in one single colour. Even if I found this idea appealing, I think this can turn the game into something much more similar to my first project with lights and cameras. If I decide to go with this idea, I need to figure out a way to produce something unique about the environment. 

#### Hot/Cold

Like in the bat vision idea, the player will navigate in a dark environment. His goal would be to find something. The process to achieve your goal would be the same as the hot/cold mechanic, but with sound. The closer the player is to the goal, the higher the pitch sound will be. On the contrary, if the player goes in the opposite direction from the target, the pitch will go lower at the same time. I think this idea can be interesting if I can create an appealing context for the game (having something unique in the sound effects). I think I can exploit the sounds to make a unique ambiance while minimizing the visual information to the player.

#### Tank hero

Having a **Guitar Hero** type of game, with tanks. I guess I can see a rhythm game made with tanks assets (having to shoot a precise moment). You could have 3 different "notes", each attributes to an angle from the hero tank's canon (up, middle, down). I picture the scene with the main tank on the left, and enemy tank going toward the player from the right in 3 different lines. When the enemy tanks/notes crossed a line, the player can shoot them, making a musical sound when the tank explodes. This can result in weird musical arrangement and can sometimes create something unique or just sound like a cacophony.

# Rough prototype 02.12.18

![](https://github.com/charlesDouc/CART-415/blob/master/screenshots/dialogue.png)

Well... Forget about all the ideas above, I kind of ditched them while working on them. Actually, after making some grey boxes for the *Tank Orchestra* and the *Hot/Cold*, I realized that something was missing. I like the idea of communication between the conductor and the tank musician in the orchestra concept. I also found the hide and seek gameplay coming out of the hot and cold concept. So I decided to merge those two aspects together and that's when *Dialogue* came up. 

#### The concept

*Dialogue* is ambitious. I failed again to make a reasonable size project knowing how much time I have to make it. However, I work on things that I want and like to make. Anyway. The concept of *Dialogue* is based on communication. The player controls this little tank that encounters a weird floating object in a vast empty area. This unknown object emits lights and weird noise. When the player came close to it, the object start playing tones and activating spotlight before fleeing away on another part of the map.

This concept is obviously based on the famous [scene](https://www.youtube.com/watch?v=S4PYI6TzqYk) of the movie *Close encounters of the third kind* (Steven Spielberg, 1977). Communication between two entities that don't understand each other. That's why the tank would have tools to communicate, and since this project is oriented toward sounds (and part of languages are made from sounds), would be based on music notes. 

#### The landscape

I want the world to be vast and empty. My main focus is not to have lots of elements into the scene, but being able to see the entity from everywhere on the map. At first, I thought of a desert environment, but after some reflexions, I think it would be more interesting to have a rocky one (since the original game of TANKS! is taking place in a desert). Also, I don't want to be cliché with the alien subject, often linked with South States of the USA. 

#### The end scene

For me, it's important for this project to have a unique ending. While my previous experience with lights and camera was pretty much in the abstract zone, I want to develop a more narrative field with this concept. I still don't know how it would end, but what certain is that this prototype will have a beginning and an ending. I have some ideas for how this could happen, however, I want to do more research before writing that down.

# Dev update 02.19.18

So far so good. I must say though that I'm having a blast right now working on this project and that I probably pass too much time on details. **Anyway**. When I began working on my sad empty scene in Unity, I kind of felt lost on what to do first. That's why one of my first moves was to write down a basic *UML* to guide me on the structure of my game. Even if I know that my code will get much more complex, I think it's a good lace to start.

![](https://github.com/charlesDouc/CART-415/blob/master/screenshots/dialogue_uml.png)

Although, I must be honest, I don't know yet how I will be able to write down half of the script that are required for this game. Especially how the two objects will be able to talk and understand each other.

#### The camera

First problem. I want a dynamic and modular camera (since the player would want sometime to look up in the sky to see the entity. I decided to use one of the prefab camera that are in the Unity Standard Assets. At this point I had two options, to go with the free cam or with the multi-porpose one. Two have advantages and inconvenience. The free camera is nice because the player can look around while the tank is moving. Although, it doesn't stick with the tank's back (making the camera really annoying). That's why I decided to go with the multi-porpose camera. It sticks with the back of the tank and I added a script to implement Y orientation depending on the user's mous Y axis. It still not perfect, but it's a start.

#### The tank

Since I want a landscape for this prototype, I decided to use the easy way with creating a terrain where the tank can navigate on it. Sounds easy right? Well once you deactivate its freeze positions, everything looks fine and it's even surprising to see how the tank sticks on the ground without any constrain. Problems come when the tank collides with other objects in the scene. The way its physic works may make it flew in the air like a thunderbird show. I tried to fix it in some way, but did not succeed, and since I don't want to put too much time on the tank movement rather than the sound mechanic, I decided to cheat by putting a reset rotation input for the player. It will change. 

# The Entity 02.23.18

While working on building my game and write down some script. I used a giant black sphere to represent the entity. I didn't want to focus too much on the design before finishing writing the mechanic. That last one took me some time to make it work, but now, its completed. I must say that since my begins with scripting last year, this has been the most complex mechanic that I needed to build. 

The communication works like that. The tank has 8 notes that he can play (do/1, ré/2, mi/3, fa/4, sol/5, la/6, si/7 and do/8). If the player is near the entity, this one will emit a small sound that gives feedback to the player that it is listening him. Amazing. Now, the player's next 6 notes will be recorded and sent to the entity object as an array. The entity will analyse this last array and see if it understand it by comparing it to known sequences. A sequence looks like that : {1, 3, 2, 5, 6, 7,}. If the entity knows it, it will answer the player and do something relevant. If not, it will emit a random noise and fly somewhere else on the map.

```csharp
bool analyse (int[] premade) {
		// create a bool and set it true
		bool same = true;
		// Compare the player sequence with any premade
		for (int i = 0; i < m_playerSequence.Length; i++) {
			// If at one point a value are not the same, 
                        // change the bool to false
			if (m_playerSequence [i] != premade [i]) {
				same = false;
			}
		}
		// Return the result of the analyse
		return same;
	}
```

*The analyse function to see if the entity know a sequence*

Now that the communication is done, I could turn and focus on what my entity will look like. I already liked the way it looked in the rough prototype, but it was made roughly and it was slowing down the application on mac. I first made a super too massive entity that broke my mac so many times. It took me so much time assembling it and felt like a failure when it didn't work after my convert-ion windows/mac. **(figure 1)**.

I decided after that to simplify the object by reducing the number of mesh it was holding. I then opened Blender, modelled and entity, textured it  in Substance Painter and trow it finally in Unity. It worked fantastically **(figure2)**. My fps on mac stayed high and stable. It was perfect, but not on the style. I found that having a rigid and symmetric object broke the flow with the cartoonish style of the original *TANK!*. Beside, I really liked the feel of having tanks popping out and merging together on a sphere. 

I finally decided to look back at my first instance. I simplified it a lot, but still was making my game crash on Mac. In a last hope gesture, I started deleting everything the tanks inside the entity object didn't need. That left most of them with only the turret and the emission inside their canon. However, even if my fps goes down a bit on Mac when the entity is in view, it's stable and fluid. Added some rotation to the *rings* of tank, et voilà! I found the organic, imperfect and tankish looking and feel I wanted for my entity **(figure 3)**.

![](https://github.com/charlesDouc/CART-415/blob/master/Screenshots/dialogue_entities.png)

# The ending and details


