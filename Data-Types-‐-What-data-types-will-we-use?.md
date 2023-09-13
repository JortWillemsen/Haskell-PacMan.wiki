_Kort waarom data types gedefinieerd moeten worden wat ze zijn_ ... 

However, before defining data types, it is important to know how Pac-Man is designed. Pac-Man is a video game in which the player plays as Pac-Man in a maze where the player is pursued by four ghostly enemies [BRON]. These four ghosts can be distinguished by their colors: red (Blinky), pink (Pinky), cyan (Inky) and orange (Clyde), and each one has its own behaviour [BRON]. Blinky actively pursues Pac-Man, maintaining a direct chase, while Pinky and Inky strive to strategically position themselves ahead of Pac-Man, often attempting to corner him. Clyde, on the other hand, alternates between pursuing Pac-Man and evading him [BRON]. If the player is hit by one of the ghosts, the player loses one of their three lives [BRON]. Accordingly, one of the goals is to flee from the four ghosts, but in addition, the player must eat all the dots that lie in the paths of the maze to move to the next level [BRON]. 

If you eat a certain number of dots, a bonus object, often a fruit, appears under the center square that earns extra points if you eat it [BRON]. The maze also has two "warp tunnels" on the sides that allow you to quickly travel to the other side [BRON]. Moreover, in the corners of the maze, you will find large "energizers" or "power pellets. [BRON]" When you eat these, the ghosts turn blue and disoriented, changing direction [BRON]. Pac-Man can then eat the blue ghosts for extra points [BRON]. After they are eaten, the ghosts respawn in the center of the maze [BRON]. Eating consecutive blue ghosts increases their point value [BRON]. Eventually, blue ghosts flash white before returning to normal after a while [BRON]. 

The levels are denoted by icons (e.g., a cherry or strawberry) at the bottom of the screen indicating how many points a player has [BRON]. As the player advances in the game, the difficulty increases [BRON]. The ghosts gain speed, and the effectiveness of energizers diminishes over time, eventually vanishing completely [BRON].

# The Data Types
Now that the context of Pac-Man is clear, the data types can be defined. 

_Pac-Man is a video game in which the player plays as Pac-Man in a maze where the player is pursued by four ghostly enemies._
From this sentence it becomes evident that one data type we need is _Ghost_, meaning:

data Ghost = Blinky
           | Pinky
           | Inky
           | Clyde

_Uitleggen waarom en wat we ermee kunnen doen._
