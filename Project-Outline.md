# Game Description

The game will have the following layouts for every 5 levels:

1. Chicken Palooza: rows of chickens, player shoots them to gain points, chickens drop eggs that the player has to avoid
2. Avoid the Eggs! : player must avoid or shoot very large eggs dropping from above (no chickens)
3. It's Raining Chickens: player must avoid or shoot chickens and their egg droppings from above (similar to layout 2)
4. Bouncing Chickens: player must avoid or shoot chickens and their egg droppings coming in from every direction
5. Big Boss: One HUGE chicken with 50 lives appears on screen and rapidly drops eggs

The format of the level and and number of lives the adversaries have (difficulty of killing them) will change on every level, but the format will repeat every 5. For example, level 1 and level 6 will have the same layout (Chicken Palooza) but the difficulty of killing the enemies on level 6 will be significantly higher. General formula: On level n, the format will be the same as level n%5 and n/5 + 1 is the number of enemy lives. Player chooses avatar from among the class. Player starts with 3 lives and loses lives from coming in contact with eggs or chickens. Killing chickens will result in 100 points. 

# Programming Problems

Our programming tasks, ordered by priority:

1. Display scoreboard through the game and overall rankings at the end of the game
2. Shoot rockets with arrow bars and aim with arrow key (keyboard input)
3. Create image objects that react according to the rules of the game (shooting, moving, etc.)
4. Reset lives on each level
5. Increase difficulty of killing through each level
6. Incorporate sound effects and background music
3. Class Descriptions

# Classes
Driver class - This class creates the frame and implements all the classes.

Display class - This class displays the correct layout according to the level.

Chicken class - This class creates chicken objects with lives according to the levels. The chickens will drop eggs and react to the player's hits.

Egg class - This class creates egg objects that drop down and kill the user.

User class - This class creates the user with the chosen avatar. The user will be able to shoot rockets with keyboard input and will move around the screen to avoid chicken objects.

Scoreboard class: This class is for the scoreboard object that will keep track of the player's points.

# Division of Labor

Natasha: Audio and general sound effects, shooting the rockets, picking avatars, and debug.

Silanur: Update points, reset lives, design overall look, and chicken class.

Anne: Scoreboard, driver, using the user class.