*Before getting into it, I must confess that I don’t find interesting the type of game that TANKS! tries to be. I notice the game **blend** and **déjà vu** without having any particular eye candy features. My goal in this project (as for all other assignments this semester) is to **dissemble** TANKS! and transform the game in something completely different and exploiting new mechanics to create (or test) a **unique** user experience.*

# Ideas // 02.05.18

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

# Rough prototype // 02.12.18

![](https://github.com/charlesDouc/CART-415/blob/master/screenshots/dialogue.png)

Well... Forget about all the ideas above, I kind of ditched them while working on them. Actually, after making some grey boxes for the *Tank Orchestra* and the *Hot/Cold*, I realized that something was missing. I like the idea of communication between the conductor and the tank musician in the orchestra concept. I also found the hide and seek gameplay coming out of the hot and cold concept. So I decided to merge those two aspects together and that's when *Dialogue* came up. 

#### The concept

*Dialogue* is ambitious. I failed again to make a reasonable size project knowing how much time I have to make it. However, I work on things that I want and like to make. Anyway. The concept of *Dialogue* is based on communication. The player controls this little tank that encounters a weird floating object in a vast empty area. This unknown object emits lights and weird noise. When the player came close to it, the object start playing tones and activating spotlight before fleeing away on another part of the map.

This concept is obviously based on the famous [scene](https://www.youtube.com/watch?v=S4PYI6TzqYk) of the movie *Close encounters of the third kind* (Steven Spielberg, 1977). Communication between two entities that don't understand each other. That's why the tank would have tools to communicate, and since this project is oriented toward sounds (and part of languages are made from sounds), would be based on music notes. 

#### The landscape

I want the world to be vast and empty. My main focus is not to have lots of elements into the scene, but being able to see the entity from everywhere on the map. At first, I thought of a desert environment, but after some reflexions, I think it would be more interesting to have a rocky one (since the original game of TANKS! is taking place in a desert). Also, I don't want to be cliché with the alien subject, often linked with South States of the USA. 

#### The end scene

For me, it's important for this project to have a unique ending. While my previous experience with lights and camera was pretty much in the abstract zone, I want to develop a more narrative field with this concept. I still don't know how it would end, but what certain is that this prototype will have a beginning and an ending. I have some ideas for how this could happen, however, I want to do more research before writing that down.

# Dev update // 02.19.18

So far so good. I must say though that I'm having a blast right now working on this project and that I probably pass too much time on details. **Anyway**. When I began working on my sad empty scene in Unity, I kind of felt lost on what to do first. That's why one of my first moves was to write down a basic *UML* to guide me on the structure of my game. Even if I know that my code will get much more complex, I think it's a good lace to start.

![](https://github.com/charlesDouc/CART-415/blob/master/screenshots/dialogue_uml.png)

Although, I must be honest, I don't know yet how I will be able to write down half of the script that is required for this game. Especially how the two objects will be able to talk and understand each other.

#### The camera

First problem. I want a dynamic and modular camera (since the player would want sometime to look up in the sky to see the entity. I decided to use one of the prefab cameras that are in the Unity Standard Assets. At this point I had two options, to go with the free cam or with the multi-purpose one. Two have advantages and inconvenience. The free camera is nice because the player can look around while the tank is moving. Although, it doesn't stick with the tank's back (making the camera really annoying). That's why I decided to go with the multi-purpose camera. It sticks with the back of the tank and I added a script to implement Y orientation depending on the user's mouse Y axis. It is still not perfect, but it's a start.

#### The tank

Since I want a landscape for this prototype, I decided to use the easy way with creating a terrain where the tank can navigate on it. Sounds easy, right? Well, once you deactivate its freeze positions, everything looks fine and it's even surprising to see how the tank sticks on the ground without any constrain. Problems come when the tank collides with other objects in the scene. The way it’s physic works may make it fly in the air like a thunderbird show. I tried to fix it in some way, but did not succeed, and since I don't want to put too much time on the tank movement rather than the sound mechanic, I decided to cheat by putting a reset rotation input for the player. It will change. 

# The Entity 02.23.18

While working on building my game and write down some script. I used a giant black sphere to represent the entity. I didn't want to focus too much on the design before finishing writing the mechanic. That last one took me some time to make it work, but now, it's completed. I must say that with my only one year experience with scripting, this has been the most complex mechanic that I needed to build. However, it just helped me confirm that I enjoy spending many hours in a row just looking at coloured and well-organized text. 

The communication works like that. The tank has 8 notes that he can play (do/1, ré/2, mi/3, fa/4, sol/5, la/6, si/7 and do/8). If the player is near the entity, this one will emit a small sound that gives feedback to the player that it is listening to him. Amazing. Now, the player's next 6 notes will be recorded and sent to the entity object as an array. The entity will analyze this last array and see if it understands it by comparing it to know sequences. A sequence looks like that : {1, 3, 2, 5, 6, 7}. If the entity knows it, it will answer the player and do something relevant. If not, it will emit a random noise and fly somewhere else on the map.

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
		// Return the result of the analyze
		return same;
	}
```

*The analyze function to see if the entity knows a sequence*

Now that the communication is done, I could turn and focus on what my entity will look like. I already liked the way it looked in the rough prototype, but it was made roughly and it was slowing down the application of mac. I first made a super too massive entity that broke my mac so many times. It took me so much time assembling it and felt like a failure when it didn't work after my convert-ion windows/mac. **(Figure 1)**.

I decided after that to simplify the object by reducing the number of mesh it was holding. I then opened Blender, modelled and entities, textured it  in Substance Painter and trow it finally in Unity. It worked fantastically **(figure2)**. My fps on mac stayed high and stable. It was perfect, but not on the style. I found that having a rigid and symmetric object broke the flow with the cartoonish style of the original *TANK!*. Besides, I really liked the feel of having tanks popping out and merging together on a sphere. 

I finally decided to look back at my first instance. I simplified it a lot, but still was making my game crash on Mac. In a last hope gesture, I started deleting everything the tanks inside the entity object didn't need. That left most of them with only the turret and the emission inside their canon. However, even if my fps goes down a bit on Mac when the entity is in view, it's stable and fluid. Added some rotation to the *rings* of tanks, et voilà! I found the organic, imperfect and tankish looking and feel I wanted for my entity **(figure 3)**.

![](https://github.com/charlesDouc/CART-415/blob/master/Screenshots/dialogue_entities.png)

# The ending and details // 02.25.18

Once the basic mechanics done, I started to get into the meaning and narrative stuff. As I mentioned in my rough prototype entry, I want to have an ending with this game. I don't find it rewarding and fair for the player if he's been struggling to communicate with the entity, without really having an outcome from the dialogue. However, I don't want to have an ending too easy to get. After all, communication between two individuals that don't understand each other needs some time to work. That's when I decided to have an ending notes sequence. A specific arrangement that will trigger the end scene. 

#### The puzzle

To be able to learn the secret sequence, I placed under each entity flee position a clue to resolve the enigma. I also stylized each clue with some scenery that is linked to the narrative (I won't say much of the narrative for now). **Solving the puzzle requires long-distance travel, illustrating how hard it can be to learn a new language**. I won't say the puzzle answer here, but I'm assuming a very little number of players will go all the way through it. I'm guessing they will get annoyed by not understanding what the entity wants. Which, in my point of view, does reflect the difficulty to communicate with someone that doesn't speak the same language.

#### The end

I really like the end scene. It's a mix of lights and music at the same time. If you make it there, enjoy the show. I passed a lot of time polishing this scene, knowing that only a little percentage of the players would get there. I've heard somewhere that triple A video games today put more time and efforts at the beginning of a game than the end, because not 100% of the players will get there (I really **DON'T** remember where I read about that. Sorry, will try to find the reference). I think it's a shame. Players deserve better ending than a full-action beginning. After all, they went through all your games. The least you can do is to say thank you with an interesting ending. Anyway. I'm actually working on a project around this idea, but that's off topic. Getting back on track, I wanted my ending of *Dialogue* to be a personal message from the entity. Like if the end notes sequence is a memory, a confession, a proof or simply an emotion. The entity will bring you to a place to show you something about what happened? Or will happen? Hint hint. If you see this scene while playing, congratulations, you did it. And once there, try to communicate again with the entity, just to see what's happening.

![](https://github.com/charlesDouc/CART-415/blob/master/Screenshots/dialogue_ending.png)

#### Pre-made tones

This is something I got obsessed with and that nobody will really try. But the moment you know about it, it's fantastic. I put into the entity script some premade sequence that if the player does, the entity will respond and stay at the same (will not flee, but will re-listen to a new player sequence). Basically, I've picked some songs that you can do on a simple phone dialler. For instance, if you start the song happy birthday (1-1-2-1-4-3), the entity will continue the song. I've set a list of song sequence that the entity understand. My favourite is the Darth Vader theme from Star Wars (find it!). I passed too much time playing the game and only stay close to the entity, playing songs and wait for him to complete them.

# Conclusion // 02.26.18

This has been a journey. It was a real challenge to me since I never really played with sounds in Unity apart from only doing the Play() function. It was also a weird idea to decide to make all the sounds in the game (unless the ambiance sound in the main scene and the song in the end scene). I don't know if I have to be ashamed of making all my sound in **Garage Band** on my computer's keyboard. Anyway, it was fun going to play tones and trying to figure out what note sounds better (throwing me back in my childhood when I practised music).

![](https://github.com/charlesDouc/CART-415/blob/master/Screenshots/fullProtype_dialogue.png)

Will you like *Dialogue*? I don't know. Maybe. I think for someone who don't understand the language of the entity, this will be a frustrating journey, but for me, I don't know. Maybe I like it because I had a drastic change of language environment last year and felt a little bit in the unknown. It's weird. I'm kind of scared of letting other people playing the game and watch them falling to communicate with the entity again and again. But at the same time, that's the point of my game. Trying until you get it. 

#### The play testers

Oh boy. That was something! Before getting into it, I must say that my game can't be played in a single 5 minutes seance (15 minutes at least if you want to solve the puzzle). So even before having a play-tester set at my computer, I already kind of felt bad. Picturing that the guests would probably want to see other games than mine and from that fact won't get the point or won't try. Just hoping that this would end soon.

In fact in the whole hour, my computer was always in use, but I only had 3 play testers. Which is not a lot, but enough to understand the major problems of the game. First of all, the puzzle. It's too abstract. Nobody figured it and even my last play tester (who passed a really long time just wandering in the map to find each clue) didn't get it. I want the puzzle to be difficult, but not impossible. I should put something right at the beginning to explain a little more about the mechanic (in the environment tho, not with a UI text saying what is what).

![](https://github.com/charlesDouc/CART-415/blob/master/Screenshots/dialogue_puzzles.png)

Only my last play-tester saw the end. He took so much time to find the meaning of the puzzle that I kind of felt bad to say to him, "Sorry! Better chance next time!" Someone mentioned me that they don't know if it's a negative answer or a positive one when the entity is doing some random noises. Which is understandable. I should do something clearly negative with the random noises (maybe with heavy noises).

I got a lot of good reactions toward the style of the game. That felt good at the beginning only to note down after-all that I didn't really have feedback on the core mechanic. I think since my game says nothing on how to communicate with the entity, it's hard to understand properly the mechanic as I do.

Overall, it was a good play-testing session. On a more ironic aspect, I found funny that while the play testers tried my game, they often talked with each other in Danish. Leaving me not understanding the meaning of their conversations. I thought the situation reflected in some way the one that I illustrated in my game, making some inception effect!

#### What's next

I think my job with *Dialogue* is not over. I want to tweak some elements to help guide the player on what to do. I probably let too much white space between the mechanic and the players. I need to link them now. The game is totally playable in the current state, but I'll make an update this week. It will get over those points: 
* Visibility of the mechanic
* Add some bit of scenery to help guide the player
* Simplify the puzzle
* Modify the random noises
* If I have time, I'll fix the collision with objects and the tank

That's it for now. Hope you'll like it. That was **Dialogue**. Enjoy.

CD

## Builds
- [Mac build](https://drive.google.com/open?id=1gIbwvquw86Z3oEWmQjwKPU-C-8I-m2mK)
- [Windows build](https://drive.google.com/open?id=1xv1u-0GmZZKdmPKXwh4BXEBWUOzNH1QM)