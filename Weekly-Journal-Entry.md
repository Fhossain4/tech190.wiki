Week #1 -
I installed Unity Hub
- This took around 25 minutes to install with Visual Studio 
- I explored around the different tabs
- I took interest in the learning tab in which Unity provided free tutorials on creating specific game genre's 
- I may utilize one of the learning tabs for the Final Project / My Game Idea 

I explored the textbook
- Looked at the variety of genres 
- The main genres I am brainstorming on are:
*Rouge-Likes > RPG elements and in-game "death" not being the end (typically means more work though)
*Platformer > simpler and much easier to do
*Action > can get complex but have many ideas like a "bullet hell" game
*Adventure > very simple but most likely will be mixed with other genres
*Shooter > like I mentioned with Action
- Probably looking towards 2D game considering the limited time and easier development

Ultimately, still brainstorming but exploring different genres and doing some research. 

Week #2- 
I have completed my Flappy Bird clone assignment a few takeaways:
- Fairly easy with understandable tutorial video to Unity
- Took me about one day (4 hours to complete the base game) 
- Although I completed, I want to add my own features and add my own twist
- I still have to create a video which I will do on Monday

Problems I had with flappy bird:
- The UI is still a bit complex to me but I do understand core functions and how scripts work
- Assets were hard to deal with (I took pictures from Google and tried to add it in Unity) 
- The pipe asset was a bit of a nightmare to bug test especially with no unity experience
- I tried to widen, shorten and manipulate the asset in order to make the game playable
- I found out that I had one of the codes wrong in pipe spawner script with "float highestPoint = transform.position.y + heightOffset;"  My code was "float highestPoint = transform.position.x + heightOffset;" 
- The small error was the x and y in tranform.position.x. I understand why now as I was confused as to why pipes were rendering off screen until now 
- With the error/bug I had, I now know the importance of looking back at the code, even small details make a difference!

Brainstorming on what I should do:
- Focus on creating a simple map where you explore different rooms and may find collectibles
- Adding enemy AI is something I should look into (as well as combat)
- I'm looking for many different types of free assets from Unity store and Itch.io
- I'm also looking for tutorial YouTube videos which can help me
- Here's one video I may utilize for the entire project: https://www.youtube.com/watch?v=wJb_NJ1x8XE&list=PLyVF7UrIzKrl1eEipJGd-w9U3ssq5qKPq

Week #3- 
MIDTERM WEEK

Decided I should ultimately create a game that was feasible given the time
- Moved to creating a fighting game genre
- Don't want to over complicate on mechanics 
- Did some research and I am following a YouTube video

Prototyping:
- Started on the project with a basic UI interface start screen 
- Went to another scene and added assets from the Unity Store
- Added a solid ground where characters can walk on. Used a Box Collider on this rectangle (without it, characters will fall through)
- Created a simple character with both a box collider (so it can walk on the ground) and a rigid body 2d (so it has physics added and can move) 
- Did a simple walk script so the character can move left, right, or jump on the ground 


Further Prototyping (later in the week):
- Decided to do a sizeable amount of work this week
- First thing I did was add a health script onto a "dummy character"
- This script gave the dummy character 100 health and when attacked by character, it will lose 5 health
- In order to make this work, I made a game object within the player called punch and kick (both had special sprites) and added box colliders onto their attacks 
- What this essentially meant is that everytime I press J or K respectively to do the animation, anytime the boxes are within the enemy characters actual box collider itself, it will do damage (otherwise known as a hitbox!) 
- Basically, have the basic foundations of a fighting game done, and all that's left is UI, which will be done later this week.

