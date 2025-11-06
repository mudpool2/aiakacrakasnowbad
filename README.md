# Unity game design: Part 2
The objective for this part is to plan my end-of-year software design project. We have the choice to create a game or a simulation demonstrating my understand of the principles and my ability to solve real-world problems through technology

                               

**Identifying a Need:** 
For this assesment task, I will be building off my previous snowman game built in unity where the snowman completes multiple levels.  My game will need to address a story where the snowman needs to complete to find his purpose. 

At the end of each level, my snowman will collect a peice of equiptment from the winter sport (Level 1: a snowboard, Level 2: A taboggan, etc.). In my first submission for the game, I will only have three levels submitted as they are just simple platformers with obstacles to dodge. Throughout the rest of the year, I am going to watch tutorials to create another 3 levels, with enemies that move and maybe even a final difficult level that uses the 6 artifacts you obtain throughout the game

**Requirements Outline:**
- Inputs: I need a couple inputs to allow my character to complete actions from my keyboard like movement or jumping
- Processing: I need game logic like collision and hitboxes where the game will know if something collides with it
- Outputs: I need the inputs to make it actually do something, like moving the sprites
- Transmission: Realisticly, i wouldn't need any transmission features as I play for my game to be single player
- Storage: An overall score will be constantly updated to show progress



**Functional Requirements**
- Easy and simple controls where its easy to learn and interact with the game
- Core mechanices and gameplay like movement and interaction with the world
- Scoring of how well the player is doing
- Overal stage progression
    - Level 1: Snowboard
    - Level 2: Toboggan
    - Level 3: Ice Skates
    - **First Submission**
    - Level 4: Ski's
    - Level 5: Hockey Stick
    - Level 6: Climbing Gear
    - **Final Product**

**Non-Functional Requirements**
- Performance like how fast it runs
- Graphics as I am limited to pixel art
- Compatibility on other devices (Most likely only web or PC)

**Social and Ethical**
Equity is the fairness and justice in an opportunity when people have different needs.

Accessibility is how usable my game is for everyone
- My Game will incude special features to allow everyone to play. I could implement text on the screen to help players understand controls, as well as making them simple for anyone to understand. I will make the levels easy to follow, but not too easy that its boring.

Privacy and Data protection
- The only data really being stored is your current progress and maybe your highscores, as the game will have no online interaction. This allows for all data to realistically be safe as no other data is being taken without consent.

Fairness and Represnentation
- The snowman is a neutral character, with no features that could be seen as somewhat discrimination or hate. Future enimies will be created for all people to ensure players feel respected.

Mental and Emotional Well-Being
- The game promotes a positive journey of the snowman finding himself through what he loves; Winter sports. This gives the game a sense of growth and joy as the player expereinces his personal discovery of his purpose


### PMI table of other games

| Game              | Pos                                                                                                                                       | Neg                                                                                                  | Implications                                                                                                                       |
|-------------------|-------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| Super Mario Bros ![alt text](image-6.png)  | The game has many levels which are all different and complex in their own ways, while following a main story                             | The sprite work isn't the best, as well as many different game-breaking bugs and glitches             | Avoid having repetitive gameplay; ensure each level gets harder and more interesting                                              |
| Cuphead   ![alt text](image-3.png)        | The game's visual design is amazing as it was hand-drawn. The boss fights themselves are incredibly hard but very rewarding, with a giant range of bosses all increasing in difficulty | Only boss fights, so there's no real platforming except for about 3 out of 50 different boss fights   | A great range of enemies; if I end up adding a boss, make it hard but very rewarding                                               |
| Hollow Knight ![alt text](image-5.png)    | One of the best games I have played personally due to its incredibly hard and punishing gameplay, but incredibly rewarding. A massive range of areas all having complex platforming, with great game progression through upgrades. All this follows a major storyline | The only downside is that many people can or will give up due to its hard gameplay                    | To incorporate rewarding gameplay, and if I end up adding different upgrades through levels, I need to consider how they progress |




### Flowcharts and Pseudocode

I need to make a flowchart and Pseudocode for every functional requirment in my game. These inclde:
- Movement
- Artificat collection leading to level ending
- Scoring (based on time)

**Movement**

The flowcharts and Pseudocode provided on the google classroom is exactly what mine are going to look like.

*Flowchart*
![alt text](image-7.png)
*Pseudocode*

    BEGIN Movement
    INPUT userInput
    If "A" or "<-" is pressed
        Move player left
    Elif "D" or "->" is pressed
        Move player right
    Elif "W", "^" or "SPACEBAR" is pressed
        If player is touching the ground
            Move player up


**Artifact collection**
*Flowchart*
![alt text](image-8.png)

*Pseudocode*


    BEGIN ArtifactCollection
    IF player touches artifact
        Remove artifact from scene
        Trigger level end sequence
        Load next level or show completion screen

  
       

### Story Boards

**Full game story board:**
![alt text](image-9.png)


**Splash screen story board:**
Scene Layout:
- Background of dark sky
- Title Snowmans Snowgame
- Buttons play and quit
- UI mouse movement

Assets required:
- Buttons
- Background

Code
- Play button click > play level 1
- Quit button click > force quit game

Animations
- none for the starting intro


**Level 1 story board:**
Scene Layout:
- Background of dark sky
- Platfroms with hot coal obstacles and gaps

Assets required:
- Snow man sprite
- Platform tiles
- Obstacle sprites (Hot coals)
- Artifact sprite

Code:
- On arrow key or A,D > Move snowman
- Space bar or w > Jump
- Collision with obstacle > Remove player hitbox to fall through void
- On collision with voic > kill player
- On collision with Artifact > remove from scene and move to next level

Animations:
- Snow man running and jumping


### GANTT chart
![alt text](image-10.png)

Using the scaffold given, My gannt chart shows my overall progress

## Evaluation
My goal was to create half of my game in time for submission on the 7th of november and finish it off in the last half of term 4, and I feel as if I have compelted this. My Unity platformer game is not only a game to play, but also somewhat creates a story of a snowman finding himself through these artifacts he collects, with obviously the story not being finished in this first submission. I plan to make the story more obvious and add a final challenge he has to overcome with all the artifacts he collected on his journey. I have overall gone through most ethical aspects and technical aspects of creating a game, and I plan on using tutorials to figure out information I don't know in Unity

Overall, I feel as my first half of the game doesn't feel full, but still covers the main aspects that a platformer game would have. I feel as my biggest enemy was time management myself, as I left all theory aspect in the last 1/6th of the time I had, as well as halfway through my game getting deleted.
