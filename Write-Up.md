### 2019 Programming Assessment
To start with I had to come up with an idea for a game. Seeing as it is to be designed for seven year olds, I thought it would be cool to let them play as a futuristic person and have the thing their dodging be missiles.

### Inputs:
Player's name, number of lives, click to stop and start the game, pressing up, down, left and right arrows to move a person up, down, left and right

### Outputs:
Display score, number of lives remaining, the player's name, cars moving right to left, and the person moving up, down, left and right.

### Variables:
Lives as integer, score as an integer, area as a rectangle, a person as bitmap

### Processing:
The program needs to move the cars across the panel from right to left. The program needs to check for collisions between the person and the Cars, and whether the Cars have passed the player and hit the right edge of the screen; then update the score and lives appropriately. If a certain score is reached, the cars speed increase. Another timer will be used to animate the cars, and another to animate the person. The program also needs to check for a key down event to see whether the up, down, left or right arrow key was pressed, to move the person. There will also be a key up event to allow for smooth movement.

### Pseudocode
Display the initial screen (or title screen if have time).

Declare the variables to be used.

Display instructions

get a valid player name

get a valid number of lives

once both are entered, grey them out disabling later changes and unlock start button.

When the user clicks ‘Start’, enable timers to start the game.

Repeat

Move Cars across the screen.

Move the player’s character left, right, up or down in response to the arrow keys.

If a car reaches the Left of the screen then

Place car back on the right of the screen Increase score by 1. Display the score. If a car hits the player’s character then

Decrease lives by 1 Display the score. If lives reach 0 then display game over screen.

Until user clicks the ‘Quit’ button or game is over.

### Initial Game Design
![](https://github.com/LukeArnoldHoonCartel/Drift_King/blob/master/Drift%20King.png)