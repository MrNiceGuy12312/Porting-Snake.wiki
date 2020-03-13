Welcome to the Porting-Snake wiki!


                                                 SNAKE

                                              
                                           Mike Jenkins – Lead
                                             Haris Salihagić 
 

                                           1.0 OVERVIEW/STORY
In this game, made using the SDL2 library, You will play as a hungry snake looking to increase its size by eating “fruits”. The more fruits you eat/obtain the larger you get and the higher the score becomes. See how large you can get before outgrow your living space.

                                            1.1 CORE GAME PLAY

                                                  PLAYER
•	The player will move up and down left and right using the arrow keys.
•	The player will move the snake over each fruit to gain a higher score. 
•	The objective is to see how big you and your score can get by eating “fruits”.
•	The player will try to avoid the enemy if he does not it will end up with the result of endgame.


                                                  FRUITS
•	Fruit will spawn randomly each time the game is started.
•	Once the fruit has been consumed by the snake the fruit will spawn in another random position on the screen.
•	Each time the fruit has been consumed the score will increase by 1 and the snake(player)’s tail will get one block 
        bigger.

                                                   TAIL
•	If the player crosses paths with the tail in any direction the player will end the game.


                                                   ENEMY
•	The enemy AI will follow the players movements by way of waypoints set buy the player when they make a change on 
        the axis, example: if player moves up, enemy moves up.

•	The objective will be to gain as many fruits as possible before you are thwarted by the enemy snake.

                                                 1.2 UI/HUD
 
                                                 START-SCREEN
•	The game will load with the Snake game title as well as appropriate rights. 
•	Once the user/player has hit enter then the game will start, loading up the play-screen.

                                                 PLAY-SCREEN
•	The player will have a score in the top right screen letting he/she know how many fruits they have consumed.

                                                1.3 END GAME
•	The game will end if the player touches his tail once.
•	The game will end if the player crosses paths with the enemy A.I.
                                                    
                           1.4 ENVIRONMENT ELEMENTS(environments, characters, weapons, etc.) 
•       There will be 2 Characters in the game and that is the Snake and the Enemy Snake.
•       The environment is going to be like a backyard a bunch of grass and mud spots with fruits around 
        The area for the player to collect.

                                  1.5 INTERFACE USAGE(keyboard, controller, etc.) 
•       The interface will be on keyboard with the usage of the Up,Down,Right and Left Arrows

                       1.6 MENU AND GENERAL GAME USAGE (play / pause / settings / credits / etc ...)

•       The Game doesnt have a pause screen but does have a Controls menu and a Game-Over Screen(if there is enough time a 
        Credits or pause menu will be added)

                                               1.4 OPTIMIZATION

                                                   PATCH 1.0
•	Our team optimized the controls to better suit the actual arcade classic of Snake, we were able to utilize 
        Boolean's to disable certain movements during certain inputs, it is unfortunately not up to par with the classic 
        but as of now we are satisfied.

•	Our team was able to utilize a queue to help our tail elements keep track of waypoints during each axis change 
        that the player would make allowing the snake parts to “follow the leader”. 

•	Unfortunately as of yet we are unable to create the classic experience using the framework we currently have 
        implemented at this time and further optimization is needed to recreate that experience.
                                                   PATCH 1.1
•	Our team will be creating an enemy A.I to follow the players movements we will attempt to make the player drop way 
        points for our A.I to follow.
•       We added SFX to the player so now whenever you “eat” a fruit you will hear a chomp.



•	Our team in the future will attempt to implement a more polished version of our menu system, detailing how to play 
        the game as well as what the objective is.

•	We hope to polish our movement to the point where it replicates the classic snake feel by the next patch.


                                                  PATCH  1.2
•	Our team added textures to the games level, player and enemy as well as the fruit(s).

•	We update the intro sound to be the classic metal gear solid alert sound.

•	We updated our game to have music while the user plays.

•	We’ve made a controls menu to show the player what controls to use while playing as well as a little detail on how 
        to play.

•      We updated our A.I snake to be more accurate when following the player to increase the play value of our game.

