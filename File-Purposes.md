## Deployment Controller
Handles user actions unique to the deployment phase, eg ship placement.

## Discovery Controller
Checks if the user's fire location hit an enemy.  Also opens the game menu if the esc key is pressed.

## Ending Game Controller
Draws the end of game screen with win/loss state and waits for the user to press a key to show high scores.

## Game Controller
Keeps track of which state the game is currently in.  Starts the game with AI difficulty based on user choice.  Plays the AI's turn.  Plays various animations.

## Game Logic
Top level of the game.  Creates a window, loops until game is quit.

## Game Resources
Loads all resources used in the game.

## Game State
Declares all states the game can be in.

## High Score Controller
Collects score information, including user's alias, and saves it into the high scores text file.

## Menu Controller
Draws the menu and handles user input regarding the menu.  Also controls the pause menu.

# Utility Functions
Checks if the mouse is within a grid square.  Draws the full field (likely used in after-action report).  Draws one player's screen (user or AI) with all information they are allowed to see (ie can't see other player's ships).  Draws various animations and images.